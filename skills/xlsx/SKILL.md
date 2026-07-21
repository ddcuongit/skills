---
name: xlsx
description: "Use this skill any time a spreadsheet file is the primary input or output. This means any task where the user wants to: open, read, edit, or fix an existing .xlsx, .xlsm, .xltx, .csv, or .tsv file (e.g., adding columns, computing formulas, formatting, charting, cleaning messy data); create a new spreadsheet from scratch or from other data sources; or convert between tabular file formats. Trigger especially when the user references a spreadsheet file by name or path — even casually (like \"the xlsx in my downloads\") — and wants something done to it or produced from it. Also trigger for cleaning or restructuring messy tabular data files (malformed rows, misplaced headers, junk data) into proper spreadsheets. The deliverable must be a spreadsheet file. Do NOT trigger when the primary deliverable is a Word document, HTML report, standalone Python script, database pipeline, or Google Sheets API integration, even if tabular data is involved."
license: Proprietary. LICENSE.txt has complete terms
---

# XLSX creation, editing, and analysis

| Task | Approach |
|---|---|
| **Create** or **edit** with formulas/formatting | `openpyxl` — see gotchas below |
| **Bulk data** in or out | `pandas` (`read_excel`, `to_excel`) |
| **Quick look** at a sheet | `markitdown file.xlsx` — `## SheetName` per sheet; reads `.xlsm` too. No cell coordinates, so don't plan edits from it |
| **Read** a model (formulas *and* values) | two `load_workbook` passes — see gotchas |

> `openpyxl`, `pandas`, and `markitdown` are preinstalled — do not run `pip install` first; write the script and import directly. Only if an import fails (or the `markitdown` command is missing): `pip install` the missing package.

> Script paths below are relative to this skill's directory.

## Requirements for every output

- **Professional font** (Arial, Times New Roman) throughout, unless the user says otherwise.
- **Zero formula errors.** Never ship while `recalc.py` reports `errors_found`. If you think an error predates you, prove it: load the *original* with `data_only=True` and look at that cell. An error you introduced looks exactly like one you inherited.
- **Use formulas, never hardcoded results.** Write `sheet['B10'] = '=SUM(B2:B9)'`, not the Python-computed total. The sheet must recalculate when its inputs change.
- **Follow the user's spec literally.** Exact tab names, exact column headers, and the formula they spelled out. A redesign that computes something else fails, however elegant.
- **Document every assumption and hardcoded number** where the reader will see it — a cell comment, or an adjacent cell at a table's end. Cite a real source when one exists (`Source: Company 10-K, FY2024, Page 45, Revenue Note, [SEC EDGAR URL]`); when the number came from the user, say so plainly.
- **A workbook *you create* for someone to fill in** needs a short legend naming which cells to edit, and one example row of realistic values showing the expected format. Never add such a row to a file you were asked to edit.
- **Editing an existing file: match its conventions exactly.** They override every guideline here. Find its designated input cells first — a distinct font color, fill, or shading marks them — write only there, and leave every existing formula untouched.

## Recalculate (mandatory whenever the file contains formulas)

openpyxl writes formulas as strings with **no cached values**. Until you recalculate, every
formula cell reads back as `None` to anything reading cached values — `pandas`,
`load_workbook(data_only=True)`, and most previewers.

```bash
python scripts/recalc.py output.xlsx [timeout_seconds]   # default 30
```

LibreOffice computes every formula, the file is **rewritten in place**, and you get JSON:
`status` (`success` | `errors_found`), `total_formulas`, `total_errors`, and an
`error_summary` naming up to 100 cells per error type (`locations_truncated` says how many it
withheld — trust `total_errors`, not the length of the list). Fix what it names and run it
again. **JSON with an `error` key instead of a `status` means nothing was recalculated**, and
only that case exits non-zero — `errors_found` exits 0, so never treat a clean exit as a clean
workbook.

**A green recalc proves your formulas *evaluate*, not that they are *right*.** An off-by-one
range or a reference to the wrong row yields a clean, error-free file with wrong numbers.
Write 2–3 formulas first and check they pull the values you expect, before building out a grid.

**A workbook that links to another file loses those links** if you re-save it with openpyxl and
then recalculate. Such a formula reads `='[1]Returns Analysis'!$B$2` — the `[1]` is an index
into the workbook's external-reference list, naming a *separate file on disk*, not a sheet.
That file is rarely present here, so the cell's cached value is the only thing holding its
data. openpyxl strips that value on save; LibreOffice then has to resolve the reference for
real, fails, writes `#NAME?`, and deletes every link. `recalc.py` refuses to run in that state
— copy those cells' values out of the original before you save over them (`--force` overrides,
and accepts the loss).

## Choosing formulas that survive verification

LibreOffice implements fewer functions than Excel, and one it cannot evaluate becomes a
literal `#NAME?` baked into the file you deliver.

- **Prefer Excel-2007-era functions** — `SUMIFS`, `INDEX`, `MATCH`, `IFERROR`, `SUMPRODUCT` — which need no prefix.
- **Six post-2007 functions work, but only with an `_xlfn.` prefix**, because openpyxl writes your formula into the XML verbatim and Excel stores post-2007 names prefixed (its UI hides the prefix): `_xlfn.TEXTJOIN`, `_xlfn.CONCAT`, `_xlfn.IFS`, `_xlfn.SWITCH`, `_xlfn.MAXIFS`, `_xlfn.MINIFS`. Written bare, each yields `#NAME?`.
- **Never use `XLOOKUP`, `XMATCH`, `SORT`, `FILTER`, `UNIQUE`, or `SEQUENCE`.** The runtime's LibreOffice cannot evaluate them under *any* prefix. Newer builds do evaluate them, but they are spilling array functions and an openpyxl-written file has no spill metadata, so only the top-left cell of the range gets a value — and `recalc.py` reports `total_errors: 0` on the truncated result. Use `INDEX`/`MATCH` for lookups, and sort, filter, and de-duplicate in Python before writing the cells.
- A formula LibreOffice could not parse is written back **lowercased** — a quick tell beside a `#NAME?`.

## openpyxl gotchas

- **Reading a model takes two loads.** `data_only=True` yields cached values with the formulas gone; the default yields formula strings with no values. One pass cannot give you both.
- **`data_only=True` is destructive if you save.** That workbook has no formulas left, so saving replaces every one with a literal — permanently.
- **`data_only=True` on a file openpyxl just wrote returns `None` everywhere** — run `recalc.py` first. (A formula whose result is `""` also reads back as `None`.)
- **Merged cells: write the top-left anchor only.** Every other cell in the range is a `MergedCell` whose `.value` is read-only.
- **`.xlsm` loses its macros unless you pass `keep_vba=True`** to `load_workbook`.
- **A sheet name containing a space must be quoted** in a cross-sheet reference: `='Assumptions Inputs'!$B$5`. Unquoted, it evaluates to `#VALUE!`.

## Financial models

Unless the user says otherwise, or the existing file already does something else.

**Color:** blue text (`0,0,255`) for hardcoded inputs and scenario levers · black for formulas ·
green (`0,128,0`) for links to another sheet · red (`255,0,0`) for links to another file ·
yellow fill (`255,255,0`) for key assumptions and cells the user should fill in.

**Numbers:** currency `$#,##0`, with the unit named in the header (`Revenue ($mm)`) · zeros
render as `-`, including in percentages (`$#,##0;($#,##0);-`) · negatives in parentheses ·
percentages `0.0%`, **stored as fractions** (`0.15` renders `15.0%`; storing `15` renders
`1500.0%`) · valuation multiples `0.0x` · years as text (`"2024"`, never `2,024`).

**Structure:** every assumption in its own labeled cell, referenced by the formulas that use it
(`=B5*(1+$B$6)`, never `=B5*1.05`) · formulas consistent across every projection period, since a
lone edited cell mid-row is the commonest silent error · guard denominators that can be zero.

## Dependencies

`openpyxl`, `pandas`, `markitdown` (pip, preinstalled — install only if an import fails or the command is missing) · LibreOffice (`soffice`, auto-configured for sandboxed environments via `scripts/office/soffice.py`)

---

## Bản dịch tiếng Việt

# Tạo, chỉnh sửa và phân tích XLSX

| Tác vụ | Cách tiếp cận |
|---|---|
| **Tạo** hoặc **chỉnh sửa** với công thức/định dạng | `openpyxl` — xem các lưu ý bên dưới |
| **Dữ liệu số lượng lớn** vào/ra | `pandas` (`read_excel`, `to_excel`) |
| **Xem nhanh** một sheet | `markitdown file.xlsx` — mỗi sheet là một `## SheetName`; cũng đọc được `.xlsm`. Không có tọa độ ô, nên đừng dựa vào đó để lên kế hoạch chỉnh sửa |
| **Đọc** một mô hình (cả công thức *và* giá trị) | hai lượt `load_workbook` — xem các lưu ý |

> `openpyxl`, `pandas`, và `markitdown` đã được cài sẵn — đừng chạy `pip install` trước; hãy viết script và import trực tiếp. Chỉ khi import thất bại (hoặc lệnh `markitdown` bị thiếu): `pip install` gói còn thiếu.

> Các đường dẫn script bên dưới tương đối so với thư mục của skill này.

## Yêu cầu cho mọi đầu ra

- **Font chuyên nghiệp** (Arial, Times New Roman) xuyên suốt, trừ khi người dùng yêu cầu khác.
- **Không có lỗi công thức.** Không bao giờ giao file khi `recalc.py` báo cáo `errors_found`. Nếu bạn nghĩ một lỗi đã tồn tại từ trước khi bạn chỉnh sửa, hãy chứng minh điều đó: tải file *gốc* với `data_only=True` và xem ô đó. Một lỗi bạn gây ra trông y hệt như một lỗi bạn kế thừa.
- **Dùng công thức, không bao giờ hardcode kết quả.** Viết `sheet['B10'] = '=SUM(B2:B9)'`, không phải tổng đã được Python tính toán sẵn. Sheet phải tính toán lại khi đầu vào của nó thay đổi.
- **Tuân theo đặc tả của người dùng theo đúng nghĩa đen.** Tên tab chính xác, tiêu đề cột chính xác, và công thức họ đã nêu rõ. Một thiết kế lại tính ra thứ khác sẽ thất bại, dù nó có tinh tế đến đâu.
- **Ghi lại mọi giả định và số hardcode** ở nơi người đọc sẽ nhìn thấy — một comment ô, hoặc một ô liền kề ở cuối bảng. Trích dẫn nguồn thực khi có (`Source: Company 10-K, FY2024, Page 45, Revenue Note, [SEC EDGAR URL]`); khi con số đến từ người dùng, hãy nói rõ điều đó.
- **Một workbook *bạn tạo ra* để ai đó điền vào** cần một chú giải ngắn nêu rõ những ô nào cần chỉnh sửa, và một hàng ví dụ với các giá trị thực tế cho thấy định dạng mong đợi. Không bao giờ thêm một hàng như vậy vào file bạn được yêu cầu chỉnh sửa.
- **Chỉnh sửa file có sẵn: khớp chính xác với quy ước của nó.** Chúng ghi đè mọi hướng dẫn ở đây. Trước tiên hãy tìm các ô đầu vào đã được chỉ định — một màu font, fill, hoặc shading riêng biệt sẽ đánh dấu chúng — chỉ viết ở đó, và giữ nguyên mọi công thức có sẵn.

## Tính toán lại (bắt buộc bất cứ khi nào file có chứa công thức)

openpyxl ghi công thức dưới dạng chuỗi **không có giá trị cache**. Cho đến khi bạn tính toán lại, mọi ô công thức
đọc về là `None` đối với bất cứ thứ gì đọc giá trị cache — `pandas`,
`load_workbook(data_only=True)`, và hầu hết các trình xem trước.

```bash
python scripts/recalc.py output.xlsx [timeout_seconds]   # mặc định 30
```

LibreOffice tính toán mọi công thức, file được **ghi đè tại chỗ**, và bạn nhận được JSON:
`status` (`success` | `errors_found`), `total_formulas`, `total_errors`, và một
`error_summary` nêu tên tối đa 100 ô cho mỗi loại lỗi (`locations_truncated` cho biết đã giữ lại
bao nhiêu — hãy tin vào `total_errors`, không phải độ dài của danh sách). Sửa những gì nó nêu tên và chạy lại.
**JSON có key `error` thay vì `status` nghĩa là không có gì được tính toán lại**, và
chỉ trường hợp đó mới thoát với mã khác 0 — `errors_found` thoát với mã 0, nên đừng bao giờ coi một exit sạch
là một workbook sạch.

**Recalc xanh (thành công) chỉ chứng minh công thức của bạn *tính được*, không phải là *đúng*.** Một
khoảng lệch một đơn vị hoặc tham chiếu đến sai hàng vẫn cho ra một file sạch, không lỗi nhưng
với con số sai. Hãy viết 2-3 công thức trước và kiểm tra chúng lấy đúng giá trị mong đợi,
trước khi xây dựng toàn bộ lưới.

**Một workbook liên kết đến file khác sẽ mất các liên kết đó** nếu bạn lưu lại bằng openpyxl và
sau đó tính toán lại. Một công thức như vậy đọc là `='[1]Returns Analysis'!$B$2` — `[1]` là một chỉ mục
vào danh sách tham chiếu ngoài của workbook, chỉ đến một *file riêng biệt trên đĩa*, không phải một sheet.
File đó hiếm khi có mặt ở đây, nên giá trị cache của ô là thứ duy nhất giữ dữ liệu đó.
openpyxl xóa giá trị đó khi lưu; LibreOffice sau đó phải giải quyết tham chiếu thực sự,
thất bại, ghi `#NAME?`, và xóa mọi liên kết. `recalc.py` từ chối chạy trong trạng thái đó
— hãy sao chép giá trị của các ô đó ra khỏi file gốc trước khi bạn lưu đè lên (`--force` sẽ ghi đè,
và chấp nhận mất mát).

## Chọn công thức có thể sống sót qua kiểm định

LibreOffice triển khai ít hàm hơn Excel, và một hàm nó không thể tính toán sẽ trở thành
một `#NAME?` cố định trong file bạn giao.

- **Ưu tiên các hàm thời Excel-2007** — `SUMIFS`, `INDEX`, `MATCH`, `IFERROR`, `SUMPRODUCT` — không cần tiền tố.
- **Sáu hàm sau 2007 hoạt động, nhưng chỉ với tiền tố `_xlfn.`**, vì openpyxl ghi công thức của bạn vào XML nguyên văn và Excel lưu trữ các tên sau 2007 có tiền tố (UI của nó ẩn tiền tố đi): `_xlfn.TEXTJOIN`, `_xlfn.CONCAT`, `_xlfn.IFS`, `_xlfn.SWITCH`, `_xlfn.MAXIFS`, `_xlfn.MINIFS`. Viết trần trụi, mỗi hàm sẽ cho ra `#NAME?`.
- **Không bao giờ dùng `XLOOKUP`, `XMATCH`, `SORT`, `FILTER`, `UNIQUE`, hoặc `SEQUENCE`.** LibreOffice của môi trường runtime này không thể tính toán chúng dưới *bất kỳ* tiền tố nào. Các bản build mới hơn có tính toán được, nhưng chúng là các hàm mảng tràn (spilling array), và một file do openpyxl ghi không có metadata tràn, nên chỉ ô trên-cùng-bên-trái của phạm vi nhận được giá trị — và `recalc.py` báo `total_errors: 0` trên kết quả đã bị cắt cụt. Hãy dùng `INDEX`/`MATCH` để tra cứu, và sắp xếp, lọc, loại bỏ trùng lặp trong Python trước khi ghi các ô.
- Một công thức mà LibreOffice không thể parse được ghi lại dưới dạng **chữ thường** — một dấu hiệu nhanh bên cạnh `#NAME?`.

## Các lưu ý về openpyxl

- **Đọc một mô hình cần hai lượt tải.** `data_only=True` cho ra các giá trị cache với công thức bị mất; mặc định cho ra chuỗi công thức không có giá trị. Một lượt không thể cho bạn cả hai.
- **`data_only=True` mang tính phá hủy nếu bạn lưu lại.** Workbook đó không còn công thức nào, nên lưu lại sẽ thay mọi công thức bằng một giá trị literal — vĩnh viễn.
- **`data_only=True` trên một file openpyxl vừa ghi trả về `None` ở mọi nơi** — hãy chạy `recalc.py` trước. (Một công thức có kết quả là `""` cũng đọc về là `None`.)
- **Ô đã merge: chỉ ghi vào ô neo trên-cùng-bên-trái.** Mọi ô khác trong phạm vi là một `MergedCell` mà `.value` của nó chỉ đọc.
- **`.xlsm` mất macro trừ khi bạn truyền `keep_vba=True`** cho `load_workbook`.
- **Tên sheet chứa khoảng trắng phải được đặt trong dấu ngoặc kép** trong tham chiếu chéo sheet: `='Assumptions Inputs'!$B$5`. Không có ngoặc kép, nó sẽ tính ra `#VALUE!`.

## Các mô hình tài chính

Trừ khi người dùng nói khác, hoặc file có sẵn đã làm theo cách khác.

**Màu sắc:** chữ xanh dương (`0,0,255`) cho các giá trị đầu vào hardcode và các đòn bẩy kịch bản · đen cho công thức ·
xanh lá (`0,128,0`) cho liên kết đến sheet khác · đỏ (`255,0,0`) cho liên kết đến file khác · fill vàng
(`255,255,0`) cho các giả định chính và các ô người dùng cần điền vào.

**Số liệu:** tiền tệ `$#,##0`, với đơn vị được nêu tên trong tiêu đề (`Revenue ($mm)`) · số 0
hiển thị dưới dạng `-`, kể cả trong phần trăm (`$#,##0;($#,##0);-`) · số âm trong ngoặc đơn ·
phần trăm `0.0%`, **lưu dưới dạng phân số** (`0.15` hiển thị `15.0%`; lưu `15` sẽ hiển thị
`1500.0%`) · hệ số định giá `0.0x` · năm dưới dạng text (`"2024"`, không bao giờ `2,024`).

**Cấu trúc:** mỗi giả định trong một ô riêng có nhãn, được tham chiếu bởi các công thức dùng nó
(`=B5*(1+$B$6)`, không bao giờ `=B5*1.05`) · công thức nhất quán qua mọi kỳ dự phóng, vì một
ô đơn lẻ bị chỉnh sửa giữa hàng là lỗi âm thầm phổ biến nhất · phòng ngừa mẫu số có thể bằng 0.

## Các phụ thuộc

`openpyxl`, `pandas`, `markitdown` (pip, đã cài sẵn — chỉ cài nếu import thất bại hoặc lệnh bị thiếu) · LibreOffice (`soffice`, tự động cấu hình cho môi trường sandbox qua `scripts/office/soffice.py`)
