**CRITICAL: You MUST complete these steps in order. Do not skip ahead to writing code.**

If you need to fill out a PDF form, first check to see if the PDF has fillable form fields. Run this script from this file's directory:
 `python scripts/check_fillable_fields <file.pdf>`, and depending on the result go to either the "Fillable fields" or "Non-fillable fields" and follow those instructions.

# Fillable fields
If the PDF has fillable form fields:
- Run this script from this file's directory: `python scripts/extract_form_field_info.py <input.pdf> <field_info.json>`. It will create a JSON file with a list of fields in this format:
```
[
  {
    "field_id": (unique ID for the field),
    "page": (page number, 1-based),
    "rect": ([left, bottom, right, top] bounding box in PDF coordinates, y=0 is the bottom of the page),
    "type": ("text", "checkbox", "radio_group", or "choice"),
  },
  // Checkboxes have "checked_value" and "unchecked_value" properties:
  {
    "field_id": (unique ID for the field),
    "page": (page number, 1-based),
    "type": "checkbox",
    "checked_value": (Set the field to this value to check the checkbox),
    "unchecked_value": (Set the field to this value to uncheck the checkbox),
  },
  // Radio groups have a "radio_options" list with the possible choices.
  {
    "field_id": (unique ID for the field),
    "page": (page number, 1-based),
    "type": "radio_group",
    "radio_options": [
      {
        "value": (set the field to this value to select this radio option),
        "rect": (bounding box for the radio button for this option)
      },
      // Other radio options
    ]
  },
  // Multiple choice fields have a "choice_options" list with the possible choices:
  {
    "field_id": (unique ID for the field),
    "page": (page number, 1-based),
    "type": "choice",
    "choice_options": [
      {
        "value": (set the field to this value to select this option),
        "text": (display text of the option)
      },
      // Other choice options
    ],
  }
]
```
- Convert the PDF to PNGs (one image for each page) with this script (run from this file's directory):
`python scripts/convert_pdf_to_images.py <file.pdf> <output_directory>`
Then analyze the images to determine the purpose of each form field (make sure to convert the bounding box PDF coordinates to image coordinates).
- Create a `field_values.json` file in this format with the values to be entered for each field:
```
[
  {
    "field_id": "last_name", // Must match the field_id from `extract_form_field_info.py`
    "description": "The user's last name",
    "page": 1, // Must match the "page" value in field_info.json
    "value": "Simpson"
  },
  {
    "field_id": "Checkbox12",
    "description": "Checkbox to be checked if the user is 18 or over",
    "page": 1,
    "value": "/On" // If this is a checkbox, use its "checked_value" value to check it. If it's a radio button group, use one of the "value" values in "radio_options".
  },
  // more fields
]
```
- Run the `fill_fillable_fields.py` script from this file's directory to create a filled-in PDF:
`python scripts/fill_fillable_fields.py <input pdf> <field_values.json> <output pdf>`
This script will verify that the field IDs and values you provide are valid; if it prints error messages, correct the appropriate fields and try again.

# Non-fillable fields
If the PDF doesn't have fillable form fields, you'll add text annotations. First try to extract coordinates from the PDF structure (more accurate), then fall back to visual estimation if needed.

## Step 1: Try Structure Extraction First

Run this script to extract text labels, lines, and checkboxes with their exact PDF coordinates:
`python scripts/extract_form_structure.py <input.pdf> form_structure.json`

This creates a JSON file containing:
- **labels**: Every text element with exact coordinates (x0, top, x1, bottom in PDF points)
- **lines**: Horizontal lines that define row boundaries
- **checkboxes**: Small square rectangles that are checkboxes (with center coordinates)
- **row_boundaries**: Row top/bottom positions calculated from horizontal lines

**Check the results**: If `form_structure.json` has meaningful labels (text elements that correspond to form fields), use **Approach A: Structure-Based Coordinates**. If the PDF is scanned/image-based and has few or no labels, use **Approach B: Visual Estimation**.

---

## Approach A: Structure-Based Coordinates (Preferred)

Use this when `extract_form_structure.py` found text labels in the PDF.

### A.1: Analyze the Structure

Read form_structure.json and identify:

1. **Label groups**: Adjacent text elements that form a single label (e.g., "Last" + "Name")
2. **Row structure**: Labels with similar `top` values are in the same row
3. **Field columns**: Entry areas start after label ends (x0 = label.x1 + gap)
4. **Checkboxes**: Use the checkbox coordinates directly from the structure

**Coordinate system**: PDF coordinates where y=0 is at TOP of page, y increases downward.

### A.2: Check for Missing Elements

The structure extraction may not detect all form elements. Common cases:
- **Circular checkboxes**: Only square rectangles are detected as checkboxes
- **Complex graphics**: Decorative elements or non-standard form controls
- **Faded or light-colored elements**: May not be extracted

If you see form fields in the PDF images that aren't in form_structure.json, you'll need to use **visual analysis** for those specific fields (see "Hybrid Approach" below).

### A.3: Create fields.json with PDF Coordinates

For each field, calculate entry coordinates from the extracted structure:

**Text fields:**
- entry x0 = label x1 + 5 (small gap after label)
- entry x1 = next label's x0, or row boundary
- entry top = same as label top
- entry bottom = row boundary line below, or label bottom + row_height

**Checkboxes:**
- Use the checkbox rectangle coordinates directly from form_structure.json
- entry_bounding_box = [checkbox.x0, checkbox.top, checkbox.x1, checkbox.bottom]

Create fields.json using `pdf_width` and `pdf_height` (signals PDF coordinates):
```json
{
  "pages": [
    {"page_number": 1, "pdf_width": 612, "pdf_height": 792}
  ],
  "form_fields": [
    {
      "page_number": 1,
      "description": "Last name entry field",
      "field_label": "Last Name",
      "label_bounding_box": [43, 63, 87, 73],
      "entry_bounding_box": [92, 63, 260, 79],
      "entry_text": {"text": "Smith", "font_size": 10}
    },
    {
      "page_number": 1,
      "description": "US Citizen Yes checkbox",
      "field_label": "Yes",
      "label_bounding_box": [260, 200, 280, 210],
      "entry_bounding_box": [285, 197, 292, 205],
      "entry_text": {"text": "X"}
    }
  ]
}
```

**Important**: Use `pdf_width`/`pdf_height` and coordinates directly from form_structure.json.

### A.4: Validate Bounding Boxes

Before filling, check your bounding boxes for errors:
`python scripts/check_bounding_boxes.py fields.json`

This checks for intersecting bounding boxes and entry boxes that are too small for the font size. Fix any reported errors before filling.

---

## Approach B: Visual Estimation (Fallback)

Use this when the PDF is scanned/image-based and structure extraction found no usable text labels (e.g., all text shows as "(cid:X)" patterns).

### B.1: Convert PDF to Images

`python scripts/convert_pdf_to_images.py <input.pdf> <images_dir/>`

### B.2: Initial Field Identification

Examine each page image to identify form sections and get **rough estimates** of field locations:
- Form field labels and their approximate positions
- Entry areas (lines, boxes, or blank spaces for text input)
- Checkboxes and their approximate locations

For each field, note approximate pixel coordinates (they don't need to be precise yet).

### B.3: Zoom Refinement (CRITICAL for accuracy)

For each field, crop a region around the estimated position to refine coordinates precisely.

**Create a zoomed crop using ImageMagick:**
```bash
magick <page_image> -crop <width>x<height>+<x>+<y> +repage <crop_output.png>
```

Where:
- `<x>, <y>` = top-left corner of crop region (use your rough estimate minus padding)
- `<width>, <height>` = size of crop region (field area plus ~50px padding on each side)

**Example:** To refine a "Name" field estimated around (100, 150):
```bash
magick images_dir/page_1.png -crop 300x80+50+120 +repage crops/name_field.png
```

(Note: if the `magick` command isn't available, try `convert` with the same arguments).

**Examine the cropped image** to determine precise coordinates:
1. Identify the exact pixel where the entry area begins (after the label)
2. Identify where the entry area ends (before next field or edge)
3. Identify the top and bottom of the entry line/box

**Convert crop coordinates back to full image coordinates:**
- full_x = crop_x + crop_offset_x
- full_y = crop_y + crop_offset_y

Example: If the crop started at (50, 120) and the entry box starts at (52, 18) within the crop:
- entry_x0 = 52 + 50 = 102
- entry_top = 18 + 120 = 138

**Repeat for each field**, grouping nearby fields into single crops when possible.

### B.4: Create fields.json with Refined Coordinates

Create fields.json using `image_width` and `image_height` (signals image coordinates):
```json
{
  "pages": [
    {"page_number": 1, "image_width": 1700, "image_height": 2200}
  ],
  "form_fields": [
    {
      "page_number": 1,
      "description": "Last name entry field",
      "field_label": "Last Name",
      "label_bounding_box": [120, 175, 242, 198],
      "entry_bounding_box": [255, 175, 720, 218],
      "entry_text": {"text": "Smith", "font_size": 10}
    }
  ]
}
```

**Important**: Use `image_width`/`image_height` and the refined pixel coordinates from the zoom analysis.

### B.5: Validate Bounding Boxes

Before filling, check your bounding boxes for errors:
`python scripts/check_bounding_boxes.py fields.json`

This checks for intersecting bounding boxes and entry boxes that are too small for the font size. Fix any reported errors before filling.

---

## Hybrid Approach: Structure + Visual

Use this when structure extraction works for most fields but misses some elements (e.g., circular checkboxes, unusual form controls).

1. **Use Approach A** for fields that were detected in form_structure.json
2. **Convert PDF to images** for visual analysis of missing fields
3. **Use zoom refinement** (from Approach B) for the missing fields
4. **Combine coordinates**: For fields from structure extraction, use `pdf_width`/`pdf_height`. For visually-estimated fields, you must convert image coordinates to PDF coordinates:
   - pdf_x = image_x * (pdf_width / image_width)
   - pdf_y = image_y * (pdf_height / image_height)
5. **Use a single coordinate system** in fields.json - convert all to PDF coordinates with `pdf_width`/`pdf_height`

---

## Step 2: Validate Before Filling

**Always validate bounding boxes before filling:**
`python scripts/check_bounding_boxes.py fields.json`

This checks for:
- Intersecting bounding boxes (which would cause overlapping text)
- Entry boxes that are too small for the specified font size

Fix any reported errors in fields.json before proceeding.

## Step 3: Fill the Form

The fill script auto-detects the coordinate system and handles conversion:
`python scripts/fill_pdf_form_with_annotations.py <input.pdf> fields.json <output.pdf>`

## Step 4: Verify Output

Convert the filled PDF to images and verify text placement:
`python scripts/convert_pdf_to_images.py <output.pdf> <verify_images/>`

If text is mispositioned:
- **Approach A**: Check that you're using PDF coordinates from form_structure.json with `pdf_width`/`pdf_height`
- **Approach B**: Check that image dimensions match and coordinates are accurate pixels
- **Hybrid**: Ensure coordinate conversions are correct for visually-estimated fields

---

## Bản dịch tiếng Việt

**QUAN TRỌNG: Bạn PHẢI hoàn thành các bước này theo đúng thứ tự. Không được bỏ qua để viết code ngay.**

Nếu bạn cần điền vào một form PDF, trước tiên hãy kiểm tra xem PDF đó có các trường form (form fields) có thể điền được hay không. Chạy script này từ thư mục chứa file này:
`python scripts/check_fillable_fields <file.pdf>`, và tùy theo kết quả, hãy chuyển đến mục "Fillable fields" hoặc "Non-fillable fields" và làm theo hướng dẫn tương ứng.

# Fillable fields (Trường có thể điền)
Nếu PDF có các trường form điền được:
- Chạy script này từ thư mục chứa file này: `python scripts/extract_form_field_info.py <input.pdf> <field_info.json>`. Script sẽ tạo ra một file JSON chứa danh sách các trường theo định dạng sau:
```
[
  {
    "field_id": (ID duy nhất của trường),
    "page": (số trang, bắt đầu từ 1),
    "rect": ([left, bottom, right, top] bounding box theo tọa độ PDF, y=0 là đáy trang),
    "type": ("text", "checkbox", "radio_group", hoặc "choice"),
  },
  // Checkbox có các thuộc tính "checked_value" và "unchecked_value":
  {
    "field_id": (ID duy nhất của trường),
    "page": (số trang, bắt đầu từ 1),
    "type": "checkbox",
    "checked_value": (Đặt trường thành giá trị này để checkbox ở trạng thái được chọn),
    "unchecked_value": (Đặt trường thành giá trị này để bỏ chọn checkbox),
  },
  // Radio group có danh sách "radio_options" chứa các lựa chọn khả dụng.
  {
    "field_id": (ID duy nhất của trường),
    "page": (số trang, bắt đầu từ 1),
    "type": "radio_group",
    "radio_options": [
      {
        "value": (đặt trường thành giá trị này để chọn tùy chọn radio này),
        "rect": (bounding box của nút radio cho tùy chọn này)
      },
      // Các tùy chọn radio khác
    ]
  },
  // Trường lựa chọn nhiều mục (multiple choice) có danh sách "choice_options" chứa các lựa chọn khả dụng:
  {
    "field_id": (ID duy nhất của trường),
    "page": (số trang, bắt đầu từ 1),
    "type": "choice",
    "choice_options": [
      {
        "value": (đặt trường thành giá trị này để chọn tùy chọn này),
        "text": (văn bản hiển thị của tùy chọn)
      },
      // Các tùy chọn khác
    ],
  }
]
```
- Chuyển đổi PDF sang ảnh PNG (mỗi trang một ảnh) bằng script này (chạy từ thư mục chứa file này):
`python scripts/convert_pdf_to_images.py <file.pdf> <output_directory>`
Sau đó phân tích các ảnh để xác định mục đích của từng trường form (nhớ chuyển đổi tọa độ bounding box từ tọa độ PDF sang tọa độ ảnh).
- Tạo file `field_values.json` theo định dạng sau, chứa các giá trị sẽ được nhập cho từng trường:
```
[
  {
    "field_id": "last_name", // Phải khớp với field_id từ `extract_form_field_info.py`
    "description": "The user's last name",
    "page": 1, // Phải khớp với giá trị "page" trong field_info.json
    "value": "Simpson"
  },
  {
    "field_id": "Checkbox12",
    "description": "Checkbox to be checked if the user is 18 or over",
    "page": 1,
    "value": "/On" // Nếu đây là checkbox, dùng giá trị "checked_value" của nó để tích chọn. Nếu là radio button group, dùng một trong các giá trị "value" trong "radio_options".
  },
  // các trường khác
]
```
- Chạy script `fill_fillable_fields.py` từ thư mục chứa file này để tạo ra PDF đã điền:
`python scripts/fill_fillable_fields.py <input pdf> <field_values.json> <output pdf>`
Script này sẽ kiểm tra xem các field ID và giá trị bạn cung cấp có hợp lệ hay không; nếu nó in ra thông báo lỗi, hãy sửa các trường tương ứng và thử lại.

# Non-fillable fields (Trường không thể điền)
Nếu PDF không có trường form điền được, bạn sẽ thêm các chú thích văn bản (text annotations). Trước tiên hãy thử trích xuất tọa độ từ cấu trúc PDF (chính xác hơn), sau đó mới chuyển sang ước lượng trực quan nếu cần.

## Bước 1: Thử trích xuất cấu trúc trước

Chạy script này để trích xuất các nhãn văn bản, đường kẻ và checkbox cùng với tọa độ PDF chính xác của chúng:
`python scripts/extract_form_structure.py <input.pdf> form_structure.json`

Script này tạo ra một file JSON chứa:
- **labels**: Mọi phần tử văn bản kèm tọa độ chính xác (x0, top, x1, bottom theo đơn vị điểm PDF)
- **lines**: Các đường kẻ ngang xác định ranh giới của các hàng
- **checkboxes**: Các hình chữ nhật vuông nhỏ là checkbox (kèm tọa độ tâm)
- **row_boundaries**: Vị trí đỉnh/đáy của hàng, được tính từ các đường kẻ ngang

**Kiểm tra kết quả**: Nếu `form_structure.json` có các nhãn có ý nghĩa (các phần tử văn bản tương ứng với các trường form), hãy dùng **Approach A: Structure-Based Coordinates** (Tọa độ dựa trên cấu trúc). Nếu PDF là dạng scan/ảnh và có ít hoặc không có nhãn nào, hãy dùng **Approach B: Visual Estimation** (Ước lượng trực quan).

---

## Approach A: Structure-Based Coordinates (Cách ưu tiên)

Dùng cách này khi `extract_form_structure.py` tìm thấy các nhãn văn bản trong PDF.

### A.1: Phân tích cấu trúc

Đọc form_structure.json và xác định:

1. **Nhóm nhãn (Label groups)**: Các phần tử văn bản liền kề nhau tạo thành một nhãn duy nhất (ví dụ: "Last" + "Name")
2. **Cấu trúc hàng (Row structure)**: Các nhãn có giá trị `top` tương tự nhau nằm trên cùng một hàng
3. **Cột trường (Field columns)**: Vùng nhập liệu bắt đầu sau khi nhãn kết thúc (x0 = label.x1 + khoảng cách)
4. **Checkbox**: Sử dụng trực tiếp tọa độ checkbox từ cấu trúc

**Hệ tọa độ**: Tọa độ PDF, trong đó y=0 nằm ở ĐỈNH trang, y tăng dần xuống dưới.

### A.2: Kiểm tra các phần tử bị thiếu

Việc trích xuất cấu trúc có thể không phát hiện được tất cả các phần tử của form. Các trường hợp thường gặp:
- **Checkbox hình tròn**: Chỉ những hình chữ nhật vuông mới được nhận diện là checkbox
- **Đồ họa phức tạp**: Các phần tử trang trí hoặc điều khiển form không theo chuẩn
- **Phần tử mờ hoặc màu nhạt**: Có thể không được trích xuất

Nếu bạn thấy các trường form trong ảnh PDF mà không xuất hiện trong form_structure.json, bạn sẽ cần dùng **phân tích trực quan** cho những trường đó (xem phần "Hybrid Approach" bên dưới).

### A.3: Tạo fields.json với tọa độ PDF

Với mỗi trường, tính toán tọa độ vùng nhập từ cấu trúc đã trích xuất:

**Trường văn bản (Text fields):**
- entry x0 = label x1 + 5 (khoảng cách nhỏ sau nhãn)
- entry x1 = x0 của nhãn tiếp theo, hoặc ranh giới hàng
- entry top = giống với top của nhãn
- entry bottom = đường ranh giới hàng bên dưới, hoặc label bottom + row_height

**Checkbox:**
- Sử dụng trực tiếp tọa độ hình chữ nhật của checkbox từ form_structure.json
- entry_bounding_box = [checkbox.x0, checkbox.top, checkbox.x1, checkbox.bottom]

Tạo fields.json sử dụng `pdf_width` và `pdf_height` (báo hiệu đây là tọa độ PDF):
```json
{
  "pages": [
    {"page_number": 1, "pdf_width": 612, "pdf_height": 792}
  ],
  "form_fields": [
    {
      "page_number": 1,
      "description": "Last name entry field",
      "field_label": "Last Name",
      "label_bounding_box": [43, 63, 87, 73],
      "entry_bounding_box": [92, 63, 260, 79],
      "entry_text": {"text": "Smith", "font_size": 10}
    },
    {
      "page_number": 1,
      "description": "US Citizen Yes checkbox",
      "field_label": "Yes",
      "label_bounding_box": [260, 200, 280, 210],
      "entry_bounding_box": [285, 197, 292, 205],
      "entry_text": {"text": "X"}
    }
  ]
}
```

**Lưu ý quan trọng**: Sử dụng `pdf_width`/`pdf_height` và tọa độ trực tiếp từ form_structure.json.

### A.4: Xác thực Bounding Box

Trước khi điền, kiểm tra các bounding box của bạn xem có lỗi hay không:
`python scripts/check_bounding_boxes.py fields.json`

Script này kiểm tra các bounding box giao nhau và các entry box quá nhỏ so với cỡ chữ (font size). Sửa mọi lỗi được báo cáo trước khi điền.

---

## Approach B: Visual Estimation (Phương án dự phòng)

Dùng cách này khi PDF là dạng scan/ảnh và việc trích xuất cấu trúc không tìm thấy nhãn văn bản nào hữu ích (ví dụ: toàn bộ văn bản hiển thị dưới dạng mẫu "(cid:X)").

### B.1: Chuyển đổi PDF sang ảnh

`python scripts/convert_pdf_to_images.py <input.pdf> <images_dir/>`

### B.2: Xác định trường ban đầu

Xem xét từng ảnh trang để xác định các phần của form và lấy **ước lượng sơ bộ** về vị trí các trường:
- Nhãn trường form và vị trí gần đúng của chúng
- Vùng nhập liệu (đường kẻ, ô, hoặc khoảng trống để nhập văn bản)
- Checkbox và vị trí gần đúng của chúng

Với mỗi trường, ghi lại tọa độ pixel gần đúng (chưa cần chính xác ở bước này).

### B.3: Tinh chỉnh bằng zoom (QUAN TRỌNG cho độ chính xác)

Với mỗi trường, cắt (crop) một vùng xung quanh vị trí ước lượng để tinh chỉnh tọa độ chính xác hơn.

**Tạo một ảnh crop phóng to bằng ImageMagick:**
```bash
magick <page_image> -crop <width>x<height>+<x>+<y> +repage <crop_output.png>
```

Trong đó:
- `<x>, <y>` = góc trên-trái của vùng crop (dùng ước lượng sơ bộ trừ đi phần đệm)
- `<width>, <height>` = kích thước vùng crop (vùng trường cộng thêm khoảng ~50px đệm mỗi bên)

**Ví dụ:** Để tinh chỉnh một trường "Name" ước lượng ở khoảng (100, 150):
```bash
magick images_dir/page_1.png -crop 300x80+50+120 +repage crops/name_field.png
```

(Lưu ý: nếu lệnh `magick` không khả dụng, hãy thử `convert` với cùng các tham số).

**Xem xét ảnh đã crop** để xác định tọa độ chính xác:
1. Xác định pixel chính xác nơi vùng nhập bắt đầu (sau nhãn)
2. Xác định nơi vùng nhập kết thúc (trước trường tiếp theo hoặc mép trang)
3. Xác định đỉnh và đáy của đường/ô nhập liệu

**Chuyển đổi tọa độ crop về tọa độ ảnh đầy đủ:**
- full_x = crop_x + crop_offset_x
- full_y = crop_y + crop_offset_y

Ví dụ: Nếu crop bắt đầu tại (50, 120) và ô nhập bắt đầu tại (52, 18) bên trong ảnh crop:
- entry_x0 = 52 + 50 = 102
- entry_top = 18 + 120 = 138

**Lặp lại cho từng trường**, gộp các trường ở gần nhau vào cùng một ảnh crop khi có thể.

### B.4: Tạo fields.json với tọa độ đã tinh chỉnh

Tạo fields.json sử dụng `image_width` và `image_height` (báo hiệu đây là tọa độ ảnh):
```json
{
  "pages": [
    {"page_number": 1, "image_width": 1700, "image_height": 2200}
  ],
  "form_fields": [
    {
      "page_number": 1,
      "description": "Last name entry field",
      "field_label": "Last Name",
      "label_bounding_box": [120, 175, 242, 198],
      "entry_bounding_box": [255, 175, 720, 218],
      "entry_text": {"text": "Smith", "font_size": 10}
    }
  ]
}
```

**Lưu ý quan trọng**: Sử dụng `image_width`/`image_height` và tọa độ pixel đã tinh chỉnh từ bước phân tích zoom.

### B.5: Xác thực Bounding Box

Trước khi điền, kiểm tra các bounding box của bạn xem có lỗi hay không:
`python scripts/check_bounding_boxes.py fields.json`

Script này kiểm tra các bounding box giao nhau và các entry box quá nhỏ so với cỡ chữ. Sửa mọi lỗi được báo cáo trước khi điền.

---

## Hybrid Approach: Kết hợp cấu trúc + trực quan

Dùng cách này khi việc trích xuất cấu trúc hoạt động tốt cho hầu hết các trường nhưng bỏ sót một số phần tử (ví dụ: checkbox hình tròn, điều khiển form khác thường).

1. **Dùng Approach A** cho các trường đã được phát hiện trong form_structure.json
2. **Chuyển đổi PDF sang ảnh** để phân tích trực quan các trường còn thiếu
3. **Dùng kỹ thuật tinh chỉnh zoom** (từ Approach B) cho các trường còn thiếu
4. **Kết hợp tọa độ**: Với các trường từ trích xuất cấu trúc, dùng `pdf_width`/`pdf_height`. Với các trường được ước lượng trực quan, bạn phải chuyển đổi tọa độ ảnh sang tọa độ PDF:
   - pdf_x = image_x * (pdf_width / image_width)
   - pdf_y = image_y * (pdf_height / image_height)
5. **Sử dụng một hệ tọa độ duy nhất** trong fields.json - chuyển tất cả sang tọa độ PDF với `pdf_width`/`pdf_height`

---

## Bước 2: Xác thực trước khi điền

**Luôn xác thực bounding box trước khi điền:**
`python scripts/check_bounding_boxes.py fields.json`

Việc này kiểm tra:
- Các bounding box giao nhau (có thể gây chồng chéo văn bản)
- Các entry box quá nhỏ so với cỡ chữ đã chỉ định

Sửa mọi lỗi được báo cáo trong fields.json trước khi tiếp tục.

## Bước 3: Điền form

Script điền form tự động phát hiện hệ tọa độ và xử lý việc chuyển đổi:
`python scripts/fill_pdf_form_with_annotations.py <input.pdf> fields.json <output.pdf>`

## Bước 4: Kiểm tra kết quả đầu ra

Chuyển đổi PDF đã điền sang ảnh và kiểm tra vị trí văn bản:
`python scripts/convert_pdf_to_images.py <output.pdf> <verify_images/>`

Nếu văn bản bị đặt sai vị trí:
- **Approach A**: Kiểm tra xem bạn có đang dùng tọa độ PDF từ form_structure.json với `pdf_width`/`pdf_height` hay không
- **Approach B**: Kiểm tra xem kích thước ảnh có khớp và tọa độ pixel có chính xác không
- **Hybrid**: Đảm bảo việc chuyển đổi tọa độ là chính xác đối với các trường được ước lượng trực quan
