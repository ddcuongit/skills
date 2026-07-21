# Managed Agents — Core Concepts

## Architecture

Managed Agents is built around four core concepts:

| Concept | Endpoint | What it is |
|---|---|---|
| **Agent** | `/v1/agents` | A persisted, versioned object defining the agent's capabilities and persona: model, system prompt, tools, MCP servers, skills. **Must be created before starting a session.** See the Agents section below. |
| **Session** | `/v1/sessions` | A stateful interaction with an agent. References a pre-created agent by ID + an environment + initial instructions. Produces an event stream. |
| **Environment** | `/v1/environments` | A template defining the configuration for container provisioning. |
| **Container** | N/A | An isolated compute instance where the agent's **tools** execute (bash, file ops, code). The agent loop does not run here — it runs on Anthropic's orchestration layer and acts on the container via tool calls. |

```
                       ┌─────────────────────────────────────┐
                       │  Anthropic orchestration layer      │
Agent (config) ───────▶│  (agent loop: Claude + tool calls)  │
                       └──────────────┬──────────────────────┘
                                      │ tool calls
                                      ▼
Environment (template) ──▶ Container (tool execution workspace)
                                 │
                         Session ─┤
                                 ├── Resources (files, repos, memory stores — attached at startup)
                                 ├── Vault IDs (MCP credential references)
                                 └── Conversation (event stream in/out)
```

> **Agent creation is a prerequisite.** Sessions reference a pre-created agent by ID — `model`/`system`/`tools` live on the agent object, never on the session. Every flow starts with `POST /v1/agents`.

---

## Session Lifecycle

```
rescheduling → running ↔ idle → terminated
```

| Status         | Description                                                        |
| -------------- | ------------------------------------------------------------------ |
| `idle` | Agent has finished the current task, and is awaiting input. It's either waiting for input to continue working via a `user.message` or blocked awaiting a `user.custom_tool_result` or `user.tool_confirmation`. The `stop_reason` attached contains more information about why the Agent has stopped working. |
| `running` | Session has starting running, and the Agent is actively doing work. |
| `rescheduling` | Session is (re)scheduling after a retryable error has occurred, ready to be picked up by the orchestration system. |
| `terminated` | Session has terminated, entering an irreversible and unusable state.  |

- Events can be sent when the session is `running` or `idle`. Messages are queued and processed in order.
- The agent transitions `idle → running` when it receives a new event, then back to `idle` when done.
- Errors surface as `session.error` events in the stream, not as a status value.

Every session has a live trace view in the Anthropic Console at `https://platform.claude.com/workspaces/default/sessions/{session_id}`. Print this URL immediately after creating a session so the user can watch tool calls and messages stream in real time. The `default` workspace segment auto-resolves to the session's actual workspace on load, so you don't need the workspace id.

### Built-in session features

- **Context compaction** — if you approach max context, the API automatically condenses session history to keep the interaction going
- **Prompt caching** — historical repeated tokens are cached, reducing processing time and cost
- **Extended thinking** — on by default, returned as `agent.thinking` events

### Session operations

| Operation | Notes |
|---|---|
| List / fetch | Paginated list or single resource by ID |
| Update | Only `title` is updatable |
| Archive | Session becomes **read-only**. Not reversible. |
| Delete | Permanently deletes session, event history, container, and checkpoints. |

These are ops/inspection calls — typically made from a terminal, not application code. From the shell (see `shared/anthropic-cli.md`):

```sh
ant beta:sessions list --transform '{id,title,status,created_at}' --format jsonl
ant beta:sessions retrieve --session-id "$SID"
ant beta:sessions:events stream --session-id "$SID"   # watch events live
ant beta:sessions archive  --session-id "$SID"
ant beta:sessions delete   --session-id "$SID"
```

---

## Sessions

A session is a running agent instance inside an environment.

### Session Object

Key fields returned by the API:

| Field           | Type     | Description                                         |
| --------------- | -------- | --------------------------------------------------- |
| `type` | string | Always `"session"` |
| `id` | string | Unique session ID |
| `title` | string | Human-readable title |
| `status` | string | `idle`, `running`, `rescheduling`, `terminated` |
| `created_at` | string | ISO 8601 timestamp |
| `updated_at` | string | ISO 8601 timestamp |
| `archived_at` | string | ISO 8601 timestamp (nullable) |
| `environment_id` | string | Environment ID |
| `agent` | object | Agent configuration |
| `resources` | array | Attached files, repos, and memory stores |
| `metadata` | object | User-provided key-value pairs (max 8 keys) |
| `usage` | object | Token usage statistics |

### Creating a session

**A session is meaningless without an agent.** Sessions reference a pre-created agent by ID. Create the agent first via `agents.create()`, then reference it:

```ts
// 1. Create the agent (reusable, versioned)
const agent = await client.beta.agents.create(
  {
    name: "Coding Assistant",
    model: "claude-opus-4-8",
    system: "You are a helpful coding agent.",
    tools: [{ type: "agent_toolset_20260401"}],
  },
);

// 2. Start a session that references it
const session = await client.beta.sessions.create(
  {
    agent: agent.id,  // string shorthand → latest version. Or: { type: "agent", id: agent.id, version: agent.version }
    environment_id: environmentId,
    title: "Hello World Session",
  },
);
```

> 💡 **Watch it live in Console.** While developing, print a link so you can click through to the session UI instead of parsing the event stream: `https://platform.claude.com/workspaces/default/sessions/{session.id}`. The `default` workspace segment auto-resolves to the session's actual workspace on load, so you don't need to know the workspace id. Include this `print`/`console.log` in code you generate for users who are iterating locally.

**Session creation parameters:**

| Field           | Type     | Required | Description                                    |
| --------------- | -------- | -------- | ---------------------------------------------- |
| `agent`         | string or object | **Yes** | Three forms: string shorthand `"agent_abc123"` (latest version); pinned `{type: "agent", id, version}`; or `{type: "agent_with_overrides", id, version?, ...}` to override `model`/`system`/`tools`/`mcp_servers`/`skills` for this session only — see § Override agent configuration for a session |
| `environment_id`| string   | **Yes**  | Environment ID                                 |
| `title`         | string   | No       | Human-readable name (appears in logs/dashboards) |
| `resources`     | array    | No       | Files, GitHub repos, or memory stores, attached to the container at startup. Memory stores are session-create-only (not addable via `resources.add()`). |
| `vault_ids`     | array    | No       | Vault IDs (`vlt_*`) — MCP credentials with auto-refresh + `environment_variable` secrets substituted at egress. See `shared/managed-agents-tools.md` → Vaults. |
| `metadata`      | object   | No       | User-provided key-value pairs                  |

**Agent configuration fields** (passed to `agents.create()`, not `sessions.create()`):

| Field         | Type     | Required | Description                                    |
| ------------- | -------- | -------- | ---------------------------------------------- |
| `name`        | string   | **Yes**  | Human-readable name (1-256 chars)              |
| `model`       | string or object | **Yes** | Claude model ID (bare string, or `{id, speed}` object). All Claude 4.5+ models supported. |
| `system`      | string   | No       | System prompt — defines the agent's behavior (up to 100K chars) |
| `tools`       | array    | No       | Encompasses three kinds: (1) pre-built Claude Agent tools (`agent_toolset_20260401`), (2) MCP tools (`mcp_toolset`), and (3) custom client-side tools. Max 128. |
| `mcp_servers` | array    | No       | MCP server connections — standardized third-party capabilities (e.g. GitHub, Asana). Max 20, unique names. See `shared/managed-agents-tools.md` → MCP Servers. |
| `skills`      | array    | No       | Customized "best-practices" context with progressive disclosure. Max 20. See `shared/managed-agents-tools.md` → Skills. |
| `description` | string   | No       | Description of the agent (up to 2048 chars)    |
| `multiagent`  | object   | No       | `{type: "coordinator", agents: [...]}` — roster this agent may delegate to. See `shared/managed-agents-multiagent.md`. |
| `metadata`    | object   | No       | Arbitrary key-value pairs (max 16, keys ≤64 chars, values ≤512 chars) |

---

## Agents

**This is where every Managed Agents flow begins.** The agent object is a persisted, versioned configuration — you create it once, then reference it by ID every time you start a session. No agent → no session.

### Agent Object

The API is **flat** — `model`, `system`, `tools` etc. are top-level fields, not wrapped in an `agent:{}` sub-object.

| Field              | Type     | Required | Description                                        |
| ------------------ | -------- | -------- | -------------------------------------------------- |
| `name`             | string   | Yes      | Human-readable name                                |
| `model`            | string   | Yes      | Claude model ID                                    |
| `system`           | string   | No       | System prompt                                      |
| `tools`            | array    | No       | Agent toolset / MCP toolset / custom tools         |
| `mcp_servers`      | array    | No       | MCP server connections                             |
| `skills`           | array    | No       | Skill references (max 20)                          |
| `description`      | string   | No       | Description of the agent                           |
| `multiagent`       | object   | No       | Coordinator roster — see `shared/managed-agents-multiagent.md` |
| `metadata`         | object   | No       | Arbitrary key-value pairs                          |

### Lifecycle: create once, run many, update in place

The agent is a **persistent resource**, not a per-run parameter. The intended pattern:

```
┌─ setup (once) ─────────┐     ┌─ runtime (every invocation) ─┐
│ agents.create()        │     │ sessions.create(             │
│   → store agent_id     │ ──→ │   agent={type:..., id: ID}   │
│     in config/env/db   │     │ )                            │
└────────────────────────┘     └──────────────────────────────┘
```

**Anti-pattern:** calling `agents.create()` at the top of every script run. This accumulates orphaned agent objects, pays create latency on every invocation, and defeats the versioning model. If you see `agents.create()` in a function that's called per-request or per-cron-tick, that's wrong — hoist it to one-time setup and persist the ID.

> **Recommended — define agents and environments as YAML + apply via the `ant` CLI.** The split is **CLI for the control plane, SDK for the data plane**: agents and environments are relatively static resources you manage with `ant` (version-controlled YAML, applied from CI); sessions are dynamic and driven by your application through the SDK. See `shared/anthropic-cli.md` → *Version-controlled Managed Agents resources* for the `ant beta:agents create < agent.yaml` / `update --version N` flow. The SDK `agents.create()` call shown elsewhere in this doc is the in-code equivalent — use it when you need to provision programmatically, but prefer the YAML flow for anything a human maintains.

### Versioning

Each `POST /v1/agents/{id}` (update) creates a new immutable version (numeric timestamp, e.g. `1772585501101368014`). The agent's history is append-only — you can't edit a past version.

**Why version:**
- **Reproducibility** — pin a session to a known-good config: `{type: "agent", id, version: 3}`
- **Safe iteration** — update the agent without breaking sessions already running on the old version
- **Rollback** — if a new system prompt regresses, pin new sessions back to the prior version while you debug

**`version` is optional.** Omit it (or use the string shorthand `agent="agent_abc123"`) to get the latest version at session-creation time. Pass it explicitly (`{type: "agent", id, version: N}`) to pin for reproducibility.

**Getting the version to pin:** `agents.create()` and `agents.update()` both return `version` in the response. Store it alongside `agent_id`. To fetch the current latest for an existing agent: `GET /v1/agents/{id}` → `.version`.

**When to update vs create new:** Update (`POST /v1/agents/{id}`) when it's conceptually the same agent with tweaked behavior (better prompt, extra tool). Create a new agent when it's a different persona/purpose. Rule of thumb: if you'd give it the same `name`, update.

### Agent Endpoints

| Operation        | Method   | Path                                  |
| ---------------- | -------- | ------------------------------------- |
| Create           | `POST`   | `/v1/agents`                          |
| List             | `GET`    | `/v1/agents`                          |
| Get              | `GET`    | `/v1/agents/{id}`                     |
| Update           | `POST`   | `/v1/agents/{id}`                     |
| Archive          | `POST`   | `/v1/agents/{id}/archive`             |

> ⚠️ **Archive is permanent.** Archiving makes the agent read-only: existing sessions continue to run, but **new sessions cannot reference it**, and there is no unarchive. Since agents have no `delete`, this is the terminal lifecycle state. Never archive a production agent as routine cleanup — confirm with the user first.

### Using an Agent in a Session

Reference the agent by string ID (latest version) or by object with an explicit version:

```python
# String shorthand — uses the agent's latest version
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment_id,
)

# Or pin to a specific version (int)
session = client.beta.sessions.create(
    agent={"type": "agent", "id": agent.id, "version": agent.version},
    environment_id=environment_id,
)
```

### Override agent configuration for a session

The third `agent` form, `agent_with_overrides`, replaces parts of the agent's configuration for **a single session** — try a different model or grant an extra tool without versioning the agent. Pass `id` (and optionally `version`; omitted = latest, same default as the other two forms) plus any of `model`, `system`, `tools`, `mcp_servers`, `skills`:

```python
session = client.beta.sessions.create(
    agent={
        "type": "agent_with_overrides",
        "id": agent.id,
        "model": "claude-opus-4-8",   # replace the agent's model for this session
        "system": None,           # clear the system prompt for this session
    },
    environment_id=environment_id,
)
```

Each overridable field follows tri-state rules:
- **Omit** → the session inherits the value from the referenced agent version.
- **`null` (or `[]` for list fields)** → the session runs with that field cleared. Applies in full to `system`, `mcp_servers`, `skills`. Two exceptions: `model` is never clearable (`model: null` → 400 `agent_model_required`); clearing `tools` returns 400 when the session's effective `skills` is non-empty (skills require the `read` tool), otherwise `tools: null` / `tools: []` clears.
- **A value** → replaces the agent's value **in full**. Overrides never merge — a `tools` override must list every tool the session should have.

Overrides are session-local: they do **not** modify the agent resource or create a new agent version. The response's `agent` object reflects the post-override configuration, while its `id` and `version` still identify the base agent — so you can trace a session back to its base. In multiagent sessions, overrides apply to the coordinator and its `{type: "self"}` copies; roster agents referenced by ID always use their own as-created configuration (see `shared/managed-agents-multiagent.md`).

### Updating the agent configuration mid-session

`sessions.update()` can change `agent.tools`, `agent.mcp_servers` (including permission policies), and `vault_ids` on an **existing** session. This is a **session-local override** — it does not create a new agent version and does not propagate back to the agent object. The provided arrays are **full replacements**; to append one tool, `GET` the session, modify, and `POST` back. The session must be `idle` — interrupt first if running.

Only `tools` and `mcp_servers` can change after a session is created — to run with a `model`, `system`, or `skills` other than the agent's values, use `agent_with_overrides` at create time (above). The agent's configured `system` field is fixed for the session's lifetime; you can still **replace the effective system prompt between turns** by sending a `system.message` event (see `shared/managed-agents-events.md` § Updating the system prompt mid-session).

```python
client.beta.sessions.update(
    session.id,
    agent={
        "tools": [
            {"type": "agent_toolset_20260401"},
            {"type": "mcp_toolset", "mcp_server_name": "linear"},
        ],
        "mcp_servers": [{"type": "url", "name": "linear", "url": "https://mcp.linear.app/sse"}],
    },
    vault_ids=["vlt_..."],
)
```

---

## Bản dịch tiếng Việt

# Managed Agents — Khái niệm cốt lõi

## Kiến trúc

Managed Agents được xây dựng xoay quanh bốn khái niệm cốt lõi:

| Khái niệm | Endpoint | Đây là gì |
|---|---|---|
| **Agent** | `/v1/agents` | Một object đã được lưu trữ (persisted), có versioning, định nghĩa năng lực và persona của agent: model, system prompt, tools, MCP servers, skills. **Phải được tạo trước khi bắt đầu một session.** Xem phần Agents bên dưới. |
| **Session** | `/v1/sessions` | Một tương tác có trạng thái (stateful) với một agent. Tham chiếu đến một agent đã được tạo trước đó bằng ID + một environment + hướng dẫn khởi tạo (initial instructions). Tạo ra một event stream. |
| **Environment** | `/v1/environments` | Một template định nghĩa cấu hình để cấp phát (provisioning) container. |
| **Container** | N/A | Một compute instance biệt lập nơi **tools** của agent thực thi (bash, thao tác file, code). Vòng lặp agent (agent loop) không chạy ở đây — nó chạy trên lớp orchestration của Anthropic và tác động lên container thông qua các tool call. |

```
                       ┌─────────────────────────────────────┐
                       │  Anthropic orchestration layer      │
Agent (config) ───────▶│  (agent loop: Claude + tool calls)  │
                       └──────────────┬──────────────────────┘
                                      │ tool calls
                                      ▼
Environment (template) ──▶ Container (tool execution workspace)
                                 │
                         Session ─┤
                                 ├── Resources (files, repos, memory stores — attached at startup)
                                 ├── Vault IDs (MCP credential references)
                                 └── Conversation (event stream in/out)
```

> **Việc tạo Agent là điều kiện tiên quyết.** Session tham chiếu đến một agent đã được tạo trước đó bằng ID — `model`/`system`/`tools` nằm trên agent object, không bao giờ nằm trên session. Mọi luồng (flow) đều bắt đầu bằng `POST /v1/agents`.

---

## Vòng đời Session (Session Lifecycle)

```
rescheduling → running ↔ idle → terminated
```

| Trạng thái | Mô tả |
| -------------- | ------------------------------------------------------------------ |
| `idle` | Agent đã hoàn thành tác vụ hiện tại, và đang chờ input. Nó đang chờ input để tiếp tục làm việc thông qua một `user.message`, hoặc đang bị chặn (blocked) chờ một `user.custom_tool_result` hoặc `user.tool_confirmation`. `stop_reason` đi kèm chứa thêm thông tin về lý do Agent đã dừng làm việc. |
| `running` | Session đã bắt đầu chạy, và Agent đang thực sự làm việc. |
| `rescheduling` | Session đang được (re)schedule sau khi xảy ra một lỗi có thể retry, sẵn sàng được hệ thống orchestration tiếp nhận lại. |
| `terminated` | Session đã kết thúc, chuyển sang trạng thái không thể đảo ngược và không thể sử dụng. |

- Event có thể được gửi khi session đang ở trạng thái `running` hoặc `idle`. Các message được xếp hàng đợi (queued) và xử lý theo thứ tự.
- Agent chuyển trạng thái `idle → running` khi nhận được một event mới, sau đó quay lại `idle` khi hoàn thành.
- Lỗi xuất hiện dưới dạng các event `session.error` trong stream, không phải dưới dạng một giá trị status.

Mỗi session đều có một giao diện xem trace (trace view) trực tiếp trong Anthropic Console tại `https://platform.claude.com/workspaces/default/sessions/{session_id}`. Hãy in URL này ngay sau khi tạo session để người dùng có thể theo dõi các tool call và message diễn ra theo thời gian thực. Phần `default` trong workspace segment sẽ tự động phân giải (auto-resolve) về workspace thực tế của session khi tải trang, nên bạn không cần biết workspace id.

### Các tính năng session được tích hợp sẵn (Built-in session features)

- **Context compaction (nén ngữ cảnh)** — nếu bạn tiến gần đến giới hạn context tối đa, API sẽ tự động cô đọng (condense) lịch sử session để duy trì tương tác
- **Prompt caching (cache prompt)** — các token lặp lại trong lịch sử được cache, giúp giảm thời gian xử lý và chi phí
- **Extended thinking (suy luận mở rộng)** — bật mặc định, được trả về dưới dạng các event `agent.thinking`

### Các thao tác trên Session (Session operations)

| Thao tác | Ghi chú |
|---|---|
| List / fetch | Danh sách có phân trang (paginated) hoặc lấy một resource đơn lẻ theo ID |
| Update | Chỉ `title` là có thể cập nhật |
| Archive | Session trở thành **chỉ đọc (read-only)**. Không thể hoàn tác. |
| Delete | Xóa vĩnh viễn session, lịch sử event, container, và các checkpoint. |

Đây là các lệnh vận hành/kiểm tra (ops/inspection) — thường được gọi từ terminal, không phải từ application code. Từ shell (xem `shared/anthropic-cli.md`):

```sh
ant beta:sessions list --transform '{id,title,status,created_at}' --format jsonl
ant beta:sessions retrieve --session-id "$SID"
ant beta:sessions:events stream --session-id "$SID"   # watch events live
ant beta:sessions archive  --session-id "$SID"
ant beta:sessions delete   --session-id "$SID"
```

---

## Sessions

Một session là một instance agent đang chạy bên trong một environment.

### Session Object

Các field quan trọng được API trả về:

| Field | Kiểu | Mô tả |
| --------------- | -------- | --------------------------------------------------- |
| `type` | string | Luôn là `"session"` |
| `id` | string | ID session duy nhất |
| `title` | string | Tiêu đề dễ đọc |
| `status` | string | `idle`, `running`, `rescheduling`, `terminated` |
| `created_at` | string | Timestamp theo chuẩn ISO 8601 |
| `updated_at` | string | Timestamp theo chuẩn ISO 8601 |
| `archived_at` | string | Timestamp theo chuẩn ISO 8601 (có thể null) |
| `environment_id` | string | Environment ID |
| `agent` | object | Cấu hình agent |
| `resources` | array | Các file, repo, và memory store đã được đính kèm |
| `metadata` | object | Các cặp key-value do người dùng cung cấp (tối đa 8 key) |
| `usage` | object | Thống kê sử dụng token |

### Tạo một session

**Một session sẽ vô nghĩa nếu không có agent.** Session tham chiếu đến một agent đã được tạo trước đó bằng ID. Hãy tạo agent trước bằng `agents.create()`, sau đó tham chiếu đến nó:

```ts
// 1. Create the agent (reusable, versioned)
const agent = await client.beta.agents.create(
  {
    name: "Coding Assistant",
    model: "claude-opus-4-8",
    system: "You are a helpful coding agent.",
    tools: [{ type: "agent_toolset_20260401"}],
  },
);

// 2. Start a session that references it
const session = await client.beta.sessions.create(
  {
    agent: agent.id,  // string shorthand → latest version. Or: { type: "agent", id: agent.id, version: agent.version }
    environment_id: environmentId,
    title: "Hello World Session",
  },
);
```

> 💡 **Theo dõi trực tiếp trong Console.** Trong quá trình phát triển, hãy in ra một link để bạn có thể click vào xem giao diện session thay vì phải phân tích event stream: `https://platform.claude.com/workspaces/default/sessions/{session.id}`. Phần `default` trong workspace segment sẽ tự động phân giải về workspace thực tế của session khi tải trang, nên bạn không cần biết workspace id. Hãy đưa lệnh `print`/`console.log` này vào trong code bạn tạo ra cho những người dùng đang phát triển cục bộ (local).

**Các tham số tạo session:**

| Field | Kiểu | Bắt buộc | Mô tả |
| --------------- | -------- | -------- | ---------------------------------------------- |
| `agent` | string hoặc object | **Có** | Ba dạng: rút gọn dạng string `"agent_abc123"` (phiên bản mới nhất); cố định phiên bản (pinned) `{type: "agent", id, version}`; hoặc `{type: "agent_with_overrides", id, version?, ...}` để ghi đè `model`/`system`/`tools`/`mcp_servers`/`skills` chỉ cho session này — xem § Ghi đè cấu hình agent cho một session |
| `environment_id`| string | **Có** | Environment ID |
| `title` | string | Không | Tên dễ đọc (xuất hiện trong log/dashboard) |
| `resources` | array | Không | Các file, repo GitHub, hoặc memory store, được đính kèm vào container khi khởi tạo. Memory store chỉ có thể được thiết lập lúc tạo session (session-create-only) (không thể thêm qua `resources.add()`). |
| `vault_ids` | array | Không | Vault ID (`vlt_*`) — thông tin xác thực (credentials) MCP với tự động làm mới (auto-refresh) + các secret dạng `environment_variable` được thay thế tại điểm ra (egress). Xem `shared/managed-agents-tools.md` → Vaults. |
| `metadata` | object | Không | Các cặp key-value do người dùng cung cấp |

**Các field cấu hình Agent** (truyền vào `agents.create()`, không phải `sessions.create()`):

| Field | Kiểu | Bắt buộc | Mô tả |
| ------------- | -------- | -------- | ---------------------------------------------- |
| `name` | string | **Có** | Tên dễ đọc (1-256 ký tự) |
| `model` | string hoặc object | **Có** | Claude model ID (chuỗi thuần, hoặc object `{id, speed}`). Hỗ trợ tất cả model Claude 4.5+. |
| `system` | string | Không | System prompt — định nghĩa hành vi của agent (tối đa 100K ký tự) |
| `tools` | array | Không | Bao gồm ba loại: (1) các Claude Agent tool dựng sẵn (`agent_toolset_20260401`), (2) MCP tools (`mcp_toolset`), và (3) custom tool phía client. Tối đa 128. |
| `mcp_servers` | array | Không | Các kết nối MCP server — năng lực chuẩn hóa từ bên thứ ba (ví dụ: GitHub, Asana). Tối đa 20, tên phải duy nhất. Xem `shared/managed-agents-tools.md` → MCP Servers. |
| `skills` | array | Không | Ngữ cảnh "best-practices" tùy chỉnh với progressive disclosure (tiết lộ dần thông tin). Tối đa 20. Xem `shared/managed-agents-tools.md` → Skills. |
| `description` | string | Không | Mô tả về agent (tối đa 2048 ký tự) |
| `multiagent` | object | Không | `{type: "coordinator", agents: [...]}` — danh sách (roster) agent mà agent này có thể ủy quyền (delegate) công việc. Xem `shared/managed-agents-multiagent.md`. |
| `metadata` | object | Không | Các cặp key-value tùy ý (tối đa 16, key ≤64 ký tự, value ≤512 ký tự) |

---

## Agents

**Đây là nơi mọi luồng Managed Agents bắt đầu.** Agent object là một cấu hình đã được lưu trữ, có versioning — bạn tạo nó một lần, sau đó tham chiếu đến nó bằng ID mỗi khi bắt đầu một session. Không có agent → không có session.

### Agent Object

API có cấu trúc **phẳng (flat)** — `model`, `system`, `tools` v.v. là các field ở cấp cao nhất (top-level), không được bọc trong một sub-object `agent:{}`.

| Field | Kiểu | Bắt buộc | Mô tả |
| ------------------ | -------- | -------- | -------------------------------------------------- |
| `name` | string | Có | Tên dễ đọc |
| `model` | string | Có | Claude model ID |
| `system` | string | Không | System prompt |
| `tools` | array | Không | Agent toolset / MCP toolset / custom tools |
| `mcp_servers` | array | Không | Các kết nối MCP server |
| `skills` | array | Không | Các tham chiếu skill (tối đa 20) |
| `description` | string | Không | Mô tả về agent |
| `multiagent` | object | Không | Danh sách coordinator — xem `shared/managed-agents-multiagent.md` |
| `metadata` | object | Không | Các cặp key-value tùy ý |

### Vòng đời: tạo một lần, chạy nhiều lần, cập nhật tại chỗ (create once, run many, update in place)

Agent là một **tài nguyên bền vững (persistent resource)**, không phải một tham số cho từng lần chạy. Mô hình dự kiến:

```
┌─ setup (once) ─────────┐     ┌─ runtime (every invocation) ─┐
│ agents.create()        │     │ sessions.create(             │
│   → store agent_id     │ ──→ │   agent={type:..., id: ID}   │
│     in config/env/db   │     │ )                            │
└────────────────────────┘     └──────────────────────────────┘
```

**Anti-pattern (mẫu hình nên tránh):** gọi `agents.create()` ở đầu mỗi lần chạy script. Việc này sẽ tích lũy các agent object bị mồ côi (orphaned), phải trả độ trễ (latency) tạo mới ở mỗi lần gọi, và phá vỡ mô hình versioning. Nếu bạn thấy `agents.create()` nằm trong một hàm được gọi theo từng request hoặc từng lần chạy cron, đó là sai — hãy đưa nó ra ngoài (hoist) thành bước setup một lần và lưu lại ID.

> **Khuyến nghị — định nghĩa agent và environment dưới dạng YAML rồi áp dụng qua `ant` CLI.** Sự phân chia ở đây là **CLI cho control plane, SDK cho data plane**: agent và environment là các tài nguyên tương đối tĩnh mà bạn quản lý bằng `ant` (YAML được version-control, áp dụng từ CI); session thì linh động (dynamic) và được ứng dụng của bạn điều khiển thông qua SDK. Xem `shared/anthropic-cli.md` → *Version-controlled Managed Agents resources* để biết luồng `ant beta:agents create < agent.yaml` / `update --version N`. Lệnh SDK `agents.create()` được trình bày ở phần khác trong tài liệu này là tương đương ở dạng code — hãy dùng nó khi bạn cần cấp phát bằng chương trình (programmatically), nhưng ưu tiên luồng YAML cho bất cứ thứ gì do con người bảo trì.

### Quản lý phiên bản (Versioning)

Mỗi lần `POST /v1/agents/{id}` (update) sẽ tạo ra một phiên bản mới bất biến (immutable) (dạng timestamp số, ví dụ `1772585501101368014`). Lịch sử của agent chỉ được thêm vào (append-only) — bạn không thể chỉnh sửa một phiên bản trong quá khứ.

**Vì sao cần versioning:**
- **Khả năng tái lập (Reproducibility)** — cố định (pin) một session vào một cấu hình đã biết là tốt: `{type: "agent", id, version: 3}`
- **Lặp lại an toàn (Safe iteration)** — cập nhật agent mà không làm hỏng các session đang chạy trên phiên bản cũ
- **Rollback** — nếu một system prompt mới bị hồi quy (regress), hãy pin các session mới về phiên bản trước đó trong khi bạn debug

**`version` là tùy chọn (optional).** Bỏ qua nó (hoặc dùng dạng rút gọn string `agent="agent_abc123"`) để lấy phiên bản mới nhất tại thời điểm tạo session. Truyền nó tường minh (`{type: "agent", id, version: N}`) để pin lại nhằm đảm bảo khả năng tái lập.

**Lấy version để pin:** `agents.create()` và `agents.update()` đều trả về `version` trong response. Hãy lưu nó cùng với `agent_id`. Để lấy phiên bản mới nhất hiện tại của một agent đã tồn tại: `GET /v1/agents/{id}` → `.version`.

**Khi nào nên update thay vì tạo mới:** Update (`POST /v1/agents/{id}`) khi về bản chất đây vẫn là cùng một agent nhưng hành vi được điều chỉnh (prompt tốt hơn, thêm tool). Tạo agent mới khi đó là một persona/mục đích khác. Nguyên tắc chung: nếu bạn sẽ đặt cùng một `name`, hãy update.

### Agent Endpoints

| Thao tác | Method | Path |
| ---------------- | -------- | ------------------------------------- |
| Create | `POST` | `/v1/agents` |
| List | `GET` | `/v1/agents` |
| Get | `GET` | `/v1/agents/{id}` |
| Update | `POST` | `/v1/agents/{id}` |
| Archive | `POST` | `/v1/agents/{id}/archive` |

> ⚠️ **Archive là vĩnh viễn.** Archive khiến agent trở thành chỉ đọc (read-only): các session hiện có vẫn tiếp tục chạy, nhưng **session mới không thể tham chiếu đến nó**, và không có thao tác unarchive. Vì agent không có `delete`, đây là trạng thái vòng đời cuối cùng (terminal). Không bao giờ archive một agent production như một thao tác dọn dẹp thường quy — hãy xác nhận với người dùng trước.

### Sử dụng một Agent trong một Session

Tham chiếu đến agent bằng string ID (phiên bản mới nhất) hoặc bằng object với version tường minh:

```python
# String shorthand — uses the agent's latest version
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment_id,
)

# Or pin to a specific version (int)
session = client.beta.sessions.create(
    agent={"type": "agent", "id": agent.id, "version": agent.version},
    environment_id=environment_id,
)
```

### Ghi đè cấu hình agent cho một session (Override agent configuration for a session)

Dạng thứ ba của `agent`, `agent_with_overrides`, thay thế một phần cấu hình của agent chỉ cho **một session duy nhất** — thử một model khác hoặc cấp thêm một tool mà không cần versioning agent. Truyền `id` (và tùy chọn `version`; nếu bỏ qua = phiên bản mới nhất, cùng mặc định như hai dạng còn lại) cùng với bất kỳ field nào trong `model`, `system`, `tools`, `mcp_servers`, `skills`:

```python
session = client.beta.sessions.create(
    agent={
        "type": "agent_with_overrides",
        "id": agent.id,
        "model": "claude-opus-4-8",   # replace the agent's model for this session
        "system": None,           # clear the system prompt for this session
    },
    environment_id=environment_id,
)
```

Mỗi field có thể ghi đè tuân theo quy tắc tam trạng (tri-state):
- **Bỏ qua (Omit)** → session kế thừa giá trị từ phiên bản agent được tham chiếu.
- **`null` (hoặc `[]` đối với field kiểu list)** → session chạy với field đó bị xóa (cleared). Áp dụng đầy đủ cho `system`, `mcp_servers`, `skills`. Có hai ngoại lệ: `model` không bao giờ có thể bị xóa (`model: null` → lỗi 400 `agent_model_required`); việc xóa `tools` sẽ trả về lỗi 400 khi `skills` hiệu lực (effective) của session không rỗng (skills yêu cầu tool `read`), nếu không thì `tools: null` / `tools: []` sẽ xóa được.
- **Một giá trị** → thay thế **toàn bộ** giá trị của agent. Các override không bao giờ được gộp (merge) — một override cho `tools` phải liệt kê đầy đủ mọi tool mà session cần có.

Override chỉ có hiệu lực cục bộ trong session (session-local): chúng **không** sửa đổi resource agent hay tạo ra một phiên bản agent mới. Object `agent` trong response phản ánh cấu hình sau khi override, trong khi `id` và `version` của nó vẫn xác định agent gốc — nhờ đó bạn có thể truy vết một session về agent gốc của nó. Trong các session multiagent, override áp dụng cho coordinator và các bản sao `{type: "self"}` của nó; các agent trong roster được tham chiếu bằng ID luôn dùng đúng cấu hình như lúc chúng được tạo (xem `shared/managed-agents-multiagent.md`).

### Cập nhật cấu hình agent giữa session (Updating the agent configuration mid-session)

`sessions.update()` có thể thay đổi `agent.tools`, `agent.mcp_servers` (bao gồm cả chính sách phân quyền - permission policies), và `vault_ids` trên một session **đã tồn tại**. Đây là một **override cục bộ trong session (session-local override)** — nó không tạo ra một phiên bản agent mới và không lan truyền ngược lại agent object. Các array được cung cấp là **thay thế toàn bộ (full replacements)**; để thêm một tool, hãy `GET` session, chỉnh sửa, rồi `POST` lại. Session phải ở trạng thái `idle` — hãy ngắt (interrupt) trước nếu đang `running`.

Chỉ có `tools` và `mcp_servers` có thể thay đổi sau khi session được tạo — để chạy với `model`, `system`, hoặc `skills` khác với giá trị của agent, hãy dùng `agent_with_overrides` tại thời điểm tạo (xem ở trên). Field `system` đã cấu hình của agent là cố định trong suốt vòng đời của session; tuy nhiên bạn vẫn có thể **thay thế system prompt hiệu lực (effective) giữa các lượt (turn)** bằng cách gửi một event `system.message` (xem `shared/managed-agents-events.md` § Updating the system prompt mid-session).

```python
client.beta.sessions.update(
    session.id,
    agent={
        "tools": [
            {"type": "agent_toolset_20260401"},
            {"type": "mcp_toolset", "mcp_server_name": "linear"},
        ],
        "mcp_servers": [{"type": "url", "name": "linear", "url": "https://mcp.linear.app/sse"}],
    },
    vault_ids=["vlt_..."],
)
```

