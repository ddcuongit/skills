# Managed Agents — Tools & Skills

## Tools

### Server tools vs client tools

| Type | Who runs it | How it works |
|---|---|---|
| **Prebuilt Claude Agent tools** (`agent_toolset_20260401`) | Anthropic, on the session's container (for `cloud` envs; for `self_hosted`, **your** worker supplies and runs them — see `shared/managed-agents-self-hosted-sandboxes.md`) | File ops, bash, web search, etc. Enable all at once or configure individually with `enabled: true/false`. |
| **MCP tools** (`mcp_toolset`) | Anthropic's orchestration layer | Capabilities exposed by connected MCP servers. Grant access per-server via the toolset. |
| **Custom tools** | **You** — your application handles the call and returns results | Agent emits a `agent.custom_tool_use` event, session goes `idle`, you send back a `user.custom_tool_result` event. |

**Recommendation:** Enable all prebuilt tools via `agent_toolset_20260401`, then disable individually as needed.

**Versioning:** The toolset is a versioned, static resource. When underlying tools change, a new toolset version is created (hence `_20260401`) so you always know exactly what you're getting.

### Agent Toolset

The `agent_toolset_20260401` provides these built-in tools:

| Tool                   | Description                              |
| ---------------------- | ---------------------------------------- |
| `bash` | Execute bash commands in a shell session |
| `read` | Read a file from the local filesystem, including text, images, PDFs, and Jupyter notebooks |
| `write` | Write a file to the local filesystem |
| `edit` | Perform string replacement in a file |
| `glob` | Fast file pattern matching using glob patterns |
| `grep` | Text search using regex patterns |
| `web_fetch` | Fetch content from a URL |
| `web_search` | Search the web for information |

Enable the full toolset:

```json
{
  "tools": [
    { "type": "agent_toolset_20260401" }
  ]
}
```

### Per-Tool Configuration

Override defaults for individual tools. This example enables everything except bash:

```json
{
  "tools": [
    {
      "type": "agent_toolset_20260401",
      "default_config": { "enabled": true },
      "configs": [
        { "name": "bash", "enabled": false }
      ]
    }
  ]
}
```

| Field | Required | Description |
|---|---|---|
| `type` | ✅ | `"agent_toolset_20260401"` |
| `default_config` | ❌ | Applied to all tools. `{ "enabled": bool, "permission_policy": {...} }` |
| `configs` | ❌ | Per-tool overrides: `[{ "name": "...", "enabled": bool, "permission_policy": {...} }]` |

### Permission Policies

Control when server-executed tools (agent toolset + MCP) run automatically vs wait for approval. Does not apply to custom tools.

| Policy | Behavior |
|---|---|
| `always_allow` | Tool executes automatically (default) |
| `always_ask` | Session emits `session.status_idle` and pauses until you send a `tool_confirmation` event |

```json
{
  "type": "agent_toolset_20260401",
  "default_config": {
    "enabled": true,
    "permission_policy": { "type": "always_allow" }
  },
  "configs": [
    { "name": "bash", "permission_policy": { "type": "always_ask" } }
  ]
}
```

**Responding to `always_ask`:** Send a `user.tool_confirmation` event with `tool_use_id` from the triggering `agent_tool_use`/`mcp_tool_use` event:

```json
{ "type": "tool_confirmation", "tool_use_id": "sevt_abc123", "result": "allow" }
{ "type": "tool_confirmation", "tool_use_id": "sevt_def456", "result": "deny", "message": "Read .env.example instead" }
```

The optional `message` on a deny is delivered to the agent so it can adjust its approach.

To enable only specific tools, flip the default off and opt-in per tool:

```json
{
  "tools": [
    {
      "type": "agent_toolset_20260401",
      "default_config": { "enabled": false },
      "configs": [
        { "name": "bash", "enabled": true },
        { "name": "read", "enabled": true }
      ]
    }
  ]
}
```

### Custom Tools (Client-Side)

Custom tools are executed by **your application**, not Anthropic. The flow:

1. Agent decides to use the tool → session emits a `agent.custom_tool_use` event with inputs
2. Session goes `idle` waiting for you
3. Your application executes the tool
4. You send back a `user.custom_tool_result` event with the output
5. Session resumes `running`

No permission policy needed — you're the one executing.

```json
{
  "tools": [
    {
      "type": "custom",
      "name": "get_weather",
      "description": "Fetch current weather for a city.",
      "input_schema": {
        "type": "object",
        "properties": {
          "city": { "type": "string", "description": "City name" }
        },
        "required": ["city"]
      }
    }
  ]
}
```

### MCP Servers

MCP (Model Context Protocol) servers expose standardized third-party capabilities (e.g. Asana, GitHub, Linear). **Configuration is split across agent and vault:**

1. **Agent creation** declares which servers to connect to (`type`, `name`, `url` — no auth). The agent's `mcp_servers` array has no auth field.
2. **Vault** stores the OAuth credentials. Attach via `vault_ids` on session create.

This keeps secrets out of reusable agent definitions. Each vault credential is tied to one MCP server URL; Anthropic matches credentials to servers by URL.

**Agent side — declare servers (no auth):**

| Field | Required | Description |
|---|---|---|
| `type` | ✅ | `"url"` |
| `name` | ✅ | Unique name — referenced by `mcp_toolset.mcp_server_name` |
| `url` | ✅ | The MCP server's endpoint URL (Streamable HTTP transport) |

```json
{
  "mcp_servers": [
    { "type": "url", "name": "linear", "url": "https://mcp.linear.app/mcp" }
  ],
  "tools": [
    { "type": "mcp_toolset", "mcp_server_name": "linear" }
  ]
}
```

**Session side — attach vault:**

```json
{
  "agent": "agent_abc123",
  "environment_id": "env_abc123",
  "vault_ids": ["vlt_abc123"]
}
```

> 💡 **Per-tool enablement (empirical):** `mcp_toolset` has been observed accepting `default_config: {enabled: false}` + `configs: [{name, enabled: true}]` for an allowlist pattern. The API ref shows only the minimal `{type, mcp_server_name}` form.

> 💡 **Changing tools/MCP servers on a running session:** `sessions.update()` can replace `agent.tools`, `agent.mcp_servers`, and `vault_ids` while the session is `idle` — a session-local override that doesn't touch the agent object. See `shared/managed-agents-core.md` → Updating the agent configuration mid-session.

**Large MCP tool outputs.** If an MCP tool returns more than **100K tokens**, the output is automatically offloaded to a file in the sandbox — the agent receives a truncated preview plus the file path and can `read` the full content. No configuration required.

**Invalid vault credentials don't block session creation.** If a vault credential is invalid for a declared MCP server, the session still creates successfully; a `session.error` event describes the MCP auth failure, and auth retries on the next `session.status_idle` → `session.status_running` transition.

> ⚠️ **MCP auth tokens ≠ REST API tokens.** Hosted MCP servers (`mcp.notion.com`, `mcp.linear.app`, etc.) typically require **OAuth bearer tokens**, not the service's native API keys. A Notion `ntn_` integration token authenticates against Notion's REST API but will **not** work as a vault credential for the Notion MCP server. These are different auth systems.

### Vaults — the credential store

**Vaults** store credentials that Anthropic manages on your behalf. Two credential categories:

- **MCP credentials** (`mcp_oauth`, `static_bearer`) — keyed by `mcp_server_url`. When the agent connects to a server at that URL, the token is injected automatically. `mcp_oauth` tokens are auto-refreshed via the standard OAuth 2.0 `refresh_token` grant. This is the only way to authenticate MCP servers.
- **Environment variables** (`environment_variable`) — keyed by `secret_name` (the env var name). The sandbox sees only an **opaque placeholder**; the real secret is substituted into the outbound request **at egress**. Use this for any service that authenticates through an environment variable: CLIs (`aws`, `gcloud`, `stripe`), SDKs, or direct `curl` calls from the `bash` tool.

Secret fields you supply (`token`, `access_token`, `refresh_token`, `client_secret`, `secret_value`) are write-only — never returned in API responses.

#### Credentials and the sandbox

Vaults store credentials; those credentials **never enter the sandbox**. This is a deliberate security boundary — code running in the sandbox (including anything the agent writes) cannot read or exfiltrate a vaulted credential, even under prompt injection. Instead, credentials are injected by Anthropic-side proxies **after** a request leaves the sandbox:

- **MCP tool calls** are routed through an Anthropic-side proxy that fetches the credential from the vault and adds it to the outbound request.
- **Git operations on attached GitHub repositories** (`git pull`, `git push`, GitHub REST calls) are routed through a git proxy that injects the `github_repository` resource's `authorization_token` the same way.
- **Environment-variable credentials** appear in the sandbox as an opaque placeholder; the real value replaces the placeholder at egress, on requests to the credential's allowed hosts only.

**When vault credentials don't fit** (e.g. self-hosted sandboxes — `environment_variable` is not yet supported there), **register a custom tool:** the agent emits `agent.custom_tool_use`, your orchestrator (which already holds the credential) executes the call and returns `user.custom_tool_result` over the same authenticated event stream. No public endpoint is exposed; the sandbox never sees the secret. See `shared/managed-agents-client-patterns.md` → Pattern 9.

**Do not put API keys in the system prompt or user messages as a workaround** — they persist in the session's event history.

> Formerly known internally as TATs (Tool/Tenant Access Tokens).

**Flow:**

1. Create a vault (`client.beta.vaults.create(...)`) — one per tenant/user, or one shared, depending on your model
2. Add credentials to it (`client.beta.vaults.credentials.create(...)`) — MCP credentials are keyed by MCP server URL; environment-variable credentials by `secret_name`
3. Reference the vault on session create via `vault_ids: ["vlt_..."]`
4. Anthropic auto-refreshes OAuth tokens before they expire and substitutes secrets at runtime

**MCP OAuth credential shape**:

```json
{
  "display_name": "Notion (workspace-foo)",
  "auth": {
    "type": "mcp_oauth",
    "mcp_server_url": "https://mcp.notion.com/mcp",
    "access_token": "<current access token>",
    "expires_at": "2026-04-02T14:00:00Z",
    "refresh": {
      "refresh_token": "<refresh token>",
      "client_id": "<your OAuth client_id>",
      "token_endpoint": "https://api.notion.com/v1/oauth/token",
      "token_endpoint_auth": { "type": "none" }
    }
  }
}
```

The `refresh` block is what enables auto-refresh — `token_endpoint` is where Anthropic posts the `refresh_token` grant. `token_endpoint_auth` is a discriminated union:

| `type` | Shape | Use when |
|---|---|---|
| `"none"` | `{type: "none"}` | Public OAuth client (no secret) |
| `"client_secret_basic"` | `{type: "client_secret_basic", client_secret: "..."}` | Confidential client, secret via HTTP Basic auth |
| `"client_secret_post"` | `{type: "client_secret_post", client_secret: "..."}` | Confidential client, secret in request body |

Omit `refresh` entirely if you only have an access token with no refresh capability — it'll work until it expires, then the agent loses access.

> 💡 **Getting an OAuth token.** How you obtain the initial access and refresh tokens depends on the MCP server — consult its documentation. Once you have them, store them in a vault credential using the shape above; Anthropic auto-refreshes via the `refresh.token_endpoint` from there.

**Environment-variable credential shape**:

```json
{
  "display_name": "Twilio API key for sandbox",
  "auth": {
    "type": "environment_variable",
    "secret_name": "TWILIO_API_KEY",
    "secret_value": "sk-your-secret-here",
    "networking": {
      "type": "limited",
      "allowed_hosts": ["api.twilio.com", "*.twilio.com"]
    }
  }
}
```

`networking.allowed_hosts` controls which outbound hosts the secret can be substituted for — `{"type": "limited", "allowed_hosts": [...]}` or `{"type": "unrestricted"}` if you can't enumerate the domains in advance. Limiting is strongly recommended: it prevents the key from ever being sent to unauthorized hosts.

**`injection_location`** (optional, sibling of `networking`) controls **where** in the outbound request the secret is substituted — `{header: bool, body: bool}`. The two are independent: `allowed_hosts` scopes *which hosts* a substituted request can target; `injection_location` scopes *which parts of the request* the secret is substituted into across all of those hosts. Most services read an API key from a request header, so `{"header": true}` is the narrower configuration — request bodies are often assembled from content the agent is working with, making the body the broader exposure surface. A placeholder in a disabled location is **neither substituted nor stripped** — the literal opaque placeholder string is sent to the third party in that location.

| Operation | `injection_location` semantics |
|---|---|
| Create credential | Omit the field entirely → both locations enabled. Provide the object → any field you omit defaults to `false` (`{"header": true}` creates a header-only credential). |
| Update credential | Fields **merge individually** — `{"body": false}` disables body substitution and leaves `header` unchanged. For a running session, the update takes effect on the session's next operation. |

A credential must have at least one location enabled; a create or update that would disable both returns 400, as does explicit `null` for the object or either field (omit instead). The response always returns both fields with their resolved values.

> ⚠️ **Two networking layers, both required.** `networking.allowed_hosts` on the credential controls which requests *use the secret*, not which requests are *allowed*. The agent must also be able to reach the domain at the **environment level** (`unrestricted`, or the host listed in the environment's `allowed_hosts` — see `shared/managed-agents-environments.md`). A domain missing from either layer means the secret-substituted request fails.

> ⚠️ **Client-side validation caveat.** Substitution happens at egress, not inside the sandbox — clients that validate the credential *format* locally before making a network request (e.g. a CLI that checks the key starts with `sk-`) will see the opaque placeholder and may fail at startup. If a client rejects the credential before any network call, that's why.

> 💡 **Scope the key minimally.** The agent can do anything the key allows; a key with broader permissions than the task needs increases the blast radius if the agent behaves unexpectedly.

**Not supported with self-hosted sandboxes** — `environment_variable` credentials require Anthropic-managed egress. See `shared/managed-agents-self-hosted-sandboxes.md`.

**Constraints (all credential types):**

- **Unique key per vault.** `mcp_server_url` (MCP credentials) and `secret_name` (environment-variable credentials) must be unique among active credentials in a vault; duplicates return a 409.
- **Keys are immutable.** Secret values, `display_name`, and (on environment-variable credentials) `injection_location` can be updated; to change `mcp_server_url`, `secret_name`, `token_endpoint`, or `client_id`, archive the credential and create a new one. Archiving purges the secret and frees the key for a replacement.
- **Maximum 20 credentials per vault.**
- Credentials are stored as provided and **not validated until session runtime** — an invalid credential surfaces as an authentication or downstream error during the session, which is emitted but does not block the session from continuing.

**Scoping:** Vaults are workspace-scoped. Anyone with developer+ role in the API workspace can create, read (metadata only — secrets are write-only), and attach vaults. `vault_ids` can be set at session **create** time but not via session update (the SDK docstring says "Not yet supported; requests setting this field are rejected").

---

## Skills

Skills are reusable, filesystem-based resources that provide your agent with domain-specific expertise: workflows, context, and best practices that transform general-purpose agents into specialists. Unlike prompts (conversation-level instructions for one-off tasks), skills load on-demand and eliminate the need to repeatedly provide the same guidance across multiple conversations.

Two types — both work the same way; the agent automatically uses them when relevant to the task at hand:

| Type | What it is |
|---|---|
| **Pre-built Anthropic skills** | Common document tasks (PowerPoint, Excel, Word, PDF). Reference by name (e.g. `xlsx`). |
| **Custom skills** | Skills you've created in your organization via the Skills API. Reference by `skill_id` + optional `version`. |

**Max 20 skills per agent.** Agent creation uses `managed-agents-2026-04-01`; the separate Skills API (for managing custom skill definitions) uses `skills-2025-10-02`.

### Enabling skills on a session

Skills are attached to the **agent** definition via `agents.create()`:

```ts
const agent = await client.beta.agents.create(
  {
    name: "Financial Agent",
    model: "claude-opus-4-8",
    system: "You are a financial analysis agent.",
    skills: [
      { type: "anthropic", skill_id: "xlsx" },
      { type: "custom", skill_id: "skill_abc123", version: "latest" },
    ],
  }
);
```

Python:

```python
agent = client.beta.agents.create(
    name="Financial Agent",
    model="claude-opus-4-8",
    system="You are a financial analysis agent.",
    skills=[
        {"type": "anthropic", "skill_id": "xlsx"},
        {"type": "custom", "skill_id": "skill_abc123", "version": "latest"},
    ]
)
```

**Skill reference fields:**

| Field | Anthropic skill | Custom skill |
|---|---|---|
| `type` | `"anthropic"` | `"custom"` |
| `skill_id` | Skill name (e.g. `"xlsx"`, `"docx"`, `"pptx"`, `"pdf"`) | Skill ID from Skills API (e.g. `"skill_abc123"`) |
| `version` | — | `"latest"` or a specific version number |

### Skills API

| Operation             | Method   | Path                                            |
| --------------------- | -------- | ----------------------------------------------- |
| Create Skill          | `POST`   | `/v1/skills`                                    |
| List Skills           | `GET`    | `/v1/skills`                                    |
| Get Skill             | `GET`    | `/v1/skills/{id}`                               |
| Delete Skill          | `DELETE` | `/v1/skills/{id}`                               |
| Create Version        | `POST`   | `/v1/skills/{id}/versions`                      |
| List Versions         | `GET`    | `/v1/skills/{id}/versions`                      |
| Get Version           | `GET`    | `/v1/skills/{id}/versions/{version}`            |
| Delete Version        | `DELETE` | `/v1/skills/{id}/versions/{version}`            |

---

## Bản dịch tiếng Việt

# Managed Agents — Tools & Skills

## Tools

### Server tools và client tools

| Loại | Ai là người chạy | Cách hoạt động |
|---|---|---|
| **Prebuilt Claude Agent tools** (`agent_toolset_20260401`) | Anthropic, trên container của session (với môi trường `cloud`; với `self_hosted`, **worker của bạn** cung cấp và chạy chúng — xem `shared/managed-agents-self-hosted-sandboxes.md`) | Thao tác file, bash, tìm kiếm web, v.v. Bật tất cả cùng lúc hoặc cấu hình riêng lẻ với `enabled: true/false`. |
| **MCP tools** (`mcp_toolset`) | Lớp điều phối (orchestration layer) của Anthropic | Các khả năng được các MCP server đã kết nối cung cấp. Cấp quyền theo từng server thông qua toolset. |
| **Custom tools** | **Bạn** — ứng dụng của bạn xử lý lệnh gọi và trả về kết quả | Agent phát ra event `agent.custom_tool_use`, session chuyển sang `idle`, bạn gửi lại event `user.custom_tool_result`. |

**Khuyến nghị:** Bật tất cả các prebuilt tools thông qua `agent_toolset_20260401`, sau đó tắt riêng lẻ nếu cần.

**Về versioning:** Toolset là một tài nguyên tĩnh có phiên bản (versioned, static resource). Khi các tool nền tảng thay đổi, một phiên bản toolset mới sẽ được tạo ra (do đó có hậu tố `_20260401`) để bạn luôn biết chính xác mình đang dùng gì.

### Agent Toolset

`agent_toolset_20260401` cung cấp các tool built-in sau:

| Tool                   | Mô tả                              |
| ---------------------- | ---------------------------------------- |
| `bash` | Thực thi các lệnh bash trong một shell session |
| `read` | Đọc một file từ hệ thống file cục bộ, bao gồm text, hình ảnh, PDF và Jupyter notebook |
| `write` | Ghi một file vào hệ thống file cục bộ |
| `edit` | Thực hiện thay thế chuỗi (string replacement) trong một file |
| `glob` | Tìm kiếm file theo pattern (glob pattern) một cách nhanh chóng |
| `grep` | Tìm kiếm văn bản bằng các pattern regex |
| `web_fetch` | Lấy nội dung từ một URL |
| `web_search` | Tìm kiếm thông tin trên web |

Bật toàn bộ toolset:

```json
{
  "tools": [
    { "type": "agent_toolset_20260401" }
  ]
}
```

### Cấu hình theo từng Tool

Ghi đè cấu hình mặc định cho từng tool riêng lẻ. Ví dụ dưới đây bật tất cả trừ bash:

```json
{
  "tools": [
    {
      "type": "agent_toolset_20260401",
      "default_config": { "enabled": true },
      "configs": [
        { "name": "bash", "enabled": false }
      ]
    }
  ]
}
```

| Trường | Bắt buộc | Mô tả |
|---|---|---|
| `type` | ✅ | `"agent_toolset_20260401"` |
| `default_config` | ❌ | Áp dụng cho tất cả các tool. `{ "enabled": bool, "permission_policy": {...} }` |
| `configs` | ❌ | Ghi đè theo từng tool: `[{ "name": "...", "enabled": bool, "permission_policy": {...} }]` |

### Permission Policies (Chính sách quyền)

Kiểm soát thời điểm các tool thực thi phía server (agent toolset + MCP) chạy tự động hay chờ được phê duyệt. Không áp dụng cho custom tools.

| Policy | Hành vi |
|---|---|
| `always_allow` | Tool thực thi tự động (mặc định) |
| `always_ask` | Session phát ra `session.status_idle` và tạm dừng cho đến khi bạn gửi event `tool_confirmation` |

```json
{
  "type": "agent_toolset_20260401",
  "default_config": {
    "enabled": true,
    "permission_policy": { "type": "always_allow" }
  },
  "configs": [
    { "name": "bash", "permission_policy": { "type": "always_ask" } }
  ]
}
```

**Phản hồi cho `always_ask`:** Gửi một event `user.tool_confirmation` với `tool_use_id` lấy từ event `agent_tool_use`/`mcp_tool_use` đã kích hoạt yêu cầu:

```json
{ "type": "tool_confirmation", "tool_use_id": "sevt_abc123", "result": "allow" }
{ "type": "tool_confirmation", "tool_use_id": "sevt_def456", "result": "deny", "message": "Read .env.example instead" }
```

Trường `message` (tùy chọn) khi deny sẽ được gửi đến agent để nó có thể điều chỉnh cách tiếp cận.

Để chỉ bật một số tool cụ thể, hãy tắt mặc định rồi bật (opt-in) từng tool:

```json
{
  "tools": [
    {
      "type": "agent_toolset_20260401",
      "default_config": { "enabled": false },
      "configs": [
        { "name": "bash", "enabled": true },
        { "name": "read", "enabled": true }
      ]
    }
  ]
}
```

### Custom Tools (Phía Client)

Custom tools được thực thi bởi **ứng dụng của bạn**, không phải Anthropic. Luồng xử lý:

1. Agent quyết định dùng tool → session phát ra event `agent.custom_tool_use` kèm theo input
2. Session chuyển sang `idle` chờ bạn
3. Ứng dụng của bạn thực thi tool
4. Bạn gửi lại event `user.custom_tool_result` kèm kết quả
5. Session tiếp tục `running`

Không cần permission policy — vì chính bạn là người thực thi.

```json
{
  "tools": [
    {
      "type": "custom",
      "name": "get_weather",
      "description": "Fetch current weather for a city.",
      "input_schema": {
        "type": "object",
        "properties": {
          "city": { "type": "string", "description": "City name" }
        },
        "required": ["city"]
      }
    }
  ]
}
```

### MCP Servers

MCP (Model Context Protocol) server cung cấp các khả năng chuẩn hóa từ bên thứ ba (ví dụ: Asana, GitHub, Linear). **Cấu hình được chia thành hai phần: agent và vault:**

1. **Tạo agent** khai báo các server cần kết nối tới (`type`, `name`, `url` — không có auth). Mảng `mcp_servers` của agent không có trường auth.
2. **Vault** lưu trữ thông tin xác thực OAuth. Gắn vault vào session thông qua `vault_ids` khi tạo session.

Cách này giúp giữ các secret tách biệt khỏi các định nghĩa agent có thể tái sử dụng. Mỗi credential trong vault gắn với một MCP server URL; Anthropic khớp credential với server dựa trên URL.

**Phía agent — khai báo server (không có auth):**

| Trường | Bắt buộc | Mô tả |
|---|---|---|
| `type` | ✅ | `"url"` |
| `name` | ✅ | Tên duy nhất — được tham chiếu bởi `mcp_toolset.mcp_server_name` |
| `url` | ✅ | URL endpoint của MCP server (transport Streamable HTTP) |

```json
{
  "mcp_servers": [
    { "type": "url", "name": "linear", "url": "https://mcp.linear.app/mcp" }
  ],
  "tools": [
    { "type": "mcp_toolset", "mcp_server_name": "linear" }
  ]
}
```

**Phía session — gắn vault:**

```json
{
  "agent": "agent_abc123",
  "environment_id": "env_abc123",
  "vault_ids": ["vlt_abc123"]
}
```

> 💡 **Bật tool theo từng cái (theo quan sát thực tế):** `mcp_toolset` được ghi nhận là chấp nhận `default_config: {enabled: false}` + `configs: [{name, enabled: true}]` theo kiểu allowlist. Tài liệu API tham chiếu chỉ thể hiện dạng tối giản `{type, mcp_server_name}`.

> 💡 **Thay đổi tools/MCP servers trên một session đang chạy:** `sessions.update()` có thể thay thế `agent.tools`, `agent.mcp_servers`, và `vault_ids` trong khi session đang ở trạng thái `idle` — đây là một override cục bộ theo session, không tác động đến đối tượng agent gốc. Xem `shared/managed-agents-core.md` → mục Updating the agent configuration mid-session.

**Output lớn từ MCP tool.** Nếu một MCP tool trả về hơn **100K token**, output sẽ tự động được đẩy ra (offload) thành một file trong sandbox — agent nhận được một bản xem trước (preview) đã cắt bớt cùng đường dẫn file, và có thể `read` toàn bộ nội dung. Không cần cấu hình gì thêm.

**Vault credential không hợp lệ không chặn việc tạo session.** Nếu một credential trong vault không hợp lệ đối với một MCP server đã khai báo, session vẫn được tạo thành công; một event `session.error` sẽ mô tả lỗi xác thực MCP, và việc xác thực sẽ được thử lại ở lần chuyển trạng thái `session.status_idle` → `session.status_running` tiếp theo.

> ⚠️ **Token xác thực MCP khác với token của REST API.** Các MCP server được host sẵn (`mcp.notion.com`, `mcp.linear.app`, v.v.) thường yêu cầu **OAuth bearer token**, chứ không phải API key gốc của dịch vụ đó. Một Notion integration token dạng `ntn_` xác thực được với REST API của Notion nhưng sẽ **không** hoạt động như một credential trong vault cho MCP server của Notion. Đây là hai hệ thống xác thực khác nhau.

### Vaults — kho lưu trữ credential

**Vaults** lưu trữ các credential mà Anthropic quản lý thay bạn. Có hai loại credential:

- **MCP credentials** (`mcp_oauth`, `static_bearer`) — được đánh khóa (keyed) theo `mcp_server_url`. Khi agent kết nối tới một server tại URL đó, token sẽ được tự động tiêm (inject) vào. Token `mcp_oauth` được tự động refresh thông qua luồng `refresh_token` chuẩn của OAuth 2.0. Đây là cách duy nhất để xác thực MCP server.
- **Environment variables** (`environment_variable`) — được đánh khóa theo `secret_name` (tên biến môi trường). Sandbox chỉ nhìn thấy một **placeholder mờ (opaque)**; secret thật sự sẽ được thay thế vào request đi ra ngoài **tại thời điểm egress**. Dùng cách này cho bất kỳ dịch vụ nào xác thực thông qua biến môi trường: các CLI (`aws`, `gcloud`, `stripe`), SDK, hoặc các lệnh gọi `curl` trực tiếp từ tool `bash`.

Các trường secret mà bạn cung cấp (`token`, `access_token`, `refresh_token`, `client_secret`, `secret_value`) chỉ ghi (write-only) — không bao giờ được trả về trong response của API.

#### Credentials và sandbox

Vaults lưu trữ credential; những credential đó **không bao giờ đi vào sandbox**. Đây là một ranh giới bảo mật có chủ đích — code chạy trong sandbox (kể cả bất cứ thứ gì agent tự viết ra) không thể đọc hoặc đánh cắp (exfiltrate) một credential trong vault, kể cả khi bị prompt injection. Thay vào đó, credential được tiêm vào bởi các proxy phía Anthropic **sau khi** request đã rời khỏi sandbox:

- **Các lệnh gọi MCP tool** được định tuyến qua một proxy phía Anthropic, proxy này lấy credential từ vault và thêm vào request đi ra ngoài.
- **Các thao tác Git trên các GitHub repository đã gắn kết** (`git pull`, `git push`, các lệnh gọi REST của GitHub) được định tuyến qua một git proxy, proxy này tiêm `authorization_token` của resource `github_repository` theo cùng cách thức.
- **Credential dạng biến môi trường** xuất hiện trong sandbox như một placeholder mờ; giá trị thật sẽ thay thế placeholder tại thời điểm egress, chỉ áp dụng cho các request tới những host được phép của credential đó.

**Khi vault credential không phù hợp** (ví dụ: sandbox tự host — `environment_variable` chưa được hỗ trợ ở đó), **hãy đăng ký một custom tool:** agent phát ra `agent.custom_tool_use`, orchestrator của bạn (nơi đã sẵn có credential) thực thi lệnh gọi và trả về `user.custom_tool_result` qua cùng luồng event đã được xác thực. Không có endpoint công khai nào bị lộ ra; sandbox không bao giờ thấy secret. Xem `shared/managed-agents-client-patterns.md` → Pattern 9.

**Không đặt API key vào system prompt hoặc user message như một cách giải quyết tạm** — chúng sẽ tồn tại vĩnh viễn trong lịch sử event của session.

> Trước đây được gọi nội bộ là TATs (Tool/Tenant Access Tokens).

**Luồng xử lý:**

1. Tạo một vault (`client.beta.vaults.create(...)`) — một vault cho mỗi tenant/user, hoặc một vault dùng chung, tùy theo mô hình của bạn
2. Thêm credential vào vault (`client.beta.vaults.credentials.create(...)`) — MCP credential được đánh khóa theo MCP server URL; credential biến môi trường được đánh khóa theo `secret_name`
3. Tham chiếu vault khi tạo session thông qua `vault_ids: ["vlt_..."]`
4. Anthropic tự động refresh OAuth token trước khi hết hạn và thay thế secret tại runtime

**Cấu trúc MCP OAuth credential**:

```json
{
  "display_name": "Notion (workspace-foo)",
  "auth": {
    "type": "mcp_oauth",
    "mcp_server_url": "https://mcp.notion.com/mcp",
    "access_token": "<current access token>",
    "expires_at": "2026-04-02T14:00:00Z",
    "refresh": {
      "refresh_token": "<refresh token>",
      "client_id": "<your OAuth client_id>",
      "token_endpoint": "https://api.notion.com/v1/oauth/token",
      "token_endpoint_auth": { "type": "none" }
    }
  }
}
```

Khối `refresh` chính là thứ cho phép tự động refresh — `token_endpoint` là nơi Anthropic gửi luồng (grant) `refresh_token` đến. `token_endpoint_auth` là một discriminated union:

| `type` | Cấu trúc | Dùng khi |
|---|---|---|
| `"none"` | `{type: "none"}` | OAuth client công khai (không có secret) |
| `"client_secret_basic"` | `{type: "client_secret_basic", client_secret: "..."}` | Confidential client, secret được gửi qua HTTP Basic auth |
| `"client_secret_post"` | `{type: "client_secret_post", client_secret: "..."}` | Confidential client, secret được gửi trong request body |

Bỏ qua (omit) hoàn toàn trường `refresh` nếu bạn chỉ có access token mà không có khả năng refresh — nó sẽ hoạt động cho đến khi hết hạn, sau đó agent sẽ mất quyền truy cập.

> 💡 **Lấy OAuth token bằng cách nào.** Cách lấy access token và refresh token ban đầu tùy thuộc vào từng MCP server — hãy tham khảo tài liệu của server đó. Sau khi có được chúng, hãy lưu vào một credential trong vault theo cấu trúc ở trên; Anthropic sẽ tự động refresh thông qua `refresh.token_endpoint` từ đó trở đi.

**Cấu trúc credential dạng biến môi trường**:

```json
{
  "display_name": "Twilio API key for sandbox",
  "auth": {
    "type": "environment_variable",
    "secret_name": "TWILIO_API_KEY",
    "secret_value": "sk-your-secret-here",
    "networking": {
      "type": "limited",
      "allowed_hosts": ["api.twilio.com", "*.twilio.com"]
    }
  }
}
```

`networking.allowed_hosts` kiểm soát những host đi ra ngoài (outbound) nào mà secret có thể được thay thế vào — `{"type": "limited", "allowed_hosts": [...]}` hoặc `{"type": "unrestricted"}` nếu bạn không thể liệt kê trước các domain. Rất khuyến khích giới hạn phạm vi này: nó ngăn key bị gửi đến các host không được phép.

**`injection_location`** (tùy chọn, đi kèm `networking`) kiểm soát **vị trí** trong request đi ra ngoài nơi secret được thay thế vào — `{header: bool, body: bool}`. Hai trường này độc lập với nhau: `allowed_hosts` giới hạn *những host nào* mà một request đã được thay secret có thể nhắm tới; `injection_location` giới hạn *những phần nào của request* mà secret được thay vào, áp dụng cho tất cả các host đó. Hầu hết dịch vụ đọc API key từ một header của request, vì vậy `{"header": true}` là cấu hình hẹp hơn — request body thường được lắp ráp từ nội dung mà agent đang xử lý, khiến body trở thành bề mặt lộ (exposure) rộng hơn. Một placeholder ở vị trí bị tắt sẽ **không được thay thế cũng không bị loại bỏ** — chuỗi placeholder mờ nguyên văn sẽ được gửi tới bên thứ ba ở vị trí đó.

| Thao tác | Ngữ nghĩa của `injection_location` |
|---|---|
| Tạo credential | Bỏ qua trường này hoàn toàn → cả hai vị trí đều được bật. Nếu cung cấp object → bất kỳ trường nào bị bỏ qua sẽ mặc định là `false` (`{"header": true}` tạo ra một credential chỉ dùng cho header). |
| Cập nhật credential | Các trường được **gộp (merge) riêng lẻ** — `{"body": false}` chỉ tắt việc thay thế trong body và giữ nguyên `header`. Đối với một session đang chạy, việc cập nhật có hiệu lực ở lần thao tác tiếp theo của session. |

Một credential phải có ít nhất một vị trí được bật; một thao tác tạo hoặc cập nhật khiến cả hai vị trí bị tắt sẽ trả về lỗi 400, tương tự với việc truyền `null` tường minh cho object hoặc cho từng trường (hãy bỏ qua thay vì truyền null). Response luôn trả về cả hai trường với giá trị đã được xác định.

> ⚠️ **Hai lớp networking, cả hai đều bắt buộc.** `networking.allowed_hosts` trên credential kiểm soát request nào *dùng secret*, chứ không phải request nào *được phép*. Agent cũng phải có khả năng truy cập tới domain đó ở **cấp độ environment** (`unrestricted`, hoặc host được liệt kê trong `allowed_hosts` của environment — xem `shared/managed-agents-environments.md`). Một domain thiếu ở một trong hai lớp sẽ khiến request đã được thay secret bị thất bại.

> ⚠️ **Lưu ý về việc validate phía client.** Việc thay thế xảy ra tại thời điểm egress, không phải bên trong sandbox — các client validate *định dạng* credential cục bộ trước khi thực hiện request mạng (ví dụ một CLI kiểm tra key có bắt đầu bằng `sk-` hay không) sẽ thấy placeholder mờ và có thể lỗi ngay từ lúc khởi động. Nếu một client từ chối credential trước khi có bất kỳ lệnh gọi mạng nào, đó chính là lý do.

> 💡 **Giới hạn phạm vi key ở mức tối thiểu.** Agent có thể làm bất cứ điều gì mà key cho phép; một key có quyền rộng hơn mức cần thiết cho tác vụ sẽ làm tăng phạm vi ảnh hưởng (blast radius) nếu agent hành xử ngoài dự kiến.

**Không được hỗ trợ với sandbox tự host** — credential `environment_variable` yêu cầu egress do Anthropic quản lý. Xem `shared/managed-agents-self-hosted-sandboxes.md`.

**Các ràng buộc (áp dụng cho tất cả loại credential):**

- **Khóa duy nhất trong mỗi vault.** `mcp_server_url` (MCP credentials) và `secret_name` (credential biến môi trường) phải là duy nhất trong số các credential đang hoạt động của một vault; trùng lặp sẽ trả về lỗi 409.
- **Khóa là bất biến (immutable).** Giá trị secret, `display_name`, và (đối với credential biến môi trường) `injection_location` có thể được cập nhật; để thay đổi `mcp_server_url`, `secret_name`, `token_endpoint`, hoặc `client_id`, hãy archive credential đó và tạo một credential mới. Việc archive sẽ xóa bỏ secret và giải phóng khóa để dùng cho một credential thay thế.
- **Tối đa 20 credential cho mỗi vault.**
- Credential được lưu trữ đúng như dữ liệu cung cấp và **không được xác thực cho đến khi session chạy thực tế (runtime)** — một credential không hợp lệ sẽ thể hiện dưới dạng lỗi xác thực hoặc lỗi downstream trong quá trình session chạy; lỗi này được phát ra nhưng không chặn session tiếp tục.

**Về phạm vi (scoping):** Vaults có phạm vi theo workspace. Bất kỳ ai có vai trò developer trở lên trong workspace API đều có thể tạo, đọc (chỉ metadata — secret là write-only), và gắn vault. `vault_ids` có thể được thiết lập ở thời điểm **tạo** session nhưng không thể qua việc cập nhật session (docstring của SDK ghi "Not yet supported; requests setting this field are rejected" — chưa được hỗ trợ; các request thiết lập trường này sẽ bị từ chối).

---

## Skills

Skills là các tài nguyên có thể tái sử dụng, dựa trên hệ thống file (filesystem-based), cung cấp cho agent của bạn kiến thức chuyên môn theo từng lĩnh vực: các quy trình làm việc (workflow), ngữ cảnh (context), và các phương pháp hay nhất (best practices) giúp biến các agent đa năng thành các chuyên gia. Khác với prompt (các chỉ dẫn ở cấp độ hội thoại cho các tác vụ đơn lẻ), skill được nạp theo yêu cầu (on-demand) và loại bỏ nhu cầu phải cung cấp lặp đi lặp lại cùng một hướng dẫn qua nhiều cuộc hội thoại.

Có hai loại — cả hai đều hoạt động theo cùng một cách; agent sẽ tự động sử dụng chúng khi phù hợp với tác vụ đang thực hiện:

| Loại | Đó là gì |
|---|---|
| **Pre-built Anthropic skills** | Các tác vụ liên quan đến tài liệu thông dụng (PowerPoint, Excel, Word, PDF). Tham chiếu theo tên (ví dụ `xlsx`). |
| **Custom skills** | Các skill do tổ chức của bạn tạo ra thông qua Skills API. Tham chiếu theo `skill_id` + tùy chọn `version`. |

**Tối đa 20 skill cho mỗi agent.** Việc tạo agent sử dụng `managed-agents-2026-04-01`; Skills API riêng biệt (để quản lý các định nghĩa custom skill) sử dụng `skills-2025-10-02`.

### Bật skills trên một session

Skills được gắn vào định nghĩa **agent** thông qua `agents.create()`:

```ts
const agent = await client.beta.agents.create(
  {
    name: "Financial Agent",
    model: "claude-opus-4-8",
    system: "You are a financial analysis agent.",
    skills: [
      { type: "anthropic", skill_id: "xlsx" },
      { type: "custom", skill_id: "skill_abc123", version: "latest" },
    ],
  }
);
```

Python:

```python
agent = client.beta.agents.create(
    name="Financial Agent",
    model="claude-opus-4-8",
    system="You are a financial analysis agent.",
    skills=[
        {"type": "anthropic", "skill_id": "xlsx"},
        {"type": "custom", "skill_id": "skill_abc123", "version": "latest"},
    ]
)
```

**Các trường tham chiếu skill:**

| Trường | Anthropic skill | Custom skill |
|---|---|---|
| `type` | `"anthropic"` | `"custom"` |
| `skill_id` | Tên skill (ví dụ `"xlsx"`, `"docx"`, `"pptx"`, `"pdf"`) | ID skill lấy từ Skills API (ví dụ `"skill_abc123"`) |
| `version` | — | `"latest"` hoặc một số phiên bản cụ thể |

### Skills API

| Thao tác             | Method   | Path                                            |
| --------------------- | -------- | ----------------------------------------------- |
| Create Skill          | `POST`   | `/v1/skills`                                    |
| List Skills           | `GET`    | `/v1/skills`                                    |
| Get Skill             | `GET`    | `/v1/skills/{id}`                               |
| Delete Skill          | `DELETE` | `/v1/skills/{id}`                               |
| Create Version        | `POST`   | `/v1/skills/{id}/versions`                      |
| List Versions         | `GET`    | `/v1/skills/{id}/versions`                      |
| Get Version           | `GET`    | `/v1/skills/{id}/versions/{version}`            |
| Delete Version        | `DELETE` | `/v1/skills/{id}/versions/{version}`            |

