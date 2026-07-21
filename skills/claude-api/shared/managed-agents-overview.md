# Managed Agents — Overview

Managed Agents provisions a container per session as the agent's workspace. The agent loop runs on Anthropic's orchestration layer; the container is where the agent's *tools* execute — bash commands, file operations, code. You create a persisted **Agent** config (model, system prompt, tools, MCP servers, skills), then start **Sessions** that reference it. The session streams events back to you; you send user messages and tool results in.

## ⚠️ THE MANDATORY FLOW: Agent (once) → Session (every run)

**Why agents are separate objects: versioning.** An agent is a persisted, versioned config — every update creates a new immutable version, and sessions pin to a version at creation time. This lets you iterate on the agent (tweak the prompt, add a tool) without breaking sessions already running, roll back if a change regresses, and A/B test versions side-by-side. None of that works if you `agents.create()` fresh on every run.

Every session references a pre-created `/v1/agents` object. Create the agent once, store the ID, and reuse it across runs.

| Step | Call | Frequency |
|---|---|---|
| 1 | `POST /v1/agents` — `model`, `system`, `tools`, `mcp_servers`, `skills` live here | **ONCE.** Store `agent.id` **and** `agent.version`. |
| 2 | `POST /v1/sessions` — `agent: "agent_abc123"` or `{type: "agent", id, version}` | **Every run.** String shorthand uses latest version. |

If you're about to write `sessions.create()` with `model`, `system`, or `tools` on the session body — **stop**. Those fields live on `agents.create()`. The session takes a *pointer* only.

**When generating code, separate setup from runtime.** `agents.create()` belongs in a setup script (or a guarded `if agent_id is None:` block), not at the top of the hot path. If the user's code calls `agents.create()` on every invocation, they're accumulating orphaned agents and paying the create latency for nothing. The correct shape is: create once → persist the ID (config file, env var, secrets manager) → every run loads the ID and calls `sessions.create()`.

**To change the agent's behavior, use `POST /v1/agents/{id}` — don't create a new one.** Each update bumps the version; running sessions keep their pinned version, new sessions get the latest (or pin explicitly via `{type: "agent", id, version}`). See `shared/managed-agents-core.md` → Agents → Versioning. To change `tools`/`mcp_servers`/`vault_ids` on **one running session** without touching the agent object, use `sessions.update()` — see `shared/managed-agents-core.md` → Updating the agent configuration mid-session.

## Beta Headers

Managed Agents is in beta. The SDK sets required beta headers automatically:

| Beta Header                    | What it enables                                      |
| ------------------------------ | ---------------------------------------------------- |
| `managed-agents-2026-04-01`    | Agents, Environments, Sessions, Events, Session Resources, Session Threads, Outcomes, Multiagent, Vaults, Credentials, Memory Stores, Deployments |
| `skills-2025-10-02`            | Skills API (for managing custom skill definitions)   |
| `files-api-2025-04-14`         | Files API for file uploads                           |

**Which beta header goes where:** The SDK sets `managed-agents-2026-04-01` automatically on `client.beta.{agents,environments,sessions,vaults,memory_stores,deployments,deployment_runs}.*` calls, and `files-api-2025-04-14` / `skills-2025-10-02` automatically on `client.beta.files.*` / `client.beta.skills.*` calls. You do NOT need to add the Skills or Files beta header when calling Managed Agents endpoints. **Exception — session-scoped file listing:** `client.beta.files.list({scope_id: session.id})` is a Files endpoint that takes a Managed Agents parameter, so it needs **both** headers. Pass `betas: ["managed-agents-2026-04-01"]` explicitly on that call (the SDK adds the Files header; you add the Managed Agents one). See `shared/managed-agents-environments.md` → Session outputs.


## Reading Guide

| User wants to...                       | Read these files                                        |
| -------------------------------------- | ------------------------------------------------------- |
| **Get started from scratch / "help me set up an agent"** | `shared/managed-agents-onboarding.md` — guided interview (WHERE→WHO→WHAT→WATCH), then emit code |
| Understand how the API works           | `shared/managed-agents-core.md`                         |
| See the full endpoint reference        | `shared/managed-agents-api-reference.md`                |
| **Create an agent** (required first step) | `shared/managed-agents-core.md` (Agents section) + language file |
| Update/version an agent                | `shared/managed-agents-core.md` (Agents → Versioning) — update, don't re-create |
| Create a session                       | `shared/managed-agents-core.md` + `{lang}/managed-agents/README.md` (cURL/C#: `curl/managed-agents.md`) |
| Configure tools and permissions        | `shared/managed-agents-tools.md`                        |
| Set up MCP servers                     | `shared/managed-agents-tools.md` (MCP Servers section)  |
| Stream events / handle tool_use        | `shared/managed-agents-events.md` + language file       |
| Get notified of session state changes via webhook (no polling) | `shared/managed-agents-webhooks.md` — Console-registered endpoint, HMAC verify, thin payload + fetch |
| Define an outcome / rubric-graded iterate loop | `shared/managed-agents-outcomes.md` — `user.define_outcome` event, grader, `span.outcome_evaluation_*` events |
| Coordinate multiple agents / subagents / threads | `shared/managed-agents-multiagent.md` — `multiagent: {type: "coordinator", agents: [...]}` on the agent, session threads, cross-posted tool confirmations |
| Set up environments                    | `shared/managed-agents-environments.md` + language file |
| Run tool execution in your own infra / VPC (self-hosted sandbox) | `shared/managed-agents-self-hosted-sandboxes.md` — `config:{type:"self_hosted"}`, `ANTHROPIC_ENVIRONMENT_KEY`, `EnvironmentWorker.run()` / `ant beta:worker poll` |
| Upload files / attach repos            | `shared/managed-agents-environments.md` (Resources)     |
| Give agents persistent memory across sessions | `shared/managed-agents-memory.md` — memory stores, `memory_store` session resource, preconditions, versions/redact |
| Define agents/environments as version-controlled YAML; drive the API from the shell | `shared/anthropic-cli.md` — `ant beta:agents create < agent.yaml`, `--transform`, `@file` inlining |
| Store credentials (MCP auth, API keys for CLIs/SDKs) | `shared/managed-agents-tools.md` (Vaults section) — `mcp_oauth` / `static_bearer` / `environment_variable` |
| Call a non-MCP API / CLI that needs a secret | `shared/managed-agents-tools.md` (Vaults section) — `environment_variable` credential, substituted at egress. If that doesn't fit (e.g. self-hosted sandboxes), `shared/managed-agents-client-patterns.md` Pattern 9 keeps the secret host-side via a custom tool |
| Run an agent on a recurring cron schedule | `shared/managed-agents-scheduled-deployments.md` — deployments, deployment runs, pause/auto-pause |

## Common Pitfalls

- **Agent FIRST, then session — NO EXCEPTIONS** — the session's `agent` field accepts **only** a string ID or `{type: "agent", id, version}`. `model`, `system`, `tools`, `mcp_servers`, `skills` are **top-level fields on `POST /v1/agents`**, never on `sessions.create()`. If the user hasn't created an agent, that is step zero of every example.
- **Agent ONCE, not every run** — `agents.create()` is a setup step. Store the returned `agent_id` and reuse it; don't call `agents.create()` at the top of your hot path. If the agent's config needs to change, `POST /v1/agents/{id}` — each update creates a new version, and sessions can pin to a specific version for reproducibility.
- **MCP auth goes through vaults** — the agent's `mcp_servers` array declares `{type, name, url}` only (no auth). Credentials live in vaults (`client.beta.vaults.credentials.create`) and attach to sessions via `vault_ids`. Anthropic auto-refreshes OAuth tokens using the stored refresh token. Vaults also hold `environment_variable` credentials for non-MCP services (CLIs, SDKs, direct API calls) — substituted at egress, never visible in the sandbox.
- **Reconcile resources before the first run** — a session with a clear ask but a missing tool, credential, data mount, or context will discover the gap mid-run, then flail and give up. Before creating the session, check that every action in the task maps to a configured tool/MCP server, every MCP server has a vault credential, and every referenced file/host is mounted/reachable. When helping a user set one up, run the reconciliation in `shared/managed-agents-onboarding.md` → §3 Pre-flight viability check.
- **Stream to get events** — `GET /v1/sessions/{id}/events/stream` is the primary way to receive agent output in real-time.
- **SSE stream has no replay — reconnect with consolidation** — if the stream drops while a `agent.tool_use`, `agent.mcp_tool_use`, or `agent.custom_tool_use` is pending resolution (`user.tool_confirmation` for the first two, `user.custom_tool_result` for the last one), the session deadlocks (client disconnects → session idles → reconnect happens → no client resolution happens). On every (re)connect: open stream with `GET /v1/sessions/{id}/events/stream` , fetch `GET /v1/sessions/{id}/events`, dedupe by event ID, then proceed. See `shared/managed-agents-events.md` → Reconnecting after a dropped stream.
- **Don't trust HTTP-library timeouts as wall-clock caps** — `requests` `timeout=(c, r)` and `httpx.Timeout(n)` are *per-chunk* read timeouts; they reset every byte, so a trickling connection can block indefinitely. For a hard deadline on raw-HTTP polling, track `time.monotonic()` at the loop level and bail explicitly. Prefer the SDK's `sessions.events.stream()` / `session.events.list()` over hand-rolled HTTP. See `shared/managed-agents-events.md` → Receiving Events.
- **Messages queue** — you can send events while the session is `running` or `idle`; they're processed in order. No need to wait for a response before sending the next message.
- **Environment `config.type` is `"cloud"` or `"self_hosted"`** — `cloud` runs the container on Anthropic's infrastructure; `self_hosted` moves tool execution to your own (see `shared/managed-agents-self-hosted-sandboxes.md`).
- **Archive is permanent on every resource** — archiving an agent, environment, session, vault, credential, or memory store makes it read-only with no unarchive. For agents, environments, and memory stores specifically, archived resources cannot be referenced by new sessions (existing sessions continue). Do not call `.archive()` on a production agent, environment, or memory store as cleanup — **always confirm with the user before archiving**.

---

## Bản dịch tiếng Việt

# Managed Agents — Tổng quan

Managed Agents cấp phát một container cho mỗi session làm không gian làm việc của agent. Vòng lặp agent (agent loop) chạy trên lớp điều phối (orchestration layer) của Anthropic; container là nơi các *tool* của agent thực thi — lệnh bash, thao tác file, code. Bạn tạo một cấu hình **Agent** được lưu trữ lâu dài (model, system prompt, tools, MCP servers, skills), sau đó khởi động các **Session** tham chiếu đến cấu hình đó. Session sẽ stream các sự kiện (event) trả về cho bạn; bạn gửi tin nhắn người dùng và kết quả tool vào.

## ⚠️ LUỒNG BẮT BUỘC: Agent (một lần) → Session (mỗi lần chạy)

**Tại sao agent là các đối tượng riêng biệt: việc quản lý phiên bản (versioning).** Một agent là một cấu hình được lưu trữ lâu dài, có phiên bản — mỗi lần cập nhật tạo ra một phiên bản bất biến (immutable) mới, và session sẽ gắn (pin) vào một phiên bản tại thời điểm được tạo. Điều này cho phép bạn cải tiến agent (chỉnh sửa prompt, thêm tool) mà không làm hỏng các session đang chạy, quay lui (rollback) nếu một thay đổi gây lỗi, và A/B test các phiên bản song song với nhau. Không điều nào trong số đó khả thi nếu bạn gọi `agents.create()` mới mỗi lần chạy.

Mỗi session tham chiếu đến một đối tượng `/v1/agents` đã được tạo trước. Hãy tạo agent một lần, lưu lại ID, và tái sử dụng nó cho các lần chạy sau.

| Bước | Lệnh gọi | Tần suất |
|---|---|---|
| 1 | `POST /v1/agents` — `model`, `system`, `tools`, `mcp_servers`, `skills` nằm ở đây | **MỘT LẦN.** Lưu lại `agent.id` **và** `agent.version`. |
| 2 | `POST /v1/sessions` — `agent: "agent_abc123"` hoặc `{type: "agent", id, version}` | **Mỗi lần chạy.** Cách viết tắt bằng string sẽ dùng phiên bản mới nhất. |

Nếu bạn sắp viết `sessions.create()` với `model`, `system`, hoặc `tools` trong body của session — **dừng lại**. Các trường đó thuộc về `agents.create()`. Session chỉ nhận một *con trỏ (pointer)* mà thôi.

**Khi sinh code, hãy tách phần setup ra khỏi phần runtime.** `agents.create()` thuộc về một script setup (hoặc một khối `if agent_id is None:` có bảo vệ), chứ không phải ở đầu của đường chạy chính (hot path). Nếu code của người dùng gọi `agents.create()` ở mỗi lần gọi, họ sẽ tích lũy các agent mồ côi (orphaned) và tốn độ trễ tạo mới một cách vô ích. Hình dạng đúng là: tạo một lần → lưu lại ID (file cấu hình, biến môi trường, trình quản lý bí mật) → mỗi lần chạy sẽ nạp ID đó và gọi `sessions.create()`.

**Để thay đổi hành vi của agent, dùng `POST /v1/agents/{id}` — đừng tạo mới.** Mỗi lần cập nhật sẽ tăng số phiên bản; các session đang chạy giữ nguyên phiên bản đã gắn, session mới sẽ nhận phiên bản mới nhất (hoặc gắn tường minh qua `{type: "agent", id, version}`). Xem `shared/managed-agents-core.md` → Agents → Versioning. Để thay đổi `tools`/`mcp_servers`/`vault_ids` trên **một session đang chạy** mà không đụng đến đối tượng agent, dùng `sessions.update()` — xem `shared/managed-agents-core.md` → Updating the agent configuration mid-session.

## Beta Headers

Managed Agents đang ở giai đoạn beta. SDK tự động thiết lập các beta header cần thiết:

| Beta Header                    | Tính năng được kích hoạt                                      |
| ------------------------------ | ---------------------------------------------------- |
| `managed-agents-2026-04-01`    | Agents, Environments, Sessions, Events, Session Resources, Session Threads, Outcomes, Multiagent, Vaults, Credentials, Memory Stores, Deployments |
| `skills-2025-10-02`            | Skills API (để quản lý các định nghĩa skill tùy chỉnh)   |
| `files-api-2025-04-14`         | Files API để tải file lên   |

**Beta header nào dùng ở đâu:** SDK tự động thiết lập `managed-agents-2026-04-01` trên các lệnh gọi `client.beta.{agents,environments,sessions,vaults,memory_stores,deployments,deployment_runs}.*`, và `files-api-2025-04-14` / `skills-2025-10-02` tự động trên các lệnh gọi `client.beta.files.*` / `client.beta.skills.*`. Bạn KHÔNG cần thêm beta header của Skills hay Files khi gọi các endpoint của Managed Agents. **Ngoại lệ — liệt kê file theo phạm vi session:** `client.beta.files.list({scope_id: session.id})` là một endpoint của Files nhưng lại nhận một tham số của Managed Agents, nên nó cần **cả hai** header. Truyền `betas: ["managed-agents-2026-04-01"]` tường minh trong lệnh gọi đó (SDK sẽ thêm header của Files; bạn thêm header của Managed Agents). Xem `shared/managed-agents-environments.md` → Session outputs.


## Hướng dẫn đọc tài liệu

| Người dùng muốn...                       | Đọc các file này                                        |
| -------------------------------------- | ------------------------------------------------------- |
| **Bắt đầu từ đầu / "giúp tôi thiết lập một agent"** | `shared/managed-agents-onboarding.md` — phỏng vấn có hướng dẫn (WHERE→WHO→WHAT→WATCH), sau đó sinh code |
| Hiểu cách API hoạt động           | `shared/managed-agents-core.md`                         |
| Xem tài liệu tham khảo endpoint đầy đủ        | `shared/managed-agents-api-reference.md`                |
| **Tạo một agent** (bước đầu tiên bắt buộc) | `shared/managed-agents-core.md` (mục Agents) + file theo ngôn ngữ |
| Cập nhật/lên phiên bản một agent                | `shared/managed-agents-core.md` (Agents → Versioning) — cập nhật, đừng tạo lại |
| Tạo một session                       | `shared/managed-agents-core.md` + `{lang}/managed-agents/README.md` (cURL/C#: `curl/managed-agents.md`) |
| Cấu hình tool và quyền hạn        | `shared/managed-agents-tools.md`                        |
| Thiết lập MCP server           | `shared/managed-agents-tools.md` (mục MCP Servers)  |
| Stream sự kiện / xử lý tool_use        | `shared/managed-agents-events.md` + file theo ngôn ngữ       |
| Nhận thông báo thay đổi trạng thái session qua webhook (không cần polling) | `shared/managed-agents-webhooks.md` — endpoint đăng ký trong Console, xác minh HMAC, payload gọn + fetch |
| Định nghĩa một outcome / vòng lặp cải tiến chấm điểm theo rubric | `shared/managed-agents-outcomes.md` — sự kiện `user.define_outcome`, grader, các sự kiện `span.outcome_evaluation_*` |
| Điều phối nhiều agent / subagent / thread | `shared/managed-agents-multiagent.md` — `multiagent: {type: "coordinator", agents: [...]}` trên agent, session threads, xác nhận tool được chuyển tiếp qua các thread |
| Thiết lập environment                    | `shared/managed-agents-environments.md` + file theo ngôn ngữ |
| Chạy việc thực thi tool trên hạ tầng/VPC riêng của bạn (self-hosted sandbox) | `shared/managed-agents-self-hosted-sandboxes.md` — `config:{type:"self_hosted"}`, `ANTHROPIC_ENVIRONMENT_KEY`, `EnvironmentWorker.run()` / `ant beta:worker poll` |
| Tải file lên / đính kèm repo            | `shared/managed-agents-environments.md` (mục Resources)     |
| Cho agent bộ nhớ lâu dài qua các session | `shared/managed-agents-memory.md` — memory stores, session resource `memory_store`, các điều kiện tiên quyết, phiên bản/redact |
| Định nghĩa agent/environment dưới dạng YAML có quản lý phiên bản; điều khiển API từ shell | `shared/anthropic-cli.md` — `ant beta:agents create < agent.yaml`, `--transform`, inline hóa `@file` |
| Lưu trữ credential (xác thực MCP, API key cho CLI/SDK) | `shared/managed-agents-tools.md` (mục Vaults) — `mcp_oauth` / `static_bearer` / `environment_variable` |
| Gọi một API/CLI không phải MCP mà cần bí mật (secret) | `shared/managed-agents-tools.md` (mục Vaults) — credential `environment_variable`, được thay thế tại lối ra (egress). Nếu điều đó không phù hợp (ví dụ self-hosted sandbox), Pattern 9 trong `shared/managed-agents-client-patterns.md` giữ bí mật ở phía host thông qua một tool tùy chỉnh |
| Chạy một agent theo lịch cron định kỳ | `shared/managed-agents-scheduled-deployments.md` — deployments, deployment runs, pause/auto-pause |

## Các lỗi thường gặp cần tránh

- **Agent TRƯỚC, rồi mới đến session — KHÔNG NGOẠI LỆ** — trường `agent` của session chỉ chấp nhận **duy nhất** một string ID hoặc `{type: "agent", id, version}`. `model`, `system`, `tools`, `mcp_servers`, `skills` là **các trường cấp cao nhất trên `POST /v1/agents`**, không bao giờ nằm trên `sessions.create()`. Nếu người dùng chưa tạo agent, đó là bước số 0 của mọi ví dụ.
- **Agent MỘT LẦN, không phải mỗi lần chạy** — `agents.create()` là một bước setup. Hãy lưu lại `agent_id` trả về và tái sử dụng; đừng gọi `agents.create()` ở đầu đường chạy chính. Nếu cấu hình của agent cần thay đổi, dùng `POST /v1/agents/{id}` — mỗi lần cập nhật tạo ra một phiên bản mới, và session có thể gắn vào một phiên bản cụ thể để đảm bảo khả năng tái tạo (reproducibility).
- **Xác thực MCP đi qua vault** — mảng `mcp_servers` của agent chỉ khai báo `{type, name, url}` (không có xác thực). Credential nằm trong vault (`client.beta.vaults.credentials.create`) và được đính kèm vào session qua `vault_ids`. Anthropic tự động làm mới OAuth token bằng refresh token đã lưu. Vault cũng lưu trữ credential `environment_variable` cho các dịch vụ không phải MCP (CLI, SDK, lệnh gọi API trực tiếp) — được thay thế tại lối ra, không bao giờ hiển thị trong sandbox.
- **Đối soát tài nguyên trước lần chạy đầu tiên** — một session có yêu cầu rõ ràng nhưng thiếu tool, credential, điểm gắn dữ liệu (data mount), hoặc ngữ cảnh sẽ phát hiện lỗ hổng giữa chừng, rồi loay hoay và bỏ cuộc. Trước khi tạo session, hãy kiểm tra rằng mọi hành động trong tác vụ đều ánh xạ tới một tool/MCP server đã cấu hình, mọi MCP server đều có credential vault, và mọi file/host được tham chiếu đều được mount/tiếp cận được. Khi giúp người dùng thiết lập, hãy chạy bước đối soát trong `shared/managed-agents-onboarding.md` → §3 Pre-flight viability check.
- **Stream để nhận sự kiện** — `GET /v1/sessions/{id}/events/stream` là cách chính để nhận đầu ra của agent theo thời gian thực.
- **Luồng SSE không có khả năng phát lại — kết nối lại kèm hợp nhất (consolidation)** — nếu luồng bị ngắt trong khi một `agent.tool_use`, `agent.mcp_tool_use`, hoặc `agent.custom_tool_use` đang chờ được giải quyết (`user.tool_confirmation` cho hai loại đầu, `user.custom_tool_result` cho loại cuối), session sẽ bị deadlock (client ngắt kết nối → session ở trạng thái idle → kết nối lại xảy ra → không có sự giải quyết nào từ client xảy ra). Ở mỗi lần (kết nối) lại: mở luồng bằng `GET /v1/sessions/{id}/events/stream`, lấy `GET /v1/sessions/{id}/events`, khử trùng lặp theo event ID, rồi mới tiếp tục. Xem `shared/managed-agents-events.md` → Reconnecting after a dropped stream.
- **Đừng tin tưởng vào timeout của thư viện HTTP như một giới hạn thời gian thực tuyệt đối (wall-clock)** — `timeout=(c, r)` của `requests` và `httpx.Timeout(n)` là timeout đọc *theo từng chunk*; chúng được reset ở mỗi byte, nên một kết nối nhỏ giọt có thể chặn vô thời hạn. Để có một deadline cứng cho việc polling qua raw-HTTP, hãy theo dõi `time.monotonic()` ở cấp vòng lặp và thoát tường minh. Ưu tiên dùng `sessions.events.stream()` / `session.events.list()` của SDK thay vì tự viết HTTP thủ công. Xem `shared/managed-agents-events.md` → Receiving Events.
- **Hàng đợi tin nhắn (Messages queue)** — bạn có thể gửi sự kiện trong khi session đang ở trạng thái `running` hoặc `idle`; chúng được xử lý theo thứ tự. Không cần chờ phản hồi trước khi gửi tin nhắn tiếp theo.
- **`config.type` của Environment là `"cloud"` hoặc `"self_hosted"`** — `cloud` chạy container trên hạ tầng của Anthropic; `self_hosted` chuyển việc thực thi tool sang hạ tầng của riêng bạn (xem `shared/managed-agents-self-hosted-sandboxes.md`).
- **Archive là vĩnh viễn đối với mọi loại tài nguyên** — archive một agent, environment, session, vault, credential, hoặc memory store sẽ khiến nó trở thành chỉ đọc và không thể unarchive. Riêng đối với agent, environment, và memory store, các tài nguyên đã archive không thể được tham chiếu bởi session mới (các session hiện có vẫn tiếp tục hoạt động). Đừng gọi `.archive()` trên một agent, environment, hoặc memory store ở môi trường production như một bước dọn dẹp — **luôn xác nhận với người dùng trước khi archive**.
