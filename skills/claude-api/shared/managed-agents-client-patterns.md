# Managed Agents — Common Client Patterns

Patterns you'll write on the client side when driving a Managed Agent session, grounded in working SDK examples.

Code samples are TypeScript — other languages follow the same shape; see `{lang}/managed-agents/README.md` (cURL and C#: `curl/managed-agents.md`) for equivalents.

---

## 1. Lossless stream reconnect

**Problem:** SSE has no replay. If the connection drops mid-session, a naive reconnect re-opens the stream from "now" and you silently miss every event emitted in between.

**Solution:** on reconnect, fetch the full event history via `events.list()` *before* consuming the live stream, and dedupe on event ID as the live stream catches up.

```ts
const seenEventIds = new Set<string>()
const stream = await client.beta.sessions.events.stream(session.id)

// Stream is now open and buffering server-side. Read history first.
for await (const event of client.beta.sessions.events.list(session.id)) {
  seenEventIds.add(event.id)
  handle(event)
}

// Tail the live stream. Dedupe only gates handle() — terminal checks must run
// even for already-seen events, or a terminal event that was in the history
// response gets skipped by `continue` and the loop never exits.
for await (const event of stream) {
  if (!seenEventIds.has(event.id)) {
    seenEventIds.add(event.id)
    handle(event)
  }
  if (event.type === 'session.status_terminated') break
  if (event.type === 'session.status_idle' && event.stop_reason.type !== 'requires_action') break
}
```

---

## 2. `processed_at` — queued vs processed

Every event on the stream carries `processed_at` (ISO 8601). For client-sent events (`user.message`, `user.interrupt`, `user.tool_confirmation`, `user.custom_tool_result`) it's `null` when the event has been queued but not yet picked up by the agent, and populated once the agent processes it. The same event appears on the stream twice — once with `processed_at: null`, once with a timestamp.

```ts
for await (const event of stream) {
  if (event.type === 'user.message') {
    if (event.processed_at == null) onQueued(event.id)
    else onProcessed(event.id, event.processed_at)
  }
}
```

Use this to drive pending → acknowledged UI state for anything you send. How you map a locally-rendered optimistic message to the server-assigned `event.id` is application-specific (typically via the return value of `events.send()` or FIFO ordering).

---

## 3. Interrupt a running session

Send `user.interrupt` as a normal event. The session keeps running until it reaches a safe boundary, then goes idle.

```ts
await client.beta.sessions.events.send(session.id, {
  events: [{ type: 'user.interrupt' }],
})

// Drain until the session is truly done — see Pattern 5 for the full gate.
for await (const event of stream) {
  if (event.type === 'session.status_terminated') break
  if (
    event.type === 'session.status_idle' &&
    event.stop_reason.type !== 'requires_action'
  ) break
}
```

Reference: `interrupt.ts` — sends the interrupt the moment it sees `span.model_request_start`, drains to idle, then verifies via `sessions.retrieve()`.

---

## 4. `tool_confirmation` round-trip

When the agent has `permission_policy: { type: 'always_ask' }`, any call to that tool fires an `agent.tool_use` event with `evaluated_permission === 'ask'` and the session goes idle waiting for a decision. Respond with `user.tool_confirmation`.

```ts
for await (const event of stream) {
  if (event.type === 'agent.tool_use' && event.evaluated_permission === 'ask') {
    await client.beta.sessions.events.send(session.id, {
      events: [{
        type: 'user.tool_confirmation',
        tool_use_id: event.id,         // not a toolu_ id — use event.id
        result: 'allow',               // or 'deny'
        // deny_message: '...',        // optional, only with result: 'deny'
      }],
    })
  }
}
```

Key points:
- `tool_use_id` is `event.id` (typically `sevt_...`), **not** a `toolu_...` ID.
- `result` is `'allow' | 'deny'`. Use `deny_message` to tell the model *why* you denied — it gets surfaced back to the agent.
- Multiple pending tools: respond once per `agent.tool_use` event with `evaluated_permission === 'ask'`.

Reference: `tool-permissions.ts`.

---

## 5. Correct idle-break gate

Do not break on `session.status_idle` alone. The session goes idle transiently — e.g. between parallel tool executions, while waiting for a `user.tool_confirmation`, or while awaiting a `user.custom_tool_result`. Break when idle with a terminal `stop_reason`, or on `session.status_terminated`.

```ts
for await (const event of stream) {
  handle(event)
  if (event.type === 'session.status_terminated') break
  if (event.type === 'session.status_idle') {
    if (event.stop_reason.type === 'requires_action') continue // waiting on you — handle it
    break // end_turn or retries_exhausted — both terminal
  }
}
```

`stop_reason.type` values on `session.status_idle`:
- `requires_action` — agent is waiting on a client-side event (tool confirmation, custom tool result). Handle it, don't break.
- `retries_exhausted` — terminal failure. Break, then check `sessions.retrieve()` for the error state.
- `end_turn` — normal completion.

---

## 6. Post-idle status-write race

The SSE stream emits `session.status_idle` slightly before the session's queryable status reflects it. Clients that break on idle and immediately call `sessions.delete()` or `sessions.archive()` will intermittently 400 with "cannot delete/archive while running."

Poll before cleanup:

```ts
let s
for (let i = 0; i < 10; i++) {
  s = await client.beta.sessions.retrieve(session.id)
  if (s.status !== 'running') break
  await new Promise(r => setTimeout(r, 200))
}
if (s?.status !== 'running') {
  await client.beta.sessions.archive(session.id)
} // else: still running after 2s — don't archive, let it settle or escalate
```

---

## 7. Stream-first, then send

Always open the stream **before** sending the kickoff event. Otherwise the agent may process the event and emit the first events before your consumer is attached, and you'll miss them.

```ts
const stream = await client.beta.sessions.events.stream(session.id)
await client.beta.sessions.events.send(session.id, {
  events: [{ type: 'user.message', content: [{ type: 'text', text: 'Hello' }] }],
})
for await (const event of stream) { /* ... */ }
```

The `Promise.all([stream, send])` shape works too, but stream-first is simpler and has the same effect — the stream starts buffering the moment it's opened.

---

## 8. File-mount gotchas

**The mounted resource has a different `file_id` than the file you uploaded.** Session creation makes a session-scoped copy.

```ts
const uploaded = await client.beta.files.upload({ file })
// uploaded.id         → the original file
const session = await client.beta.sessions.create({
  /* ... */
  resources: [{ type: 'file', file_id: uploaded.id, mount_path: '/workspace/data.csv' }],
})
// session.resources[0].file_id !== uploaded.id  ← different IDs
```

Delete the original via `files.delete(uploaded.id)`; the session-scoped copy is garbage-collected with the session. `mount_path` must be absolute — see `shared/managed-agents-environments.md`.

---

## 9. Secrets for non-MCP APIs and CLIs — keep them host-side via custom tools

**Problem:** you want the agent to call a third-party API or run a CLI that needs a secret (API key, token, service-account credential), but you can't or don't want to hand the secret to a vault.

**First check:** for cloud environments, the first-class answer is now a vault `environment_variable` credential — the agent's shell sees an opaque placeholder and the real secret is substituted at egress. See `shared/managed-agents-tools.md` → Vaults. Use this pattern instead when that doesn't fit: **self-hosted sandboxes** (env-var credentials not yet supported there), clients that reject the placeholder via local format validation, secrets that must never leave your infrastructure, or calls that need host-side binaries.

**Solution:** move the authenticated call to your side. Declare a custom tool on the agent; when the agent emits `agent.custom_tool_use`, your orchestrator (the process reading the SSE stream) executes the call with its own credentials and responds with `user.custom_tool_result`. The container never sees the key.

```ts
// Agent template: declare the tool, no credentials
tools: [{ type: 'custom', name: 'linear_graphql', input_schema: { /* query, vars */ } }]

// Orchestrator: handle the call with host-side creds
for await (const event of stream) {
  if (event.type === 'agent.custom_tool_use' && event.name === 'linear_graphql') {
    const result = await linear.request(event.input.query, event.input.vars) // host's key
    await client.beta.sessions.events.send(session.id, {
      events: [{ type: 'user.custom_tool_result', tool_use_id: event.id, result }],
    })
  }
}
```

Same shape works for `gh` CLI, local eval scripts, or anything else that needs host-side auth or binaries.

**Security note:** this does not expose a public endpoint. `agent.custom_tool_use` arrives on the SSE stream your orchestrator already holds open with your Anthropic API key, and `user.custom_tool_result` goes back via `events.send()` under the same key. Your orchestrator is a client, not a server — nothing unauthenticated is listening.

**Do not embed API keys in the system prompt or user messages as a workaround.** Prompts and messages are stored in the session's event history, returned by `events.list()`, and included in compaction summaries — a secret placed there is durably persisted and readable via the API for the life of the session.

---

## Bản dịch tiếng Việt

# Managed Agents — Các Khuôn mẫu Client Thường gặp

Các khuôn mẫu bạn sẽ viết ở phía client khi điều khiển một session Managed Agent, dựa trên các ví dụ SDK hoạt động thực tế.

Các đoạn mã ví dụ là TypeScript — các ngôn ngữ khác theo cùng cấu trúc; xem `{lang}/managed-agents/README.md` (cURL và C#: `curl/managed-agents.md`) để biết phần tương đương.

---

## 1. Kết nối lại stream không mất dữ liệu (lossless)

**Vấn đề:** SSE không có khả năng phát lại (replay). Nếu kết nối bị rớt giữa chừng session, việc kết nối lại một cách ngây thơ sẽ mở lại stream từ "bây giờ" và bạn sẽ âm thầm bỏ lỡ mọi event đã phát sinh trong khoảng thời gian đó.

**Giải pháp:** khi kết nối lại, hãy lấy toàn bộ lịch sử event qua `events.list()` *trước khi* tiêu thụ live stream, và loại trùng (dedupe) theo event ID khi live stream bắt kịp.

```ts
const seenEventIds = new Set<string>()
const stream = await client.beta.sessions.events.stream(session.id)

// Stream giờ đã mở và đang buffer phía server. Đọc lịch sử trước.
for await (const event of client.beta.sessions.events.list(session.id)) {
  seenEventIds.add(event.id)
  handle(event)
}

// Theo dõi live stream. Dedupe chỉ gate hàm handle() — các kiểm tra terminal phải chạy
// ngay cả với các event đã thấy rồi, nếu không một event terminal đã có trong response
// lịch sử sẽ bị bỏ qua bởi `continue` và vòng lặp sẽ không bao giờ thoát.
for await (const event of stream) {
  if (!seenEventIds.has(event.id)) {
    seenEventIds.add(event.id)
    handle(event)
  }
  if (event.type === 'session.status_terminated') break
  if (event.type === 'session.status_idle' && event.stop_reason.type !== 'requires_action') break
}
```

---

## 2. `processed_at` — đã đưa vào hàng đợi vs đã xử lý

Mọi event trên stream đều mang `processed_at` (ISO 8601). Đối với các event do client gửi (`user.message`, `user.interrupt`, `user.tool_confirmation`, `user.custom_tool_result`), nó là `null` khi event đã được đưa vào hàng đợi nhưng agent chưa xử lý, và được điền giá trị khi agent đã xử lý xong. Cùng một event xuất hiện trên stream hai lần — một lần với `processed_at: null`, một lần với timestamp.

```ts
for await (const event of stream) {
  if (event.type === 'user.message') {
    if (event.processed_at == null) onQueued(event.id)
    else onProcessed(event.id, event.processed_at)
  }
}
```

Dùng cái này để điều khiển trạng thái UI pending → đã xác nhận (acknowledged) cho bất cứ thứ gì bạn gửi. Cách bạn ánh xạ một message được render lạc quan (optimistic) cục bộ với `event.id` do server gán tùy thuộc vào ứng dụng (thường qua giá trị trả về của `events.send()` hoặc thứ tự FIFO).

---

## 3. Ngắt (interrupt) một session đang chạy

Gửi `user.interrupt` như một event bình thường. Session tiếp tục chạy cho đến khi đạt tới một ranh giới an toàn, sau đó chuyển sang idle.

```ts
await client.beta.sessions.events.send(session.id, {
  events: [{ type: 'user.interrupt' }],
})

// Rút cạn (drain) cho đến khi session thực sự hoàn tất — xem Khuôn mẫu 5 để biết cổng chặn (gate) đầy đủ.
for await (const event of stream) {
  if (event.type === 'session.status_terminated') break
  if (
    event.type === 'session.status_idle' &&
    event.stop_reason.type !== 'requires_action'
  ) break
}
```

Tham khảo: `interrupt.ts` — gửi interrupt ngay khi thấy `span.model_request_start`, drain đến idle, sau đó xác minh qua `sessions.retrieve()`.

---

## 4. Vòng gửi-nhận `tool_confirmation`

Khi agent có `permission_policy: { type: 'always_ask' }`, bất kỳ lệnh gọi nào đến tool đó sẽ kích hoạt một event `agent.tool_use` với `evaluated_permission === 'ask'` và session sẽ chuyển sang idle chờ quyết định. Phản hồi bằng `user.tool_confirmation`.

```ts
for await (const event of stream) {
  if (event.type === 'agent.tool_use' && event.evaluated_permission === 'ask') {
    await client.beta.sessions.events.send(session.id, {
      events: [{
        type: 'user.tool_confirmation',
        tool_use_id: event.id,         // không phải ID toolu_ — dùng event.id
        result: 'allow',               // hoặc 'deny'
        // deny_message: '...',        // tùy chọn, chỉ dùng với result: 'deny'
      }],
    })
  }
}
```

Các điểm cần lưu ý:
- `tool_use_id` là `event.id` (thường là `sevt_...`), **không phải** một ID `toolu_...`.
- `result` là `'allow' | 'deny'`. Dùng `deny_message` để cho model biết *lý do* bạn từ chối — nó sẽ được đưa trở lại cho agent.
- Nhiều tool đang chờ: phản hồi một lần cho mỗi event `agent.tool_use` có `evaluated_permission === 'ask'`.

Tham khảo: `tool-permissions.ts`.

---

## 5. Cổng chặn idle chính xác

Đừng dừng (break) chỉ dựa trên `session.status_idle`. Session có thể chuyển sang idle tạm thời — ví dụ giữa các lượt thực thi tool song song, trong khi chờ `user.tool_confirmation`, hoặc trong khi chờ `user.custom_tool_result`. Hãy dừng khi idle với một `stop_reason` cuối cùng (terminal), hoặc khi có `session.status_terminated`.

```ts
for await (const event of stream) {
  handle(event)
  if (event.type === 'session.status_terminated') break
  if (event.type === 'session.status_idle') {
    if (event.stop_reason.type === 'requires_action') continue // đang chờ bạn — hãy xử lý
    break // end_turn hoặc retries_exhausted — cả hai đều là terminal
  }
}
```

Các giá trị `stop_reason.type` trên `session.status_idle`:
- `requires_action` — agent đang chờ một event từ phía client (tool confirmation, custom tool result). Hãy xử lý, đừng dừng.
- `retries_exhausted` — thất bại cuối cùng (terminal). Dừng, sau đó kiểm tra `sessions.retrieve()` để biết trạng thái lỗi.
- `end_turn` — hoàn tất bình thường.

---

## 6. Cuộc đua ghi trạng thái sau-idle (post-idle status-write race)

SSE stream phát ra `session.status_idle` hơi sớm một chút trước khi trạng thái có thể truy vấn (queryable) của session phản ánh điều đó. Các client dừng khi thấy idle và ngay lập tức gọi `sessions.delete()` hoặc `sessions.archive()` sẽ thỉnh thoảng gặp lỗi 400 với thông báo "cannot delete/archive while running."

Hãy poll trước khi dọn dẹp (cleanup):

```ts
let s
for (let i = 0; i < 10; i++) {
  s = await client.beta.sessions.retrieve(session.id)
  if (s.status !== 'running') break
  await new Promise(r => setTimeout(r, 200))
}
if (s?.status !== 'running') {
  await client.beta.sessions.archive(session.id)
} // else: vẫn đang chạy sau 2 giây — đừng archive, hãy để nó ổn định hoặc leo thang xử lý
```

---

## 7. Stream trước, gửi sau

Luôn mở stream **trước khi** gửi event kickoff. Nếu không, agent có thể xử lý event và phát ra các event đầu tiên trước khi consumer của bạn được gắn vào, và bạn sẽ bỏ lỡ chúng.

```ts
const stream = await client.beta.sessions.events.stream(session.id)
await client.beta.sessions.events.send(session.id, {
  events: [{ type: 'user.message', content: [{ type: 'text', text: 'Hello' }] }],
})
for await (const event of stream) { /* ... */ }
```

Cấu trúc `Promise.all([stream, send])` cũng hoạt động, nhưng stream-trước đơn giản hơn và có cùng hiệu ứng — stream bắt đầu buffer ngay khi nó được mở.

---

## 8. Các cạm bẫy khi mount file

**Resource đã mount có `file_id` khác với file bạn đã upload.** Việc tạo session tạo ra một bản sao có phạm vi (scope) theo session.

```ts
const uploaded = await client.beta.files.upload({ file })
// uploaded.id         → file gốc
const session = await client.beta.sessions.create({
  /* ... */
  resources: [{ type: 'file', file_id: uploaded.id, mount_path: '/workspace/data.csv' }],
})
// session.resources[0].file_id !== uploaded.id  ← ID khác nhau
```

Xóa file gốc qua `files.delete(uploaded.id)`; bản sao có phạm vi session sẽ được thu dọn rác (garbage-collected) cùng với session. `mount_path` phải là đường dẫn tuyệt đối — xem `shared/managed-agents-environments.md`.

---

## 9. Secret cho các API và CLI không phải MCP — giữ chúng ở phía host qua custom tool

**Vấn đề:** bạn muốn agent gọi một API bên thứ ba hoặc chạy một CLI cần một secret (API key, token, credential service-account), nhưng bạn không thể hoặc không muốn giao secret đó cho một vault.

**Kiểm tra trước tiên:** đối với các cloud environment, giải pháp chính thức bây giờ là một credential vault `environment_variable` — shell của agent thấy một placeholder không rõ nghĩa (opaque) và secret thật được thay thế tại điểm egress. Xem `shared/managed-agents-tools.md` → Vaults. Chỉ dùng khuôn mẫu này thay thế khi giải pháp đó không phù hợp: **sandbox tự host** (credential dạng env-var chưa được hỗ trợ ở đó), các client từ chối placeholder do kiểm tra định dạng cục bộ (local format validation), các secret không bao giờ được phép rời khỏi hạ tầng của bạn, hoặc các lệnh gọi cần binary phía host.

**Giải pháp:** chuyển lệnh gọi có xác thực sang phía bạn. Khai báo một custom tool trên agent; khi agent phát ra `agent.custom_tool_use`, orchestrator của bạn (tiến trình đang đọc SSE stream) sẽ thực thi lệnh gọi bằng credential của chính nó và phản hồi bằng `user.custom_tool_result`. Container không bao giờ thấy key đó.

```ts
// Agent template: khai báo tool, không có credential
tools: [{ type: 'custom', name: 'linear_graphql', input_schema: { /* query, vars */ } }]

// Orchestrator: xử lý lệnh gọi bằng credential phía host
for await (const event of stream) {
  if (event.type === 'agent.custom_tool_use' && event.name === 'linear_graphql') {
    const result = await linear.request(event.input.query, event.input.vars) // key của host
    await client.beta.sessions.events.send(session.id, {
      events: [{ type: 'user.custom_tool_result', tool_use_id: event.id, result }],
    })
  }
}
```

Cấu trúc tương tự hoạt động cho CLI `gh`, script eval cục bộ, hoặc bất cứ thứ gì khác cần auth hoặc binary phía host.

**Lưu ý bảo mật:** cách này không phơi bày một endpoint công khai. `agent.custom_tool_use` đến qua SSE stream mà orchestrator của bạn đã mở sẵn bằng API key Anthropic của bạn, và `user.custom_tool_result` được gửi trở lại qua `events.send()` dưới cùng key đó. Orchestrator của bạn là một client, không phải một server — không có gì không được xác thực đang lắng nghe cả.

**Đừng nhúng API key vào system prompt hoặc user message như một giải pháp tạm.** Prompt và message được lưu trong lịch sử event của session, được trả về bởi `events.list()`, và được đưa vào các bản tóm tắt nén (compaction summaries) — một secret đặt ở đó sẽ được lưu trữ bền vững và có thể đọc được qua API trong suốt vòng đời của session.
