# Prompt Caching — Design & Optimization

This file covers how to design prompt-building code for effective caching. For language-specific syntax, see the `## Prompt Caching` section in each language's README or single-file doc.

## The one invariant everything follows from

**Prompt caching is a prefix match. Any change anywhere in the prefix invalidates everything after it.**

The cache key is derived from the exact bytes of the rendered prompt up to each `cache_control` breakpoint. A single byte difference at position N — a timestamp, a reordered JSON key, a different tool in the list — invalidates the cache for all breakpoints at positions ≥ N.

Render order is: `tools` → `system` → `messages`. A breakpoint on the last system block caches both tools and system together.

Design the prompt-building path around this constraint. Get the ordering right and most caching works for free. Get it wrong and no amount of `cache_control` markers will help.

---

## Workflow for optimizing existing code

When asked to add or optimize caching:

1. **Trace the prompt assembly path.** Find where `system`, `tools`, and `messages` are constructed. Identify every input that flows into them.
2. **Classify each input by stability:**
   - Never changes → belongs early in the prompt, before any breakpoint
   - Changes per-session → belongs after the global prefix, cache per-session
   - Changes per-turn → belongs at the end, after the last breakpoint
   - Changes per-request (timestamps, UUIDs, random IDs) → **eliminate or move to the very end**
3. **Check rendered order matches stability order.** Stable content must physically precede volatile content. If a timestamp is interpolated into the system prompt header, everything after it is uncacheable regardless of markers.
4. **Place breakpoints at stability boundaries.** See placement patterns below.
5. **Audit for silent invalidators.** See anti-patterns table.

---

## Placement patterns

### Large system prompt shared across many requests

Put a breakpoint on the last system text block. If there are tools, they render before system — the marker on the last system block caches tools + system together.

```json
"system": [
  {"type": "text", "text": "<large shared prompt>", "cache_control": {"type": "ephemeral"}}
]
```

### Multi-turn conversations

Put a breakpoint on the last content block of the most-recently-appended turn. Each subsequent request reuses the entire prior conversation prefix. Earlier breakpoints remain valid read points, so hits accrue incrementally as the conversation grows.

```json
// Last content block of the last user turn
messages[-1].content[-1].cache_control = {"type": "ephemeral"}
```

### Shared prefix, varying suffix

Many requests share a large fixed preamble (few-shot examples, retrieved docs, instructions) but differ in the final question. Put the breakpoint at the end of the **shared** portion, not at the end of the whole prompt — otherwise every request writes a distinct cache entry and nothing is ever read.

```json
"messages": [{"role": "user", "content": [
  {"type": "text", "text": "<shared context>", "cache_control": {"type": "ephemeral"}},
  {"type": "text", "text": "<varying question>"}  // no marker — differs every time
]}]
```

### Mid-conversation system messages

**Claude Opus 4.8 only; no beta header.** When an operator instruction arrives mid-conversation — a mode switch, updated context, dynamically injected state — send it as `{"role": "system", "content": "..."}` appended to `messages[]`, rather than editing top-level `system`. Editing top-level `system` changes the prefix ahead of the entire conversation history, so every cached turn is re-processed uncached; a `role: "system"` message sits after the history and leaves the cached prefix intact.

```json
// Top-level system stays byte-identical; new instruction goes after the cached history
"system": [{"type": "text", "text": "<stable core>", "cache_control": {"type": "ephemeral"}}],
"messages": [
  ...history,
  {"role": "user", "content": "..."},
  {"role": "system", "content": "Terse mode enabled — keep responses under 40 words."}
]
```

This is also the prompt-injection-safe replacement for embedding operator instructions as text inside a user turn (the `<system-reminder>` pattern): both have the same caching profile, but `role: "system"` is the non-spoofable operator channel, whereas text inside user/tool content can be forged by anything that writes to user-visible input.

Available on Claude Opus 4.8; no beta header is required. Must follow a `role: "user"` message (or an `assistant` message ending in server-tool use), and must be either the last entry in `messages` or be followed by an `assistant` turn; cannot be `messages[0]` — use top-level `system` for the initial prompt. Content is text-only. Unsupported models return a 400 (`BadRequestError`: `role 'system' is not supported on this model`); catch that error and fall back to putting the instruction in a user-turn `<system-reminder>` block.

### Prompts that change from the beginning every time

Don't cache. If the first 1K tokens differ per request, there is no reusable prefix. Adding `cache_control` only pays the cache-write premium with zero reads. Leave it off.

---

## Architectural guidance

These are the decisions that matter more than marker placement. Fix these first.

**Keep the system prompt frozen.** Don't interpolate "current date: X", "mode: Y", "user name: Z" into the system prompt — those sit at the front of the prefix and invalidate everything downstream. Inject dynamic context later in `messages` instead — as a `{"role": "system", ...}` message where supported (see § Mid-conversation system messages above), or as text in a user message otherwise. A message at turn 5 invalidates nothing before turn 5.

**Don't change tools or model mid-conversation.** Tools render at position 0; adding, removing, or reordering a tool invalidates the entire cache. Same for switching models (caches are model-scoped). If you need "modes", don't swap the tool set — give Claude a tool that records the mode transition, or pass the mode as message content. Serialize tools deterministically (sort by name).

**Fork operations must reuse the parent's exact prefix.** Side computations (summarization, compaction, sub-agents) often spin up a separate API call. If the fork rebuilds `system` / `tools` / `model` with any difference, it misses the parent's cache entirely. Copy the parent's `system`, `tools`, and `model` verbatim, then append fork-specific content at the end.

---

## Silent invalidators

When reviewing code, grep for these inside anything that feeds the prompt prefix:

| Pattern | Why it breaks caching |
|---|---|
| `datetime.now()` / `Date.now()` / `time.time()` in system prompt | Prefix changes every request |
| `uuid4()` / `crypto.randomUUID()` / request IDs early in content | Same — every request is unique |
| `json.dumps(d)` without `sort_keys=True` / iterating a `set` | Non-deterministic serialization → prefix bytes differ |
| f-string interpolating session/user ID into system prompt | Per-user prefix; no cross-user sharing |
| Conditional system sections (`if flag: system += ...`) | Every flag combination is a distinct prefix |
| `tools=build_tools(user)` where set varies per user | Tools render at position 0; nothing caches across users |

Fix by moving the dynamic piece after the last breakpoint, making it deterministic, or deleting it if it's not load-bearing.

---

## API reference

```json
"cache_control": {"type": "ephemeral"}              // 5-minute TTL (default)
"cache_control": {"type": "ephemeral", "ttl": "1h"} // 1-hour TTL
```

- Max **4** `cache_control` breakpoints per request.
- Goes on any content block: system text blocks, tool definitions, message content blocks (`text`, `image`, `tool_use`, `tool_result`, `document`).
- Top-level `cache_control` on `messages.create()` auto-places on the last cacheable block — simplest option when you don't need fine-grained placement.
- Minimum cacheable prefix is model-dependent. Shorter prefixes silently won't cache even with a marker — no error, just `cache_creation_input_tokens: 0`:

| Model | Minimum |
|---|---:|
| Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5, Haiku 4.5 | 4096 tokens |
| Fable 5, Sonnet 4.6, Haiku 3.5, Haiku 3 | 2048 tokens |
| Sonnet 4.5, Sonnet 4.1, Sonnet 4, Sonnet 3.7 | 1024 tokens |

A 3K-token prompt caches on Sonnet 4.5 and Fable 5 but silently won't on Opus 4.8.

**Economics:** Cache reads cost ~0.1× base input price. Cache writes cost **1.25× for 5-minute TTL, 2× for 1-hour TTL**. Break-even depends on TTL: with 5-minute TTL, two requests break even (1.25× + 0.1× = 1.35× vs 2× uncached); with 1-hour TTL, you need at least three requests (2× + 0.2× = 2.2× vs 3× uncached). The 1-hour TTL keeps entries alive across gaps in bursty traffic, but the doubled write cost means it needs more reads to pay off.

---

## Verifying cache hits

The response `usage` object reports cache activity:

| Field | Meaning |
|---|---|
| `cache_creation_input_tokens` | Tokens written to cache this request (you paid the ~1.25× write premium) |
| `cache_read_input_tokens` | Tokens served from cache this request (you paid ~0.1×) |
| `input_tokens` | Tokens processed at full price (not cached) |

If `cache_read_input_tokens` is zero across repeated requests with identical prefixes, a silent invalidator is at work — diff the rendered prompt bytes between two requests to find it.

**`input_tokens` is the uncached remainder only.** Total prompt size = `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`. If your agent ran for hours but `input_tokens` shows 4K, the rest was served from cache — check the sum, not the single field.

Language-specific access: `response.usage.cache_read_input_tokens` (Python/TS/Ruby), `$message->usage->cacheReadInputTokens` (PHP), `resp.Usage.CacheReadInputTokens` (Go/C#), `.usage().cacheReadInputTokens()` (Java).

---

## Invalidation hierarchy

Not every parameter change invalidates everything. The API has three cache tiers, and changes only invalidate their own tier and below:

| Change | Tools cache | System cache | Messages cache |
|---|:---:|:---:|:---:|
| Tool definitions (add/remove/reorder) | ❌ | ❌ | ❌ |
| Model switch | ❌ | ❌ | ❌ |
| `speed`, web-search, citations toggle | ✅ | ❌ | ❌ |
| System prompt content | ✅ | ❌ | ❌ |
| `tool_choice`, images, `thinking` enable/disable | ✅ | ✅ | ❌ |
| Message content | ✅ | ✅ | ❌ |

Implication: you can change `tool_choice` per-request or toggle `thinking` without losing the tools+system cache. Don't over-worry about these — only tool-definition and model changes force a full rebuild.

---

## 20-block lookback window

Each breakpoint walks backward **at most 20 content blocks** to find a prior cache entry. If a single turn adds more than 20 blocks (common in agentic loops with many tool_use/tool_result pairs), the next request's breakpoint won't find the previous cache and silently misses.

Fix: place an intermediate breakpoint every ~15 blocks in long turns, or put the marker on a block that's within 20 of the previous turn's last cached block.

---

## Concurrent-request timing

A cache entry becomes readable only after the first response **begins streaming**. N parallel requests with identical prefixes all pay full price — none can read what the others are still writing.

For fan-out patterns: send 1 request, await the first streamed token (not the full response), then fire the remaining N−1. They'll read the cache the first one just wrote.

## Pre-warming the cache

To eliminate the cache-miss latency on the *first* real request, send a **`max_tokens: 0`** request at startup (or on an interval). The API runs prefill — writing the cache at your `cache_control` breakpoint — and returns immediately with `content: []`, `stop_reason: "max_tokens"`, and a populated `usage` block (zero output tokens billed; normal cache-write charge on `cache_creation_input_tokens`).

**When to pre-warm** — pre-warming trades a cache-write charge *now* for lower TTFT on the *next* real request. It's worth it when all three hold: (a) first-request latency is user-visible (chat/voice/interactive — not background jobs), (b) the shared prefix is large enough that a cold write is noticeably slow, and (c) there's a moment *before* traffic to fire it — app startup, worker boot, post-deploy, start of a scheduled window.

| Skip pre-warming when… | Because |
|---|---|
| Traffic is continuous (requests ≤ TTL apart) | The first real request warms the cache and every subsequent one hits it; a separate warm call is a pure extra write |
| The prefix is small or below the cacheable minimum | The cold-write penalty is negligible |
| The prefix varies per request/user | Nothing shared to pre-warm |
| You'd pre-warm many distinct prefixes speculatively | Each is a ~1.25× write; cost can exceed the latency you save |

**Scheduled re-warms:** only needed when traffic has gaps longer than the TTL. If real requests arrive more often than every 5 minutes, they keep the cache warm on their own — don't add an interval re-warm. For bursty traffic with long idle gaps, either re-warm just under the TTL or switch to `ttl: "1h"` and re-warm less often.

```python
client.messages.create(
    model="claude-opus-4-8",
    max_tokens=0,
    system=[{
        "type": "text",
        "text": SYSTEM_PROMPT,
        "cache_control": {"type": "ephemeral"},
    }],
    messages=[{"role": "user", "content": "warmup"}],
)
```

**Breakpoint placement:** put `cache_control` on the **last block shared with the real request** (the system prompt or tool definitions) — **not** on the placeholder user message, and **not** via top-level automatic caching (which would key the cache to the placeholder). The placeholder can be any non-whitespace string; it's read during prefill but never answered.

**Rejected combinations:** `max_tokens: 0` is an `invalid_request_error` with `stream: true`, `thinking.type: "enabled"`, `output_config.format`, `tool_choice` of `{"type":"tool"}` or `{"type":"any"}`, or inside a Message Batches request.

**TTL still applies** — re-warm at least every 5 minutes for the default cache, or use the 1-hour TTL. This replaces the older `max_tokens: 1` workaround (no single-token reply to discard, no output tokens billed, intent is unambiguous).

---

## Bản dịch tiếng Việt

# Prompt Caching — Thiết kế & Tối ưu hóa

File này trình bày cách thiết kế mã xây dựng prompt (prompt-building code) để caching hoạt động hiệu quả. Về cú pháp riêng cho từng ngôn ngữ, xem mục `## Prompt Caching` trong README hoặc tài liệu single-file của từng ngôn ngữ.

## Bất biến duy nhất mà mọi thứ khác đều xuất phát từ đó

**Prompt caching là một phép khớp tiền tố (prefix match). Bất kỳ thay đổi nào ở bất kỳ đâu trong tiền tố cũng làm mất hiệu lực mọi thứ phía sau nó.**

Cache key được suy ra từ các byte chính xác của prompt đã được render, tính đến từng breakpoint `cache_control`. Chỉ một byte khác biệt tại vị trí N — một timestamp, một khóa JSON bị đảo thứ tự, một tool khác trong danh sách — sẽ làm mất hiệu lực cache cho mọi breakpoint ở vị trí ≥ N.

Thứ tự render là: `tools` → `system` → `messages`. Một breakpoint ở block system cuối cùng sẽ cache cả tools và system cùng nhau.

Hãy thiết kế đường dẫn xây dựng prompt xoay quanh ràng buộc này. Đặt đúng thứ tự thì phần lớn việc caching sẽ tự động hoạt động miễn phí. Đặt sai thứ tự thì dù có bao nhiêu marker `cache_control` cũng vô ích.

---

## Quy trình tối ưu hóa mã hiện có

Khi được yêu cầu thêm hoặc tối ưu caching:

1. **Truy vết đường dẫn lắp ráp prompt.** Tìm nơi `system`, `tools`, và `messages` được xây dựng. Xác định mọi input chảy vào chúng.
2. **Phân loại từng input theo mức độ ổn định:**
   - Không bao giờ thay đổi → nên đặt sớm trong prompt, trước bất kỳ breakpoint nào
   - Thay đổi theo từng session → nên đặt sau tiền tố chung (global prefix), cache theo từng session
   - Thay đổi theo từng turn → nên đặt ở cuối, sau breakpoint cuối cùng
   - Thay đổi theo từng request (timestamp, UUID, ID ngẫu nhiên) → **loại bỏ hoặc chuyển xuống cuối cùng**
3. **Kiểm tra thứ tự render có khớp với thứ tự ổn định không.** Nội dung ổn định phải nằm về mặt vật lý trước nội dung biến động. Nếu một timestamp được nội suy vào phần đầu system prompt, thì mọi thứ sau nó đều không thể cache được bất kể có marker hay không.
4. **Đặt breakpoint tại các ranh giới ổn định.** Xem các khuôn mẫu đặt breakpoint bên dưới.
5. **Rà soát các yếu tố âm thầm gây mất hiệu lực (silent invalidators).** Xem bảng anti-pattern.

---

## Các khuôn mẫu đặt breakpoint

### System prompt lớn dùng chung cho nhiều request

Đặt một breakpoint ở block text system cuối cùng. Nếu có tools, chúng render trước system — marker ở block system cuối sẽ cache cả tools + system cùng nhau.

```json
"system": [
  {"type": "text", "text": "<large shared prompt>", "cache_control": {"type": "ephemeral"}}
]
```

### Hội thoại nhiều lượt (multi-turn)

Đặt một breakpoint ở block content cuối cùng của lượt (turn) vừa được thêm gần nhất. Mỗi request tiếp theo sẽ tái sử dụng toàn bộ tiền tố hội thoại trước đó. Các breakpoint trước đó vẫn là các điểm đọc hợp lệ, nên số lượt cache hit sẽ tích lũy dần khi hội thoại phát triển.

```json
// Block content cuối cùng của lượt user cuối cùng
messages[-1].content[-1].cache_control = {"type": "ephemeral"}
```

### Tiền tố chung, phần đuôi biến đổi

Nhiều request chia sẻ một phần mở đầu cố định lớn (ví dụ few-shot, tài liệu được truy xuất, hướng dẫn) nhưng khác nhau ở câu hỏi cuối cùng. Đặt breakpoint ở cuối phần **chung**, không phải ở cuối toàn bộ prompt — nếu không mỗi request sẽ ghi một mục cache riêng biệt và sẽ không bao giờ có mục nào được đọc lại.

```json
"messages": [{"role": "user", "content": [
  {"type": "text", "text": "<shared context>", "cache_control": {"type": "ephemeral"}},
  {"type": "text", "text": "<varying question>"}  // không có marker — khác nhau mỗi lần
]}]
```

### Tin nhắn system giữa cuộc hội thoại

**Chỉ dành cho Claude Opus 4.8; không cần beta header.** Khi một chỉ thị từ operator xuất hiện giữa cuộc hội thoại — chuyển chế độ, cập nhật ngữ cảnh, trạng thái được chèn động — hãy gửi nó dưới dạng `{"role": "system", "content": "..."}` được append vào `messages[]`, thay vì sửa `system` ở cấp cao nhất. Việc sửa `system` cấp cao nhất sẽ thay đổi tiền tố phía trước toàn bộ lịch sử hội thoại, khiến mọi lượt đã cache phải xử lý lại không qua cache; còn một message `role: "system"` nằm sau lịch sử và giữ nguyên tiền tố đã cache.

```json
// system cấp cao nhất giữ nguyên byte; chỉ thị mới đi sau lịch sử đã cache
"system": [{"type": "text", "text": "<stable core>", "cache_control": {"type": "ephemeral"}}],
"messages": [
  ...history,
  {"role": "user", "content": "..."},
  {"role": "system", "content": "Terse mode enabled — keep responses under 40 words."}
]
```

Đây cũng là giải pháp thay thế an toàn trước prompt injection cho việc nhúng chỉ thị của operator dưới dạng text bên trong lượt user (kiểu mẫu `<system-reminder>`): cả hai có cùng đặc tính về caching, nhưng `role: "system"` là kênh operator không thể giả mạo, trong khi text bên trong nội dung user/tool có thể bị giả mạo bởi bất cứ thứ gì ghi vào input hiển thị cho người dùng.

Có sẵn trên Claude Opus 4.8; không cần beta header. Phải theo sau một message `role: "user"` (hoặc một message `assistant` kết thúc bằng việc sử dụng server-tool), và phải là entry cuối cùng trong `messages` hoặc được theo sau bởi một lượt `assistant`; không thể là `messages[0]` — hãy dùng `system` cấp cao nhất cho prompt ban đầu. Nội dung chỉ ở dạng text. Các model không hỗ trợ sẽ trả về lỗi 400 (`BadRequestError`: `role 'system' is not supported on this model`); hãy bắt lỗi đó và chuyển sang đặt chỉ thị trong block `<system-reminder>` của lượt user.

### Các prompt thay đổi ngay từ đầu mỗi lần

Đừng cache. Nếu 1K token đầu tiên khác nhau ở mỗi request, thì không có tiền tố nào để tái sử dụng. Thêm `cache_control` chỉ khiến bạn trả phí cache-write premium mà không có lần đọc nào. Hãy bỏ nó đi.

---

## Hướng dẫn về kiến trúc

Đây là những quyết định quan trọng hơn cả việc đặt marker. Hãy sửa những thứ này trước.

**Giữ system prompt đóng băng (frozen).** Đừng nội suy "current date: X", "mode: Y", "user name: Z" vào system prompt — những thứ đó nằm ở đầu tiền tố và làm mất hiệu lực mọi thứ phía sau. Thay vào đó, hãy chèn ngữ cảnh động sau này trong `messages` — dưới dạng một message `{"role": "system", ...}` ở nơi được hỗ trợ (xem mục Tin nhắn system giữa cuộc hội thoại ở trên), hoặc dưới dạng text trong một message user nếu không được hỗ trợ. Một message ở turn thứ 5 sẽ không làm mất hiệu lực bất cứ thứ gì trước turn thứ 5.

**Đừng đổi tools hoặc model giữa cuộc hội thoại.** Tools render ở vị trí 0; thêm, xóa, hoặc sắp xếp lại một tool sẽ làm mất hiệu lực toàn bộ cache. Tương tự với việc đổi model (cache được scope theo model). Nếu bạn cần "chế độ" (modes), đừng hoán đổi tập tool — hãy cho Claude một tool để ghi lại việc chuyển chế độ, hoặc truyền chế độ dưới dạng nội dung message. Serialize tools một cách xác định (deterministic) (sắp xếp theo tên).

**Các thao tác fork phải tái sử dụng chính xác tiền tố của parent.** Các phép tính phụ (tóm tắt, nén, sub-agent) thường khởi tạo một lệnh gọi API riêng. Nếu fork xây dựng lại `system` / `tools` / `model` với bất kỳ khác biệt nào, nó sẽ hoàn toàn bỏ lỡ cache của parent. Hãy sao chép `system`, `tools`, và `model` của parent nguyên văn, sau đó append nội dung riêng của fork vào cuối.

---

## Các yếu tố âm thầm gây mất hiệu lực (silent invalidators)

Khi review code, hãy grep những mẫu này bên trong bất cứ thứ gì nạp vào tiền tố prompt:

| Mẫu | Vì sao nó phá vỡ caching |
|---|---|
| `datetime.now()` / `Date.now()` / `time.time()` trong system prompt | Tiền tố thay đổi mỗi request |
| `uuid4()` / `crypto.randomUUID()` / request ID sớm trong nội dung | Tương tự — mỗi request là duy nhất |
| `json.dumps(d)` không có `sort_keys=True` / duyệt qua một `set` | Serialization không xác định (non-deterministic) → byte tiền tố khác nhau |
| f-string nội suy session/user ID vào system prompt | Tiền tố theo từng user; không chia sẻ được giữa các user |
| Các đoạn system có điều kiện (`if flag: system += ...`) | Mỗi tổ hợp flag là một tiền tố riêng biệt |
| `tools=build_tools(user)` với tập tool khác nhau theo từng user | Tools render ở vị trí 0; không có gì cache được giữa các user |

Khắc phục bằng cách chuyển phần động ra sau breakpoint cuối cùng, làm cho nó xác định (deterministic), hoặc xóa nó nếu không thực sự cần thiết.

---

## Tham chiếu API

```json
"cache_control": {"type": "ephemeral"}              // TTL 5 phút (mặc định)
"cache_control": {"type": "ephemeral", "ttl": "1h"} // TTL 1 giờ
```

- Tối đa **4** breakpoint `cache_control` mỗi request.
- Có thể đặt trên bất kỳ content block nào: block text system, định nghĩa tool, block nội dung message (`text`, `image`, `tool_use`, `tool_result`, `document`).
- `cache_control` cấp cao nhất trên `messages.create()` tự động đặt vào block cacheable cuối cùng — lựa chọn đơn giản nhất khi bạn không cần đặt vị trí chi tiết.
- Tiền tố tối thiểu có thể cache tùy thuộc vào model. Tiền tố ngắn hơn sẽ âm thầm không được cache dù có marker — không có lỗi, chỉ là `cache_creation_input_tokens: 0`:

| Model | Tối thiểu |
|---|---:|
| Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5, Haiku 4.5 | 4096 token |
| Fable 5, Sonnet 4.6, Haiku 3.5, Haiku 3 | 2048 token |
| Sonnet 4.5, Sonnet 4.1, Sonnet 4, Sonnet 3.7 | 1024 token |

Một prompt 3K token sẽ cache được trên Sonnet 4.5 và Fable 5 nhưng sẽ âm thầm không cache được trên Opus 4.8.

**Kinh tế học:** Đọc cache tốn chi phí ~0.1× giá input cơ bản. Ghi cache tốn **1.25× cho TTL 5 phút, 2× cho TTL 1 giờ**. Điểm hòa vốn phụ thuộc vào TTL: với TTL 5 phút, hai request là hòa vốn (1.25× + 0.1× = 1.35× so với 2× không cache); với TTL 1 giờ, bạn cần ít nhất ba request (2× + 0.2× = 2.2× so với 3× không cache). TTL 1 giờ giữ cho các mục cache còn sống qua các khoảng trống trong traffic dồn dập (bursty), nhưng chi phí ghi gấp đôi nghĩa là cần nhiều lượt đọc hơn để bù lại.

---

## Xác minh cache hit

Đối tượng `usage` trong response báo cáo hoạt động cache:

| Trường | Ý nghĩa |
|---|---|
| `cache_creation_input_tokens` | Số token được ghi vào cache trong request này (bạn đã trả phí ghi ~1.25×) |
| `cache_read_input_tokens` | Số token được phục vụ từ cache trong request này (bạn đã trả ~0.1×) |
| `input_tokens` | Số token được xử lý với giá đầy đủ (không cache) |

Nếu `cache_read_input_tokens` bằng 0 qua nhiều request lặp lại có cùng tiền tố, có một yếu tố âm thầm gây mất hiệu lực đang tồn tại — hãy so sánh (diff) byte prompt đã render giữa hai request để tìm ra nó.

**`input_tokens` chỉ là phần dư không được cache.** Tổng kích thước prompt = `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`. Nếu agent của bạn chạy nhiều giờ nhưng `input_tokens` chỉ hiện 4K, phần còn lại đã được phục vụ từ cache — hãy kiểm tra tổng, không chỉ một trường đơn lẻ.

Cách truy cập theo từng ngôn ngữ: `response.usage.cache_read_input_tokens` (Python/TS/Ruby), `$message->usage->cacheReadInputTokens` (PHP), `resp.Usage.CacheReadInputTokens` (Go/C#), `.usage().cacheReadInputTokens()` (Java).

---

## Hệ thống phân cấp về việc mất hiệu lực (invalidation)

Không phải mọi thay đổi tham số đều làm mất hiệu lực mọi thứ. API có ba tầng cache, và các thay đổi chỉ làm mất hiệu lực tầng của chính nó và các tầng bên dưới:

| Thay đổi | Cache tools | Cache system | Cache messages |
|---|:---:|:---:|:---:|
| Định nghĩa tool (thêm/xóa/sắp xếp lại) | ❌ | ❌ | ❌ |
| Đổi model | ❌ | ❌ | ❌ |
| Bật/tắt `speed`, web-search, citations | ✅ | ❌ | ❌ |
| Nội dung system prompt | ✅ | ❌ | ❌ |
| `tool_choice`, images, bật/tắt `thinking` | ✅ | ✅ | ❌ |
| Nội dung message | ✅ | ✅ | ❌ |

Hệ quả: bạn có thể đổi `tool_choice` theo từng request hoặc bật/tắt `thinking` mà không mất cache tools+system. Đừng quá lo lắng về những thứ này — chỉ có thay đổi định nghĩa tool và đổi model mới buộc phải xây dựng lại toàn bộ.

---

## Cửa sổ nhìn lại 20 block

Mỗi breakpoint quay ngược lại **tối đa 20 content block** để tìm một mục cache trước đó. Nếu một lượt (turn) đơn lẻ thêm nhiều hơn 20 block (thường gặp trong các vòng lặp agentic với nhiều cặp tool_use/tool_result), breakpoint của request tiếp theo sẽ không tìm thấy cache trước đó và âm thầm bị miss.

Khắc phục: đặt một breakpoint trung gian mỗi ~15 block trong các lượt dài, hoặc đặt marker trên một block nằm trong phạm vi 20 block tính từ block cache cuối cùng của lượt trước.

---

## Thời điểm với các request đồng thời (concurrent)

Một mục cache chỉ có thể đọc được sau khi response đầu tiên **bắt đầu stream**. N request song song với cùng tiền tố đều sẽ trả phí đầy đủ — không request nào có thể đọc được thứ mà các request khác vẫn đang ghi.

Đối với các mẫu fan-out: gửi 1 request, chờ token đầu tiên được stream (không phải toàn bộ response), sau đó bắn ra N−1 request còn lại. Chúng sẽ đọc được cache mà request đầu tiên vừa ghi.

## Làm nóng trước cache (pre-warming)

Để loại bỏ độ trễ cache-miss ở request thực *đầu tiên*, hãy gửi một request **`max_tokens: 0`** lúc khởi động (hoặc theo chu kỳ). API sẽ chạy prefill — ghi cache tại breakpoint `cache_control` của bạn — và trả về ngay lập tức với `content: []`, `stop_reason: "max_tokens"`, và một block `usage` đã được điền (không tính phí output token; tính phí ghi cache bình thường trên `cache_creation_input_tokens`).

**Khi nào nên pre-warm** — pre-warming đánh đổi một khoản phí ghi cache *ngay bây giờ* để lấy TTFT thấp hơn cho request thực *tiếp theo*. Nó đáng làm khi cả ba điều sau đều đúng: (a) độ trễ của request đầu tiên có thể nhìn thấy được bởi người dùng (chat/voice/tương tác — không phải background job), (b) tiền tố chung đủ lớn để việc ghi nguội (cold write) chậm một cách đáng chú ý, và (c) có một thời điểm *trước* khi có traffic để kích hoạt nó — lúc app khởi động, worker boot, sau khi deploy, đầu một khung giờ đã lên lịch.

| Bỏ qua pre-warming khi… | Vì sao |
|---|---|
| Traffic liên tục (các request cách nhau ≤ TTL) | Request thực đầu tiên đã làm nóng cache và mọi request tiếp theo đều hit nó; một lệnh gọi làm nóng riêng biệt chỉ là một lượt ghi thừa |
| Tiền tố nhỏ hoặc dưới mức tối thiểu có thể cache | Khoản phạt ghi nguội không đáng kể |
| Tiền tố khác nhau theo từng request/user | Không có gì chung để pre-warm |
| Bạn sẽ phải pre-warm nhiều tiền tố khác nhau một cách suy đoán | Mỗi cái là một lượt ghi ~1.25×; chi phí có thể vượt quá độ trễ bạn tiết kiệm được |

**Làm nóng lại theo lịch:** chỉ cần thiết khi traffic có khoảng trống dài hơn TTL. Nếu các request thực đến thường xuyên hơn mỗi 5 phút, chúng tự giữ cache luôn nóng — đừng thêm việc làm nóng lại theo chu kỳ. Đối với traffic dồn dập (bursty) với khoảng nghỉ dài, hoặc làm nóng lại ngay trước khi hết TTL, hoặc chuyển sang `ttl: "1h"` và làm nóng lại ít thường xuyên hơn.

```python
client.messages.create(
    model="claude-opus-4-8",
    max_tokens=0,
    system=[{
        "type": "text",
        "text": SYSTEM_PROMPT,
        "cache_control": {"type": "ephemeral"},
    }],
    messages=[{"role": "user", "content": "warmup"}],
)
```

**Vị trí đặt breakpoint:** đặt `cache_control` trên **block cuối cùng được chia sẻ với request thực** (system prompt hoặc định nghĩa tool) — **không** đặt trên message user giữ chỗ (placeholder), và **không** thông qua caching tự động cấp cao nhất (vì nó sẽ gắn cache key với placeholder). Placeholder có thể là bất kỳ chuỗi không rỗng (non-whitespace) nào; nó được đọc trong lúc prefill nhưng không bao giờ được trả lời.

**Các tổ hợp bị từ chối:** `max_tokens: 0` sẽ là một `invalid_request_error` khi đi cùng `stream: true`, `thinking.type: "enabled"`, `output_config.format`, `tool_choice` kiểu `{"type":"tool"}` hoặc `{"type":"any"}`, hoặc bên trong một request Message Batches.

**TTL vẫn được áp dụng** — hãy làm nóng lại ít nhất mỗi 5 phút cho cache mặc định, hoặc dùng TTL 1 giờ. Cách này thay thế cho giải pháp tạm `max_tokens: 1` cũ (không có phản hồi một token nào cần bỏ đi, không tính phí output token, ý định rõ ràng không mơ hồ).
