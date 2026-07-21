# Managed Agents — Self-Hosted Sandboxes

With `config.type: "self_hosted"`, the **agent loop stays on Anthropic's orchestration layer** but **tool execution moves to infrastructure you control** — bash, file ops, and code run inside your container, so filesystem contents and network egress never leave your environment. Contrast with `config.type: "cloud"`, where Anthropic runs the container. Connectivity is **outbound-only**: your worker long-polls Anthropic's work queue; Anthropic never dials into your network.

## Flow

```
1. Create environment:      config: {type: "self_hosted"}        → env_...
2. Generate environment key (Console, on the environment page)   → sk-ant-oat01-...  as ANTHROPIC_ENVIRONMENT_KEY
3. Run a worker:            EnvironmentWorker.run()  or  ant beta:worker poll
4. Sessions reference       environment_id=env_... exactly as for cloud
```

## Create the environment

```python
client = anthropic.Anthropic()

environment = client.beta.environments.create(
    name="self-hosted", config={"type": "self_hosted"}
)
```

`{"type": "self_hosted"}` is the entire config — there are no pool, capacity, or networking sub-fields; you control those on your side.

## Run a worker — SDK (primary path)

`EnvironmentWorker` wraps the poll → dispatch → tool-execute loop. `.run()` is the always-on loop; `.run_one()` / `.runOne()` handles one work item (for webhook-driven wake).

**Python — always-on:**

```python
import asyncio
import os
from anthropic import AsyncAnthropic
from anthropic.lib.environments import EnvironmentWorker


async def main() -> None:
    environment_key = os.environ["ANTHROPIC_ENVIRONMENT_KEY"]
    environment_id = os.environ["ANTHROPIC_ENVIRONMENT_ID"]
    async with AsyncAnthropic(auth_token=environment_key) as client:
        await EnvironmentWorker(
            client,
            environment_id=environment_id,
            environment_key=environment_key,
            workdir="/workspace",
        ).run()


asyncio.run(main())
```

**TypeScript — always-on:**

```typescript
import Anthropic from "@anthropic-ai/sdk";
import { EnvironmentWorker } from "@anthropic-ai/sdk/helpers/beta/environments";

const environmentKey = process.env.ANTHROPIC_ENVIRONMENT_KEY!;
const environmentId = process.env.ANTHROPIC_ENVIRONMENT_ID!;
const client = new Anthropic({ authToken: environmentKey });
const ctrl = new AbortController();
process.once("SIGTERM", () => ctrl.abort());

await new EnvironmentWorker({
  client,
  environmentId,
  environmentKey,
  workdir: "/workspace",
  signal: ctrl.signal
}).run();
```

**Customizing tools.** `EnvironmentWorker` runs the built-in toolset by default. To add or replace tools, use `AgentToolContext(workdir=, client=, session_id=)` with `beta_agent_toolset(env)` / `betaAgentToolset(env)` and pass the resulting tools to the lower-level `tool_runner()`. Skills attached to the agent are downloaded into `{workdir}/skills/<name>/` before tool calls begin (`AgentToolContext` handles this when given `client` and `session_id`). Downloaded skill files are marked executable automatically by the CLI and SDK; if you implement skills download yourself, you set permissions.

> **Runtime deps:** the SDK helpers require `/bin/bash` at that exact path. The TypeScript SDK additionally requires `unzip`, `tar`, and Node.js 22+. These are resolved at fixed paths and do **not** respect `PATH` overrides.

## Run a worker — `ant` CLI (fixed tools)

The `ant` CLI ships a worker with the fixed built-in toolset (`bash`, `read`, `write`, `edit`, `glob`, `grep`). Install per `shared/anthropic-cli.md`, then:

```sh
export ANTHROPIC_ENVIRONMENT_KEY=sk-ant-oat01-...
ant beta:worker poll --environment-id env_... --workdir /workspace
```

- `--workdir` is the directory tools operate in (default `.`); tool calls are sandboxed to it.
- `--environment-key` overrides the env var.
- `--on-work <script>` runs your script per work item (e.g. to spin a fresh container per session — see Container orchestration below).
- `--unrestricted-paths`, `--max-idle` (default `60s`), `--log-format` — see `ant beta:worker poll --help`.
- Flags fall back to env vars (`ANTHROPIC_ENVIRONMENT_ID`, `ANTHROPIC_ENVIRONMENT_KEY`).
- Exits cleanly on SIGTERM/SIGINT after draining in-flight work.
- **Fixed toolset** — for custom tools, use the SDK worker above.

Inside an `--on-work` container, run `ant beta:worker run --workdir <dir>` as the entrypoint.

## Webhook-driven wake (instead of always-on)

Register a webhook for `session.status_run_started` (see `shared/managed-agents-webhooks.md`), verify the delivery, then drain one work item with `.run_one()`:

```python
import os
import anthropic
from anthropic.lib.environments import EnvironmentWorker

environment_key = os.environ["ANTHROPIC_ENVIRONMENT_KEY"]
environment_id = os.environ["ANTHROPIC_ENVIRONMENT_ID"]
client = anthropic.AsyncAnthropic(
    auth_token=environment_key,
)  # reads ANTHROPIC_WEBHOOK_SIGNING_KEY from env for webhooks.unwrap()


async def handle(raw: bytes, headers: dict[str, str]) -> dict:
    event = client.beta.webhooks.unwrap(raw.decode(), headers=headers)
    if event.data.type != "session.status_run_started":
        return {"status": "ignored"}
    await EnvironmentWorker(
        client,
        environment_id=environment_id,
        environment_key=environment_key,
        workdir="/workspace",
    ).run_one()
    return {"status": "ok"}
```

TypeScript: same shape with `client.beta.webhooks.unwrap(body, {headers})` and `new EnvironmentWorker({...}).runOne()`.

## Container orchestration (mid-level)

`EnvironmentWorker.run()` polls and executes tools in the same process. To run each session in its **own** container, use the mid-level poller in a thin orchestrator — Python `client.beta.environments.work.poller(environment_id=, environment_key=, drain=, block_ms=, reclaim_older_than_ms=, auto_stop=)`; TypeScript `new WorkPoller({client, environmentId, environmentKey, autoStop})` from `@anthropic-ai/sdk/helpers/beta/environments` — and, for each yielded `work` item, start a fresh container with these env vars injected, whose entrypoint runs `ant beta:worker run` or an `EnvironmentWorker(...).run_one()`. `block_ms` is 1–999 (or `None` for non-blocking); `reclaim_older_than_ms` re-claims items leased to a dead worker; `drain` stops once the queue is empty; `auto_stop` posts a stop signal after the iterator exits (set `False` when the launched container owns the stop call). **Go's poller has no `auto_stop` opt-out** — it calls `work.Stop` when the handler returns, so block in the handler until the session completes rather than detaching.

| Env var | Value |
|---|---|
| `ANTHROPIC_SESSION_ID` | `work.data.id` |
| `ANTHROPIC_WORK_ID` | `work.id` |
| `ANTHROPIC_ENVIRONMENT_ID` | `work.environment_id` |
| `ANTHROPIC_ENVIRONMENT_KEY` | pass through |
| `ANTHROPIC_BASE_URL` | pass through |

Skip items where `work.data.type != "session"`.

## Monitoring & control

These are **control-plane** calls — authenticate with `x-api-key` (not the environment key); `managed-agents-2026-04-01` beta header. **Call them from outside the worker host** — setting `ANTHROPIC_API_KEY` on the worker host exposes an organization-scoped credential to agent tool calls.

| SDK (`client.beta.environments.work.*`) | REST | CLI | Returns |
|---|---|---|---|
| `stats(environment_id)` | `GET /v1/environments/{id}/work/stats` | `ant beta:environments:work stats` | `{type:"work_queue_stats", depth, pending, oldest_queued_at, workers_polling}` |
| `stop(work_id, environment_id=)` | `POST /v1/environments/{id}/work/{work_id}/stop` | `ant beta:environments:work stop` | `work.state` |

## What changes vs `cloud`

| Concern | `cloud` | `self_hosted` |
|---|---|---|
| Container lifecycle, hardening, networking | Anthropic | **You** — run non-root, read-only rootfs, drop caps; egress is whatever your VPC/firewall allows |
| `file` / `github_repository` resource mounting | Anthropic mounts into the container | **You** — pass pointers via `sessions.create(metadata={...})` and have your orchestrator fetch/clone before dispatch |
| `memory_store` resources | Supported | **Not yet supported** |
| Vault `environment_variable` credentials | Supported (substituted at Anthropic-managed egress) | **Not yet supported** — egress is yours, so there's nowhere to substitute the secret. Use MCP credentials or a host-side custom tool (`shared/managed-agents-client-patterns.md` Pattern 9) |
| Built-in tools | Via `agent_toolset_20260401` | Supplied by your worker (`EnvironmentWorker` default / `beta_agent_toolset(env)` / `ant` CLI fixed set) |
| Skills download | Automatic | `EnvironmentWorker` / `AgentToolContext` fetch into `{workdir}/skills/` (needs `client` + `session_id`) |
| Claude Platform on AWS | Supported | **Not available** |
| SDK worker helpers | All SDKs | **Python, TypeScript, Go only** (`EnvironmentWorker` / poller not in Java, Ruby, PHP, or C#) — use one of those three or the `ant` CLI |

## Credentials

| Credential | Format | Scope |
|---|---|---|
| `ANTHROPIC_ENVIRONMENT_KEY` | `sk-ant-oat01-...` | One environment's work queue. Generate in Console ("Generate environment key"). Pass as `auth_token=` / `authToken` on the client **and** as `environment_key=` / `environmentKey` on `EnvironmentWorker`. Store in a secrets manager; rotate on exposure. |
| `ANTHROPIC_WEBHOOK_SIGNING_KEY` | `whsec_...` | Webhook signature verification (if using webhook-driven wake). The SDK reads this env var automatically for `client.beta.webhooks.unwrap()`. |

## Security — what you own

Container hardening; egress restriction (there is no default); `ANTHROPIC_ENVIRONMENT_KEY` custody and rotation; one workspace + environment per trust boundary when running untrusted code; least-privilege for the tool process; log retention and redaction. **Anthropic cannot**: fast-revoke a leaked environment key, verify your image or supply chain, sandbox tool execution inside your container, or enforce retention after tool output reaches your infrastructure. See the Self-Hosted Sandboxes Security page in `shared/live-sources.md` for the full checklist.

---

## Bản dịch tiếng Việt

# Managed Agents — Sandbox Tự host (Self-Hosted)

Với `config.type: "self_hosted"`, **vòng lặp agent vẫn nằm ở tầng điều phối (orchestration) của Anthropic** nhưng **việc thực thi tool chuyển sang hạ tầng do bạn kiểm soát** — bash, thao tác file, và mã sẽ chạy bên trong container của bạn, nên nội dung filesystem và egress mạng không bao giờ rời khỏi môi trường của bạn. Trái ngược với `config.type: "cloud"`, nơi Anthropic vận hành container. Kết nối là **chỉ outbound**: worker của bạn thực hiện long-poll tới hàng đợi công việc của Anthropic; Anthropic không bao giờ gọi vào (dial into) mạng của bạn.

## Luồng hoạt động

```
1. Tạo environment:      config: {type: "self_hosted"}        → env_...
2. Tạo environment key (Console, trên trang environment)   → sk-ant-oat01-...  dưới dạng ANTHROPIC_ENVIRONMENT_KEY
3. Chạy một worker:            EnvironmentWorker.run()  hoặc  ant beta:worker poll
4. Session tham chiếu       environment_id=env_... y hệt như với cloud
```

## Tạo environment

```python
client = anthropic.Anthropic()

environment = client.beta.environments.create(
    name="self-hosted", config={"type": "self_hosted"}
)
```

`{"type": "self_hosted"}` là toàn bộ config — không có các trường con pool, capacity, hay networking; bạn kiểm soát những thứ đó ở phía mình.

## Chạy một worker — SDK (đường dẫn chính)

`EnvironmentWorker` bọc vòng lặp poll → dispatch → thực thi tool. `.run()` là vòng lặp luôn bật (always-on); `.run_one()` / `.runOne()` xử lý một work item (dùng cho việc đánh thức bởi webhook).

**Python — always-on:**

```python
import asyncio
import os
from anthropic import AsyncAnthropic
from anthropic.lib.environments import EnvironmentWorker


async def main() -> None:
    environment_key = os.environ["ANTHROPIC_ENVIRONMENT_KEY"]
    environment_id = os.environ["ANTHROPIC_ENVIRONMENT_ID"]
    async with AsyncAnthropic(auth_token=environment_key) as client:
        await EnvironmentWorker(
            client,
            environment_id=environment_id,
            environment_key=environment_key,
            workdir="/workspace",
        ).run()


asyncio.run(main())
```

**TypeScript — always-on:**

```typescript
import Anthropic from "@anthropic-ai/sdk";
import { EnvironmentWorker } from "@anthropic-ai/sdk/helpers/beta/environments";

const environmentKey = process.env.ANTHROPIC_ENVIRONMENT_KEY!;
const environmentId = process.env.ANTHROPIC_ENVIRONMENT_ID!;
const client = new Anthropic({ authToken: environmentKey });
const ctrl = new AbortController();
process.once("SIGTERM", () => ctrl.abort());

await new EnvironmentWorker({
  client,
  environmentId,
  environmentKey,
  workdir: "/workspace",
  signal: ctrl.signal
}).run();
```

**Tùy chỉnh tool.** `EnvironmentWorker` chạy bộ toolset dựng sẵn theo mặc định. Để thêm hoặc thay thế tool, hãy dùng `AgentToolContext(workdir=, client=, session_id=)` với `beta_agent_toolset(env)` / `betaAgentToolset(env)` và truyền các tool kết quả cho `tool_runner()` cấp thấp hơn. Các skill đính kèm vào agent được tải về `{workdir}/skills/<name>/` trước khi các lệnh gọi tool bắt đầu (`AgentToolContext` xử lý việc này khi được cung cấp `client` và `session_id`). File skill đã tải về sẽ tự động được đánh dấu executable bởi CLI và SDK; nếu bạn tự triển khai việc tải skill, bạn phải tự đặt quyền.

> **Phụ thuộc runtime:** các helper của SDK yêu cầu `/bin/bash` phải nằm đúng đường dẫn đó. TypeScript SDK còn yêu cầu thêm `unzip`, `tar`, và Node.js 22+. Những thứ này được phân giải theo đường dẫn cố định và **không** tuân theo các ghi đè của `PATH`.

## Chạy một worker — CLI `ant` (tool cố định)

CLI `ant` đi kèm một worker với bộ toolset dựng sẵn cố định (`bash`, `read`, `write`, `edit`, `glob`, `grep`). Cài đặt theo `shared/anthropic-cli.md`, sau đó:

```sh
export ANTHROPIC_ENVIRONMENT_KEY=sk-ant-oat01-...
ant beta:worker poll --environment-id env_... --workdir /workspace
```

- `--workdir` là thư mục mà tool thao tác trên đó (mặc định `.`); các lệnh gọi tool bị giới hạn (sandboxed) trong đó.
- `--environment-key` ghi đè biến môi trường.
- `--on-work <script>` chạy script của bạn cho mỗi work item (ví dụ để khởi tạo một container mới cho mỗi session — xem phần Điều phối container bên dưới).
- `--unrestricted-paths`, `--max-idle` (mặc định `60s`), `--log-format` — xem `ant beta:worker poll --help`.
- Các flag sẽ dùng lại giá trị từ biến môi trường nếu không được truyền (`ANTHROPIC_ENVIRONMENT_ID`, `ANTHROPIC_ENVIRONMENT_KEY`).
- Thoát sạch sẽ khi nhận SIGTERM/SIGINT sau khi rút cạn (drain) công việc đang xử lý.
- **Bộ toolset cố định** — đối với tool tùy chỉnh, hãy dùng SDK worker ở trên.

Bên trong một container `--on-work`, hãy chạy `ant beta:worker run --workdir <dir>` làm entrypoint.

## Đánh thức theo webhook (thay vì always-on)

Đăng ký một webhook cho `session.status_run_started` (xem `shared/managed-agents-webhooks.md`), xác minh delivery, sau đó rút cạn một work item bằng `.run_one()`:

```python
import os
import anthropic
from anthropic.lib.environments import EnvironmentWorker

environment_key = os.environ["ANTHROPIC_ENVIRONMENT_KEY"]
environment_id = os.environ["ANTHROPIC_ENVIRONMENT_ID"]
client = anthropic.AsyncAnthropic(
    auth_token=environment_key,
)  # đọc ANTHROPIC_WEBHOOK_SIGNING_KEY từ env cho webhooks.unwrap()


async def handle(raw: bytes, headers: dict[str, str]) -> dict:
    event = client.beta.webhooks.unwrap(raw.decode(), headers=headers)
    if event.data.type != "session.status_run_started":
        return {"status": "ignored"}
    await EnvironmentWorker(
        client,
        environment_id=environment_id,
        environment_key=environment_key,
        workdir="/workspace",
    ).run_one()
    return {"status": "ok"}
```

TypeScript: cấu trúc tương tự với `client.beta.webhooks.unwrap(body, {headers})` và `new EnvironmentWorker({...}).runOne()`.

## Điều phối container (mid-level)

`EnvironmentWorker.run()` poll và thực thi tool trong cùng một tiến trình. Để chạy mỗi session trong **container riêng** của nó, hãy dùng poller cấp trung gian (mid-level) trong một orchestrator mỏng — Python `client.beta.environments.work.poller(environment_id=, environment_key=, drain=, block_ms=, reclaim_older_than_ms=, auto_stop=)`; TypeScript `new WorkPoller({client, environmentId, environmentKey, autoStop})` từ `@anthropic-ai/sdk/helpers/beta/environments` — và, với mỗi item `work` được yield ra, khởi động một container mới với các biến môi trường này được chèn vào, có entrypoint chạy `ant beta:worker run` hoặc `EnvironmentWorker(...).run_one()`. `block_ms` là 1–999 (hoặc `None` cho non-blocking); `reclaim_older_than_ms` lấy lại các item đã được cho thuê (leased) bởi một worker đã chết; `drain` dừng khi hàng đợi rỗng; `auto_stop` gửi tín hiệu dừng sau khi iterator thoát (đặt `False` khi container được khởi chạy tự sở hữu lệnh gọi stop). **Poller của Go không có tùy chọn tắt `auto_stop`** — nó gọi `work.Stop` khi handler trả về, nên hãy block trong handler cho đến khi session hoàn tất thay vì tách rời (detach).

| Biến môi trường | Giá trị |
|---|---|
| `ANTHROPIC_SESSION_ID` | `work.data.id` |
| `ANTHROPIC_WORK_ID` | `work.id` |
| `ANTHROPIC_ENVIRONMENT_ID` | `work.environment_id` |
| `ANTHROPIC_ENVIRONMENT_KEY` | truyền qua (pass through) |
| `ANTHROPIC_BASE_URL` | truyền qua (pass through) |

Bỏ qua các item có `work.data.type != "session"`.

## Giám sát & điều khiển

Đây là các lệnh gọi **control-plane** — xác thực bằng `x-api-key` (không phải environment key); beta header `managed-agents-2026-04-01`. **Gọi chúng từ bên ngoài worker host** — việc đặt `ANTHROPIC_API_KEY` trên worker host sẽ phơi bày một credential có phạm vi tổ chức (organization-scoped) cho các lệnh gọi tool của agent.

| SDK (`client.beta.environments.work.*`) | REST | CLI | Trả về |
|---|---|---|---|
| `stats(environment_id)` | `GET /v1/environments/{id}/work/stats` | `ant beta:environments:work stats` | `{type:"work_queue_stats", depth, pending, oldest_queued_at, workers_polling}` |
| `stop(work_id, environment_id=)` | `POST /v1/environments/{id}/work/{work_id}/stop` | `ant beta:environments:work stop` | `work.state` |

## Những gì thay đổi so với `cloud`

| Vấn đề | `cloud` | `self_hosted` |
|---|---|---|
| Vòng đời container, hardening, networking | Anthropic | **Bạn** — chạy non-root, rootfs read-only, drop caps; egress là bất cứ gì VPC/firewall của bạn cho phép |
| Mount resource `file` / `github_repository` | Anthropic mount vào container | **Bạn** — truyền con trỏ (pointer) qua `sessions.create(metadata={...})` và để orchestrator của bạn fetch/clone trước khi dispatch |
| Resource `memory_store` | Được hỗ trợ | **Chưa được hỗ trợ** |
| Credential vault `environment_variable` | Được hỗ trợ (thay thế tại điểm egress do Anthropic quản lý) | **Chưa được hỗ trợ** — egress là của bạn, nên không có nơi nào để thay thế secret. Dùng credential MCP hoặc một custom tool phía host (`shared/managed-agents-client-patterns.md` Khuôn mẫu 9) |
| Tool dựng sẵn | Qua `agent_toolset_20260401` | Do worker của bạn cung cấp (`EnvironmentWorker` mặc định / `beta_agent_toolset(env)` / bộ cố định của CLI `ant`) |
| Tải skill | Tự động | `EnvironmentWorker` / `AgentToolContext` fetch vào `{workdir}/skills/` (cần `client` + `session_id`) |
| Claude Platform trên AWS | Được hỗ trợ | **Không khả dụng** |
| SDK worker helper | Mọi SDK | **Chỉ Python, TypeScript, Go** (`EnvironmentWorker` / poller không có trong Java, Ruby, PHP, hoặc C#) — dùng một trong ba ngôn ngữ đó hoặc CLI `ant` |

## Credential

| Credential | Định dạng | Phạm vi |
|---|---|---|
| `ANTHROPIC_ENVIRONMENT_KEY` | `sk-ant-oat01-...` | Hàng đợi công việc của một environment. Tạo trong Console ("Generate environment key"). Truyền dưới dạng `auth_token=` / `authToken` trên client **và** dưới dạng `environment_key=` / `environmentKey` trên `EnvironmentWorker`. Lưu trong một secrets manager; xoay vòng (rotate) khi bị lộ. |
| `ANTHROPIC_WEBHOOK_SIGNING_KEY` | `whsec_...` | Xác minh chữ ký webhook (nếu dùng chế độ đánh thức bằng webhook). SDK tự động đọc biến môi trường này cho `client.beta.webhooks.unwrap()`. |

## Bảo mật — những gì bạn phải tự chịu trách nhiệm

Hardening container; giới hạn egress (không có mặc định); giữ và xoay vòng `ANTHROPIC_ENVIRONMENT_KEY`; một workspace + environment cho mỗi ranh giới tin cậy (trust boundary) khi chạy mã không tin cậy; least-privilege cho tiến trình tool; lưu trữ và redact log. **Anthropic không thể**: thu hồi nhanh (fast-revoke) một environment key bị rò rỉ, xác minh image hoặc supply chain của bạn, sandbox việc thực thi tool bên trong container của bạn, hoặc thực thi chính sách lưu trữ sau khi output của tool đã đến hạ tầng của bạn. Xem trang Self-Hosted Sandboxes Security trong `shared/live-sources.md` để có checklist đầy đủ.
