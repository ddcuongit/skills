# Managed Agents — Outcomes

An **outcome** elevates a session from *conversation* to *work*: you state what "done" looks like, and the harness runs an iterate → grade → revise loop until the artifact meets the rubric, hits `max_iterations`, or is interrupted. A separate **grader** (independent context window) scores each iteration against your rubric and feeds per-criterion gaps back to the agent.

The SDK sets the `managed-agents-2026-04-01` beta header automatically on all `client.beta.sessions.*` calls; no additional header is required for outcomes.

---

## The `user.define_outcome` event

Outcomes are not a field on `sessions.create()`. You create a normal session, then send a `user.define_outcome` event. The agent starts working on receipt — **do not also send a `user.message`** to kick it off.

```python
session = client.beta.sessions.create(
    agent=AGENT_ID,
    environment_id=ENVIRONMENT_ID,
    title="Financial analysis on Costco",
)

client.beta.sessions.events.send(
    session_id=session.id,
    events=[
        {
            "type": "user.define_outcome",
            "description": "Build a DCF model for Costco in .xlsx",
            "rubric": {"type": "text", "content": RUBRIC_MD},
            # or: "rubric": {"type": "file", "file_id": rubric.id}
            "max_iterations": 5,  # optional; default 3, max 20
        }
    ],
)
```

| Field | Type | Notes |
|---|---|---|
| `type` | `"user.define_outcome"` | |
| `description` | string | The task. This is what the agent works toward — no separate `user.message` needed. |
| `rubric` | `{type: "text", content}` \| `{type: "file", file_id}` | **Required.** Markdown with explicit, independently gradeable criteria. Upload once via `client.beta.files.upload(...)` (beta `files-api-2025-04-14`) to reuse across sessions. |
| `max_iterations` | int | Optional. Default **3**, max **20**. |

The event is echoed back on the stream with a server-assigned `outcome_id` and `processed_at`.

> **Writing rubrics.** Use explicit, gradeable criteria ("CSV has a numeric `price` column"), not vibes ("data looks good") — the grader scores each criterion independently, so vague criteria produce noisy loops. If you don't have a rubric, have Claude analyze a known-good artifact and turn that analysis into one.

---

## Outcome-specific events

These appear on the standard event stream (`sessions.events.stream` / `.list`) alongside the usual `agent.*` / `session.*` events.

| Event | Payload highlights | Meaning |
|---|---|---|
| `span.outcome_evaluation_start` | `outcome_id`, `iteration` (0-indexed) | Grader began scoring iteration *N*. |
| `span.outcome_evaluation_ongoing` | `outcome_id` | Heartbeat while the grader runs. Grader reasoning is opaque — you see *that* it's working, not *what* it's thinking. |
| `span.outcome_evaluation_end` | `outcome_evaluation_start_id`, `outcome_id`, `iteration`, `result`, `explanation`, `usage` | Grader finished one iteration. `result` drives what happens next (table below). |

### `span.outcome_evaluation_end.result`

| `result` | Next |
|---|---|
| `satisfied` | Session → `idle`. Terminal for this outcome. |
| `needs_revision` | Agent starts another iteration. |
| `max_iterations_reached` | No further grader cycles. Agent may run one final revision, then session → `idle`. |
| `failed` | Session → `idle`. Rubric fundamentally doesn't match the task (e.g. description and rubric contradict). |
| `interrupted` | Only emitted if `_start` had already fired before a `user.interrupt` arrived. |

```json
{
  "type": "span.outcome_evaluation_end",
  "id": "sevt_01jkl...",
  "outcome_evaluation_start_id": "sevt_01def...",
  "outcome_id": "outc_01a...",
  "result": "satisfied",
  "explanation": "All 12 criteria met: revenue projections use 5 years of historical data, ...",
  "iteration": 0,
  "usage": { "input_tokens": 2400, "output_tokens": 350, "cache_creation_input_tokens": 0, "cache_read_input_tokens": 1800 },
  "processed_at": "2026-03-25T14:03:00Z"
}
```

---

## Checking status & retrieving deliverables

**Status** — either watch the stream for `span.outcome_evaluation_end`, or poll the session and read `outcome_evaluations`:

```python
session = client.beta.sessions.retrieve(session.id)
for ev in session.outcome_evaluations:
    print(f"{ev.outcome_id}: {ev.result}")  # outc_01a...: satisfied
```

**Deliverables** — the agent writes to `/mnt/session/outputs/`. Once idle, fetch via the Files API with `scope_id=session.id`. This is the same session-outputs mechanism documented in `shared/managed-agents-environments.md` → Session outputs (including the dual-beta-header requirement on `files.list`).

---

## Interaction rules & pitfalls

- **One outcome at a time.** Chain by sending the next `user.define_outcome` only after the previous one's terminal `span.outcome_evaluation_end` (`satisfied` / `max_iterations_reached` / `failed` / `interrupted`). The session retains history across chained outcomes.
- **Steering is allowed but optional.** You *may* send `user.message` events mid-outcome to nudge direction, but the agent already knows to keep working until terminal — don't send "keep going" prompts.
- **`user.interrupt` pauses the current outcome** — it marks `result: "interrupted"` and leaves the session `idle`, ready for a new outcome or conversational turn.
- **After terminal, the session is reusable** — continue conversationally or define a new outcome.
- **Outcome ≠ session-create field.** Don't put `outcome`, `rubric`, or `description` on `sessions.create()` — outcomes are always sent as a `user.define_outcome` event.
- **Idle-break gate is unchanged.** In your drain loop, keep using `event.type === 'session.status_idle' && event.stop_reason?.type !== 'requires_action'` — do **not** gate on `span.outcome_evaluation_end` alone (on `needs_revision` the session keeps running). See `shared/managed-agents-client-patterns.md` Pattern 5.

For the raw HTTP shapes and per-language SDK bindings beyond Python, WebFetch `https://platform.claude.com/docs/en/managed-agents/define-outcomes.md` (see `shared/live-sources.md`).

---

## Bản dịch tiếng Việt

# Managed Agents — Outcome

Một **outcome** nâng một session từ *hội thoại* lên thành *công việc*: bạn nêu rõ "hoàn thành" trông như thế nào, và harness sẽ chạy một vòng lặp lặp lại → chấm điểm → sửa (iterate → grade → revise) cho đến khi artifact đáp ứng rubric, đạt `max_iterations`, hoặc bị ngắt. Một **grader** riêng biệt (với context window độc lập) chấm điểm mỗi iteration theo rubric của bạn và phản hồi các khoảng trống (gap) theo từng tiêu chí trở lại cho agent.

SDK tự động đặt beta header `managed-agents-2026-04-01` trên mọi lệnh gọi `client.beta.sessions.*`; không cần thêm header nào khác cho outcome.

---

## Event `user.define_outcome`

Outcome không phải là một trường trên `sessions.create()`. Bạn tạo một session bình thường, sau đó gửi một event `user.define_outcome`. Agent bắt đầu làm việc ngay khi nhận được — **đừng đồng thời gửi thêm một `user.message`** để khởi động nó.

```python
session = client.beta.sessions.create(
    agent=AGENT_ID,
    environment_id=ENVIRONMENT_ID,
    title="Financial analysis on Costco",
)

client.beta.sessions.events.send(
    session_id=session.id,
    events=[
        {
            "type": "user.define_outcome",
            "description": "Build a DCF model for Costco in .xlsx",
            "rubric": {"type": "text", "content": RUBRIC_MD},
            # hoặc: "rubric": {"type": "file", "file_id": rubric.id}
            "max_iterations": 5,  # tùy chọn; mặc định 3, tối đa 20
        }
    ],
)
```

| Trường | Loại | Ghi chú |
|---|---|---|
| `type` | `"user.define_outcome"` | |
| `description` | string | Nhiệm vụ. Đây là thứ mà agent hướng tới — không cần `user.message` riêng. |
| `rubric` | `{type: "text", content}` \| `{type: "file", file_id}` | **Bắt buộc.** Markdown với các tiêu chí rõ ràng, có thể chấm điểm độc lập. Upload một lần qua `client.beta.files.upload(...)` (beta `files-api-2025-04-14`) để tái sử dụng qua nhiều session. |
| `max_iterations` | int | Tùy chọn. Mặc định **3**, tối đa **20**. |

Event này được vọng lại (echo) trên stream cùng với một `outcome_id` do server gán và `processed_at`.

> **Viết rubric.** Hãy dùng các tiêu chí rõ ràng, có thể chấm điểm được ("CSV có một cột số `price`"), không phải cảm tính ("dữ liệu trông ổn") — grader chấm điểm mỗi tiêu chí một cách độc lập, nên các tiêu chí mơ hồ sẽ tạo ra các vòng lặp nhiễu (noisy). Nếu bạn không có rubric, hãy để Claude phân tích một artifact đã biết là tốt và biến phân tích đó thành một rubric.

---

## Các event dành riêng cho outcome

Những event này xuất hiện trên event stream tiêu chuẩn (`sessions.events.stream` / `.list`) cùng với các event `agent.*` / `session.*` thông thường.

| Event | Nội dung nổi bật của payload | Ý nghĩa |
|---|---|---|
| `span.outcome_evaluation_start` | `outcome_id`, `iteration` (đánh số từ 0) | Grader bắt đầu chấm điểm iteration thứ *N*. |
| `span.outcome_evaluation_ongoing` | `outcome_id` | Nhịp tim (heartbeat) trong khi grader đang chạy. Việc suy luận của grader không minh bạch (opaque) — bạn chỉ thấy *rằng* nó đang hoạt động, không thấy *nó đang nghĩ gì*. |
| `span.outcome_evaluation_end` | `outcome_evaluation_start_id`, `outcome_id`, `iteration`, `result`, `explanation`, `usage` | Grader hoàn tất một iteration. `result` quyết định điều gì xảy ra tiếp theo (xem bảng bên dưới). |

### `span.outcome_evaluation_end.result`

| `result` | Tiếp theo |
|---|---|
| `satisfied` | Session → `idle`. Kết thúc cho outcome này. |
| `needs_revision` | Agent bắt đầu một iteration khác. |
| `max_iterations_reached` | Không còn chu kỳ chấm điểm nào nữa. Agent có thể chạy một lần sửa cuối cùng, sau đó session → `idle`. |
| `failed` | Session → `idle`. Rubric về cơ bản không khớp với nhiệm vụ (ví dụ description và rubric mâu thuẫn nhau). |
| `interrupted` | Chỉ phát ra nếu `_start` đã kích hoạt trước khi một `user.interrupt` đến. |

```json
{
  "type": "span.outcome_evaluation_end",
  "id": "sevt_01jkl...",
  "outcome_evaluation_start_id": "sevt_01def...",
  "outcome_id": "outc_01a...",
  "result": "satisfied",
  "explanation": "All 12 criteria met: revenue projections use 5 years of historical data, ...",
  "iteration": 0,
  "usage": { "input_tokens": 2400, "output_tokens": 350, "cache_creation_input_tokens": 0, "cache_read_input_tokens": 1800 },
  "processed_at": "2026-03-25T14:03:00Z"
}
```

---

## Kiểm tra trạng thái & lấy deliverable

**Trạng thái** — hoặc theo dõi stream để tìm `span.outcome_evaluation_end`, hoặc poll session và đọc `outcome_evaluations`:

```python
session = client.beta.sessions.retrieve(session.id)
for ev in session.outcome_evaluations:
    print(f"{ev.outcome_id}: {ev.result}")  # outc_01a...: satisfied
```

**Deliverable** — agent ghi vào `/mnt/session/outputs/`. Khi đã idle, hãy fetch qua Files API với `scope_id=session.id`. Đây là cùng cơ chế session-output được tài liệu hóa trong `shared/managed-agents-environments.md` → Session outputs (bao gồm yêu cầu về dual-beta-header trên `files.list`).

---

## Quy tắc tương tác & các cạm bẫy

- **Mỗi lần chỉ một outcome.** Hãy nối tiếp (chain) bằng cách chỉ gửi `user.define_outcome` tiếp theo sau khi `span.outcome_evaluation_end` cuối cùng của outcome trước đó xảy ra (`satisfied` / `max_iterations_reached` / `failed` / `interrupted`). Session giữ lại lịch sử qua các outcome nối tiếp nhau.
- **Điều hướng (steering) được cho phép nhưng là tùy chọn.** Bạn *có thể* gửi các event `user.message` giữa lúc thực hiện outcome để định hướng, nhưng agent đã biết là cần tiếp tục làm việc cho đến khi kết thúc — đừng gửi các prompt kiểu "tiếp tục đi".
- **`user.interrupt` tạm dừng outcome hiện tại** — nó đánh dấu `result: "interrupted"` và để session ở trạng thái `idle`, sẵn sàng cho một outcome mới hoặc một lượt hội thoại.
- **Sau khi kết thúc (terminal), session vẫn có thể tái sử dụng** — tiếp tục theo kiểu hội thoại hoặc định nghĩa một outcome mới.
- **Outcome ≠ trường của session-create.** Đừng đặt `outcome`, `rubric`, hoặc `description` trên `sessions.create()` — outcome luôn được gửi dưới dạng một event `user.define_outcome`.
- **Cổng chặn idle-break không đổi.** Trong vòng lặp drain của bạn, hãy tiếp tục dùng `event.type === 'session.status_idle' && event.stop_reason?.type !== 'requires_action'` — **đừng** chỉ gate dựa trên `span.outcome_evaluation_end` (khi `needs_revision`, session vẫn tiếp tục chạy). Xem `shared/managed-agents-client-patterns.md` Khuôn mẫu 5.

Để xem các cấu trúc raw HTTP và binding SDK theo từng ngôn ngữ ngoài Python, hãy WebFetch `https://platform.claude.com/docs/en/managed-agents/define-outcomes.md` (xem `shared/live-sources.md`).
