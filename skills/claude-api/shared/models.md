# Claude Model Catalog

**Only use exact model IDs listed in this file.** Never guess or construct model IDs — incorrect IDs will cause API errors. Use aliases wherever available. For the latest information, WebFetch the Models Overview URL in `shared/live-sources.md`, or query the Models API directly (see Programmatic Model Discovery below).

## Programmatic Model Discovery

For **live** capability data — context window, max output tokens, feature support (thinking, vision, effort, structured outputs, etc.) — query the Models API instead of relying on the cached tables below. Use this when the user asks "what's the context window for X", "does model X support vision/thinking/effort", "which models support feature Y", or wants to select a model by capability at runtime.

```python
m = client.models.retrieve("claude-opus-4-8")
m.id                 # "claude-opus-4-8"
m.display_name       # "Claude Opus 4.8"
m.max_input_tokens   # context window (int)
m.max_tokens         # max output tokens (int)

# capabilities is an untyped nested dict — bracket access, check ["supported"] at the leaf
caps = m.capabilities
caps["image_input"]["supported"]                       # vision
caps["thinking"]["types"]["adaptive"]["supported"]     # adaptive thinking
caps["effort"]["max"]["supported"]                     # effort: max (also low/medium/high)
caps["structured_outputs"]["supported"]
caps["context_management"]["compact_20260112"]["supported"]

# filter across all models — iterate the page object directly (auto-paginates); do NOT use .data
[m for m in client.models.list()
 if m.capabilities["thinking"]["types"]["adaptive"]["supported"]
 and m.max_input_tokens >= 200_000]
```

Top-level fields (`id`, `display_name`, `max_input_tokens`, `max_tokens`) are typed attributes. `capabilities` is a dict — use bracket access, not attribute access. The API returns the full capability tree for every model with `supported: true/false` at each leaf, so bracket chains are safe without `.get()` guards. TypeScript SDK: same method names, also auto-paginates on iteration.

### Raw HTTP

```bash
curl https://api.anthropic.com/v1/models/claude-opus-4-8 \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01"
```

```json
{
  "id": "claude-opus-4-8",
  "display_name": "Claude Opus 4.8",
  "max_input_tokens": 1000000,
  "max_tokens": 128000,
  "capabilities": {
    "image_input": {"supported": true},
    "structured_outputs": {"supported": true},
    "thinking": {"supported": true, "types": {"enabled": {"supported": false}, "adaptive": {"supported": true}}},
    "effort": {"supported": true, "low": {"supported": true}, …, "max": {"supported": true}},
    …
  }
}
```

## Current Models (recommended)

| Friendly Name     | Alias (use this)    | Full ID                       | Context        | Max Output | Status |
|-------------------|---------------------|-------------------------------|----------------|------------|--------|
| Claude Fable 5    | `claude-fable-5`      | —                             | 1M             | 128K       | Active |
| Claude Mythos 5   | `claude-mythos-5`     | —                             | 1M             | 128K       | Active (Project Glasswing only) |
| Claude Opus 4.8   | `claude-opus-4-8`   | —                             | 1M             | 128K       | Active |
| Claude Opus 4.7   | `claude-opus-4-7`   | —                             | 1M             | 128K       | Active |
| Claude Opus 4.6   | `claude-opus-4-6`   | —                             | 1M             | 128K       | Active |
| Claude Sonnet 5 | `claude-sonnet-5` | —                         | 1M             | 128K       | Active |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | -                             | 1M             | 128K       | Active |
| Claude Haiku 4.5  | `claude-haiku-4-5`  | `claude-haiku-4-5-20251001`   | 200K           | 64K        | Active |

### Model Descriptions
- **Claude Fable 5** — Anthropic's most capable widely released model, for the most demanding reasoning and long-horizon agentic work. Same API surface as Opus 4.7/4.8 with one new breaking change: an explicit `thinking: {type: "disabled"}` returns a 400 — omit the `thinking` parameter instead (thinking is always on; the raw chain of thought is never returned — summaries via `display: "summarized"`). Same tokenizer as Opus 4.8 (token counts roughly unchanged vs Opus 4.7/4.8). Safety classifiers may return `stop_reason: "refusal"`. No assistant prefill. Requires 30-day data retention (not available under ZDR). $10/$50 per MTok; 1M context window (default), 128K max output. See `shared/model-migration.md` → Migrating to Claude Fable 5.
- **Claude Mythos 5** — Same capabilities, pricing, limits, and API behavior as Claude Fable 5; only the model ID differs. Available exclusively through Project Glasswing, where it joins (and succeeds) the invitation-only Claude Mythos Preview (`claude-mythos-preview`). Use it only when the org participates in Project Glasswing; otherwise use claude-fable-5.
- **Claude Opus 4.8** — The most capable Opus-tier model — highly autonomous, state-of-the-art on long-horizon agentic work, knowledge work, and memory; clearer, warmer writing. Same API surface as Opus 4.7 (adaptive thinking only; sampling parameters and `budget_tokens` removed). 1M context window at standard API pricing (no long-context premium). See `shared/model-migration.md` → Migrating to Opus 4.8 — a 4.7 → 4.8 move is a model-ID swap plus prompt re-tuning, no new breaking changes.
- **Claude Opus 4.7** — Previous-generation Opus. Highly autonomous; strong on long-horizon agentic work, knowledge work, vision, and memory. Adaptive thinking only; sampling parameters and `budget_tokens` removed. 1M context window. See `shared/model-migration.md` → Migrating to Opus 4.7.
- **Claude Opus 4.6** — Older Opus. Supports adaptive thinking (recommended), 128K max output tokens (requires streaming for large outputs). 1M context window.
- **Claude Sonnet 5** — The best combination of speed and intelligence in the Sonnet tier; near-Opus quality on coding and agentic work. Adaptive thinking on by default (omitting `thinking` runs adaptive); manual `budget_tokens` removed; non-default sampling parameters rejected. `effort` supports `low`/`medium`/`high`/`xhigh`/`max`. New tokenizer (~30% more tokens for the same text vs Sonnet 4.6). High-resolution vision (2576px). 1M context window, 128K max output. See `shared/model-migration.md` → Migrating to Claude Sonnet 5.
- **Claude Sonnet 4.6** — Previous-generation Sonnet. Supports adaptive thinking (recommended). 1M context window. 128K max output tokens.
- **Claude Haiku 4.5** — Fastest and most cost-effective model for simple tasks.

## Legacy Models (still active)

| Friendly Name     | Alias (use this)    | Full ID                       | Status |
|-------------------|---------------------|-------------------------------|--------|
| Claude Opus 4.5   | `claude-opus-4-5`   | `claude-opus-4-5-20251101`    | Active |
| Claude Opus 4.1   | `claude-opus-4-1`   | `claude-opus-4-1-20250805`    | Deprecated (retires 2026-08-05 — migrate to `claude-opus-4-8`) |
| Claude Sonnet 4.5 | `claude-sonnet-4-5` | `claude-sonnet-4-5-20250929`  | Active |

## Deprecated Models (retiring soon)

| Friendly Name     | Alias (use this)    | Full ID                       | Status     | Retires      |
|-------------------|---------------------|-------------------------------|------------|--------------|
| Claude Sonnet 4   | `claude-sonnet-4-0` | `claude-sonnet-4-20250514`    | Deprecated | TBD          |
| Claude Opus 4     | `claude-opus-4-0`   | `claude-opus-4-20250514`      | Deprecated | TBD          |
| Claude Haiku 3    | —                   | `claude-3-haiku-20240307`     | Deprecated | Apr 19, 2026 |

## Retired Models (no longer available)

| Friendly Name     | Full ID                       | Retired     |
|-------------------|-------------------------------|-------------|
| Claude Sonnet 3.7 | `claude-3-7-sonnet-20250219`  | Feb 19, 2026 |
| Claude Haiku 3.5  | `claude-3-5-haiku-20241022`   | Feb 19, 2026 |
| Claude Opus 3     | `claude-3-opus-20240229`      | Jan 5, 2026 |
| Claude Sonnet 3.5 | `claude-3-5-sonnet-20241022`  | Oct 28, 2025 |
| Claude Sonnet 3.5 | `claude-3-5-sonnet-20240620`  | Oct 28, 2025 |
| Claude Sonnet 3   | `claude-3-sonnet-20240229`    | Jul 21, 2025 |
| Claude 2.1        | `claude-2.1`                  | Jul 21, 2025 |
| Claude 2.0        | `claude-2.0`                  | Jul 21, 2025 |

## Resolving User Requests

When a user asks for a model by name, use this table to find the correct model ID:

| User says...                              | Use this model ID              |
|-------------------------------------------|--------------------------------|
| "fable", "most capable model"             | `claude-fable-5`                 |
| "most powerful"                           | `claude-fable-5`                 |
| "mythos", "mythos 5"                      | `claude-mythos-5` (Project Glasswing participants only; otherwise use `claude-fable-5`) |
| "mythos preview"                          | `claude-mythos-5` (successor to `claude-mythos-preview` — see migration guide) |
| "opus"                                    | `claude-opus-4-8`              |
| "opus 4.8"                                | `claude-opus-4-8`              |
| "opus 4.7"                                | `claude-opus-4-7`              |
| "opus 4.6"                                | `claude-opus-4-6`              |
| "opus 4.5"                                | `claude-opus-4-5`              |
| "opus 4.1"                                | `claude-opus-4-1` (deprecated, retires 2026-08-05 — suggest `claude-opus-4-8`) |
| "opus 4", "opus 4.0"                      | `claude-opus-4-0` (deprecated — suggest `claude-opus-4-8`) |
| "sonnet", "balanced"                      | `claude-sonnet-5`           |
| "sonnet 5"                                | `claude-sonnet-5`           |
| "sonnet 4.6"                              | `claude-sonnet-4-6`            |
| "sonnet 4.5"                              | `claude-sonnet-4-5`            |
| "sonnet 4", "sonnet 4.0"                  | `claude-sonnet-4-0` (deprecated — suggest `claude-sonnet-5`) |
| "sonnet 3.7"                              | Retired — suggest `claude-sonnet-5` |
| "sonnet 3.5"                              | Retired — suggest `claude-sonnet-5` |
| "haiku", "fast", "cheap"                  | `claude-haiku-4-5`             |
| "haiku 4.5"                               | `claude-haiku-4-5`             |
| "haiku 3.5"                               | Retired — suggest `claude-haiku-4-5` |
| "haiku 3"                                 | Deprecated — suggest `claude-haiku-4-5` |

---

## Bản dịch tiếng Việt

# Danh mục Model Claude

**Chỉ dùng đúng ID model được liệt kê trong file này.** Không bao giờ đoán hoặc tự tạo ID model — ID không chính xác sẽ gây ra lỗi API. Hãy dùng alias bất cứ khi nào có thể. Để có thông tin mới nhất, hãy WebFetch URL Models Overview trong `shared/live-sources.md`, hoặc truy vấn trực tiếp Models API (xem mục Khám phá Model theo Chương trình bên dưới).

## Khám phá Model theo Chương trình (Programmatic)

Đối với dữ liệu năng lực **trực tuyến (live)** — context window, số token output tối đa, hỗ trợ tính năng (thinking, vision, effort, structured outputs, v.v.) — hãy truy vấn Models API thay vì dựa vào các bảng đã cache bên dưới. Dùng cách này khi người dùng hỏi "context window của model X là bao nhiêu", "model X có hỗ trợ vision/thinking/effort không", "những model nào hỗ trợ tính năng Y", hoặc muốn chọn model theo năng lực tại runtime.

```python
m = client.models.retrieve("claude-opus-4-8")
m.id                 # "claude-opus-4-8"
m.display_name       # "Claude Opus 4.8"
m.max_input_tokens   # context window (int)
m.max_tokens         # số token output tối đa (int)

# capabilities là một dict lồng nhau không có kiểu (untyped) — truy cập bằng ngoặc vuông, kiểm tra ["supported"] ở lá cây
caps = m.capabilities
caps["image_input"]["supported"]                       # vision
caps["thinking"]["types"]["adaptive"]["supported"]     # adaptive thinking
caps["effort"]["max"]["supported"]                     # effort: max (cũng có low/medium/high)
caps["structured_outputs"]["supported"]
caps["context_management"]["compact_20260112"]["supported"]

# lọc qua tất cả model — duyệt trực tiếp đối tượng page (tự phân trang); ĐỪNG dùng .data
[m for m in client.models.list()
 if m.capabilities["thinking"]["types"]["adaptive"]["supported"]
 and m.max_input_tokens >= 200_000]
```

Các trường cấp cao nhất (`id`, `display_name`, `max_input_tokens`, `max_tokens`) là các thuộc tính có kiểu (typed). `capabilities` là một dict — hãy dùng cách truy cập bằng ngoặc vuông (bracket access), không phải truy cập thuộc tính (attribute access). API trả về toàn bộ cây năng lực cho mọi model với `supported: true/false` ở mỗi lá, nên việc truy cập theo chuỗi ngoặc vuông là an toàn mà không cần dùng `.get()` để bảo vệ. TypeScript SDK: cùng tên phương thức, cũng tự động phân trang khi lặp (iteration).

### Raw HTTP

```bash
curl https://api.anthropic.com/v1/models/claude-opus-4-8 \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01"
```

```json
{
  "id": "claude-opus-4-8",
  "display_name": "Claude Opus 4.8",
  "max_input_tokens": 1000000,
  "max_tokens": 128000,
  "capabilities": {
    "image_input": {"supported": true},
    "structured_outputs": {"supported": true},
    "thinking": {"supported": true, "types": {"enabled": {"supported": false}, "adaptive": {"supported": true}}},
    "effort": {"supported": true, "low": {"supported": true}, …, "max": {"supported": true}},
    …
  }
}
```

## Model Hiện tại (được khuyến nghị)

| Tên thân thiện     | Alias (dùng cái này)    | Full ID                       | Context        | Output Tối đa | Trạng thái |
|-------------------|---------------------|--------------------------------|----------------|------------|--------|
| Claude Fable 5    | `claude-fable-5`      | —                             | 1M             | 128K       | Đang hoạt động |
| Claude Mythos 5   | `claude-mythos-5`     | —                             | 1M             | 128K       | Đang hoạt động (chỉ dành cho Project Glasswing) |
| Claude Opus 4.8   | `claude-opus-4-8`   | —                             | 1M             | 128K       | Đang hoạt động |
| Claude Opus 4.7   | `claude-opus-4-7`   | —                             | 1M             | 128K       | Đang hoạt động |
| Claude Opus 4.6   | `claude-opus-4-6`   | —                             | 1M             | 128K       | Đang hoạt động |
| Claude Sonnet 5 | `claude-sonnet-5` | —                         | 1M             | 128K       | Đang hoạt động |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | -                             | 1M             | 128K       | Đang hoạt động |
| Claude Haiku 4.5  | `claude-haiku-4-5`  | `claude-haiku-4-5-20251001`   | 200K           | 64K        | Đang hoạt động |

### Mô tả Model
- **Claude Fable 5** — Model được phát hành rộng rãi có năng lực cao nhất của Anthropic, dành cho các công việc reasoning và agentic dài hạn (long-horizon) đòi hỏi khắt khe nhất. Cùng bề mặt API với Opus 4.7/4.8 với một breaking change mới: một `thinking: {type: "disabled"}` tường minh sẽ trả về lỗi 400 — hãy bỏ qua tham số `thinking` thay vì đặt nó (thinking luôn được bật; chuỗi suy luận thô (raw chain of thought) không bao giờ được trả về; bản tóm tắt qua `display: "summarized"`). Cùng bộ tokenizer với Opus 4.8 (số lượng token gần như không đổi so với Opus 4.7/4.8). Bộ phân loại an toàn (safety classifiers) có thể trả về `stop_reason: "refusal"`. Không có assistant prefill. Yêu cầu lưu trữ dữ liệu 30 ngày (không khả dụng dưới ZDR). Giá $10/$50 mỗi MTok; context window 1M (mặc định), output tối đa 128K. Xem `shared/model-migration.md` → Migrating to Claude Fable 5.
- **Claude Mythos 5** — Cùng năng lực, giá cả, giới hạn, và hành vi API như Claude Fable 5; chỉ khác ID model. Chỉ khả dụng qua Project Glasswing, nơi nó tham gia (và kế thừa) Claude Mythos Preview chỉ-theo-lời-mời (`claude-mythos-preview`). Chỉ dùng nó khi tổ chức tham gia Project Glasswing; nếu không hãy dùng claude-fable-5.
- **Claude Opus 4.8** — Model có năng lực cao nhất trong tầng Opus — tự chủ cao, tiên tiến nhất (state-of-the-art) trong công việc agentic dài hạn, công việc tri thức, và ghi nhớ; văn phong rõ ràng hơn, ấm áp hơn. Cùng bề mặt API với Opus 4.7 (chỉ có adaptive thinking; tham số sampling và `budget_tokens` đã bị loại bỏ). Context window 1M ở mức giá API tiêu chuẩn (không phụ phí long-context). Xem `shared/model-migration.md` → Migrating to Opus 4.8 — chuyển từ 4.7 → 4.8 chỉ là đổi ID model cộng với tinh chỉnh lại prompt, không có breaking change mới nào.
- **Claude Opus 4.7** — Opus thế hệ trước. Tự chủ cao; mạnh về công việc agentic dài hạn, công việc tri thức, vision, và ghi nhớ. Chỉ có adaptive thinking; tham số sampling và `budget_tokens` đã bị loại bỏ. Context window 1M. Xem `shared/model-migration.md` → Migrating to Opus 4.7.
- **Claude Opus 4.6** — Opus cũ hơn. Hỗ trợ adaptive thinking (khuyến nghị), tối đa 128K token output (cần streaming cho output lớn). Context window 1M.
- **Claude Sonnet 5** — Sự kết hợp tốt nhất giữa tốc độ và trí tuệ trong tầng Sonnet; chất lượng gần bằng Opus trong coding và công việc agentic. Adaptive thinking bật mặc định (bỏ qua `thinking` sẽ chạy adaptive); `budget_tokens` thủ công đã bị loại bỏ; tham số sampling không mặc định bị từ chối. `effort` hỗ trợ `low`/`medium`/`high`/`xhigh`/`max`. Vision độ phân giải cao (2576px). Context window 1M, output tối đa 128K. Xem `shared/model-migration.md` → Migrating to Claude Sonnet 5.
- **Claude Sonnet 4.6** — Sonnet thế hệ trước. Hỗ trợ adaptive thinking (khuyến nghị). Context window 1M. Output tối đa 128K token.
- **Claude Haiku 4.5** — Model nhanh nhất và tiết kiệm chi phí nhất cho các tác vụ đơn giản.

## Model Cũ (Legacy, vẫn đang hoạt động)

| Tên thân thiện     | Alias (dùng cái này)    | Full ID                       | Trạng thái |
|-------------------|---------------------|--------------------------------|--------|
| Claude Opus 4.5   | `claude-opus-4-5`   | `claude-opus-4-5-20251101`    | Đang hoạt động |
| Claude Opus 4.1   | `claude-opus-4-1`   | `claude-opus-4-1-20250805`    | Deprecated (ngừng hoạt động 2026-08-05 — hãy chuyển sang `claude-opus-4-8`) |
| Claude Sonnet 4.5 | `claude-sonnet-4-5` | `claude-sonnet-4-5-20250929`  | Đang hoạt động |

## Model Deprecated (sắp ngừng hoạt động)

| Tên thân thiện     | Alias (dùng cái này)    | Full ID                       | Trạng thái     | Ngừng hoạt động      |
|-------------------|---------------------|--------------------------------|------------|--------------|
| Claude Sonnet 4   | `claude-sonnet-4-0` | `claude-sonnet-4-20250514`    | Deprecated | Chưa xác định          |
| Claude Opus 4     | `claude-opus-4-0`   | `claude-opus-4-20250514`      | Deprecated | Chưa xác định          |
| Claude Haiku 3    | —                   | `claude-3-haiku-20240307`     | Deprecated | 19/04/2026 |

## Model Đã Ngừng hoạt động (Retired — không còn khả dụng)

| Tên thân thiện     | Full ID                       | Đã ngừng     |
|-------------------|--------------------------------|-------------|
| Claude Sonnet 3.7 | `claude-3-7-sonnet-20250219`  | 19/02/2026 |
| Claude Haiku 3.5  | `claude-3-5-haiku-20241022`   | 19/02/2026 |
| Claude Opus 3     | `claude-3-opus-20240229`      | 05/01/2026 |
| Claude Sonnet 3.5 | `claude-3-5-sonnet-20241022`  | 28/10/2025 |
| Claude Sonnet 3.5 | `claude-3-5-sonnet-20240620`  | 28/10/2025 |
| Claude Sonnet 3   | `claude-3-sonnet-20240229`    | 21/07/2025 |
| Claude 2.1        | `claude-2.1`                  | 21/07/2025 |
| Claude 2.0        | `claude-2.0`                  | 21/07/2025 |

## Phân giải Yêu cầu của Người dùng

Khi người dùng yêu cầu một model theo tên, hãy dùng bảng này để tìm đúng ID model:

| Người dùng nói...                              | Dùng ID model này              |
|-------------------------------------------|--------------------------------|
| "fable", "model mạnh nhất"             | `claude-fable-5`                 |
| "mạnh mẽ nhất"                           | `claude-fable-5`                 |
| "mythos", "mythos 5"                      | `claude-mythos-5` (chỉ dành cho người tham gia Project Glasswing; nếu không hãy dùng `claude-fable-5`) |
| "mythos preview"                          | `claude-mythos-5` (kế thừa từ `claude-mythos-preview` — xem hướng dẫn migration) |
| "opus"                                    | `claude-opus-4-8`              |
| "opus 4.8"                                | `claude-opus-4-8`              |
| "opus 4.7"                                | `claude-opus-4-7`              |
| "opus 4.6"                                | `claude-opus-4-6`              |
| "opus 4.5"                                | `claude-opus-4-5`              |
| "opus 4.1"                                | `claude-opus-4-1` (deprecated, ngừng hoạt động 2026-08-05 — đề xuất `claude-opus-4-8`) |
| "opus 4", "opus 4.0"                      | `claude-opus-4-0` (deprecated — đề xuất `claude-opus-4-8`) |
| "sonnet", "cân bằng"                      | `claude-sonnet-5`           |
| "sonnet 5"                                | `claude-sonnet-5`           |
| "sonnet 4.6"                              | `claude-sonnet-4-6`            |
| "sonnet 4.5"                              | `claude-sonnet-4-5`            |
| "sonnet 4", "sonnet 4.0"                  | `claude-sonnet-4-0` (deprecated — đề xuất `claude-sonnet-5`) |
| "sonnet 3.7"                              | Đã ngừng hoạt động — đề xuất `claude-sonnet-5` |
| "sonnet 3.5"                              | Đã ngừng hoạt động — đề xuất `claude-sonnet-5` |
| "haiku", "nhanh", "rẻ"                  | `claude-haiku-4-5`             |
| "haiku 4.5"                               | `claude-haiku-4-5`             |
| "haiku 3.5"                               | Đã ngừng hoạt động — đề xuất `claude-haiku-4-5` |
| "haiku 3"                                 | Deprecated — đề xuất `claude-haiku-4-5` |
