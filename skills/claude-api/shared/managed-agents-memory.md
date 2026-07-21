# Managed Agents — Memory Stores

> **Public beta.** Memory stores ship under the `managed-agents-2026-04-01` beta header; the SDK sets it automatically on all `client.beta.memory_stores.*` calls. If `client.beta.memory_stores` is missing, upgrade to the latest SDK release.

Sessions are ephemeral by default — when one ends, anything the agent learned is gone. A **memory store** is a workspace-scoped collection of small text documents that persists across sessions. When a store is attached to a session (via `resources[]`), it is mounted into the container as a filesystem directory; the agent reads and writes it with the ordinary file tools, and a system-prompt note tells it the mount is there.

Every mutation to a memory produces an immutable **memory version** (`memver_...`), giving you an audit trail and point-in-time rollback/redact.

## Object model

| Object | ID prefix | Scope | Notes |
| --- | --- | --- | --- |
| Memory store | `memstore_...` | Workspace | Attach to sessions via `resources[]` |
| Memory | `mem_...` | Store | One text file, addressed by `path` (≤ 100KB each — prefer many small files) |
| Memory version | `memver_...` | Memory | Immutable snapshot per mutation; `operation` ∈ `created` / `modified` / `deleted` |

## Create a store

`description` is passed to the agent so it knows what the store contains — write it for the model, not for humans.

```python
store = client.beta.memory_stores.create(
    name="User Preferences",
    description="Per-user preferences and project context.",
)
print(store.id)  # memstore_01Hx...
```

Other SDKs: TypeScript `client.beta.memoryStores.create({...})`; Go `client.Beta.MemoryStores.New(ctx, ...)`. See `shared/managed-agents-api-reference.md` → SDK Method Reference for the full per-language table.

Stores support `retrieve` / `update` / `list` (with `include_archived`, `created_at_{gte,lte}` filters) / `delete` / **`archive`**. Archive makes the store read-only — existing session attachments continue, new sessions cannot reference it; no unarchive.

### Seed with content (optional)

Pre-load reference material before any session runs. `memories.create` creates a memory at the given `path`; if a memory already exists there the call returns `409` (`memory_path_conflict_error`, with the `conflicting_memory_id`). The store ID is the first positional argument.

```python
client.beta.memory_stores.memories.create(
    store.id,
    path="/formatting_standards.md",
    content="All reports use GAAP formatting. Dates are ISO-8601...",
)
```

## Attach to a session

Memory stores go in the session's `resources[]` array alongside `file` and `github_repository` resources (see `shared/managed-agents-environments.md` → Resources). Memory stores attach at **session create time only** — `sessions.resources.add()` does not accept `memory_store`.

```python
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    resources=[
        {
            "type": "memory_store",
            "memory_store_id": store.id,
            "access": "read_write",  # or "read_only"; default is "read_write"
            "instructions": "User preferences and project context. Check before starting any task.",
        }
    ],
)
```

| Field | Required | Notes |
| --- | --- | --- |
| `type` | ✅ | `"memory_store"` |
| `memory_store_id` | ✅ | `memstore_...` |
| `access` | — | `"read_write"` (default) or `"read_only"` — enforced at the filesystem level on the mount |
| `instructions` | — | Session-specific guidance for this store, in addition to the store's `name`/`description`. ≤ 4,096 chars. |

**Max 8 memory stores per session.** Attach multiple when different slices of memory have different owners or lifecycles — e.g. one read-only shared-reference store plus one read-write per-user store, or one store per end-user/team/project sharing a single agent config.

### How the agent sees it (FUSE mount)

Each attached store is mounted in the session container at `/mnt/memory/<store-name>/`. The agent interacts with it using the standard file tools (`bash`, `read`, `write`, `edit`, `glob`, `grep`) — there are no dedicated memory tools. `access: "read_only"` makes the mount read-only at the filesystem level; `"read_write"` allows the agent to create, edit, and delete files under it. A short description of each mount (name, path, `instructions`, access) is automatically injected into the system prompt so the agent knows the store exists without you having to mention it.

Writes the agent makes under the mount are persisted back to the store and produce memory versions just like host-side `memories.update` calls.

## Manage memories directly (host-side)

Use these for review workflows, correcting bad memories, or seeding stores out-of-band.

### List

Returns `Memory | MemoryPrefix` entries — a `MemoryPrefix` (`type: "memory_prefix"`, just a `path`) is a directory-like node when listing hierarchically. Use `path_prefix` to scope (include a trailing slash: `"/notes/"` matches `/notes/a.md` but not `/notes_backup/old.md`) and `depth` to bound the tree walk. `order_by` / `order` sort the result. Pass `view="full"` to include `content` in each item; the default `"basic"` returns metadata only.

```python
for m in client.beta.memory_stores.memories.list(store.id, path_prefix="/"):
    if m.type == "memory":
        print(f"{m.path}  ({m.content_size_bytes} bytes, sha={m.content_sha256[:8]})")
    else:  # "memory_prefix"
        print(f"{m.path}/")
```

### Read

```python
mem = client.beta.memory_stores.memories.retrieve(memory_id, memory_store_id=store.id)
print(mem.content)
```

`retrieve` defaults to `view="full"` (content included); `view` matters mainly on list endpoints.

### Create vs. update

| Operation | Addressed by | Semantics |
| --- | --- | --- |
| `memories.create(store_id, path=..., content=...)` | **Path** | Create at `path`. `409` (`memory_path_conflict_error`, includes `conflicting_memory_id`) if the path is already occupied. |
| `memories.update(mem_id, memory_store_id=..., path=..., content=...)` | **`mem_...` ID** | Mutate existing memory. Change `content`, `path` (rename), or both. Renaming onto an occupied path returns the same `409 memory_path_conflict_error`. |

```python
mem = client.beta.memory_stores.memories.create(
    store.id,
    path="/preferences/formatting.md",
    content="Always use tabs, not spaces.",
)

client.beta.memory_stores.memories.update(
    mem.id,
    memory_store_id=store.id,
    path="/archive/2026_q1_formatting.md",  # rename
)
```

### Optimistic concurrency (precondition on `update`)

`memories.update` accepts a `precondition` so you can read → modify → write back without clobbering a concurrent writer. The only supported type is `content_sha256`. On mismatch the API returns `409` (`memory_precondition_failed_error`) — re-read and retry against fresh state.

```python
client.beta.memory_stores.memories.update(
    mem.id,
    memory_store_id=store.id,
    content="CORRECTED: Always use 2-space indentation.",
    precondition={"type": "content_sha256", "content_sha256": mem.content_sha256},
)
```

### Delete

```python
client.beta.memory_stores.memories.delete(mem.id, memory_store_id=store.id)
```

Pass `expected_content_sha256` for a conditional delete.

## Audit and rollback — memory versions

Every mutation creates an immutable `memver_...` snapshot. Versions accumulate for the lifetime of the parent memory; `memories.retrieve` always returns the current head, the version endpoints give you history.

| Operation that triggers it | `operation` field on the version |
| --- | --- |
| `memories.create` at a new path | `"created"` |
| `memories.update` changing `content`, `path`, or both (or an agent-side write to the mount) | `"modified"` |
| `memories.delete` | `"deleted"` |

Each version also records `created_by` — an actor object with `type` ∈ `session_actor` / `api_actor` / `user_actor` — and, after redaction, `redacted_at` + `redacted_by`.

### List versions

Newest-first, paginated. Filter by `memory_id`, `operation`, `session_id`, `api_key_id`, or `created_at_gte` / `created_at_lte`. Pass `view="full"` to include `content`; default is metadata-only.

```python
for v in client.beta.memory_stores.memory_versions.list(store.id, memory_id=mem.id):
    print(f"{v.id}: {v.operation}")
```

### Retrieve a version

```python
version = client.beta.memory_stores.memory_versions.retrieve(
    version_id, memory_store_id=store.id
)
print(version.content)
```

### Redact a version

Scrubs content from a historical version while preserving the audit trail (actor + timestamps). Clears `content`, `content_sha256`, `content_size_bytes`, and `path`; everything else stays. Use for leaked secrets, PII, or user-deletion requests.

```python
client.beta.memory_stores.memory_versions.redact(version_id, memory_store_id=store.id)
```

## Endpoint reference

See `shared/managed-agents-api-reference.md` → Memory Stores / Memories / Memory Versions for the full HTTP method/path tables. Raw HTTP base path:

```
POST   /v1/memory_stores
POST   /v1/memory_stores/{memory_store_id}/archive
GET    /v1/memory_stores/{memory_store_id}/memories
PATCH  /v1/memory_stores/{memory_store_id}/memories/{memory_id}
GET    /v1/memory_stores/{memory_store_id}/memory_versions
POST   /v1/memory_stores/{memory_store_id}/memory_versions/{version_id}/redact
```

For cURL examples and the CLI (`ant beta:memory-stores ...`), WebFetch the Memory URL in `shared/live-sources.md` → Managed Agents.

---

## Bản dịch tiếng Việt

# Managed Agents — Memory Store

> **Public beta.** Memory store hoạt động dưới beta header `managed-agents-2026-04-01`; SDK tự động đặt header này trên mọi lệnh gọi `client.beta.memory_stores.*`. Nếu `client.beta.memory_stores` không tồn tại, hãy nâng cấp lên phiên bản SDK mới nhất.

Session mặc định là tạm thời (ephemeral) — khi một session kết thúc, bất cứ điều gì agent đã học được sẽ biến mất. Một **memory store** là một tập hợp các tài liệu văn bản nhỏ, có phạm vi (scope) theo workspace, tồn tại lâu dài qua các session. Khi một store được đính kèm vào một session (qua `resources[]`), nó được mount vào container dưới dạng một thư mục filesystem; agent đọc và ghi vào đó bằng các tool file thông thường, và một ghi chú trong system prompt cho agent biết mount đó tồn tại.

Mỗi lần sửa đổi (mutation) một memory sẽ tạo ra một **phiên bản memory (memory version)** bất biến (`memver_...`), cho bạn một dấu vết kiểm toán (audit trail) và khả năng rollback/redact theo thời điểm.

## Mô hình đối tượng

| Đối tượng | Tiền tố ID | Phạm vi | Ghi chú |
| --- | --- | --- | --- |
| Memory store | `memstore_...` | Workspace | Đính kèm vào session qua `resources[]` |
| Memory | `mem_...` | Store | Một file văn bản, được định địa chỉ bằng `path` (≤ 100KB mỗi file — ưu tiên nhiều file nhỏ) |
| Memory version | `memver_...` | Memory | Snapshot bất biến cho mỗi lần sửa đổi; `operation` ∈ `created` / `modified` / `deleted` |

## Tạo một store

`description` được truyền cho agent để nó biết store chứa gì — hãy viết cho model, không phải cho con người.

```python
store = client.beta.memory_stores.create(
    name="User Preferences",
    description="Per-user preferences and project context.",
)
print(store.id)  # memstore_01Hx...
```

Các SDK khác: TypeScript `client.beta.memoryStores.create({...})`; Go `client.Beta.MemoryStores.New(ctx, ...)`. Xem `shared/managed-agents-api-reference.md` → SDK Method Reference để có bảng đầy đủ theo từng ngôn ngữ.

Store hỗ trợ `retrieve` / `update` / `list` (với các filter `include_archived`, `created_at_{gte,lte}`) / `delete` / **`archive`**. Archive làm cho store thành read-only — các session đã đính kèm tiếp tục hoạt động, session mới không thể tham chiếu đến nó; không có unarchive.

### Nạp sẵn nội dung (tùy chọn)

Nạp sẵn tài liệu tham khảo trước khi bất kỳ session nào chạy. `memories.create` tạo một memory tại `path` đã cho; nếu một memory đã tồn tại ở đó, lệnh gọi sẽ trả về `409` (`memory_path_conflict_error`, kèm `conflicting_memory_id`). ID của store là tham số vị trí đầu tiên.

```python
client.beta.memory_stores.memories.create(
    store.id,
    path="/formatting_standards.md",
    content="All reports use GAAP formatting. Dates are ISO-8601...",
)
```

## Đính kèm vào một session

Memory store nằm trong mảng `resources[]` của session cùng với các resource `file` và `github_repository` (xem `shared/managed-agents-environments.md` → Resources). Memory store chỉ có thể đính kèm **tại thời điểm tạo session** — `sessions.resources.add()` không chấp nhận `memory_store`.

```python
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    resources=[
        {
            "type": "memory_store",
            "memory_store_id": store.id,
            "access": "read_write",  # hoặc "read_only"; mặc định là "read_write"
            "instructions": "User preferences and project context. Check before starting any task.",
        }
    ],
)
```

| Trường | Bắt buộc | Ghi chú |
| --- | --- | --- |
| `type` | ✅ | `"memory_store"` |
| `memory_store_id` | ✅ | `memstore_...` |
| `access` | — | `"read_write"` (mặc định) hoặc `"read_only"` — được thực thi ở cấp filesystem trên điểm mount |
| `instructions` | — | Hướng dẫn riêng cho session đối với store này, bổ sung cho `name`/`description` của store. ≤ 4.096 ký tự. |

**Tối đa 8 memory store mỗi session.** Đính kèm nhiều store khi các phần khác nhau của memory có chủ sở hữu hoặc vòng đời khác nhau — ví dụ một store tham chiếu chung read-only cộng với một store read-write theo từng user, hoặc một store cho mỗi end-user/team/project chia sẻ chung một cấu hình agent.

### Cách agent nhìn thấy nó (FUSE mount)

Mỗi store được đính kèm sẽ được mount trong container của session tại `/mnt/memory/<store-name>/`. Agent tương tác với nó bằng các tool file tiêu chuẩn (`bash`, `read`, `write`, `edit`, `glob`, `grep`) — không có tool memory chuyên dụng nào. `access: "read_only"` làm cho mount chỉ đọc ở cấp filesystem; `"read_write"` cho phép agent tạo, sửa, và xóa file bên dưới đó. Một mô tả ngắn của mỗi mount (tên, đường dẫn, `instructions`, quyền truy cập) được tự động chèn vào system prompt để agent biết store tồn tại mà bạn không cần phải đề cập đến nó.

Các thao tác ghi mà agent thực hiện dưới mount được lưu trữ lại vào store và tạo ra các phiên bản memory giống như các lệnh gọi `memories.update` phía host.

## Quản lý memory trực tiếp (phía host)

Dùng những thao tác này cho các luồng review, sửa các memory sai, hoặc nạp sẵn store ngoài luồng (out-of-band).

### List

Trả về các entry `Memory | MemoryPrefix` — một `MemoryPrefix` (`type: "memory_prefix"`, chỉ là một `path`) là một node dạng thư mục khi liệt kê theo cấp bậc. Dùng `path_prefix` để giới hạn phạm vi (bao gồm dấu gạch chéo ở cuối: `"/notes/"` khớp `/notes/a.md` nhưng không khớp `/notes_backup/old.md`) và `depth` để giới hạn việc duyệt cây. `order_by` / `order` sắp xếp kết quả. Truyền `view="full"` để bao gồm `content` trong mỗi item; mặc định `"basic"` chỉ trả về metadata.

```python
for m in client.beta.memory_stores.memories.list(store.id, path_prefix="/"):
    if m.type == "memory":
        print(f"{m.path}  ({m.content_size_bytes} bytes, sha={m.content_sha256[:8]})")
    else:  # "memory_prefix"
        print(f"{m.path}/")
```

### Đọc (Read)

```python
mem = client.beta.memory_stores.memories.retrieve(memory_id, memory_store_id=store.id)
print(mem.content)
```

`retrieve` mặc định `view="full"` (bao gồm content); `view` chủ yếu ảnh hưởng đến các endpoint list.

### Create so với update

| Thao tác | Được định địa chỉ bởi | Ngữ nghĩa |
| --- | --- | --- |
| `memories.create(store_id, path=..., content=...)` | **Path** | Tạo tại `path`. `409` (`memory_path_conflict_error`, bao gồm `conflicting_memory_id`) nếu path đã bị chiếm. |
| `memories.update(mem_id, memory_store_id=..., path=..., content=...)` | **ID `mem_...`** | Sửa đổi memory hiện có. Đổi `content`, `path` (đổi tên), hoặc cả hai. Đổi tên tới một path đã bị chiếm sẽ trả về cùng lỗi `409 memory_path_conflict_error`. |

```python
mem = client.beta.memory_stores.memories.create(
    store.id,
    path="/preferences/formatting.md",
    content="Always use tabs, not spaces.",
)

client.beta.memory_stores.memories.update(
    mem.id,
    memory_store_id=store.id,
    path="/archive/2026_q1_formatting.md",  # đổi tên
)
```

### Concurrency lạc quan (điều kiện tiên quyết trên `update`)

`memories.update` chấp nhận một `precondition` để bạn có thể đọc → sửa đổi → ghi lại mà không đè lên một tiến trình ghi đồng thời khác. Loại được hỗ trợ duy nhất là `content_sha256`. Khi không khớp, API trả về `409` (`memory_precondition_failed_error`) — hãy đọc lại và thử lại trên trạng thái mới nhất.

```python
client.beta.memory_stores.memories.update(
    mem.id,
    memory_store_id=store.id,
    content="CORRECTED: Always use 2-space indentation.",
    precondition={"type": "content_sha256", "content_sha256": mem.content_sha256},
)
```

### Xóa (Delete)

```python
client.beta.memory_stores.memories.delete(mem.id, memory_store_id=store.id)
```

Truyền `expected_content_sha256` để xóa có điều kiện.

## Kiểm toán và rollback — phiên bản memory

Mỗi lần sửa đổi tạo ra một snapshot bất biến `memver_...`. Các phiên bản tích lũy trong suốt vòng đời của memory cha; `memories.retrieve` luôn trả về bản mới nhất (head), còn các endpoint version cho bạn lịch sử.

| Thao tác kích hoạt nó | Trường `operation` trên phiên bản |
| --- | --- |
| `memories.create` tại một path mới | `"created"` |
| `memories.update` thay đổi `content`, `path`, hoặc cả hai (hoặc một lượt ghi phía agent vào mount) | `"modified"` |
| `memories.delete` | `"deleted"` |

Mỗi phiên bản cũng ghi lại `created_by` — một đối tượng actor với `type` ∈ `session_actor` / `api_actor` / `user_actor` — và, sau khi bị redact, `redacted_at` + `redacted_by`.

### Liệt kê các phiên bản

Mới nhất trước, có phân trang. Lọc theo `memory_id`, `operation`, `session_id`, `api_key_id`, hoặc `created_at_gte` / `created_at_lte`. Truyền `view="full"` để bao gồm `content`; mặc định chỉ là metadata.

```python
for v in client.beta.memory_stores.memory_versions.list(store.id, memory_id=mem.id):
    print(f"{v.id}: {v.operation}")
```

### Lấy một phiên bản

```python
version = client.beta.memory_stores.memory_versions.retrieve(
    version_id, memory_store_id=store.id
)
print(version.content)
```

### Redact một phiên bản

Xóa sạch nội dung khỏi một phiên bản lịch sử trong khi vẫn giữ lại dấu vết kiểm toán (actor + timestamp). Xóa `content`, `content_sha256`, `content_size_bytes`, và `path`; mọi thứ khác vẫn giữ nguyên. Dùng cho các secret bị rò rỉ, PII, hoặc yêu cầu xóa dữ liệu của người dùng.

```python
client.beta.memory_stores.memory_versions.redact(version_id, memory_store_id=store.id)
```

## Tham chiếu endpoint

Xem `shared/managed-agents-api-reference.md` → Memory Stores / Memories / Memory Versions để có bảng đầy đủ về HTTP method/path. Base path raw HTTP:

```
POST   /v1/memory_stores
POST   /v1/memory_stores/{memory_store_id}/archive
GET    /v1/memory_stores/{memory_store_id}/memories
PATCH  /v1/memory_stores/{memory_store_id}/memories/{memory_id}
GET    /v1/memory_stores/{memory_store_id}/memory_versions
POST   /v1/memory_stores/{memory_store_id}/memory_versions/{version_id}/redact
```

Để xem ví dụ cURL và CLI (`ant beta:memory-stores ...`), hãy WebFetch URL Memory trong `shared/live-sources.md` → Managed Agents.
