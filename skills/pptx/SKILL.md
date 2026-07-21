---
name: pptx
description: "Use this skill any time a .pptx or .potx file is involved in any way — as input, output, or both. This includes: creating slide decks, pitch decks, or presentations; reading, parsing, or extracting text from any .pptx or .potx file (even if the extracted content will be used elsewhere, like in an email or summary); editing, modifying, or updating existing presentations; combining or splitting slide files; working with templates (.potx), layouts, speaker notes, or comments. Trigger whenever the user mentions \"deck,\" \"slides,\" \"presentation,\" or references a .pptx or .potx filename, regardless of what they plan to do with the content afterward. If a .pptx or .potx file needs to be opened, created, or touched, use this skill."
license: Proprietary. LICENSE.txt has complete terms
---

# PPTX creation, editing, and analysis

A `.pptx` is a ZIP archive of XML files. Choose your approach by task:

| Task | Approach |
|---|---|
| **Create** a new deck | Write a `pptxgenjs` script — see gotchas below |
| **Edit** an existing deck, or build from a template | unzip → edit `ppt/slides/slideN.xml` → zip |
| **Read** content | `markitdown deck.pptx` (one block per slide under `<!-- Slide number: N -->` markers); visual grid: `python scripts/thumbnail.py deck.pptx` |

## Scripts

Paths are relative to this skill's directory. Everything else is plain Python, `node`, or shell.

| Script | What it does |
|---|---|
| `scripts/thumbnail.py deck.pptx [prefix]` | Labeled grid of every slide, for picking template layouts. `.pptx` only. Pass `prefix` — it defaults to `thumbnails`, which overwrites the grids of any other deck done in the same directory |
| `scripts/add_slide.py unpacked/ slide2.xml [--after slideN.xml]` | Duplicate a slide (or a `slideLayoutN.xml`) with all the package bookkeeping. Also takes a `.pptx` directly with `-o out.pptx` |
| `scripts/clean.py unpacked/` | Delete slides, media, and rels no longer referenced. Run **after** `<p:sldIdLst>` is final |
| `scripts/office/validate.py deck.pptx [--original src.pptx]` | Schema, relationship, content-type, chart and slide checks; each failure names its fix. Pass `--original` for any template-derived deck — it baselines the schema checks against the template, so the template's own XSD errors don't read as yours |
| `scripts/office/soffice.py --headless --convert-to pdf deck.pptx` | LibreOffice wrapper — bare `soffice` hangs in this sandbox |

## Creating with pptxgenjs — gotchas

`pptxgenjs` is preinstalled — do not run `npm install` first; write the script and `require('pptxgenjs')` directly. Only if that require fails: `npm install pptxgenjs`. The model knows the API; these are the footguns:

- **Set `pres.layout` before adding slides.** The default canvas is `LAYOUT_16x9` = **10" × 5.625"**, not 13.3" wide. Coordinates past the edge are written, not clamped — the shape just isn't on the slide. (`LAYOUT_WIDE` is 13.3" × 7.5".)
- **Hex colors: never `#`, never 8 digits.** `color: "FF0000"`. Both `"#FF0000"` and alpha baked into the hex (`"00000020"`) **corrupt the file**. For translucency: `transparency: 0-100` on fills and images, `opacity: 0.0-1.0` on shadows — each is silently ignored on the other.
- **pptxgenjs mutates option objects in place** (converts values to EMU on first use). Never share one `shadow`/options object across two `add*` calls — build a fresh object each time.
- **Shadow `offset` must be ≥ 0** — a negative offset corrupts the file. To cast a shadow upward, use `angle: 270` with a positive offset.
- **`letterSpacing` is silently ignored** — the real option is `charSpacing`.
- **Lists:** `bullet: true` on each item, never a literal `•` (renders double bullets). Set `breakLine: true` on every array item except the last. Space bulleted paragraphs with `paraSpaceAfter`, not `lineSpacing` (huge gaps).
- **One `new pptxgen()` per output file** — never reuse an instance.
- **`rectRadius` only works on `ROUNDED_RECTANGLE`**, not `RECTANGLE`.
- **Gradient fills aren't supported** — use a gradient image as the background instead.
- **Text boxes have built-in internal padding** — set `margin: 0` whenever text must align with a shape, line, or icon at the same x.
- **Speaker notes go in `slide.addNotes("...")`** (plain text, once per slide), never in a text box on the slide.
- **Keep charts native.** Use `addChart()` for everything PowerPoint can chart (pass an array of `{type, data, options}` for combos). For PowerPoint-native features the library doesn't expose (trendlines, error bars), compute the extra series yourself or post-process the generated OOXML — do not fall back to a rendered image. Only chart types PowerPoint has no native form for (Sankey, network, chord) go in as images.
- **Default charts render bare** — no title, no data labels, dated palette. Set `showTitle` + `title`, `showValue: true` + `dataLabelPosition`, `chartColors: [...]` from your palette, and quiet the frame (`catAxisLabelColor`/`valAxisLabelColor`, `valGridLine: { color, size }`, `catGridLine: { style: "none" }`, `showLegend: false` for a single series).
- **On a stacked bar or column chart, `dataLabelPosition` must be `ctr`, `inEnd`, or `inBase`.** `outEnd` **corrupts the file**.
- **A combo series using `secondaryValAxis`/`secondaryCatAxis` needs both `valAxes` and `catAxes` on the chart options, two entries each.** Without them pptxgenjs writes axis *ids* it never declares, and PowerPoint **discards that chart** and reports the file as corrupt. Supplying only `valAxes` is not enough.
- **After `writeFile()`, run `python scripts/office/validate.py deck.pptx`.** It reports the two chart faults above and the slide-XML defects PowerPoint refuses, and names the fix for each. Fix them in your generator, not by hand-editing the packed XML.
- **Never reorder the children of `<p:presentation>`.** pptxgenjs writes `<p:notesMasterIdLst>` right after `<p:sldIdLst>` and points both masters at one theme part. PowerPoint reads that happily — move the element and the same deck becomes unopenable.
- **Icons:** render `react-icons` to SVG (`ReactDOMServer.renderToStaticMarkup`), rasterize with `sharp` at ≥256px, and insert via `addImage({ data: "image/png;base64," + buf.toString("base64") })` — the `image/png;base64,` prefix is required (`react-icons`, `react`, `react-dom`, and `sharp` are preinstalled — `npm install react-icons react react-dom sharp` only if a require fails).

## Editing existing decks and templates

Pick layouts first: `python scripts/thumbnail.py template.pptx template-thumbs` writes a labeled grid of every slide and prints the file(s) it created — `template-thumbs.jpg`, split into `template-thumbs-N.jpg` past 12 slides. **Always pass that second argument, named after the deck.** It defaults to `thumbnails`, so two decks thumbnailed in one directory silently overwrite each other's grids — the first deck's are simply gone (template analysis only — visual QA needs the full-resolution renders from [Converting to Images](#converting-to-images); it only accepts `.pptx`, so copy a `.potx` to a `.pptx` name first). Use it with `markitdown` to map each content section onto a template slide, and vary the layouts — don't put every section on the same title-and-bullets slide.

```bash
python3 -c "import sys,zipfile; zipfile.ZipFile(sys.argv[1]).extractall('unpacked')" deck.pptx
python scripts/add_slide.py unpacked/ slide2.xml --after slide2.xml   # duplicate a slide (or slideLayoutN.xml); prints the new slide's path
# reorder / delete slides = edit <p:sldIdLst> in ppt/presentation.xml
python scripts/clean.py unpacked/                                     # after deletions: removes orphaned slides, media, rels
# edit slide content in ppt/slides/slideN.xml
(cd unpacked && rm -f ../out.pptx && zip -Xr ../out.pptx .)           # zip from INSIDE the dir; rm first or deleted parts survive
python scripts/office/validate.py out.pptx --original deck.pptx
```

- **Do all structural work — add, delete, reorder — before editing any slide's content.** `add_slide.py` copies a slide file verbatim, so duplicating after you edit clones the edited content; and `clean.py` deletes any slide missing from `<p:sldIdLst>`, including one you just wrote.
- **Never copy a slide file by hand** — `add_slide.py` does every registration a new slide needs and reports what it made (`Created ppt/slides/slide17.xml from slide2.xml`). It also works directly on a file: `add_slide.py deck.pptx slide2.xml -o out.pptx` — **pass `-o`, or it rewrites the input deck in place.** A duplicated slide still *references* its source's chart/SmartArt/embedded-object parts rather than cloning them, so editing one slide's chart changes the other's.
- **If you use `python-pptx`**, three things it won't do: duplicate a slide (its only entry point is `add_slide(layout)`), preserve formatting through `text_frame.text = "..."` (that collapses the paragraph to a single unstyled run — assign `run.text` instead), or read the SVG/EMF most template art uses (`add_picture` raises `UnidentifiedImageError`).
- Legacy `.ppt` must be converted first: `python scripts/office/soffice.py --headless --convert-to pptx file.ppt`. `.potx` templates unpack and pack identically — keep the `.potx` extension on the output.
- To reuse a template icon or image, duplicate a slide or layout that already contains it.

When filling in a template:

- If you script an XML transform, parse with `defusedxml.minidom` — round-tripping OOXML through `xml.etree.ElementTree` rewrites namespace prefixes and corrupts the deck.
- **Template slots ≠ source items.** If the template shows 4 team members and you have 3, delete the 4th member's entire group (image + text boxes), not just its text — then check for orphaned visuals in QA.
- One `<a:p>` per list item — never concatenate items into a single paragraph. Copy the sibling `<a:pPr>` to preserve spacing, and put `b="1"` on the `<a:rPr>` of titles, section headers, and inline labels (`Status:`, `Owner:`).
- Let bullets inherit from the layout; only add `<a:buChar>`, `<a:buAutoNum>` (numbered), or `<a:buNone>` to override — never a literal `•` in the text.
- Text with leading or trailing spaces needs `xml:space="preserve"` on its `<a:t>`.

## Design Ideas

**Don't create boring slides.** Plain bullets on a white background won't impress anyone. Consider ideas from this list for each slide.

### Before Starting

- **Pick a bold, content-informed color palette**: The palette should feel designed for THIS topic. If swapping your colors into a completely different presentation would still "work," you haven't made specific enough choices.
- **Dominance over equality**: One color should dominate (60-70% visual weight), with 1-2 supporting tones and one sharp accent. Never give all colors equal weight.
- **Dark/light contrast**: Dark backgrounds for title + conclusion slides, light for content ("sandwich" structure). Or commit to dark throughout for a premium feel.
- **Commit to a visual motif**: Pick ONE distinctive element and repeat it — rounded image frames, icons in colored circles. Carry it across every slide. **Do not use a color bar or accent stripe as your motif** (see Avoid list).

### Color Palettes

Choose colors that match your topic — don't default to generic blue. Use these palettes as inspiration:

| Theme | Primary | Secondary | Accent |
|-------|---------|-----------|--------|
| **Midnight Executive** | `1E2761` (navy) | `CADCFC` (ice blue) | `FFFFFF` (white) |
| **Forest & Moss** | `2C5F2D` (forest) | `97BC62` (moss) | `F5F5F5` (cream) |
| **Coral Energy** | `F96167` (coral) | `F9E795` (gold) | `2F3C7E` (navy) |
| **Warm Terracotta** | `B85042` (terracotta) | `E7E8D1` (sand) | `A7BEAE` (sage) |
| **Ocean Gradient** | `065A82` (deep blue) | `1C7293` (teal) | `21295C` (midnight) |
| **Charcoal Minimal** | `36454F` (charcoal) | `F2F2F2` (off-white) | `212121` (black) |
| **Teal Trust** | `028090` (teal) | `00A896` (seafoam) | `02C39A` (mint) |
| **Berry & Cream** | `6D2E46` (berry) | `A26769` (dusty rose) | `ECE2D0` (cream) |
| **Sage Calm** | `84B59F` (sage) | `69A297` (eucalyptus) | `50808E` (slate) |
| **Cherry Bold** | `990011` (cherry) | `FCF6F5` (off-white) | `2F3C7E` (navy) |

### For Each Slide

**Every slide needs a visual element** — image, chart, icon, or shape. Text-only slides are forgettable.

**Layout options:**
- Two-column (text left, illustration on right)
- Icon + text rows (icon in colored circle, bold header, description below)
- 2x2 or 2x3 grid (image on one side, grid of content blocks on other)
- Half-bleed image (full left or right side) with content overlay

**Data display:**
- Large stat callouts (big numbers 60-72pt with small labels below)
- Comparison columns (before/after, pros/cons, side-by-side options)
- Timeline or process flow (numbered steps, arrows)

**Visual polish:**
- Icons in small colored circles next to section headers
- Italic accent text for key stats or taglines

### Typography

**Font names you write into the .pptx are rendered by the user's PowerPoint, not by this environment.** Your visual QA renders via LibreOffice, which substitutes fonts it doesn't have — and for some fonts the substitute has different widths, so your QA preview can show text overflow (or fit) that the real deck won't have. To keep your QA trustworthy:

- **Safe fonts** (render true-to-width in QA *and* ship with Office): **Arial, Calibri, Cambria, Times New Roman, Courier New, Bookman Old Style, Century Schoolbook**. Use these for body text and anything where fit matters.
- **Headers with personality at zero QA risk**: pair a safe-list serif header (Cambria, Bookman Old Style, Century Schoolbook) with a safe-list sans body (Calibri or Arial). You get visual contrast without giving up reliable overflow checks.
- **If the user asks for a font outside the safe list** (e.g. Georgia or Trebuchet MS): use it where the user asked, but size those containers with extra slack (~10%) and don't trust QA text-fit on those elements — the preview of that font is approximate. If the user hasn't specified, prefer safe-list fonts for body text.
- **QA-unreliable fonts** (substitute has different widths — overflow checks can be wrong): Georgia, Trebuchet MS, Impact, Arial Black, Garamond, Consolas, Palatino Linotype. Calibri Light substitution varies by environment; treat as QA-unreliable. Fine for titles/accents with slack; don't trust QA text-fit on these.
- **Never default to Aptos** — Office's post-2023 default has no metric-compatible substitute here *and* is missing from older Office installs, so it's unreliable on both ends.

| Element | Size |
|---------|------|
| Slide title | 36-44pt bold |
| Section header | 20-24pt bold |
| Body text | 14-16pt |
| Captions | 10-12pt muted |

### Spacing

- 0.5" minimum margins
- 0.3-0.5" between content blocks
- Leave breathing room—don't fill every inch

### Avoid (Common Mistakes)

- **Don't repeat the same layout** — vary columns, cards, and callouts across slides
- **Don't center body text** — left-align paragraphs and lists; center only titles
- **Don't skimp on size contrast** — titles need 36pt+ to stand out from 14-16pt body
- **Don't default to blue** — pick colors that reflect the specific topic
- **Don't mix spacing randomly** — choose 0.3" or 0.5" gaps and use consistently
- **Don't style one slide and leave the rest plain** — commit fully or keep it simple throughout
- **Don't create text-only slides** — add images, icons, charts, or visual elements; avoid plain title + bullets
- **Don't forget text box padding** — when aligning lines or shapes with text edges, set `margin: 0` on the text box or offset the shape to account for padding
- **Don't use low-contrast elements** — icons AND text need strong contrast against the background; avoid light text on light backgrounds or dark text on dark backgrounds
- **NEVER use accent lines under titles** — these are a hallmark of AI-generated slides; use whitespace or background color instead
- **NEVER add decorative color bars or accent stripes** — this includes: header/footer bars spanning the slide width, vertical sidebar stripes down one edge of the slide, thin accent stripes along one edge of a card or content block, and "single-side borders" on rectangles. These read as AI-generated filler. If you want to set a card apart, use a subtle background tint, a drop shadow, or an icon — not an edge stripe.
- **Don't default to cream/beige backgrounds** — when no background is specified, use white (`FFFFFF`) or the user's brand palette; avoid warm-neutral defaults like `F5F5DC`, `FAF0E6`, `FAEBD7`, `FFF8E1`
- **Don't ship text that overflows its shape** — if text doesn't fit, reduce font size, split across slides, or enlarge the container; never leave content cut off or spilling past bounds

## QA (Required)

Your first render usually has a few real issues — overlaps, overflow, misalignment. Find and fix those, re-render only the slides you changed, and stop.

### Content QA

```bash
markitdown output.pptx
```

Check for missing content, typos, wrong order.

**When using templates, check for leftover placeholder text:**

```bash
markitdown output.pptx | grep -iE "\bx{3,}\b|lorem|ipsum|\bTODO|\[insert|this.*(page|slide).*layout"
```

If grep returns results, fix them before declaring success.

### File QA (required)

```bash
python scripts/office/validate.py output.pptx                      # built from scratch
python scripts/office/validate.py output.pptx --original src.pptx  # built from a template
```

**If the deck came from a template, always pass `--original`.** A template may itself
contain parts the XSD rejects, so a bare run can report failures you never caused — and
a genuine regression can hide among them. `--original` baselines
the schema and slide checks against the template, suppressing errors it already had.
The structural checks — relationships, content types, charts — ignore `--original` and
report template-inherited problems either way, so read those on their own merits.

pptxgenjs emits chart XML PowerPoint refuses to open, and every other tool
accepts: python-pptx opens those decks, LibreOffice renders them, the XSD
passes them. Every failure names its fix. Fix it in the generator and rebuild.

### Visual QA

Convert the slides to images (see [Converting to Images](#converting-to-images)) and inspect every one. After staring at the generating code you tend to see what you expect rather than what rendered, so look at the images fresh (a subagent works well for this if you have one). User-visible defects to look for:

- **Text overflow or text cut off at a box or slide boundary — check this first.** It is the most common defect and always user-visible. (For a font the previewer renders unreliably per Typography, the preview is approximate: trust the ~10% slack you left, not its apparent fit.)
- Overlapping elements (text through shapes, lines through words, stacked elements)
- Source citations or footers colliding with content above
- Elements too close (< 0.3" gaps) or cards/sections nearly touching
- Uneven gaps (large empty area in one place, cramped in another)
- Insufficient margin from slide edges (< 0.5")
- Columns or similar elements not aligned consistently
- Low-contrast text (e.g., light gray text on cream-colored background)
- Template decoration mispositioned after text replacement — e.g., a title underline positioned for one line, but the replaced title wrapped to two
- Low-contrast icons (e.g., dark icons on dark backgrounds without a contrasting circle)
- Text boxes too narrow causing excessive wrapping
- Leftover placeholder content

## Converting to Images

Convert presentations to individual slide images for visual inspection:

```bash
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
rm -f slide-*.jpg
pdftoppm -jpeg -r 150 output.pdf slide
ls -1 "$PWD"/slide-*.jpg
```

**Pass the absolute paths printed above directly to the view tool.** The `rm` clears stale images from prior runs. `pdftoppm` zero-pads based on page count: `slide-1.jpg` for decks under 10 pages, `slide-01.jpg` for 10-99, `slide-001.jpg` for 100+.

**After fixes, rerun all four commands above** — the PDF must be regenerated from the edited `.pptx` before `pdftoppm` can reflect your changes.

## Dependencies

`pptxgenjs` (npm, preinstalled — install only if `require('pptxgenjs')` fails) · `markitdown[pptx]`, `Pillow`, `defusedxml`, `lxml` (pip — text dump, thumbnail, clean, validate) · LibreOffice (`soffice`, auto-configured for sandboxed environments via `scripts/office/soffice.py`) · `pdftoppm` (Poppler)

---

## Bản dịch tiếng Việt

# Tạo, chỉnh sửa và phân tích PPTX

Một file `.pptx` là một kho lưu trữ ZIP chứa các file XML. Chọn cách tiếp cận theo tác vụ:

| Tác vụ | Cách tiếp cận |
|---|---|
| **Tạo** một deck mới | Viết một script `pptxgenjs` — xem các lưu ý bên dưới |
| **Chỉnh sửa** một deck có sẵn, hoặc dựng từ template | giải nén (unzip) → chỉnh sửa `ppt/slides/slideN.xml` → nén lại (zip) |
| **Đọc** nội dung | `markitdown deck.pptx` (mỗi khối tương ứng một slide dưới các dấu `<!-- Slide number: N -->`); dạng lưới trực quan: `python scripts/thumbnail.py deck.pptx` |

## Các Script

Đường dẫn tương đối so với thư mục của skill này. Mọi thứ khác là Python, `node`, hoặc shell thông thường.

| Script | Chức năng |
|---|---|
| `scripts/thumbnail.py deck.pptx [prefix]` | Tạo lưới có nhãn cho từng slide, dùng để chọn layout template. Chỉ dùng cho `.pptx`. Truyền `prefix` — mặc định là `thumbnails`, sẽ ghi đè lưới của bất kỳ deck nào khác đã xử lý trong cùng thư mục |
| `scripts/add_slide.py unpacked/ slide2.xml [--after slideN.xml]` | Nhân bản một slide (hoặc một `slideLayoutN.xml`) cùng toàn bộ công việc đăng ký cần thiết cho package. Cũng nhận trực tiếp file `.pptx` với `-o out.pptx` |
| `scripts/clean.py unpacked/` | Xóa các slide, media, và rels không còn được tham chiếu. Chạy **sau khi** `<p:sldIdLst>` đã hoàn thiện |
| `scripts/office/validate.py deck.pptx [--original src.pptx]` | Kiểm tra schema, quan hệ (relationship), content-type, biểu đồ và slide; mỗi lỗi đều nêu rõ cách khắc phục. Truyền `--original` cho bất kỳ deck nào bắt nguồn từ template — nó lấy schema check của template làm mốc so sánh, để các lỗi XSD vốn có của template không bị hiểu nhầm là lỗi do bạn gây ra |
| `scripts/office/soffice.py --headless --convert-to pdf deck.pptx` | Wrapper cho LibreOffice — chạy `soffice` trần sẽ bị treo trong sandbox này |

## Tạo bằng pptxgenjs — các lưu ý cần tránh

`pptxgenjs` đã được cài đặt sẵn — đừng chạy `npm install` trước; hãy viết script và `require('pptxgenjs')` trực tiếp. Chỉ khi require đó thất bại: `npm install pptxgenjs`. Model đã biết API này; đây là những cạm bẫy thường gặp:

- **Đặt `pres.layout` trước khi thêm slide.** Canvas mặc định là `LAYOUT_16x9` = **10" × 5.625"**, không phải rộng 13.3". Tọa độ vượt quá cạnh vẫn được ghi, không bị cắt (clamp) — hình đơn giản là không hiện trên slide. (`LAYOUT_WIDE` là 13.3" × 7.5".)
- **Màu hex: không bao giờ dùng `#`, không bao giờ dùng 8 ký tự số.** `color: "FF0000"`. Cả `"#FF0000"` lẫn alpha nhúng trong hex (`"00000020"`) đều **làm hỏng file**. Để tạo độ trong suốt: dùng `transparency: 0-100` cho fill và ảnh, `opacity: 0.0-1.0` cho shadow — mỗi tham số bị bỏ qua âm thầm nếu dùng sai chỗ.
- **pptxgenjs thay đổi (mutate) đối tượng option tại chỗ** (chuyển giá trị sang EMU ngay lần dùng đầu tiên). Không bao giờ dùng chung một đối tượng `shadow`/options cho hai lệnh gọi `add*` — hãy tạo một đối tượng mới mỗi lần.
- **`offset` của shadow phải ≥ 0** — offset âm sẽ làm hỏng file. Để đổ bóng hướng lên trên, dùng `angle: 270` với offset dương.
- **`letterSpacing` bị bỏ qua âm thầm** — tùy chọn thực sự là `charSpacing`.
- **Danh sách:** dùng `bullet: true` cho từng mục, không bao giờ gõ ký tự `•` trực tiếp (sẽ hiển thị bullet kép). Đặt `breakLine: true` cho mọi phần tử mảng trừ phần tử cuối. Giãn cách các đoạn có bullet bằng `paraSpaceAfter`, không dùng `lineSpacing` (sẽ tạo khoảng trống quá lớn).
- **Mỗi file đầu ra dùng một `new pptxgen()` riêng** — không bao giờ dùng lại một instance.
- **`rectRadius` chỉ hoạt động trên `ROUNDED_RECTANGLE`**, không phải `RECTANGLE`.
- **Không hỗ trợ fill gradient** — hãy dùng ảnh gradient làm nền thay thế.
- **Text box có padding nội bộ tích hợp sẵn** — đặt `margin: 0` bất cứ khi nào văn bản cần căn thẳng hàng với một hình, đường kẻ, hoặc icon ở cùng tọa độ x.
- **Ghi chú thuyết trình (speaker notes) đặt trong `slide.addNotes("...")`** (văn bản thuần, một lần cho mỗi slide), không bao giờ đặt trong text box trên slide.
- **Giữ biểu đồ ở dạng native.** Dùng `addChart()` cho mọi thứ PowerPoint có thể vẽ biểu đồ (truyền một mảng `{type, data, options}` cho biểu đồ kết hợp). Với các tính năng native của PowerPoint mà thư viện không hỗ trợ (đường xu hướng, thanh sai số), hãy tự tính toán chuỗi dữ liệu bổ sung hoặc xử lý hậu kỳ OOXML đã sinh ra — không quay về dùng ảnh render. Chỉ những loại biểu đồ mà PowerPoint không có dạng native (Sankey, network, chord) mới đưa vào dưới dạng ảnh.
- **Biểu đồ mặc định hiển thị trơ trụi** — không tiêu đề, không nhãn dữ liệu, bảng màu lỗi thời. Hãy đặt `showTitle` + `title`, `showValue: true` + `dataLabelPosition`, `chartColors: [...]` theo bảng màu của bạn, và làm dịu khung biểu đồ (`catAxisLabelColor`/`valAxisLabelColor`, `valGridLine: { color, size }`, `catGridLine: { style: "none" }`, `showLegend: false` cho chuỗi đơn).
- **Trên biểu đồ cột hoặc thanh xếp chồng (stacked), `dataLabelPosition` phải là `ctr`, `inEnd`, hoặc `inBase`.** `outEnd` sẽ **làm hỏng file**.
- **Một chuỗi combo dùng `secondaryValAxis`/`secondaryCatAxis` cần cả `valAxes` và `catAxes` trong option của biểu đồ, mỗi loại hai mục.** Thiếu chúng, pptxgenjs sẽ ghi ra các *id* trục mà nó chưa từng khai báo, và PowerPoint sẽ **loại bỏ biểu đồ đó** và báo file bị hỏng. Chỉ cung cấp `valAxes` là chưa đủ.
- **Sau khi `writeFile()`, chạy `python scripts/office/validate.py deck.pptx`.** Nó sẽ báo hai lỗi biểu đồ nêu trên cùng các lỗi slide-XML mà PowerPoint từ chối, và nêu rõ cách khắc phục từng lỗi. Hãy sửa trong generator của bạn, không chỉnh tay trên XML đã đóng gói.
- **Không bao giờ đảo thứ tự các phần tử con của `<p:presentation>`.** pptxgenjs ghi `<p:notesMasterIdLst>` ngay sau `<p:sldIdLst>` và trỏ cả hai master vào cùng một theme part. PowerPoint đọc điều này bình thường — di chuyển phần tử đi và cùng deck đó sẽ không mở được nữa.
- **Icon:** render `react-icons` thành SVG (`ReactDOMServer.renderToStaticMarkup`), rasterize bằng `sharp` ở độ phân giải ≥256px, và chèn vào qua `addImage({ data: "image/png;base64," + buf.toString("base64") })` — tiền tố `image/png;base64,` là bắt buộc (`react-icons`, `react`, `react-dom`, và `sharp` đã được cài sẵn — chỉ `npm install react-icons react react-dom sharp` nếu require thất bại).

## Chỉnh sửa deck và template có sẵn

Chọn layout trước: `python scripts/thumbnail.py template.pptx template-thumbs` tạo ra một lưới có nhãn cho mọi slide và in ra (các) file đã tạo — `template-thumbs.jpg`, chia thành `template-thumbs-N.jpg` nếu vượt quá 12 slide. **Luôn truyền tham số thứ hai đó, đặt tên theo deck.** Nó mặc định là `thumbnails`, nên hai deck được tạo thumbnail trong cùng một thư mục sẽ âm thầm ghi đè lưới của nhau — lưới của deck đầu tiên đơn giản là biến mất (chỉ dùng để phân tích template — QA trực quan cần bản render độ phân giải đầy đủ từ [Converting to Images](#converting-to-images); nó chỉ chấp nhận `.pptx`, nên hãy copy `.potx` sang tên `.pptx` trước). Dùng công cụ này cùng `markitdown` để ánh xạ từng phần nội dung vào một slide template, và đa dạng hóa layout — đừng đặt mọi phần nội dung vào cùng một slide dạng tiêu đề-và-bullet.

```bash
python3 -c "import sys,zipfile; zipfile.ZipFile(sys.argv[1]).extractall('unpacked')" deck.pptx
python scripts/add_slide.py unpacked/ slide2.xml --after slide2.xml   # nhân bản một slide (hoặc slideLayoutN.xml); in ra đường dẫn của slide mới
# sắp xếp lại / xóa slide = chỉnh sửa <p:sldIdLst> trong ppt/presentation.xml
python scripts/clean.py unpacked/                                     # sau khi xóa: loại bỏ slide, media, rels mồ côi
# chỉnh sửa nội dung slide trong ppt/slides/slideN.xml
(cd unpacked && rm -f ../out.pptx && zip -Xr ../out.pptx .)           # nén từ BÊN TRONG thư mục; xóa trước, nếu không các phần đã xóa vẫn còn sót lại
python scripts/office/validate.py out.pptx --original deck.pptx
```

- **Làm mọi thay đổi cấu trúc — thêm, xóa, sắp xếp lại — trước khi chỉnh sửa nội dung của bất kỳ slide nào.** `add_slide.py` sao chép file slide nguyên văn, nên nhân bản sau khi đã chỉnh sửa sẽ nhân bản cả nội dung đã sửa; và `clean.py` sẽ xóa bất kỳ slide nào thiếu trong `<p:sldIdLst>`, kể cả slide bạn vừa viết.
- **Không bao giờ sao chép file slide bằng tay** — `add_slide.py` thực hiện mọi việc đăng ký mà một slide mới cần và báo cáo những gì nó đã tạo (`Created ppt/slides/slide17.xml from slide2.xml`). Nó cũng hoạt động trực tiếp trên file: `add_slide.py deck.pptx slide2.xml -o out.pptx` — **hãy truyền `-o`, nếu không nó sẽ ghi đè deck gốc tại chỗ.** Một slide được nhân bản vẫn *tham chiếu* đến các phần biểu đồ/SmartArt/đối tượng nhúng của slide gốc thay vì nhân bản chúng, nên chỉnh sửa biểu đồ của một slide sẽ làm thay đổi cả slide kia.
- **Nếu dùng `python-pptx`**, có ba điều nó không làm được: nhân bản một slide (điểm vào duy nhất của nó là `add_slide(layout)`), giữ định dạng khi gán `text_frame.text = "..."` (thao tác này sẽ gộp đoạn văn thành một run không có định dạng — hãy gán `run.text` thay vào đó), hoặc đọc SVG/EMF mà hầu hết đồ họa template sử dụng (`add_picture` sẽ ném lỗi `UnidentifiedImageError`).
- File `.ppt` cũ phải được chuyển đổi trước: `python scripts/office/soffice.py --headless --convert-to pptx file.ppt`. Template `.potx` giải nén và nén lại giống hệt nhau — giữ nguyên phần mở rộng `.potx` cho file đầu ra.
- Để tái sử dụng một icon hoặc ảnh trong template, hãy nhân bản một slide hoặc layout đã có sẵn nó.

Khi điền nội dung vào một template:

- Nếu bạn viết script biến đổi XML, hãy parse bằng `defusedxml.minidom` — chuyển đổi qua lại OOXML bằng `xml.etree.ElementTree` sẽ viết lại tiền tố namespace và làm hỏng deck.
- **Slot của template ≠ số lượng mục nguồn.** Nếu template hiển thị 4 thành viên nhóm mà bạn chỉ có 3, hãy xóa toàn bộ nhóm của thành viên thứ 4 (ảnh + text box), không chỉ xóa text của nó — sau đó kiểm tra các yếu tố hình ảnh mồ côi trong bước QA.
- Mỗi mục danh sách dùng một `<a:p>` — không bao giờ nối các mục thành một đoạn văn duy nhất. Sao chép `<a:pPr>` liền kề để giữ khoảng cách, và đặt `b="1"` trên `<a:rPr>` của tiêu đề, tiêu đề mục, và nhãn nội tuyến (`Status:`, `Owner:`).
- Để bullet kế thừa từ layout; chỉ thêm `<a:buChar>`, `<a:buAutoNum>` (đánh số), hoặc `<a:buNone>` để ghi đè — không bao giờ gõ ký tự `•` trực tiếp trong text.
- Văn bản có khoảng trắng đầu hoặc cuối cần `xml:space="preserve"` trên `<a:t>` của nó.

## Ý tưởng thiết kế

**Đừng tạo slide nhàm chán.** Bullet đơn giản trên nền trắng sẽ không gây ấn tượng với ai cả. Hãy cân nhắc các ý tưởng trong danh sách này cho mỗi slide.

### Trước khi bắt đầu

- **Chọn bảng màu táo bạo, phù hợp với nội dung**: Bảng màu phải cảm giác như được thiết kế RIÊNG cho chủ đề này. Nếu đổi màu của bạn sang một bài thuyết trình hoàn toàn khác mà vẫn "ổn", thì lựa chọn của bạn chưa đủ cụ thể.
- **Ưu thế thay vì cân bằng**: Một màu nên chiếm ưu thế (60-70% trọng lượng thị giác), với 1-2 tông màu hỗ trợ và một điểm nhấn sắc nét. Không bao giờ cho tất cả các màu trọng lượng ngang nhau.
- **Tương phản tối/sáng**: Nền tối cho slide tiêu đề + kết luận, nền sáng cho nội dung (cấu trúc kiểu "bánh sandwich"). Hoặc cam kết dùng nền tối xuyên suốt để tạo cảm giác cao cấp.
- **Cam kết với một họa tiết thị giác**: Chọn MỘT yếu tố đặc trưng và lặp lại nó — khung ảnh bo tròn, icon trong vòng tròn màu. Duy trì nó xuyên suốt mọi slide. **Không dùng thanh màu hoặc sọc điểm nhấn làm họa tiết** (xem danh sách Tránh).

### Bảng màu

Chọn màu phù hợp với chủ đề — đừng mặc định dùng màu xanh dương chung chung. Dùng các bảng màu sau làm cảm hứng:

| Chủ đề | Chính | Phụ | Điểm nhấn |
|-------|---------|-----------|--------|
| **Midnight Executive** | `1E2761` (xanh navy) | `CADCFC` (xanh băng) | `FFFFFF` (trắng) |
| **Forest & Moss** | `2C5F2D` (xanh rừng) | `97BC62` (rêu) | `F5F5F5` (kem) |
| **Coral Energy** | `F96167` (san hô) | `F9E795` (vàng gold) | `2F3C7E` (navy) |
| **Warm Terracotta** | `B85042` (đất nung) | `E7E8D1` (cát) | `A7BEAE` (xanh xô thơm) |
| **Ocean Gradient** | `065A82` (xanh biển sâu) | `1C7293` (xanh ngọc) | `21295C` (xanh nửa đêm) |
| **Charcoal Minimal** | `36454F` (than chì) | `F2F2F2` (trắng ngà) | `212121` (đen) |
| **Teal Trust** | `028090` (xanh ngọc) | `00A896` (xanh bọt biển) | `02C39A` (bạc hà) |
| **Berry & Cream** | `6D2E46` (mọng đỏ) | `A26769` (hồng phấn bụi) | `ECE2D0` (kem) |
| **Sage Calm** | `84B59F` (xô thơm) | `69A297` (bạch đàn) | `50808E` (xám đá) |
| **Cherry Bold** | `990011` (đỏ anh đào) | `FCF6F5` (trắng ngà) | `2F3C7E` (navy) |

### Cho mỗi slide

**Mỗi slide cần một yếu tố hình ảnh** — ảnh, biểu đồ, icon, hoặc hình khối. Slide chỉ có chữ sẽ dễ bị quên.

**Các tùy chọn bố cục:**
- Hai cột (chữ bên trái, minh họa bên phải)
- Dòng icon + chữ (icon trong vòng tròn màu, tiêu đề đậm, mô tả bên dưới)
- Lưới 2x2 hoặc 2x3 (ảnh ở một bên, lưới các khối nội dung ở bên kia)
- Ảnh tràn nửa trang (toàn bộ bên trái hoặc phải) với nội dung chồng lên

**Hiển thị dữ liệu:**
- Số liệu nổi bật lớn (số lớn 60-72pt với nhãn nhỏ bên dưới)
- Cột so sánh (trước/sau, ưu/nhược điểm, các phương án song song)
- Dòng thời gian hoặc luồng quy trình (các bước đánh số, mũi tên)

**Điểm nhấn thị giác:**
- Icon trong các vòng tròn màu nhỏ cạnh tiêu đề mục
- Chữ nghiêng làm điểm nhấn cho số liệu chính hoặc khẩu hiệu

### Typography (Kiểu chữ)

**Tên font bạn viết vào file .pptx được render bởi PowerPoint của người dùng, không phải bởi môi trường này.** QA trực quan của bạn render qua LibreOffice, phần mềm này sẽ thay thế các font nó không có — và với một số font, font thay thế có độ rộng khác, nên bản xem trước QA của bạn có thể hiển thị tràn chữ (hoặc vừa khít) khác với deck thật. Để giữ QA của bạn đáng tin cậy:

- **Font an toàn** (render đúng độ rộng trong QA *và* có sẵn trong Office): **Arial, Calibri, Cambria, Times New Roman, Courier New, Bookman Old Style, Century Schoolbook**. Dùng các font này cho phần thân văn bản và bất cứ nơi nào độ vừa khít quan trọng.
- **Tiêu đề có cá tính mà không có rủi ro QA**: kết hợp một font serif tiêu đề trong danh sách an toàn (Cambria, Bookman Old Style, Century Schoolbook) với một font sans thân bài an toàn (Calibri hoặc Arial). Bạn có được sự tương phản thị giác mà vẫn giữ được khả năng kiểm tra tràn chữ đáng tin cậy.
- **Nếu người dùng yêu cầu font ngoài danh sách an toàn** (ví dụ Georgia hoặc Trebuchet MS): dùng nó ở nơi người dùng yêu cầu, nhưng đặt kích thước các khung chứa đó dư ra thêm (~10%) và đừng tin vào việc QA kiểm tra độ vừa khít chữ trên các phần tử đó — bản xem trước của font đó chỉ là ước lượng. Nếu người dùng không chỉ định, ưu tiên font trong danh sách an toàn cho phần thân văn bản.
- **Font QA không đáng tin cậy** (font thay thế có độ rộng khác — kiểm tra tràn chữ có thể sai): Georgia, Trebuchet MS, Impact, Arial Black, Garamond, Consolas, Palatino Linotype. Việc thay thế Calibri Light thay đổi tùy môi trường; coi như không đáng tin cậy cho QA. Được dùng cho tiêu đề/điểm nhấn nếu có khoảng dư; đừng tin QA về độ vừa khít chữ trên các font này.
- **Không bao giờ mặc định dùng Aptos** — font mặc định của Office sau 2023 không có font thay thế tương thích về độ đo ở đây *và* cũng không có trong các bản Office cũ hơn, nên không đáng tin cậy ở cả hai phía.

| Phần tử | Kích thước |
|---------|------|
| Tiêu đề slide | 36-44pt đậm |
| Tiêu đề mục | 20-24pt đậm |
| Văn bản thân bài | 14-16pt |
| Chú thích | 10-12pt màu nhạt |

### Khoảng cách

- Lề tối thiểu 0.5"
- Khoảng cách 0.3-0.5" giữa các khối nội dung
- Để lại khoảng thở — đừng lấp đầy từng inch

### Tránh (Các lỗi thường gặp)

- **Đừng lặp lại cùng một layout** — đa dạng hóa cột, thẻ, và số liệu nổi bật qua các slide
- **Đừng căn giữa văn bản thân bài** — căn trái đoạn văn và danh sách; chỉ căn giữa tiêu đề
- **Đừng tiết kiệm độ tương phản kích thước** — tiêu đề cần 36pt+ để nổi bật so với thân bài 14-16pt
- **Đừng mặc định dùng màu xanh dương** — chọn màu phản ánh đúng chủ đề cụ thể
- **Đừng trộn lẫn khoảng cách một cách tùy tiện** — chọn khoảng cách 0.3" hoặc 0.5" và dùng nhất quán
- **Đừng chỉ tạo phong cách cho một slide rồi để phần còn lại đơn giản** — cam kết hoàn toàn hoặc giữ đơn giản xuyên suốt
- **Đừng tạo slide chỉ có chữ** — thêm ảnh, icon, biểu đồ, hoặc yếu tố hình ảnh; tránh chỉ có tiêu đề + bullet đơn thuần
- **Đừng quên padding của text box** — khi căn chỉnh dòng hoặc hình với mép chữ, đặt `margin: 0` trên text box hoặc bù trừ hình để tính đến padding
- **Đừng dùng các yếu tố tương phản thấp** — icon VÀ chữ cần độ tương phản mạnh với nền; tránh chữ sáng trên nền sáng hoặc chữ tối trên nền tối
- **KHÔNG BAO GIỜ dùng đường kẻ điểm nhấn dưới tiêu đề** — đây là đặc điểm nhận diện của slide do AI tạo ra; hãy dùng khoảng trắng hoặc màu nền thay thế
- **KHÔNG BAO GIỜ thêm thanh màu trang trí hoặc sọc điểm nhấn** — bao gồm: thanh header/footer trải dài toàn bộ chiều rộng slide, sọc dọc bên hông slide, sọc điểm nhấn mỏng dọc theo một cạnh của thẻ hoặc khối nội dung, và "viền một cạnh" trên hình chữ nhật. Những thứ này đọc như là chi tiết lấp đầy do AI tạo. Nếu muốn làm nổi bật một thẻ, hãy dùng sắc thái nền nhẹ, đổ bóng, hoặc icon — không dùng sọc cạnh.
- **Đừng mặc định dùng nền màu kem/be** — khi không có yêu cầu về nền cụ thể, dùng trắng (`FFFFFF`) hoặc bảng màu thương hiệu của người dùng; tránh các màu nền trung tính ấm mặc định như `F5F5DC`, `FAF0E6`, `FAEBD7`, `FFF8E1`
- **Đừng để chữ tràn ra ngoài hình chứa** — nếu chữ không vừa, giảm cỡ chữ, chia sang nhiều slide, hoặc mở rộng khung chứa; không bao giờ để nội dung bị cắt cụt hoặc tràn ra ngoài ranh giới

## QA (Bắt buộc)

Bản render đầu tiên của bạn thường có vài lỗi thực sự — chồng lấp, tràn chữ, lệch căn chỉnh. Hãy tìm và sửa chúng, chỉ render lại các slide đã thay đổi, rồi dừng lại.

### QA Nội dung

```bash
markitdown output.pptx
```

Kiểm tra nội dung thiếu, lỗi chính tả, sai thứ tự.

**Khi dùng template, kiểm tra văn bản placeholder còn sót lại:**

```bash
markitdown output.pptx | grep -iE "\bx{3,}\b|lorem|ipsum|\bTODO|\[insert|this.*(page|slide).*layout"
```

Nếu grep trả về kết quả, hãy sửa trước khi tuyên bố hoàn thành.

### QA File (bắt buộc)

```bash
python scripts/office/validate.py output.pptx                      # dựng từ đầu
python scripts/office/validate.py output.pptx --original src.pptx  # dựng từ template
```

**Nếu deck bắt nguồn từ template, luôn truyền `--original`.** Bản thân một template có thể chứa các phần bị XSD từ chối, nên chạy trần có thể báo lỗi bạn không hề gây ra — và một lỗi thực sự có thể ẩn giữa chúng. `--original` lấy các kiểm tra schema và slide làm mốc so sánh với template, ẩn đi những lỗi template vốn đã có sẵn. Các kiểm tra cấu trúc — quan hệ, content type, biểu đồ — bỏ qua `--original` và luôn báo cáo các vấn đề kế thừa từ template, nên hãy tự đánh giá chúng theo giá trị riêng.

pptxgenjs tạo ra XML biểu đồ mà PowerPoint từ chối mở, trong khi mọi công cụ khác đều chấp nhận: python-pptx mở được các deck đó, LibreOffice render được, XSD cũng chấp nhận. Mỗi lỗi đều nêu rõ cách khắc phục. Hãy sửa trong generator và dựng lại.

### QA Trực quan

Chuyển các slide thành ảnh (xem [Converting to Images](#converting-to-images)) và kiểm tra từng ảnh một. Sau khi nhìn chằm chằm vào code tạo ra chúng, bạn thường có xu hướng thấy những gì mình mong đợi thay vì những gì thực sự được render, vì vậy hãy nhìn ảnh với con mắt mới (một subagent làm việc này khá tốt nếu bạn có). Các lỗi mà người dùng có thể nhìn thấy cần chú ý:

- **Tràn chữ hoặc chữ bị cắt tại ranh giới hộp hoặc slide — kiểm tra điều này trước tiên.** Đây là lỗi phổ biến nhất và luôn dễ nhận thấy đối với người dùng. (Với một font mà công cụ xem trước render không đáng tin cậy theo mục Typography, bản xem trước chỉ là ước lượng: hãy tin vào khoảng dư ~10% bạn đã để, không phải vẻ vừa khít bề ngoài của nó.)
- Các yếu tố chồng lấp (chữ xuyên qua hình, đường kẻ xuyên qua chữ, các phần tử xếp chồng)
- Trích dẫn nguồn hoặc footer va chạm với nội dung phía trên
- Các yếu tố quá gần nhau (khoảng cách < 0.3") hoặc thẻ/mục gần chạm nhau
- Khoảng cách không đều (một vùng trống lớn ở chỗ này, chật chội ở chỗ khác)
- Lề không đủ so với mép slide (< 0.5")
- Cột hoặc các yếu tố tương tự không căn chỉnh nhất quán
- Chữ độ tương phản thấp (ví dụ: chữ xám nhạt trên nền màu kem)
- Trang trí của template bị lệch vị trí sau khi thay thế văn bản — ví dụ: đường gạch chân tiêu đề được định vị cho một dòng, nhưng tiêu đề thay thế lại xuống hai dòng
- Icon độ tương phản thấp (ví dụ: icon tối trên nền tối mà không có vòng tròn tương phản)
- Text box quá hẹp gây xuống dòng quá mức
- Nội dung placeholder còn sót lại

## Chuyển đổi sang ảnh

Chuyển bài thuyết trình thành các ảnh slide riêng lẻ để kiểm tra trực quan:

```bash
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
rm -f slide-*.jpg
pdftoppm -jpeg -r 150 output.pdf slide
ls -1 "$PWD"/slide-*.jpg
```

**Truyền các đường dẫn tuyệt đối được in ra ở trên trực tiếp vào công cụ xem.** Lệnh `rm` xóa ảnh cũ từ các lần chạy trước. `pdftoppm` tự động thêm số 0 phía trước dựa trên số trang: `slide-1.jpg` cho deck dưới 10 trang, `slide-01.jpg` cho 10-99, `slide-001.jpg` cho 100+.

**Sau khi sửa, chạy lại cả bốn lệnh trên** — file PDF phải được tạo lại từ file `.pptx` đã chỉnh sửa trước khi `pdftoppm` có thể phản ánh các thay đổi của bạn.

## Các phụ thuộc

`pptxgenjs` (npm, đã cài sẵn — chỉ cài nếu `require('pptxgenjs')` thất bại) · `markitdown[pptx]`, `Pillow`, `defusedxml`, `lxml` (pip — dùng để xuất text, tạo thumbnail, dọn dẹp, kiểm định) · LibreOffice (`soffice`, tự động cấu hình cho môi trường sandbox qua `scripts/office/soffice.py`) · `pdftoppm` (Poppler)
