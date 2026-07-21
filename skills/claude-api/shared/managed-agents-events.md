# Managed Agents — Events & Steering

## Events

### Sending Events

Send events to a session via `POST /v1/sessions/{id}/events`.

| Event Type                | When to Send                                        |
| ------------------------- | --------------------------------------------------- |
| `user.message`            | Send a user message |
| `user.interrupt`          | Interrupt the agent while it's running |
| `user.tool_confirmation`  | Approve/deny a tool call (when `always_ask` policy) |
| `user.custom_tool_result` | Provide result for a custom tool call |
| `user.define_outcome`     | Start a rubric-graded iterate loop — see `shared/managed-agents-outcomes.md` |
| `system.message`          | Update the agent's system prompt between turns — **Claude Opus 4.8 only**; see § Updating the system prompt mid-session |

#### Updating the system prompt mid-session (`system.message`)

Unlike the `system` field on the agent definition (fixed at session creation), a `system.message` event changes the system prompt **as the session progresses** — a different persona, revised constraints, or runtime-fetched context that should shape behavior going forward:

```python
client.beta.sessions.events.send(
    session.id,
    events=[
        {
            "type": "system.message",
            "content": [
                {"type": "text", "text": "The user's current timezone is America/New_York."},
            ],
        },
    ],
)
```

Constraints:

- **Claude Opus 4.8 only.** If any model configured on the agent does not support mid-conversation system injection, the event is rejected with a `model_does_not_support_mid_conversation_system` validation error.
- **Cannot be sent while the session is idle with `stop_reason: requires_action`** (blocked on `user.custom_tool_result` / `user.tool_confirmation`).
- `content` accepts 1–1000 text items.

### Receiving Events

Three methods:

1. **Streaming (SSE)**: `GET /v1/sessions/{id}/events/stream` — real-time Server-Sent Events. **Long-lived** — the server sends periodic heartbeats to keep the connection alive.
2. **Polling**: `GET /v1/sessions/{id}/events` — paginated event list (query params: `limit` default 1000, `page`). **Returns immediately** — this is a plain paginated GET, not a long-poll.
3. **Webhooks**: Anthropic POSTs session state transitions to your HTTPS endpoint — thin payloads (IDs only), HMAC-signed, Console-registered. See `shared/managed-agents-webhooks.md`.

All **persisted** events carry `id`, `type`, and `processed_at` (ISO 8601; `null` if not yet processed by the agent). The stream-only `event_start` / `event_delta` preview events (see § Live previews) carry only the `id` of the event they preview.

> ⚠️ **Robust polling (raw HTTP).** If you bypass the SDK and roll your own poll loop, don't rely on `requests` or `httpx` timeouts as wall-clock caps — they're **per-chunk** read timeouts, reset every time a byte arrives. A trickling response (heartbeats, a wedged chunked-encoding body, a misbehaving proxy) can keep the call blocked indefinitely even with `timeout=(5, 60)` or `httpx.Timeout(120)`. Neither library has a "total wall-clock" timeout built in. For a hard deadline: track `time.monotonic()` at the loop level and break/cancel if a single request exceeds your budget (e.g. via a watchdog thread, or `asyncio.wait_for()` around async httpx). **Prefer the SDK** — `client.beta.sessions.events.stream()` and `client.beta.sessions.events.list()` handle timeout + retry sanely.
>
> If `GET /v1/sessions/{id}/events` (paginated) ever hangs after headers, you've likely hit `GET /v1/sessions/{id}/events` by mistake or a server-side stall — report it; don't treat it as a client-config problem.

### Event Types (Received)

Event types use dot notation, grouped by namespace:

| Event Type | Description |
| --- | --- |
| `agent.message` | Agent text output |
| `agent.thinking` | Extended thinking blocks |
| `agent.tool_use` | Agent used a built-in tool (`agent_toolset_20260401`) |
| `agent.tool_result` | Result from a built-in tool |
| `agent.mcp_tool_use` | Agent used an MCP tool |
| `agent.mcp_tool_result` | Result from an MCP tool |
| `agent.custom_tool_use` | Agent invoked a custom tool — session goes idle, you respond with `user.custom_tool_result` |
| `agent.thread_context_compacted` | Conversation context was compacted |
| `session.status_idle` | Agent has finished the current task, and is awaiting input. It's either waiting for input to continue working via a `user.message` or blocked awaiting a `user.custom_tool_result` or `user.tool_confirmation`. The `stop_reason` attached contains more information about why the Agent has stopped working. |
| `session.status_running` | Session has starting running, and the Agent is actively doing work. |
| `session.status_rescheduled` | Session is (re)scheduling after a retryable error has occurred, ready to be picked up by the orchestration system. |
| `session.status_terminated` | Session has terminated, entering an irreversible and unusable state.  |
| `session.error` | Error occurred during processing |
| `span.model_request_start` | Model inference started |
| `span.model_request_end` | Model inference completed |
| `span.outcome_evaluation_start` / `_ongoing` / `_end` | Grader progress for outcome-oriented sessions — see `shared/managed-agents-outcomes.md` |
| `session.thread_created` | Subagent thread spawned (multiagent) — see `shared/managed-agents-multiagent.md` |
| `session.thread_status_running` / `_idle` / `_rescheduled` / `_terminated` | Subagent thread status transitions (multiagent). `_idle` carries `stop_reason`. |
| `agent.thread_message_sent` / `_received` | Cross-thread message, carries `to_session_thread_id` / `from_session_thread_id` (multiagent) |

The stream also echoes back user-sent events (`user.message`, `user.interrupt`, `user.tool_confirmation`, `user.custom_tool_result`, `user.define_outcome`).

Stream-only delta preview events (`event_start`, `event_delta`) are the one exception to the `{domain}.{action}` naming convention — see § Live previews below; they never appear in `GET /v1/sessions/{id}/events`.

---

## Live previews

By default, assistant text reaches the stream as buffered `agent.message` events — emitted only after the model request that produced them finishes. **Live previews** let you render that text incrementally while the model is still generating. The buffered `agent.message` is always the authoritative record; a client that ignores previews still receives a complete, correct stream. The wire format is **not** Messages-API streaming: the delta type is `content_delta`, not `content_block_delta`, so Messages-API accumulator code does not carry over unchanged.

**Opt in per stream connection** by adding the `event_deltas[]` query parameter to `GET /v1/sessions/{id}/events/stream`, repeated once per event type to preview. Accepted values: `agent.message`, `agent.thinking` (any other value → 400). Only the session-level stream supports it — per-thread streams (`/threads/{tid}/stream`) reject the parameter.

```python
stream = client.beta.sessions.events.stream(
    session_id=session.id,
    event_deltas=["agent.message"],
)
```

When a previewed event begins, the stream emits an `event_start` carrying the upcoming event's `type` and `id`; for `agent.message` it's followed by `event_delta` events carrying incremental text:

```json
{"type": "event_start", "event": {"type": "agent.message", "id": "sevt_01abc..."}}
{"type": "event_delta", "event_id": "sevt_01abc...", "delta": {"type": "content_delta", "index": 0, "content": {"type": "text", "text": "Here is the summary"}}}
```

`event_start` and `event_delta` have no `id` or `processed_at` of their own — the only identifier they carry is the `id` of the event they preview. For `agent.thinking`, **only** the `event_start` is emitted (a "thinking has started" signal) — no deltas follow; read content from the buffered `agent.thinking` event.

**Accumulate-and-reconcile pattern.** Treat the preview as a scratch buffer keyed by `(event_id, index)`. On `event_start`, create an empty entry for the announced `id`. On each `event_delta`, append `delta.content.text` to `(event_id, delta.index)` and render the running text. When the buffered `agent.message` arrives, match it by `id`, **discard the accumulated preview**, and render the message's content instead. The identifiers always line up: `event_start.event.id`, every `event_delta.event_id`, and the buffered event's `id` are the same value. On a normal turn the order is fixed: `session.status_running` → `span.model_request_start` → `event_start` → `event_delta`* → buffered `agent.message` → `span.model_request_end`. If the turn errors or is interrupted the buffered event may never arrive, but `span.model_request_end` still does — close any unreconciled preview when you see it. Python/TypeScript/Go SDKs ship an accumulator helper that implements this; in other SDKs apply the manual pattern to the generated event types.

**Limitations:**
- **Best effort** — under load the server may shed deltas for an event; you receive a contiguous prefix and then no further deltas for that event. The buffered `agent.message` still arrives complete. Never treat an accumulated preview as final.
- **No replay on reconnect** — deltas are delivered only to the connection that opted in, while it's open. After a drop, follow the consolidation pattern in § Reconnecting after a dropped stream — the history fetch returns any buffered events emitted during the gap; missed deltas cannot be re-requested.
- **Primary thread, text only** — tool use, tool results, MCP results, and subagent-thread activity are never previewed.
- **Never persisted** — `event_start` / `event_delta` exist only on the live SSE stream, never in `GET /v1/sessions/{id}/events`.

---

## Steering Patterns

Practical patterns for driving a session via the events surface.

### Stream-first ordering

**Open the stream before sending events.** The stream only delivers events that occur *after* it's opened — it does not replay current state or historical events. If you send a message first and open the stream second, early events (including fast status transitions) arrive buffered in a single batch and you lose the ability to react to them in real time.

```ts
// ✅ Correct — stream and send concurrently
const [response] = await Promise.all([
  streamEvents(sessionId),   // opens SSE connection
  sendMessage(sessionId, text),
]);

// ❌ Wrong — events before stream opens arrive as a single buffered batch
await sendMessage(sessionId, text);
const response = await streamEvents(sessionId);
```

**For full history,** use `GET /v1/sessions/{id}/events` (paginated list) — the stream only gives you live events from connection onward.

### Reconnecting after a dropped stream

**The SSE stream has no replay.** If your connection drops (httpx read timeout, network blip) and you reconnect, you only get events emitted *after* reconnection. Any events emitted during the gap are lost from the stream.

**The consolidation pattern:** on every (re)connect, overlap the stream with a history fetch and dedupe by event ID:

```python
def connect_with_consolidation(client, session_id):
    # 1. Open the SSE stream first
    stream = client.beta.sessions.events.stream(session_id=session_id)

    # 2. Fetch history to cover any gap
    history = client.beta.sessions.events.list(
        session_id=session_id,
    )

    # 3. Yield history first, then stream — dedupe by event.id
    seen = set()
    for ev in history.data:
        seen.add(ev.id)
        yield ev
    for ev in stream:
        if ev.id not in seen:
            seen.add(ev.id)
            yield ev
```

### Message queuing

**You don't have to wait for a response before sending the next message.** User events are queued server-side and processed in order. This is useful for chat bridges where the user sends rapid follow-ups:

```ts
// All three go into one session; agent processes them in order
await sendMessage(sessionId, "Summarize the README");
await sendMessage(sessionId, "Actually also check the CONTRIBUTING guide");
await sendMessage(sessionId, "And compare the two");
// Stream once — agent responds to all three as a coherent turn
```

Events can be sent up to the Session at any time. There is no need to wait on a specific session status to enqueue new events via `client.beta.sessions.events.send()`

### Interrupt

An `interrupt` event **jumps the queue** (ahead of any pending user messages) and forces the session into `idle`. Use this for "stop" / "nevermind" / "cancel" commands:

```ts
await client.beta.sessions.events.send(sessionId, {
  events: [{ type: 'interrupt' }],
});
```

The agent stops mid-task. It does not see the interrupt as a message — it just halts. Send a follow-up `user` event to explain what to do instead. If an outcome is active, the interrupt also marks `span.outcome_evaluation_end.result: "interrupted"` (see `shared/managed-agents-outcomes.md`).

> **Note**: Interrupt events may have empty IDs in the current implementation. When troubleshooting, use the `processed_at` timestamp along with surrounding event IDs.

### Event payloads

some events carry useful metadata beyond the status change itself:

`session.status_idle` — includes a `stop_reason` field which elaborates on why the session stopped and what type of further action is required by the user.
```json
{
  "id": "sevt_456",
  "processed_at": "2026-04-07T04:27:43.197Z",
  "stop_reason": {
    "event_ids": [
      "sevt_123"
    ],
    "type": "requires_action"
  },
  "type": "status_idle"
}
```

`span.model_request_end` contains a `model_usage` field for cost tracking and efficiency analysis:

```json
{
  "type": "span.model_request_end",
  "id": "sevt_456",
  "is_error": false,
  "model_request_start_id": "sevt_123",
  "model_usage": {
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 6656,
    "input_tokens": 3571,
    "output_tokens": 727
  },
  "processed_at": "2026-04-07T04:11:32.189Z"
}
```

**`agent.thread_context_compacted`** — emitted when the conversation history was summarized to fit context. Includes `pre_compaction_tokens` so you know how much was squeezed:

```json
{
  "id": "sevt_abc123",
  "processed_at": "2026-03-24T14:05:15.787Z",
  "type": "agent.thread_context_compacted"
}
```

### Archive

When done with a session, archive it to free resources:

```ts
await client.beta.sessions.archive(sessionId);
```

> Archiving a **session** is routine cleanup — sessions are per-run and disposable. **Do not generalize this to agents or environments**: those are persistent, reusable resources, and archiving them is permanent (no unarchive; new sessions cannot reference them). See `shared/managed-agents-overview.md` → Common Pitfalls.

---

## Bản dịch tiếng Việt

# Managed Agents — Events & Steering

## Events (Sự kiện)

### Gửi Events

Gửi events đến một session qua `POST /v1/sessions/{id}/events`.

| Event Type                | Khi nào gửi                                        |
| ------------------------- | --------------------------------------------------- |
| `user.message`            | Gửi một tin nhắn của user |
| `user.interrupt`          | Ngắt agent khi nó đang chạy |
| `user.tool_confirmation`  | Chấp thuận/từ chối một lệnh gọi tool (khi dùng policy `always_ask`) |
| `user.custom_tool_result` | Cung cấp kết quả cho một lệnh gọi custom tool |
| `user.define_outcome`     | Bắt đầu một vòng lặp iterate được chấm điểm theo rubric — xem `shared/managed-agents-outcomes.md` |
| `system.message`          | Cập nhật system prompt của agent giữa các turn — **chỉ dành cho Claude Opus 4.8**; xem mục § Cập nhật system prompt giữa phiên |

#### Cập nhật system prompt giữa phiên (`system.message`)

Khác với field `system` trên định nghĩa agent (cố định tại thời điểm tạo session), một event `system.message` sẽ thay đổi system prompt **trong khi session đang diễn ra** — một persona khác, các ràng buộc được sửa đổi, hoặc ngữ cảnh lấy được lúc runtime cần định hình hành vi từ thời điểm đó trở đi:

```python
client.beta.sessions.events.send(
    session.id,
    events=[
        {
            "type": "system.message",
            "content": [
                {"type": "text", "text": "The user's current timezone is America/New_York."},
            ],
        },
    ],
)
```

Các ràng buộc:

- **Chỉ dành cho Claude Opus 4.8.** Nếu bất kỳ model nào được cấu hình trên agent không hỗ trợ việc chèn system prompt giữa cuộc hội thoại, event sẽ bị từ chối với lỗi validation `model_does_not_support_mid_conversation_system`.
- **Không thể gửi khi session đang idle với `stop_reason: requires_action`** (đang bị chặn chờ `user.custom_tool_result` / `user.tool_confirmation`).
- `content` chấp nhận từ 1 đến 1000 text items.

### Nhận Events

Có ba phương thức:

1. **Streaming (SSE)**: `GET /v1/sessions/{id}/events/stream` — Server-Sent Events theo thời gian thực. **Kết nối tồn tại lâu (long-lived)** — server gửi các heartbeat định kỳ để giữ kết nối luôn hoạt động.
2. **Polling**: `GET /v1/sessions/{id}/events` — danh sách event có phân trang (query params: `limit` mặc định là 1000, `page`). **Trả về ngay lập tức** — đây là một GET phân trang thông thường, không phải long-poll.
3. **Webhooks**: Anthropic sẽ POST các trạng thái chuyển tiếp (state transitions) của session đến HTTPS endpoint của bạn — payload gọn nhẹ (chỉ chứa ID), được ký HMAC, đăng ký qua Console. Xem `shared/managed-agents-webhooks.md`.

Tất cả các event được **lưu trữ (persisted)** đều mang `id`, `type`, và `processed_at` (định dạng ISO 8601; là `null` nếu chưa được agent xử lý). Các event xem trước chỉ tồn tại trên stream là `event_start` / `event_delta` (xem § Xem trước trực tiếp) chỉ mang `id` của event mà chúng đang xem trước.

> ⚠️ **Polling một cách chắc chắn (raw HTTP).** Nếu bạn bỏ qua SDK và tự viết vòng lặp poll của riêng mình, đừng dựa vào timeout của `requests` hay `httpx` như một giới hạn thời gian thực (wall-clock cap) — chúng là timeout đọc **theo từng chunk (per-chunk)**, được reset mỗi khi có byte mới đến. Một response chảy nhỏ giọt (heartbeat, một chunked-encoding body bị kẹt, một proxy hoạt động sai) có thể khiến lệnh gọi bị chặn vô thời hạn ngay cả khi dùng `timeout=(5, 60)` hoặc `httpx.Timeout(120)`. Không thư viện nào trong hai thư viện này có sẵn timeout "tổng thời gian thực (total wall-clock)". Để có một deadline cứng: theo dõi `time.monotonic()` ở cấp độ vòng lặp và break/cancel nếu một request vượt quá ngân sách thời gian của bạn (ví dụ qua một watchdog thread, hoặc `asyncio.wait_for()` bao quanh httpx bất đồng bộ). **Nên ưu tiên dùng SDK** — `client.beta.sessions.events.stream()` và `client.beta.sessions.events.list()` đã xử lý timeout + retry một cách hợp lý.
>
> Nếu `GET /v1/sessions/{id}/events` (phân trang) từng bị treo sau khi đã nhận headers, rất có thể bạn đã vô tình gọi nhầm `GET /v1/sessions/{id}/events` hoặc gặp sự cố phía server — hãy báo cáo vấn đề đó; đừng coi đây là vấn đề cấu hình phía client.

### Các loại Event (Nhận được)

Các loại event dùng ký hiệu dấu chấm, được nhóm theo namespace:

| Event Type | Mô tả |
| --- | --- |
| `agent.message` | Nội dung text đầu ra của agent |
| `agent.thinking` | Các khối extended thinking |
| `agent.tool_use` | Agent đã sử dụng một built-in tool (`agent_toolset_20260401`) |
| `agent.tool_result` | Kết quả từ một built-in tool |
| `agent.mcp_tool_use` | Agent đã sử dụng một MCP tool |
| `agent.mcp_tool_result` | Kết quả từ một MCP tool |
| `agent.custom_tool_use` | Agent đã gọi một custom tool — session chuyển sang idle, bạn phản hồi bằng `user.custom_tool_result` |
| `agent.thread_context_compacted` | Lịch sử hội thoại đã được nén (compact) |
| `session.status_idle` | Agent đã hoàn thành tác vụ hiện tại, và đang chờ input. Nó đang chờ input để tiếp tục làm việc thông qua một `user.message`, hoặc đang bị chặn chờ `user.custom_tool_result` hay `user.tool_confirmation`. `stop_reason` đi kèm chứa thêm thông tin về lý do Agent dừng làm việc. |
| `session.status_running` | Session đã bắt đầu chạy, và Agent đang tích cực thực hiện công việc. |
| `session.status_rescheduled` | Session đang được (re)schedule sau khi xảy ra một lỗi có thể retry, sẵn sàng để hệ thống điều phối (orchestration) tiếp nhận lại. |
| `session.status_terminated` | Session đã chấm dứt, chuyển sang trạng thái không thể đảo ngược và không còn sử dụng được.  |
| `session.error` | Lỗi xảy ra trong quá trình xử lý |
| `span.model_request_start` | Model inference bắt đầu |
| `span.model_request_end` | Model inference đã hoàn thành |
| `span.outcome_evaluation_start` / `_ongoing` / `_end` | Tiến trình chấm điểm (grader) cho các session hướng theo outcome — xem `shared/managed-agents-outcomes.md` |
| `session.thread_created` | Một subagent thread được tạo ra (multiagent) — xem `shared/managed-agents-multiagent.md` |
| `session.thread_status_running` / `_idle` / `_rescheduled` / `_terminated` | Các chuyển đổi trạng thái của subagent thread (multiagent). `_idle` mang theo `stop_reason`. |
| `agent.thread_message_sent` / `_received` | Tin nhắn liên thread (cross-thread), mang theo `to_session_thread_id` / `from_session_thread_id` (multiagent) |

Stream cũng echo lại các event do user gửi (`user.message`, `user.interrupt`, `user.tool_confirmation`, `user.custom_tool_result`, `user.define_outcome`).

Các event xem trước dạng delta chỉ có trên stream (`event_start`, `event_delta`) là ngoại lệ duy nhất đối với quy ước đặt tên `{domain}.{action}` — xem § Xem trước trực tiếp bên dưới; chúng không bao giờ xuất hiện trong `GET /v1/sessions/{id}/events`.

---

## Xem trước trực tiếp (Live previews)

Theo mặc định, nội dung text của assistant đến stream dưới dạng các event `agent.message` đã được buffer — chỉ được phát ra sau khi model request tạo ra chúng đã hoàn tất. **Live previews** cho phép bạn render nội dung text đó dần dần trong khi model vẫn đang generate. Event `agent.message` đã buffer luôn là bản ghi chính thức (authoritative); một client bỏ qua các preview vẫn nhận được một stream hoàn chỉnh và chính xác. Định dạng truyền tải (wire format) **không phải** là streaming của Messages API — loại delta là `content_delta`, không phải `content_block_delta`, do đó code accumulator của Messages API không thể tái sử dụng nguyên trạng.

**Đăng ký (opt in) theo từng kết nối stream** bằng cách thêm query parameter `event_deltas[]` vào `GET /v1/sessions/{id}/events/stream`, lặp lại một lần cho mỗi loại event muốn xem trước. Các giá trị được chấp nhận: `agent.message`, `agent.thinking` (bất kỳ giá trị nào khác → lỗi 400). Chỉ session-level stream mới hỗ trợ tham số này — các stream theo từng thread (`/threads/{tid}/stream`) sẽ từ chối tham số này.

```python
stream = client.beta.sessions.events.stream(
    session_id=session.id,
    event_deltas=["agent.message"],
)
```

Khi một event được xem trước bắt đầu, stream phát ra một `event_start` mang `type` và `id` của event sắp tới; đối với `agent.message`, theo sau nó là các event `event_delta` mang nội dung text tăng dần:

```json
{"type": "event_start", "event": {"type": "agent.message", "id": "sevt_01abc..."}}
{"type": "event_delta", "event_id": "sevt_01abc...", "delta": {"type": "content_delta", "index": 0, "content": {"type": "text", "text": "Here is the summary"}}}
```

`event_start` và `event_delta` không có `id` hay `processed_at` của riêng chúng — định danh duy nhất mà chúng mang theo là `id` của event mà chúng xem trước. Đối với `agent.thinking`, **chỉ** `event_start` được phát ra (một tín hiệu "thinking đã bắt đầu") — không có delta nào theo sau — hãy đọc nội dung từ event `agent.thinking` đã buffer.

**Mẫu hình tích lũy-và-đối chiếu (Accumulate-and-reconcile pattern).** Hãy coi preview như một bộ đệm nháp (scratch buffer) được đánh khóa theo `(event_id, index)`. Khi có `event_start`, tạo một mục nhập rỗng cho `id` được thông báo. Với mỗi `event_delta`, nối `delta.content.text` vào `(event_id, delta.index)` và render phần text đang chạy. Khi event `agent.message` đã buffer đến, khớp nó theo `id`, **loại bỏ preview đã tích lũy**, và render nội dung của message đó thay thế. Các định danh luôn khớp nhau: `event_start.event.id`, mọi `event_delta.event_id`, và `id` của event đã buffer đều là cùng một giá trị. Trong một turn bình thường, thứ tự là cố định: `session.status_running` → `span.model_request_start` → `event_start` → `event_delta`* → event `agent.message` đã buffer → `span.model_request_end`. Nếu turn gặp lỗi hoặc bị ngắt, event đã buffer có thể không bao giờ đến, nhưng `span.model_request_end` vẫn sẽ đến — hãy đóng bất kỳ preview nào chưa được đối chiếu khi bạn thấy nó. Các SDK Python/TypeScript/Go đi kèm một accumulator helper hiện thực mẫu hình này; ở các SDK khác, hãy áp dụng mẫu hình thủ công cho các event type được sinh ra.

**Các giới hạn:**
- **Best effort (cố gắng hết sức)** — dưới tải cao, server có thể loại bỏ (shed) các delta của một event; bạn sẽ nhận được một phần tiền tố liên tục (contiguous prefix) và sau đó không còn delta nào nữa cho event đó. Event `agent.message` đã buffer vẫn sẽ đến đầy đủ. Không bao giờ coi một preview đã tích lũy là kết quả cuối cùng.
- **Không phát lại (replay) khi kết nối lại** — các delta chỉ được gửi đến kết nối đã opt-in, trong khi nó còn mở. Sau khi bị rớt kết nối, hãy làm theo mẫu hình hợp nhất (consolidation pattern) trong § Kết nối lại sau khi stream bị rớt — việc lấy lịch sử (history fetch) sẽ trả về bất kỳ event nào đã buffer được phát ra trong khoảng thời gian gián đoạn; các delta bị bỏ lỡ không thể yêu cầu lại được.
- **Chỉ thread chính, chỉ text** — tool use, tool result, kết quả MCP, và hoạt động của subagent-thread không bao giờ được xem trước.
- **Không bao giờ được lưu trữ (persisted)** — `event_start` / `event_delta` chỉ tồn tại trên live SSE stream, không bao giờ có trong `GET /v1/sessions/{id}/events`.

---

## Các mẫu hình điều khiển (Steering Patterns)

Các mẫu hình thực tế để điều khiển một session thông qua bề mặt events.

### Thứ tự ưu tiên stream trước (Stream-first ordering)

**Mở stream trước khi gửi event.** Stream chỉ phát các event xảy ra *sau khi* nó được mở — nó không phát lại trạng thái hiện tại hoặc các event lịch sử. Nếu bạn gửi một message trước rồi mới mở stream sau, các event xảy ra sớm (bao gồm cả các chuyển trạng thái diễn ra nhanh) sẽ đến dưới dạng một lô đã buffer duy nhất, và bạn mất khả năng phản ứng với chúng theo thời gian thực.

```ts
// ✅ Correct — stream and send concurrently
const [response] = await Promise.all([
  streamEvents(sessionId),   // opens SSE connection
  sendMessage(sessionId, text),
]);

// ❌ Wrong — events before stream opens arrive as a single buffered batch
await sendMessage(sessionId, text);
const response = await streamEvents(sessionId);
```

**Để lấy toàn bộ lịch sử,** hãy dùng `GET /v1/sessions/{id}/events` (danh sách phân trang) — stream chỉ cung cấp cho bạn các event trực tiếp kể từ thời điểm kết nối trở đi.

### Kết nối lại sau khi stream bị rớt

**SSE stream không có tính năng phát lại (replay).** Nếu kết nối của bạn bị rớt (httpx read timeout, gián đoạn mạng) và bạn kết nối lại, bạn chỉ nhận được các event được phát ra *sau khi* kết nối lại. Bất kỳ event nào phát ra trong khoảng gián đoạn đó sẽ bị mất khỏi stream.

**Mẫu hình hợp nhất (consolidation pattern):** ở mỗi lần (kết nối lại), hãy chồng lấp (overlap) stream với một lần lấy lịch sử (history fetch) và loại trùng lặp (dedupe) theo event ID:

```python
def connect_with_consolidation(client, session_id):
    # 1. Open the SSE stream first
    stream = client.beta.sessions.events.stream(session_id=session_id)

    # 2. Fetch history to cover any gap
    history = client.beta.sessions.events.list(
        session_id=session_id,
    )

    # 3. Yield history first, then stream — dedupe by event.id
    seen = set()
    for ev in history.data:
        seen.add(ev.id)
        yield ev
    for ev in stream:
        if ev.id not in seen:
            seen.add(ev.id)
            yield ev
```

### Xếp hàng đợi message (Message queuing)

**Bạn không cần phải chờ phản hồi trước khi gửi message tiếp theo.** Các event của user được xếp hàng đợi (queued) ở phía server và được xử lý theo đúng thứ tự. Điều này hữu ích cho các chat bridge nơi user gửi các tin nhắn liên tiếp nhanh:

```ts
// All three go into one session; agent processes them in order
await sendMessage(sessionId, "Summarize the README");
await sendMessage(sessionId, "Actually also check the CONTRIBUTING guide");
await sendMessage(sessionId, "And compare the two");
// Stream once — agent responds to all three as a coherent turn
```

Các event có thể được gửi đến Session vào bất kỳ lúc nào. Không cần phải chờ một trạng thái session cụ thể nào để đưa (enqueue) event mới vào hàng đợi thông qua `client.beta.sessions.events.send()`

### Ngắt (Interrupt)

Một event `interrupt` sẽ **chen ngang hàng đợi (jumps the queue)** (đi trước bất kỳ user message nào đang chờ xử lý) và buộc session chuyển sang trạng thái `idle`. Dùng cái này cho các lệnh "dừng lại" / "thôi bỏ qua" / "hủy":

```ts
await client.beta.sessions.events.send(sessionId, {
  events: [{ type: 'interrupt' }],
});
```

Agent dừng lại giữa chừng tác vụ. Nó không xem interrupt như một message — nó chỉ dừng lại. Hãy gửi một event `user` tiếp theo để giải thích việc cần làm thay thế. Nếu một outcome đang hoạt động, interrupt cũng sẽ đánh dấu `span.outcome_evaluation_end.result: "interrupted"` (xem `shared/managed-agents-outcomes.md`).

> **Lưu ý**: Các event interrupt có thể có ID rỗng trong hiện thực hiện tại. Khi khắc phục sự cố, hãy dùng timestamp `processed_at` cùng với các event ID xung quanh.

### Payload của Event

một số event mang theo metadata hữu ích ngoài bản thân việc thay đổi trạng thái:

`session.status_idle` — bao gồm một field `stop_reason` giải thích rõ lý do session dừng lại và loại hành động tiếp theo nào cần được user thực hiện.
```json
{
  "id": "sevt_456",
  "processed_at": "2026-04-07T04:27:43.197Z",
  "stop_reason": {
    "event_ids": [
      "sevt_123"
    ],
    "type": "requires_action"
  },
  "type": "status_idle"
}
```

`span.model_request_end` chứa một field `model_usage` để theo dõi chi phí và phân tích hiệu quả:

```json
{
  "type": "span.model_request_end",
  "id": "sevt_456",
  "is_error": false,
  "model_request_start_id": "sevt_123",
  "model_usage": {
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 6656,
    "input_tokens": 3571,
    "output_tokens": 727
  },
  "processed_at": "2026-04-07T04:11:32.189Z"
}
```

**`agent.thread_context_compacted`** — được phát ra khi lịch sử hội thoại đã được tóm tắt để vừa với context. Bao gồm `pre_compaction_tokens` để bạn biết được lượng dữ liệu đã bị nén lại là bao nhiêu:

```json
{
  "id": "sevt_abc123",
  "processed_at": "2026-03-24T14:05:15.787Z",
  "type": "agent.thread_context_compacted"
}
```

### Lưu trữ (Archive)

Khi đã xong việc với một session, hãy archive nó để giải phóng tài nguyên:

```ts
await client.beta.sessions.archive(sessionId);
```

> Việc archive một **session** là công việc dọn dẹp thông thường (routine cleanup) — session mang tính chất theo từng lần chạy (per-run) và có thể vứt bỏ (disposable). **Đừng suy rộng điều này ra cho agent hay environment**: đó là những tài nguyên bền vững (persistent), có thể tái sử dụng, và việc archive chúng là vĩnh viễn (không thể unarchive; các session mới không thể tham chiếu đến chúng nữa). Xem `shared/managed-agents-overview.md` → Common Pitfalls.

