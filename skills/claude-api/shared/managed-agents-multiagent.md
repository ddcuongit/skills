# Managed Agents — Multiagent Sessions

A coordinator agent can delegate to other agents within one session. All agents **share the container and filesystem**; each runs in its own **thread** — a context-isolated event stream with its own conversation history, model, system prompt, tools, MCP servers, and skills (from that agent's own config). Threads are persistent: the coordinator can send a follow-up to a subagent it called earlier and that subagent retains its prior turns.

The SDK sets the `managed-agents-2026-04-01` beta header automatically on all `client.beta.{agents,sessions}.*` calls; no additional header is required for multiagent.

---

## Declare the roster on the coordinator

`multiagent` is a **top-level field** on `agents.create()` / `agents.update()` — **not** a `tools[]` entry. `agents` lists 1–20 roster entries. Nothing changes on `sessions.create()` — the roster is resolved from the coordinator's config.

```python
orchestrator = client.beta.agents.create(
    name="Engineering Lead",
    model="claude-opus-4-8",
    system="You coordinate engineering work. Delegate code review to the reviewer and test writing to the test agent.",
    tools=[{"type": "agent_toolset_20260401"}],
    multiagent={
        "type": "coordinator",
        "agents": [
            reviewer.id,                                            # bare string — latest version
            {"type": "agent", "id": test_writer.id, "version": 4},  # pinned version
            {"type": "self"},                                       # the coordinator itself
        ],
    },
)

session = client.beta.sessions.create(agent=orchestrator.id, environment_id=env.id)
```

| Roster entry | Shape | Notes |
|---|---|---|
| String shorthand | `"agent_abc123"` | References the latest version of a stored agent. |
| Agent reference | `{type: "agent", id, version?}` | Omit `version` to pin the latest at coordinator save time. |
| Self | `{type: "self"}` | The coordinator can spawn copies of itself. |

If the session was created with `agent_with_overrides` (see `shared/managed-agents-core.md` → Override agent configuration for a session), those overrides apply to the **coordinator and its `self` copies**. Roster agents referenced by ID always use their own as-created configuration — overrides do not propagate to them.

Up to **20 unique agents** in the roster; the coordinator may spawn **multiple copies** of each. **One level of delegation only** — depth > 1 is ignored.

---

## Threads

The session-level event stream is the **primary thread** — it shows the coordinator's trace plus a condensed view of subagent activity (thread status transitions and cross-thread messages, not every subagent tool call). Drill into a specific subagent via the per-thread endpoints:

| Operation | HTTP | SDK (`client.beta.sessions.threads.*`) |
|---|---|---|
| List threads | `GET /v1/sessions/{sid}/threads` | `.list(session_id)` |
| Retrieve one | `GET /v1/sessions/{sid}/threads/{tid}` | `.retrieve(thread_id, session_id=...)` |
| Archive | `POST /v1/sessions/{sid}/threads/{tid}/archive` | `.archive(thread_id, session_id=...)` |
| List thread events | `GET /v1/sessions/{sid}/threads/{tid}/events` | `.events.list(thread_id, session_id=...)` |
| Stream thread events | `GET /v1/sessions/{sid}/threads/{tid}/stream` | `.events.stream(thread_id, session_id=...)` |

Each `SessionThread` carries `id`, `status` (`running` | `idle` | `rescheduling` | `terminated`), `agent` (a resolved snapshot of the agent config — `id`, `name`, `model`, `system`, `tools`, `skills`, `mcp_servers`, `version`), `parent_thread_id` (null for the primary thread, which is included in the list), `archived_at`, and optional `stats`/`usage`. **Session status aggregates thread statuses** — if any thread is `running`, `session.status` is `running`. Max **25 concurrent threads**. When draining a per-thread stream, break on `session.thread_status_idle` (and check its `stop_reason` as you would for the session-level idle).

---

## Multiagent events (on the session stream)

| Event | Payload highlights | Meaning |
|---|---|---|
| `session.thread_created` | `session_thread_id`, `agent_name` | A new thread was created. |
| `session.thread_status_running` | `session_thread_id`, `agent_name` | Thread started activity. |
| `session.thread_status_idle` | `session_thread_id`, `agent_name`, **`stop_reason`** | Thread is awaiting input. Inspect `stop_reason` (same shape as `session.status_idle.stop_reason`). |
| `session.thread_status_rescheduled` | `session_thread_id`, `agent_name` | Thread is rescheduling after a retryable error. |
| `session.thread_status_terminated` | `session_thread_id`, `agent_name` | Thread was archived or hit a terminal error. |
| `agent.thread_message_sent` | `to_session_thread_id`, `to_agent_name`, `content` | Coordinator sent a follow-up to another thread. |
| `agent.thread_message_received` | `from_session_thread_id`, `from_agent_name`, `content` | An agent delivered its result to the coordinator. |

---

## Tool permissions and custom tools from subagent threads

When a subagent needs your client (an `always_ask` confirmation, or a custom tool result), the request is **cross-posted to the primary thread** with `session_thread_id` identifying the originating thread — so you only need to watch the session stream. Reply with `user.tool_confirmation` (carrying `tool_use_id`) or `user.custom_tool_result` (carrying `custom_tool_use_id`), and **echo the `session_thread_id` from the originating event** (the SDK param type and docstring expect it). The server also routes by the tool-use ID, so the echo is belt-and-suspenders rather than load-bearing — but include it.

```python
for event_id in stop.event_ids:
    pending = events_by_id[event_id]
    confirmation = {
        "type": "user.tool_confirmation",
        "tool_use_id": event_id,
        "result": "allow",
    }
    if pending.session_thread_id is not None:
        confirmation["session_thread_id"] = pending.session_thread_id
    client.beta.sessions.events.send(session.id, events=[confirmation])
```

The same pattern applies to `user.custom_tool_result`.

---

## Pitfalls

- **Don't put the roster on `sessions.create()` or in `tools[]`.** `multiagent` is a top-level agent field; update the coordinator, then start a session that references it.
- **Don't assume shared context.** Threads share the filesystem but not conversation history or tools. If the coordinator needs a subagent to act on something, it must say so in the delegated message (or write it to disk).
- **Depth > 1 is ignored.** A subagent's own `multiagent` roster (if any) doesn't cascade — only the session's coordinator delegates.

For per-language bindings beyond Python, WebFetch `https://platform.claude.com/docs/en/managed-agents/multi-agent.md` (see `shared/live-sources.md`).

---

## Bản dịch tiếng Việt

# Managed Agents — Session đa agent (Multiagent)

Một coordinator agent có thể ủy quyền (delegate) cho các agent khác trong cùng một session. Tất cả các agent **chia sẻ chung container và filesystem**; mỗi agent chạy trong **thread** riêng của nó — một luồng sự kiện (event stream) được cách ly về context, có lịch sử hội thoại, model, system prompt, tools, MCP servers, và skills riêng (từ chính cấu hình của agent đó). Thread có tính bền vững (persistent): coordinator có thể gửi một tin nhắn theo dõi (follow-up) đến một subagent mà nó đã gọi trước đó, và subagent đó vẫn giữ nguyên các lượt trước của nó.

SDK tự động thiết lập beta header `managed-agents-2026-04-01` trên tất cả lệnh gọi `client.beta.{agents,sessions}.*`; không cần header bổ sung nào cho multiagent.

---

## Khai báo danh sách (roster) trên coordinator

`multiagent` là một **trường cấp cao nhất** trên `agents.create()` / `agents.update()` — **không phải** một mục trong `tools[]`. `agents` liệt kê 1–20 mục trong roster. Không có gì thay đổi trên `sessions.create()` — roster được phân giải từ cấu hình của coordinator.

```python
orchestrator = client.beta.agents.create(
    name="Engineering Lead",
    model="claude-opus-4-8",
    system="You coordinate engineering work. Delegate code review to the reviewer and test writing to the test agent.",
    tools=[{"type": "agent_toolset_20260401"}],
    multiagent={
        "type": "coordinator",
        "agents": [
            reviewer.id,                                            # bare string — latest version
            {"type": "agent", "id": test_writer.id, "version": 4},  # pinned version
            {"type": "self"},                                       # the coordinator itself
        ],
    },
)

session = client.beta.sessions.create(agent=orchestrator.id, environment_id=env.id)
```

| Mục trong roster | Hình dạng | Ghi chú |
|---|---|---|
| Viết tắt bằng string | `"agent_abc123"` | Tham chiếu đến phiên bản mới nhất của một agent đã lưu. |
| Tham chiếu agent | `{type: "agent", id, version?}` | Bỏ qua `version` để gắn vào phiên bản mới nhất tại thời điểm coordinator được lưu. |
| Self | `{type: "self"}` | Coordinator có thể sinh ra các bản sao của chính nó. |

Nếu session được tạo bằng `agent_with_overrides` (xem `shared/managed-agents-core.md` → Override agent configuration for a session), những override đó áp dụng cho **coordinator và các bản sao `self` của nó**. Các agent trong roster được tham chiếu theo ID luôn dùng cấu hình như-đã-tạo (as-created) của riêng chúng — override không lan truyền đến chúng.

Tối đa **20 agent duy nhất** trong roster; coordinator có thể sinh ra **nhiều bản sao** của mỗi agent. **Chỉ một cấp ủy quyền (delegation)** — độ sâu > 1 sẽ bị bỏ qua.

---

## Threads

Luồng sự kiện ở cấp session là **thread chính (primary thread)** — nó hiển thị dấu vết (trace) của coordinator cộng với một góc nhìn rút gọn về hoạt động của subagent (các chuyển đổi trạng thái thread và tin nhắn liên thread, không phải mọi lệnh gọi tool của subagent). Đi sâu vào một subagent cụ thể thông qua các endpoint theo từng thread:

| Thao tác | HTTP | SDK (`client.beta.sessions.threads.*`) |
|---|---|---|
| Liệt kê thread | `GET /v1/sessions/{sid}/threads` | `.list(session_id)` |
| Lấy một thread | `GET /v1/sessions/{sid}/threads/{tid}` | `.retrieve(thread_id, session_id=...)` |
| Archive | `POST /v1/sessions/{sid}/threads/{tid}/archive` | `.archive(thread_id, session_id=...)` |
| Liệt kê sự kiện của thread | `GET /v1/sessions/{sid}/threads/{tid}/events` | `.events.list(thread_id, session_id=...)` |
| Stream sự kiện của thread | `GET /v1/sessions/{sid}/threads/{tid}/stream` | `.events.stream(thread_id, session_id=...)` |

Mỗi `SessionThread` mang theo `id`, `status` (`running` | `idle` | `rescheduling` | `terminated`), `agent` (một bản chụp (snapshot) đã phân giải của cấu hình agent — `id`, `name`, `model`, `system`, `tools`, `skills`, `mcp_servers`, `version`), `parent_thread_id` (null đối với thread chính, thread này được bao gồm trong danh sách), `archived_at`, và `stats`/`usage` tùy chọn. **Trạng thái session tổng hợp từ trạng thái của các thread** — nếu bất kỳ thread nào đang `running`, `session.status` sẽ là `running`. Tối đa **25 thread đồng thời**. Khi xử lý hết một luồng theo từng thread, hãy thoát vòng lặp khi có `session.thread_status_idle` (và kiểm tra `stop_reason` của nó giống như bạn làm với trạng thái idle ở cấp session).

---

## Các sự kiện Multiagent (trên luồng session)

| Sự kiện | Nội dung payload nổi bật | Ý nghĩa |
|---|---|---|
| `session.thread_created` | `session_thread_id`, `agent_name` | Một thread mới đã được tạo. |
| `session.thread_status_running` | `session_thread_id`, `agent_name` | Thread bắt đầu hoạt động. |
| `session.thread_status_idle` | `session_thread_id`, `agent_name`, **`stop_reason`** | Thread đang chờ đầu vào. Kiểm tra `stop_reason` (cùng hình dạng với `session.status_idle.stop_reason`). |
| `session.thread_status_rescheduled` | `session_thread_id`, `agent_name` | Thread đang lên lịch lại sau một lỗi có thể thử lại (retryable). |
| `session.thread_status_terminated` | `session_thread_id`, `agent_name` | Thread đã được archive hoặc gặp lỗi kết thúc (terminal). |
| `agent.thread_message_sent` | `to_session_thread_id`, `to_agent_name`, `content` | Coordinator đã gửi một tin nhắn theo dõi đến thread khác. |
| `agent.thread_message_received` | `from_session_thread_id`, `from_agent_name`, `content` | Một agent đã gửi kết quả của nó cho coordinator. |

---

## Quyền tool và custom tool từ các thread của subagent

Khi một subagent cần đến client của bạn (một xác nhận `always_ask`, hoặc kết quả custom tool), yêu cầu sẽ được **chuyển tiếp (cross-post) sang thread chính** kèm `session_thread_id` xác định thread gốc — vì vậy bạn chỉ cần theo dõi luồng session. Trả lời bằng `user.tool_confirmation` (mang theo `tool_use_id`) hoặc `user.custom_tool_result` (mang theo `custom_tool_use_id`), và **lặp lại (echo) `session_thread_id` từ sự kiện gốc** (kiểu tham số SDK và docstring đều yêu cầu điều này). Server cũng định tuyến theo ID của tool-use, nên việc echo này mang tính bổ sung an toàn (belt-and-suspenders) hơn là bắt buộc phải có — nhưng vẫn nên bao gồm.

```python
for event_id in stop.event_ids:
    pending = events_by_id[event_id]
    confirmation = {
        "type": "user.tool_confirmation",
        "tool_use_id": event_id,
        "result": "allow",
    }
    if pending.session_thread_id is not None:
        confirmation["session_thread_id"] = pending.session_thread_id
    client.beta.sessions.events.send(session.id, events=[confirmation])
```

Cùng một mẫu áp dụng cho `user.custom_tool_result`.

---

## Các lỗi thường gặp cần tránh

- **Đừng đặt roster trên `sessions.create()` hoặc trong `tools[]`.** `multiagent` là một trường cấp agent, ở cấp cao nhất; hãy cập nhật coordinator, rồi khởi động một session tham chiếu đến nó.
- **Đừng cho rằng context được chia sẻ.** Các thread chia sẻ filesystem nhưng không chia sẻ lịch sử hội thoại hay tools. Nếu coordinator cần một subagent hành động dựa trên điều gì đó, nó phải nói rõ điều đó trong tin nhắn được ủy quyền (hoặc ghi ra đĩa).
- **Độ sâu > 1 sẽ bị bỏ qua.** Roster `multiagent` riêng của một subagent (nếu có) không lan tầng — chỉ coordinator của session mới ủy quyền.

Để biết các binding theo từng ngôn ngữ ngoài Python, dùng WebFetch `https://platform.claude.com/docs/en/managed-agents/multi-agent.md` (xem `shared/live-sources.md`).
