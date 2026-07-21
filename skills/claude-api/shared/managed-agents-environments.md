# Managed Agents — Environments & Resources

## Environments

Creating a session requires an `environment_id`. Environments are **reusable configuration templates** for spinning up containers in Anthropic's infrastructure — you might create different environments for different use cases (e.g. data visualization vs web development, with different package sets). Anthropic handles scaling, container lifecycle, and work orchestration.

**Environment names must be unique.** Creating an environment with an existing name returns 409.

### Networking

| Network Policy   | Description                                                   |
| ---------------- | ------------------------------------------------------------- |
| `unrestricted`   | Full egress (except legal blocklist)                          |
| `limited`        | Deny-by-default; opt in via `allowed_hosts` / `allow_package_managers` / `allow_mcp_servers` |

```json
{
  "networking": {
    "type": "limited",
    "allow_package_managers": true,
    "allow_mcp_servers": true,
    "allowed_hosts": ["api.example.com"]
  }
}
```

All three `limited` fields are optional. `allow_package_managers` (default `false`) permits PyPI/npm/etc.; `allow_mcp_servers` (default `false`) permits the agent's configured MCP server endpoints without listing them in `allowed_hosts`.

**MCP caveat:** Under `limited` networking, either set `allow_mcp_servers: true` or add each MCP server domain to `allowed_hosts`. Otherwise the container can't reach them and tools silently fail.

### Creating an environment

The SDK adds `managed-agents-2026-04-01` automatically. TypeScript:

```ts
const env = await client.beta.environments.create({
  name: "my_env",
  config: {
    type: "cloud",
    networking: { type: "unrestricted" },
  },
});
```

### Self-hosted sandboxes

To run tool execution in **your own infrastructure** instead of Anthropic's, set `config: {type: "self_hosted"}` — the agent loop stays on Anthropic's side, but `bash` / file ops / code execute in a container you control via an outbound-polling worker. The `networking` block does not apply (you control egress). Resource mounting (`file`, `github_repository`) and memory stores behave differently — see `shared/managed-agents-self-hosted-sandboxes.md` for the worker, credentials, and cloud-vs-self-hosted comparison.

### Environment CRUD

| Operation        | Method   | Path                                       | Notes |
| ---------------- | -------- | ------------------------------------------ | ----- |
| Create           | `POST`   | `/v1/environments`                         | |
| List             | `GET`    | `/v1/environments`                         | Paginated (`limit`, `after_id`, `before_id`) |
| Get              | `GET`    | `/v1/environments/{id}`                    | |
| Update           | `POST`   | `/v1/environments/{id}`                    | Changes apply only to **new** containers; existing sessions keep their original config |
| Delete           | `DELETE` | `/v1/environments/{id}`                    | Returns 204. |
| Archive          | `POST`   | `/v1/environments/{id}/archive`            | Makes it **read-only**; existing sessions continue, new sessions cannot reference it. No unarchive — terminal state. |

---

## Resources

Attach files, GitHub repositories, and memory stores to a session. **Session creation blocks until all resources are mounted** — the container won't go `running` until every file and repo is in place. Max **999 file resources** per session. Multiple GitHub repositories per session are supported. For `type: "memory_store"` resources (persistent cross-session memory — max 8 per session), see `shared/managed-agents-memory.md`.

### File Uploads (input — host → agent)

Upload a file first via the Files API, then reference by `file_id` + `mount_path`:

```ts
// 1. Upload
const file = await client.beta.files.upload({
  file: fs.createReadStream("data.csv"),
});

// 2. Attach as a session resource
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: envId,
  resources: [
    { type: "file", file_id: file.id, mount_path: "/workspace/data.csv" }
  ],
});
```

**`mount_path` is required** and must be absolute. Parent directories are created automatically. Agent working directory defaults to `/workspace`. Files are mounted read-only — the agent writes modified versions to new paths.

### Session outputs (output — agent → host)

The agent can write files to `/mnt/session/outputs/` during a session. These are automatically captured by the Files API and can be listed and downloaded afterwards:

```ts
// After the turn completes, list output files scoped to this session:
for await (const f of client.beta.files.list({
  scope_id: session.id,
  betas: ["managed-agents-2026-04-01"],
})) {
  console.log(f.filename, f.size_bytes);
  const resp = await client.beta.files.download(f.id);
  const text = await resp.text();
}
```

**Requirements:**
- The `write` tool (or `bash`) must be enabled for the agent to create output files.
- Session-scoped `files.list` / `files.download` captures outputs written to `/mnt/session/outputs/`.
- The filter parameter is **`scope_id`** (REST query param `?scope_id=<session_id>`). The SDK's files resource auto-adds only the `files-api-2025-04-14` header, so pass `betas: ["managed-agents-2026-04-01"]` explicitly (or both headers on raw HTTP) — without it the API may reject `scope_id` as an unknown field. Requires `@anthropic-ai/sdk` ≥ 0.88.0 / `anthropic` (Python) ≥ 0.92.0 — older versions don't type `scope_id`. The `ant` CLI does **not** expose this flag yet; use the SDK or curl.
- Pass the session ID returned by `sessions.create()` verbatim (e.g. `sesn_011CZx...`) — the API validates the prefix.
- There's a brief indexing lag (~1–3s) between `session.status_idle` and output files appearing in `files.list`. Retry once or twice if empty.

> **Fallback when `scope_id` filtering is unavailable** (older SDK, or endpoint returns an error): send a follow-up `user.message` asking the agent to `read` each file under `/mnt/session/outputs/` and return the contents. The agent streams the file bodies back as `agent.message` text. This works for text files only and costs output tokens — use it to unblock, not as the primary path.

This gives you a bidirectional file bridge: upload reference data in, download agent artifacts out.

### GitHub Repositories

Clones a GitHub repository into the session container during initialization, before the agent begins execution. The agent can read, edit, commit, and push via `bash` (`git`). Multiple repositories per session are supported — add one `resources` entry per repo. Repositories are cached, so future sessions that use the same repository start faster.

Repositories are attached for the lifetime of the session — to change which repositories are mounted, create a new session. You **can** rotate a repository's `authorization_token` on a running session via `client.beta.sessions.resources.update(resource_id, {session_id, authorization_token})`; the resource `id` is returned at session creation and by `resources.list()`.

**Fields:**

| Field | Required | Notes |
|---|---|---|
| `type` | ✅ | `"github_repository"` |
| `url` | ✅ | The GitHub repository URL |
| `authorization_token` | ✅ | GitHub Personal Access Token with repository access. **Never echoed in API responses.** |
| `mount_path` | ❌ | Path where the repository will be cloned. Defaults to `/workspace/<repo-name>`. |
| `checkout` | ❌ | `{type: "branch", name: "..."}` or `{type: "commit", sha: "..."}`. Defaults to the repo's default branch. |

**Token permission levels** (fine-grained PATs):
- `Contents: Read` — clone only
- `Contents: Read and write` — push changes and create pull requests

**How auth works:** `authorization_token` is never placed inside the container. `git pull` / `git push` and GitHub REST calls against the attached repository are routed through an Anthropic-side git proxy that injects the token after the request leaves the sandbox. Code running in the container — including anything the agent writes — cannot read or exfiltrate it.

> ‼️ **To generate pull requests** you also need GitHub **MCP server** access — the `github_repository` resource gives filesystem + git access only. See `shared/managed-agents-tools.md` → MCP Servers. The PR workflow is: edit files in the mounted repo → push branch via `bash` (authenticated via the git proxy using `authorization_token`) → create PR via the MCP `create_pull_request` tool (authenticated via the vault).

**TypeScript:**

```ts
// 1. Create the agent — declare GitHub MCP (no auth here)
const agent = await client.beta.agents.create(
  {
    name: 'GitHub Agent',
    model: 'claude-opus-4-8',
    mcp_servers: [
      { type: 'url', name: 'github', url: 'https://api.githubcopilot.com/mcp/' },
    ],
    tools: [
      { type: 'agent_toolset_20260401', default_config: { enabled: true } },
      { type: 'mcp_toolset', mcp_server_name: 'github' },
    ],
  },
);

// 2. Start a session — attach vault for MCP auth + mount the repo
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: envId,
  vault_ids: [vaultId],  // vault contains the GitHub MCP OAuth credential
  resources: [
    {
      type: 'github_repository',
      url: 'https://github.com/owner/repo',
      authorization_token: process.env.GITHUB_TOKEN,  // repo clone token (≠ MCP auth)
      checkout: { type: 'branch', name: 'main' },
    },
  ],
});
```

**Python:**

```python
import os

agent = client.beta.agents.create(
    name="GitHub Agent",
    model="claude-opus-4-8",
    mcp_servers=[{
        "type": "url",
        "name": "github",
        "url": "https://api.githubcopilot.com/mcp/",
    }],
    tools=[
        {"type": "agent_toolset_20260401", "default_config": {"enabled": True}},
        {"type": "mcp_toolset", "mcp_server_name": "github"},
    ],
)

session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=env_id,
    vault_ids=[vault_id],  # vault contains the GitHub MCP OAuth credential
    resources=[{
        "type": "github_repository",
        "url": "https://github.com/owner/repo",
        "authorization_token": os.environ["GITHUB_TOKEN"],  # repo clone token (≠ MCP auth)
        "checkout": {"type": "branch", "name": "main"},
    }],
)
```

---

## Files API

Upload and manage files for use as session resources, and download files the agent wrote to `/mnt/session/outputs/`.

| Operation        | Method   | Path                                  | SDK |
| ---------------- | -------- | ------------------------------------- | --- |
| Upload           | `POST`   | `/v1/files`                           | `client.beta.files.upload({ file })` |
| List             | `GET`    | `/v1/files?scope_id=...`              | `client.beta.files.list({ scope_id, betas: ["managed-agents-2026-04-01"] })` |
| Get Metadata     | `GET`    | `/v1/files/{id}`                      | `client.beta.files.retrieveMetadata(id)` |
| Download         | `GET`    | `/v1/files/{id}/content`              | `client.beta.files.download(id)` → `Response` |
| Delete           | `DELETE` | `/v1/files/{id}`                      | `client.beta.files.delete(id)` |

The `scope_id` filter on List scopes the results to files written to `/mnt/session/outputs/` by that session. Without the filter, you get all files uploaded to your account.

---

## Bản dịch tiếng Việt

# Managed Agents — Environment & Resource

## Environment

Việc tạo một session yêu cầu một `environment_id`. Environment là các **mẫu cấu hình có thể tái sử dụng** dùng để khởi tạo container trong hạ tầng của Anthropic — bạn có thể tạo các environment khác nhau cho các use case khác nhau (ví dụ: trực quan hóa dữ liệu so với phát triển web, với các bộ package khác nhau). Anthropic đảm nhận việc scaling, vòng đời container, và điều phối công việc.

**Tên environment phải là duy nhất.** Tạo một environment với tên đã tồn tại sẽ trả về lỗi 409.

### Networking

| Chính sách mạng   | Mô tả                                                   |
| ---------------- | ------------------------------------------------------------- |
| `unrestricted`   | Egress toàn phần (trừ danh sách chặn theo pháp lý)                          |
| `limited`        | Mặc định từ chối; opt-in qua `allowed_hosts` / `allow_package_managers` / `allow_mcp_servers` |

```json
{
  "networking": {
    "type": "limited",
    "allow_package_managers": true,
    "allow_mcp_servers": true,
    "allowed_hosts": ["api.example.com"]
  }
}
```

Cả ba trường của `limited` đều tùy chọn. `allow_package_managers` (mặc định `false`) cho phép PyPI/npm/v.v.; `allow_mcp_servers` (mặc định `false`) cho phép các endpoint MCP server đã cấu hình của agent mà không cần liệt kê chúng trong `allowed_hosts`.

**Lưu ý về MCP:** Trong networking `limited`, hãy đặt `allow_mcp_servers: true` hoặc thêm từng domain MCP server vào `allowed_hosts`. Nếu không, container sẽ không thể truy cập chúng và các tool sẽ âm thầm thất bại.

### Tạo một environment

SDK tự động thêm `managed-agents-2026-04-01`. TypeScript:

```ts
const env = await client.beta.environments.create({
  name: "my_env",
  config: {
    type: "cloud",
    networking: { type: "unrestricted" },
  },
});
```

### Sandbox tự host (self-hosted)

Để chạy việc thực thi tool trên **hạ tầng của riêng bạn** thay vì hạ tầng của Anthropic, hãy đặt `config: {type: "self_hosted"}` — vòng lặp agent vẫn nằm ở phía Anthropic, nhưng `bash` / thao tác file / mã sẽ thực thi trong một container do bạn kiểm soát thông qua một worker outbound-polling. Khối `networking` không áp dụng ở đây (bạn kiểm soát egress). Việc mount resource (`file`, `github_repository`) và memory store hoạt động khác đi — xem `shared/managed-agents-self-hosted-sandboxes.md` để biết về worker, credential, và so sánh cloud-so-với-self-hosted.

### CRUD cho Environment

| Thao tác        | Method   | Path                                       | Ghi chú |
| ---------------- | -------- | ------------------------------------------ | ----- |
| Tạo (Create)          | `POST`   | `/v1/environments`                         | |
| Liệt kê (List)             | `GET`    | `/v1/environments`                         | Có phân trang (`limit`, `after_id`, `before_id`) |
| Lấy (Get)              | `GET`    | `/v1/environments/{id}`                    | |
| Cập nhật (Update)           | `POST`   | `/v1/environments/{id}`                    | Thay đổi chỉ áp dụng cho container **mới**; session hiện tại giữ nguyên cấu hình gốc |
| Xóa (Delete)           | `DELETE` | `/v1/environments/{id}`                    | Trả về 204. |
| Lưu trữ (Archive)          | `POST`   | `/v1/environments/{id}/archive`            | Làm cho nó thành **read-only**; session hiện tại tiếp tục chạy, session mới không thể tham chiếu đến nó. Không có unarchive — trạng thái cuối cùng (terminal). |

---

## Resource

Đính kèm file, GitHub repository, và memory store vào một session. **Việc tạo session sẽ bị chặn (block) cho đến khi mọi resource được mount xong** — container sẽ không chuyển sang trạng thái `running` cho đến khi mọi file và repo đã sẵn sàng. Tối đa **999 resource file** mỗi session. Nhiều GitHub repository mỗi session được hỗ trợ. Đối với resource `type: "memory_store"` (bộ nhớ liên-session bền vững — tối đa 8 mỗi session), xem `shared/managed-agents-memory.md`.

### Upload file (input — host → agent)

Upload một file trước qua Files API, sau đó tham chiếu bằng `file_id` + `mount_path`:

```ts
// 1. Upload
const file = await client.beta.files.upload({
  file: fs.createReadStream("data.csv"),
});

// 2. Đính kèm như một session resource
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: envId,
  resources: [
    { type: "file", file_id: file.id, mount_path: "/workspace/data.csv" }
  ],
});
```

**`mount_path` là bắt buộc** và phải là đường dẫn tuyệt đối. Thư mục cha được tự động tạo. Thư mục làm việc mặc định của agent là `/workspace`. File được mount ở chế độ read-only — agent sẽ ghi các phiên bản đã sửa đổi vào đường dẫn mới.

### Session output (output — agent → host)

Agent có thể ghi file vào `/mnt/session/outputs/` trong lúc session diễn ra. Các file này được Files API tự động thu nhận và có thể được liệt kê, tải về sau đó:

```ts
// Sau khi turn hoàn tất, liệt kê các file output thuộc phạm vi session này:
for await (const f of client.beta.files.list({
  scope_id: session.id,
  betas: ["managed-agents-2026-04-01"],
})) {
  console.log(f.filename, f.size_bytes);
  const resp = await client.beta.files.download(f.id);
  const text = await resp.text();
}
```

**Yêu cầu:**
- Tool `write` (hoặc `bash`) phải được bật cho agent để nó có thể tạo file output.
- `files.list` / `files.download` được scope theo session sẽ thu nhận các output được ghi vào `/mnt/session/outputs/`.
- Tham số filter là **`scope_id`** (query param REST `?scope_id=<session_id>`). Resource files của SDK chỉ tự động thêm header `files-api-2025-04-14`, nên hãy truyền tường minh `betas: ["managed-agents-2026-04-01"]` (hoặc cả hai header trên raw HTTP) — nếu không API có thể từ chối `scope_id` như một trường không xác định. Yêu cầu `@anthropic-ai/sdk` ≥ 0.88.0 / `anthropic` (Python) ≥ 0.92.0 — các phiên bản cũ hơn không định kiểu (type) cho `scope_id`. CLI `ant` **chưa** hỗ trợ flag này; hãy dùng SDK hoặc curl.
- Truyền chính xác session ID trả về bởi `sessions.create()` (ví dụ `sesn_011CZx...`) — API xác thực tiền tố.
- Có một độ trễ đánh chỉ mục ngắn (~1–3 giây) giữa `session.status_idle` và lúc các file output xuất hiện trong `files.list`. Hãy thử lại một hoặc hai lần nếu kết quả rỗng.

> **Phương án dự phòng khi việc lọc `scope_id` không khả dụng** (SDK cũ, hoặc endpoint trả lỗi): gửi một `user.message` tiếp theo yêu cầu agent `read` từng file trong `/mnt/session/outputs/` và trả về nội dung. Agent sẽ stream nội dung file trở lại dưới dạng text `agent.message`. Cách này chỉ hoạt động cho file text và tốn output token — dùng nó để gỡ tắc (unblock), không phải như đường chính.

Cách này cho bạn một cầu nối file hai chiều: upload dữ liệu tham chiếu vào, tải các artifact của agent ra.

### GitHub Repository

Clone một GitHub repository vào container của session trong quá trình khởi tạo, trước khi agent bắt đầu thực thi. Agent có thể đọc, sửa, commit, và push qua `bash` (`git`). Nhiều repository mỗi session được hỗ trợ — thêm một entry `resources` cho mỗi repo. Repository được cache lại, nên các session tương lai dùng cùng repository sẽ khởi động nhanh hơn.

Repository được đính kèm trong suốt vòng đời của session — để thay đổi repository nào được mount, hãy tạo một session mới. Bạn **có thể** xoay vòng (rotate) `authorization_token` của một repository trên một session đang chạy qua `client.beta.sessions.resources.update(resource_id, {session_id, authorization_token})`; `id` của resource được trả về lúc tạo session và bởi `resources.list()`.

**Các trường:**

| Trường | Bắt buộc | Ghi chú |
|---|---|---|
| `type` | ✅ | `"github_repository"` |
| `url` | ✅ | URL của GitHub repository |
| `authorization_token` | ✅ | GitHub Personal Access Token có quyền truy cập repository. **Không bao giờ được echo lại trong API response.** |
| `mount_path` | ❌ | Đường dẫn nơi repository sẽ được clone tới. Mặc định là `/workspace/<repo-name>`. |
| `checkout` | ❌ | `{type: "branch", name: "..."}` hoặc `{type: "commit", sha: "..."}`. Mặc định là branch mặc định của repo. |

**Các mức quyền của token** (fine-grained PAT):
- `Contents: Read` — chỉ clone
- `Contents: Read and write` — push thay đổi và tạo pull request

**Cách xác thực hoạt động:** `authorization_token` không bao giờ được đặt bên trong container. `git pull` / `git push` và các lệnh gọi GitHub REST đối với repository đã đính kèm được định tuyến qua một git proxy phía Anthropic, nơi token được chèn vào sau khi request đã rời khỏi sandbox. Mã đang chạy trong container — kể cả bất cứ thứ gì agent viết ra — không thể đọc hoặc rò rỉ (exfiltrate) nó.

> ‼️ **Để tạo pull request** bạn cũng cần quyền truy cập **GitHub MCP server** — resource `github_repository` chỉ cung cấp quyền truy cập filesystem + git. Xem `shared/managed-agents-tools.md` → MCP Servers. Luồng làm việc tạo PR là: sửa file trong repo đã mount → push branch qua `bash` (xác thực qua git proxy dùng `authorization_token`) → tạo PR qua tool MCP `create_pull_request` (xác thực qua vault).

**TypeScript:**

```ts
// 1. Tạo agent — khai báo GitHub MCP (không cần auth ở đây)
const agent = await client.beta.agents.create(
  {
    name: 'GitHub Agent',
    model: 'claude-opus-4-8',
    mcp_servers: [
      { type: 'url', name: 'github', url: 'https://api.githubcopilot.com/mcp/' },
    ],
    tools: [
      { type: 'agent_toolset_20260401', default_config: { enabled: true } },
      { type: 'mcp_toolset', mcp_server_name: 'github' },
    ],
  },
);

// 2. Khởi động một session — đính kèm vault cho MCP auth + mount repo
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: envId,
  vault_ids: [vaultId],  // vault chứa credential OAuth của GitHub MCP
  resources: [
    {
      type: 'github_repository',
      url: 'https://github.com/owner/repo',
      authorization_token: process.env.GITHUB_TOKEN,  // token clone repo (≠ MCP auth)
      checkout: { type: 'branch', name: 'main' },
    },
  ],
});
```

**Python:**

```python
import os

agent = client.beta.agents.create(
    name="GitHub Agent",
    model="claude-opus-4-8",
    mcp_servers=[{
        "type": "url",
        "name": "github",
        "url": "https://api.githubcopilot.com/mcp/",
    }],
    tools=[
        {"type": "agent_toolset_20260401", "default_config": {"enabled": True}},
        {"type": "mcp_toolset", "mcp_server_name": "github"},
    ],
)

session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=env_id,
    vault_ids=[vault_id],  # vault chứa credential OAuth của GitHub MCP
    resources=[{
        "type": "github_repository",
        "url": "https://github.com/owner/repo",
        "authorization_token": os.environ["GITHUB_TOKEN"],  # token clone repo (≠ MCP auth)
        "checkout": {"type": "branch", "name": "main"},
    }],
)
```

---

## Files API

Upload và quản lý file để dùng làm session resource, và tải về các file mà agent đã ghi vào `/mnt/session/outputs/`.

| Thao tác        | Method   | Path                                  | SDK |
| ---------------- | -------- | ------------------------------------- | --- |
| Upload           | `POST`   | `/v1/files`                           | `client.beta.files.upload({ file })` |
| List             | `GET`    | `/v1/files?scope_id=...`              | `client.beta.files.list({ scope_id, betas: ["managed-agents-2026-04-01"] })` |
| Get Metadata     | `GET`    | `/v1/files/{id}`                      | `client.beta.files.retrieveMetadata(id)` |
| Download         | `GET`    | `/v1/files/{id}/content`              | `client.beta.files.download(id)` → `Response` |
| Delete           | `DELETE` | `/v1/files/{id}`                      | `client.beta.files.delete(id)` |

Bộ lọc `scope_id` trên List giới hạn phạm vi kết quả về các file được session đó ghi vào `/mnt/session/outputs/`. Không có bộ lọc này, bạn sẽ nhận được tất cả file đã upload vào tài khoản của bạn.
