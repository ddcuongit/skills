---
name: webapp-testing
description: Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend functionality, debugging UI behavior, capturing browser screenshots, and viewing browser logs.
license: Complete terms in LICENSE.txt
---

# Web Application Testing

To test local web applications, write native Python Playwright scripts.

**Helper Scripts Available**:
- `scripts/with_server.py` - Manages server lifecycle (supports multiple servers)

**Always run scripts with `--help` first** to see usage. DO NOT read the source until you try running the script first and find that a customized solution is abslutely necessary. These scripts can be very large and thus pollute your context window. They exist to be called directly as black-box scripts rather than ingested into your context window.

## Decision Tree: Choosing Your Approach

```
User task → Is it static HTML?
    ├─ Yes → Read HTML file directly to identify selectors
    │         ├─ Success → Write Playwright script using selectors
    │         └─ Fails/Incomplete → Treat as dynamic (below)
    │
    └─ No (dynamic webapp) → Is the server already running?
        ├─ No → Run: python scripts/with_server.py --help
        │        Then use the helper + write simplified Playwright script
        │
        └─ Yes → Reconnaissance-then-action:
            1. Navigate and wait for networkidle
            2. Take screenshot or inspect DOM
            3. Identify selectors from rendered state
            4. Execute actions with discovered selectors
```

## Example: Using with_server.py

To start a server, run `--help` first, then use the helper:

**Single server:**
```bash
python scripts/with_server.py --server "npm run dev" --port 5173 -- python your_automation.py
```

**Multiple servers (e.g., backend + frontend):**
```bash
python scripts/with_server.py \
  --server "cd backend && python server.py" --port 3000 \
  --server "cd frontend && npm run dev" --port 5173 \
  -- python your_automation.py
```

To create an automation script, include only Playwright logic (servers are managed automatically):
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True) # Always launch chromium in headless mode
    page = browser.new_page()
    page.goto('http://localhost:5173') # Server already running and ready
    page.wait_for_load_state('networkidle') # CRITICAL: Wait for JS to execute
    # ... your automation logic
    browser.close()
```

## Reconnaissance-Then-Action Pattern

1. **Inspect rendered DOM**:
   ```python
   page.screenshot(path='/tmp/inspect.png', full_page=True)
   content = page.content()
   page.locator('button').all()
   ```

2. **Identify selectors** from inspection results

3. **Execute actions** using discovered selectors

## Common Pitfall

❌ **Don't** inspect the DOM before waiting for `networkidle` on dynamic apps
✅ **Do** wait for `page.wait_for_load_state('networkidle')` before inspection

## Best Practices

- **Use bundled scripts as black boxes** - To accomplish a task, consider whether one of the scripts available in `scripts/` can help. These scripts handle common, complex workflows reliably without cluttering the context window. Use `--help` to see usage, then invoke directly. 
- Use `sync_playwright()` for synchronous scripts
- Always close the browser when done
- Use descriptive selectors: `text=`, `role=`, CSS selectors, or IDs
- Add appropriate waits: `page.wait_for_selector()` or `page.wait_for_timeout()`

## Reference Files

- **examples/** - Examples showing common patterns:
  - `element_discovery.py` - Discovering buttons, links, and inputs on a page
  - `static_html_automation.py` - Using file:// URLs for local HTML
  - `console_logging.py` - Capturing console logs during automation

---

## Bản dịch tiếng Việt

# Kiểm thử Web Application

Để kiểm thử các web application cục bộ, hãy viết script Playwright thuần bằng Python.

**Các Script hỗ trợ có sẵn**:
- `scripts/with_server.py` - Quản lý vòng đời server (hỗ trợ nhiều server)

**Luôn chạy script với `--help` trước** để xem cách dùng. KHÔNG đọc mã nguồn cho đến khi bạn đã thử chạy script trước và thấy rằng cần một giải pháp tùy chỉnh là hoàn toàn cần thiết. Các script này có thể rất lớn và do đó làm đầy context window của bạn. Chúng tồn tại để được gọi trực tiếp như các script hộp đen (black-box) thay vì được nạp vào context window của bạn.

## Cây quyết định: Chọn cách tiếp cận

```
Tác vụ của người dùng → Đây có phải là HTML tĩnh không?
    ├─ Có → Đọc trực tiếp file HTML để xác định các selector
    │         ├─ Thành công → Viết script Playwright dùng các selector
    │         └─ Thất bại/Không đầy đủ → Xử lý như dynamic (bên dưới)
    │
    └─ Không (webapp động) → Server đã đang chạy chưa?
        ├─ Chưa → Chạy: python scripts/with_server.py --help
        │        Sau đó dùng helper + viết script Playwright đơn giản hóa
        │
        └─ Rồi → Trinh sát rồi hành động (Reconnaissance-then-action):
            1. Điều hướng và chờ networkidle
            2. Chụp screenshot hoặc kiểm tra DOM
            3. Xác định selector từ trạng thái đã render
            4. Thực hiện hành động với các selector đã phát hiện
```

## Ví dụ: Dùng with_server.py

Để khởi động một server, chạy `--help` trước, sau đó dùng helper:

**Một server:**
```bash
python scripts/with_server.py --server "npm run dev" --port 5173 -- python your_automation.py
```

**Nhiều server (ví dụ: backend + frontend):**
```bash
python scripts/with_server.py \
  --server "cd backend && python server.py" --port 3000 \
  --server "cd frontend && npm run dev" --port 5173 \
  -- python your_automation.py
```

Để tạo một script tự động hóa, chỉ bao gồm logic Playwright (server được quản lý tự động):
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True) # Luôn khởi chạy chromium ở chế độ headless
    page = browser.new_page()
    page.goto('http://localhost:5173') # Server đã chạy và sẵn sàng
    page.wait_for_load_state('networkidle') # QUAN TRỌNG: Chờ JS thực thi
    # ... logic tự động hóa của bạn
    browser.close()
```

## Mô hình Trinh sát-rồi-Hành động

1. **Kiểm tra DOM đã render**:
   ```python
   page.screenshot(path='/tmp/inspect.png', full_page=True)
   content = page.content()
   page.locator('button').all()
   ```

2. **Xác định selector** từ kết quả kiểm tra

3. **Thực hiện hành động** dùng các selector đã phát hiện

## Cạm bẫy thường gặp

❌ **Đừng** kiểm tra DOM trước khi chờ `networkidle` với các app động
✅ **Hãy** chờ `page.wait_for_load_state('networkidle')` trước khi kiểm tra

## Thực hành tốt nhất

- **Dùng các script đóng gói sẵn như hộp đen** - Để hoàn thành một tác vụ, hãy cân nhắc xem một trong các script có sẵn trong `scripts/` có thể giúp được không. Các script này xử lý các quy trình phức tạp, phổ biến một cách đáng tin cậy mà không làm rối context window. Dùng `--help` để xem cách dùng, sau đó gọi trực tiếp.
- Dùng `sync_playwright()` cho các script đồng bộ
- Luôn đóng browser khi hoàn tất
- Dùng selector mô tả rõ ràng: `text=`, `role=`, CSS selector, hoặc ID
- Thêm các khoảng chờ phù hợp: `page.wait_for_selector()` hoặc `page.wait_for_timeout()`

## Các file tham khảo

- **examples/** - Các ví dụ minh họa các pattern phổ biến:
  - `element_discovery.py` - Phát hiện các nút, liên kết, và ô nhập trên một trang
  - `static_html_automation.py` - Dùng URL file:// cho HTML cục bộ
  - `console_logging.py` - Ghi lại console log trong quá trình tự động hóa