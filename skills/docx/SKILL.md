---
name: docx
description: "Use this skill whenever the user wants to create, read, edit, or manipulate Word documents (.docx files) or Word templates (.dotx files). Triggers include: any mention of 'Word doc', 'word document', '.docx', '.dotx', or requests to produce professional documents with formatting like tables of contents, headings, page numbers, or letterheads. Also use when extracting or reorganizing content from .docx or .dotx files, inserting or replacing images in documents, performing find-and-replace in Word files, working with tracked changes or comments, or converting content into a polished Word document. If the user asks for a 'report', 'memo', 'letter', 'template', or similar deliverable as a Word or .docx file, use this skill. Do NOT use for PDFs, spreadsheets, Google Docs, or general coding tasks unrelated to document generation."
license: Proprietary. LICENSE.txt has complete terms
---

# DOCX creation, editing, and analysis

A `.docx` is a ZIP archive of XML files. Choose your approach by task:

| Task | Approach |
|---|---|
| **Create** a new document | Write a `docx` (npm) script — see gotchas below |
| **Edit** an existing document | `unzip` → edit `word/document.xml` → `zip` (docx-js cannot open existing files) |
| **Read** content | `pandoc -t markdown file.docx` |

> Script paths below are relative to this skill's directory.

## Creating with docx-js — gotchas

`docx` is preinstalled — do not run `npm install` first; write the script and `require('docx')` directly. Only if that require fails: `npm install docx`. The model knows the API; these are the footguns:

- **Page size defaults to A4.** For US Letter set `page: { size: { width: 12240, height: 15840 } }` (DXA; 1440 = 1″).
- **Landscape:** pass portrait dimensions and `orientation: PageOrientation.LANDSCAPE` — docx-js swaps width/height internally.
- **Tables need dual widths:** set `columnWidths` on the table AND `width` on every cell, both in `WidthType.DXA` (PERCENTAGE breaks in Google Docs). Column widths must sum to the table width.
- **Table shading:** use `ShadingType.CLEAR`, never `SOLID` (renders black).
- **Lists:** never insert `•` literally; use a `numbering` config with `LevelFormat.BULLET`.
- **`ImageRun` requires `type:`** (`"png"`, `"jpg"`, …).
- **`PageBreak` must be inside a `Paragraph`.**
- **Never use `\n`** — use separate `Paragraph` elements.
- **TOC:** headings must use built-in `HeadingLevel.*`; custom heading styles need `outlineLevel` set or they won't appear.
- **Don't use a table as a horizontal rule** — use a paragraph bottom border instead.
- **Dot-leader / right-aligned-on-same-line:** use `PositionalTab` (`alignment: PositionalTabAlignment.RIGHT`, `leader: PositionalTabLeader.DOT`) inside a `TextRun`, not literal `.` or space padding.

## Verify the output

After writing a `.docx`, render it and look at it:

```bash
python scripts/office/soffice.py --headless --convert-to pdf output.docx
pdftoppm -jpeg -r 100 output.pdf page
ls page-*.jpg   # then Read the images
```

`pdftoppm` zero-pads page numbers to the width of the page count (`page-01.jpg`…`page-12.jpg`).

## Editing existing documents

Legacy `.doc` files must be converted first: `python scripts/office/soffice.py --headless --convert-to docx file.doc`.

```bash
unzip -q doc.docx -d unpacked/
find unpacked -type l -delete   # strip symlink entries — docx from external parties is untrusted
python scripts/merge_runs.py unpacked/   # coalesce fragmented runs so text is findable
# edit unpacked/word/document.xml in place — do NOT reformat or pretty-print
(cd unpacked && rm -f ../out.docx && zip -Xr ../out.docx .)
python scripts/office/validate.py out.docx --original doc.docx   # XSD checks; --auto-repair fixes common issues
# redlining? add --author "<the name you redlined under>" to check every edit is tracked
```

Word splits text across many `<w:r>` runs (revision ids, spell-check markers), so a phrase you can see in the document often doesn't exist as a contiguous string in the XML. `merge_runs.py` merges adjacent identically-formatted runs in `word/document.xml` without changing content or rendering; it also accepts a `.docx` directly (`python scripts/merge_runs.py doc.docx -o merged.docx`).

**Tracked changes:** when redlining, validate with `--author "<the name you redlined under>"` (needs `--original`) — it reports any text you changed without a `<w:ins>`/`<w:del>` around it, which is easy to do by accident and invisible in the accepted view. Wrap runs in `<w:ins>`/`<w:del>` with `w:id`, `w:author`, `w:date` attributes. Inside `<w:del>`, the text element is `<w:delText>`, not `<w:t>`. A deleted paragraph mark (`<w:pPr><w:rPr><w:del w:id=".." w:author=".." w:date=".."/></w:rPr></w:pPr>`) means "merge this paragraph into the next" — so deleting a paragraph outright is that plus a `<w:del>` around every run. The `<w:del/>` must come before the rPr's other children; their order is schema-enforced.

To produce a clean copy with all tracked changes accepted: `python scripts/accept_changes.py in.docx out.docx`.

Accepting a deleted paragraph mark should join that paragraph to the one below it, so a paragraph whose runs are *all* deleted vanishes. Word does this; `accept_changes.py` and `pandoc --track-changes=accept` don't always. Both fail the same way — they strip the deleted text but leave the emptied paragraph behind, which reads as a stray empty bullet when it was auto-numbered:

- `pandoc --track-changes=accept` never joins the paragraphs.
- `accept_changes.py` (LibreOffice) joins them correctly, except when the deleted paragraph is followed by an empty spacer paragraph.

An empty bullet in either view is an artifact of that view, not a defect in the document. Check paragraph deletions in the XML.

## Comments

Comments require six cross-linked files. Use the helper — directory mode when you'll also be editing `document.xml` (saves an unzip/rezip cycle), `.docx`-direct mode otherwise:

```bash
# Against an already-unpacked directory (preferred when also placing markers)
python scripts/comment.py unpacked/ "Fees & expenses cap is too low"
python scripts/comment.py unpacked/ "Agreed" --parent 0

# Against a .docx directly
python scripts/comment.py contract.docx "This cap is too low" -o annotated.docx
```

The script writes `comments.xml`, `commentsExtended.xml`, `commentsIds.xml`, `commentsExtensible.xml`, the relationships, and the content-type overrides. Comment IDs are auto-assigned. It then prints the `<w:commentRangeStart>`/`<w:commentRangeEnd>`/`<w:commentReference>` snippet to add to `word/document.xml` so the comment anchors to specific text — until you place those markers, the comment exists but is not visible.

## Dependencies

`docx` (npm, preinstalled — install only if `require('docx')` fails) · `pandoc` · LibreOffice (`soffice`) · `pdftoppm` (Poppler)

---

## Bản dịch tiếng Việt

# Tạo, chỉnh sửa và phân tích DOCX

Một file `.docx` là một kho lưu trữ ZIP chứa các file XML. Chọn cách tiếp cận theo tác vụ:

| Tác vụ | Cách tiếp cận |
|---|---|
| **Tạo** một tài liệu mới | Viết một script `docx` (npm) — xem các lưu ý bên dưới |
| **Chỉnh sửa** một tài liệu có sẵn | `unzip` → chỉnh sửa `word/document.xml` → `zip` (docx-js không thể mở file có sẵn) |
| **Đọc** nội dung | `pandoc -t markdown file.docx` |

> Đường dẫn script bên dưới tương đối so với thư mục của skill này.

## Tạo bằng docx-js — các lưu ý cần tránh

`docx` đã được cài sẵn — đừng chạy `npm install` trước; hãy viết script và `require('docx')` trực tiếp. Chỉ khi require đó thất bại: `npm install docx`. Model đã biết API này; đây là những cạm bẫy thường gặp:

- **Kích thước trang mặc định là A4.** Với US Letter đặt `page: { size: { width: 12240, height: 15840 } }` (DXA; 1440 = 1″).
- **Landscape (ngang):** truyền kích thước dạng portrait (dọc) và `orientation: PageOrientation.LANDSCAPE` — docx-js tự hoán đổi width/height nội bộ.
- **Bảng cần độ rộng kép:** đặt `columnWidths` trên bảng VÀ `width` trên mỗi ô, cả hai dùng `WidthType.DXA` (dùng PERCENTAGE sẽ hỏng trên Google Docs). Tổng độ rộng cột phải bằng độ rộng bảng.
- **Tô màu bảng (Table shading):** dùng `ShadingType.CLEAR`, không bao giờ dùng `SOLID` (sẽ hiển thị màu đen).
- **Danh sách:** không bao giờ chèn `•` trực tiếp; hãy dùng cấu hình `numbering` với `LevelFormat.BULLET`.
- **`ImageRun` yêu cầu `type:`** (`"png"`, `"jpg"`, …).
- **`PageBreak` phải nằm bên trong một `Paragraph`.**
- **Không bao giờ dùng `\n`** — hãy dùng các phần tử `Paragraph` riêng biệt.
- **Mục lục (TOC):** tiêu đề phải dùng `HeadingLevel.*` có sẵn; các style tiêu đề tùy chỉnh cần đặt `outlineLevel` nếu không chúng sẽ không xuất hiện.
- **Đừng dùng bảng làm đường kẻ ngang** — hãy dùng border dưới của đoạn văn thay thế.
- **Dấu chấm dẫn (dot-leader) / căn phải trên cùng dòng:** dùng `PositionalTab` (`alignment: PositionalTabAlignment.RIGHT`, `leader: PositionalTabLeader.DOT`) bên trong một `TextRun`, không dùng dấu `.` hoặc đệm khoảng trắng theo kiểu literal.

## Xác minh đầu ra

Sau khi ghi một file `.docx`, hãy render nó và xem lại:

```bash
python scripts/office/soffice.py --headless --convert-to pdf output.docx
pdftoppm -jpeg -r 100 output.pdf page
ls page-*.jpg   # sau đó Read các ảnh
```

`pdftoppm` tự động thêm số 0 phía trước số trang theo độ rộng của tổng số trang (`page-01.jpg`…`page-12.jpg`).

## Chỉnh sửa tài liệu có sẵn

File `.doc` cũ phải được chuyển đổi trước: `python scripts/office/soffice.py --headless --convert-to docx file.doc`.

```bash
unzip -q doc.docx -d unpacked/
find unpacked -type l -delete   # loại bỏ các symlink — docx từ bên thứ ba không đáng tin cậy
python scripts/merge_runs.py unpacked/   # gộp các run bị phân mảnh để văn bản có thể tìm được
# chỉnh sửa unpacked/word/document.xml tại chỗ — KHÔNG định dạng lại hoặc pretty-print
(cd unpacked && rm -f ../out.docx && zip -Xr ../out.docx .)
python scripts/office/validate.py out.docx --original doc.docx   # kiểm tra XSD; --auto-repair sửa các lỗi phổ biến
# redline (đánh dấu sửa đổi)? thêm --author "<tên bạn dùng khi redline>" để kiểm tra mọi chỉnh sửa đều được theo dõi
```

Word chia văn bản thành nhiều run `<w:r>` (id sửa đổi, dấu kiểm tra chính tả), nên một cụm từ bạn thấy được trong tài liệu thường không tồn tại như một chuỗi liền mạch trong XML. `merge_runs.py` gộp các run liền kề có định dạng giống hệt nhau trong `word/document.xml` mà không thay đổi nội dung hay cách hiển thị; nó cũng nhận trực tiếp một file `.docx` (`python scripts/merge_runs.py doc.docx -o merged.docx`).

**Theo dõi thay đổi (Tracked changes):** khi redline, hãy kiểm định với `--author "<tên bạn dùng khi redline>"` (cần `--original`) — nó báo cáo bất kỳ văn bản nào bạn đã thay đổi mà không có `<w:ins>`/`<w:del>` bao quanh, điều rất dễ xảy ra vô tình và không thể thấy được trong chế độ xem đã chấp nhận. Bọc các run trong `<w:ins>`/`<w:del>` với các thuộc tính `w:id`, `w:author`, `w:date`. Bên trong `<w:del>`, phần tử văn bản là `<w:delText>`, không phải `<w:t>`. Một dấu ngắt đoạn văn bị xóa (`<w:pPr><w:rPr><w:del w:id=".." w:author=".." w:date=".."/></w:rPr></w:pPr>`) nghĩa là "gộp đoạn văn này vào đoạn tiếp theo" — nên xóa hẳn một đoạn văn tức là làm việc này cộng với bọc `<w:del>` quanh mọi run. `<w:del/>` phải đứng trước các phần tử con khác của rPr; thứ tự của chúng được schema quy định bắt buộc.

Để tạo một bản sao chép sạch với mọi thay đổi được theo dõi đã chấp nhận: `python scripts/accept_changes.py in.docx out.docx`.

Chấp nhận một dấu ngắt đoạn văn bị xóa nên gộp đoạn văn đó vào đoạn bên dưới, nên một đoạn văn mà *tất cả* các run của nó bị xóa sẽ biến mất. Word làm việc này; `accept_changes.py` và `pandoc --track-changes=accept` không phải lúc nào cũng làm vậy. Cả hai đều thất bại theo cùng một cách — chúng loại bỏ văn bản bị xóa nhưng để lại đoạn văn đã rỗng, điều này đọc như một bullet trống lạc lõng khi nó được đánh số tự động:

- `pandoc --track-changes=accept` không bao giờ gộp các đoạn văn.
- `accept_changes.py` (LibreOffice) gộp chúng đúng cách, ngoại trừ khi đoạn văn bị xóa được theo sau bởi một đoạn văn đệm (spacer) rỗng.

Một bullet trống ở bất kỳ chế độ xem nào cũng là hiện tượng phụ (artifact) của chế độ xem đó, không phải lỗi trong tài liệu. Hãy kiểm tra việc xóa đoạn văn trong XML.

## Comments (Bình luận)

Comment cần sáu file liên kết chéo. Hãy dùng helper — chế độ thư mục khi bạn cũng đang chỉnh sửa `document.xml` (tiết kiệm một vòng unzip/rezip), chế độ trực tiếp trên `.docx` trong các trường hợp khác:

```bash
# Với một thư mục đã giải nén sẵn (ưu tiên khi cũng đặt marker)
python scripts/comment.py unpacked/ "Fees & expenses cap is too low"
python scripts/comment.py unpacked/ "Agreed" --parent 0

# Trực tiếp với một file .docx
python scripts/comment.py contract.docx "This cap is too low" -o annotated.docx
```

Script ghi ra `comments.xml`, `commentsExtended.xml`, `commentsIds.xml`, `commentsExtensible.xml`, các quan hệ (relationships), và các ghi đè content-type. ID comment được tự động gán. Sau đó nó in ra đoạn `<w:commentRangeStart>`/`<w:commentRangeEnd>`/`<w:commentReference>` để thêm vào `word/document.xml` để comment được neo vào đúng văn bản cụ thể — cho đến khi bạn đặt các marker đó, comment tồn tại nhưng không hiển thị.

## Các phụ thuộc

`docx` (npm, đã cài sẵn — chỉ cài nếu `require('docx')` thất bại) · `pandoc` · LibreOffice (`soffice`) · `pdftoppm` (Poppler)
