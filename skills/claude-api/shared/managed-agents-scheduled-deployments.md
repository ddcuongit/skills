# Managed Agents — Scheduled Deployments

A **scheduled deployment** runs an agent on a recurring cron schedule — each firing creates a session autonomously. Use it for predictable-cadence work: nightly triage, weekly compliance scans, hourly monitors.

Requires the `managed-agents-2026-04-01` beta header (the SDK sets it automatically for `client.beta.deployments.*` / `client.beta.deployment_runs.*` calls).

## Create a deployment

A deployment bundles everything a session needs (agent, environment, optional files / GitHub / memory stores / vaults) plus a `schedule` and the `initial_events` that kick off each run:

- `agent` and `environment_id` are required — same shapes as `sessions.create` (see `shared/managed-agents-core.md`).
- `initial_events` must contain the starting `user.message`.
- `schedule` takes a cron `expression` and an IANA `timezone`. Minute-level granularity is the maximum.

```bash
curl -fsSL https://api.anthropic.com/v1/deployments \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d @- <<EOF
{
  "name": "Weekly compliance scan",
  "agent": "$AGENT_ID",
  "environment_id": "$ENVIRONMENT_ID",
  "initial_events": [
    {"type": "user.message", "content": [{"type": "text", "text": "Run the weekly compliance scan."}]}
  ],
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York"
  }
}
EOF
```

```python
deployment = client.beta.deployments.create(
    name="Weekly compliance scan",
    agent=agent.id,
    environment_id=environment.id,
    initial_events=[
        {
            "type": "user.message",
            "content": [{"type": "text", "text": "Run the weekly compliance scan."}],
        },
    ],
    schedule={
        "type": "cron",
        "expression": "0 20 * * 5",
        "timezone": "America/New_York",
    },
)
```

The response is a deployment object (`depl_` ID prefix). Check `schedule.upcoming_runs_at` — the next fire times — to confirm the schedule parses the way you intended:

```json
{
  "id": "depl_01xyz",
  "status": "active",
  "paused_reason": null,
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York",
    "last_run_at": null,
    "upcoming_runs_at": ["2026-05-09T00:00:00Z", "2026-05-16T00:00:00Z", "2026-05-23T00:00:00Z"]
  }
}
```

Deployments may apply up to **10 seconds of jitter** to distribute load. Maximum **1000 scheduled deployments per organization** (contact Anthropic support for more).

### Cron and timezone semantics

- **Expression:** standard POSIX cron (`minute hour day-of-month month day-of-week`).
- **Timezone:** IANA identifier (e.g. `"America/Los_Angeles"`).
- **DST:** literal wall-clock matching — `"0 20 * * *"` in `America/New_York` fires at 8:00 PM local regardless of EST/EDT.

> ⚠️ **DST edge:** wall-clock times that don't exist on a spring-forward day (e.g. 2AM) are **skipped**; times that occur twice on a fall-back day **fire twice**. Schedule outside the 1–3AM local window, or use UTC, when missed or duplicate executions are unacceptable.

## Deployment runs

Every trigger attempt — successful or not — writes a **deployment run** record (`drun_` prefix), so you can audit failures independent of the session lifecycle. A successful run carries the created `session_id`; follow that session via the event stream (`shared/managed-agents-events.md`) or webhooks (`shared/managed-agents-webhooks.md`) as usual. A failed run carries an `error` whose `type` explains why session creation was rejected.

```python
# All runs for a deployment
for run in client.beta.deployment_runs.list(deployment_id=deployment.id):
    print(run.created_at, run.session_id or run.error.type)

# Failures only
for run in client.beta.deployment_runs.list(deployment_id=deployment.id, has_error=True):
    print(run.created_at, run.error.type, run.error.message)
```

```typescript
for await (const run of client.beta.deploymentRuns.list({
  deployment_id: deployment.id,
  has_error: true,
})) {
  console.log(run.created_at, run.error?.type, run.error?.message);
}
```

Raw HTTP: `GET /v1/deployment_runs?deployment_id=...&has_error=true`. To retrieve a single run by ID, `GET /v1/deployment_runs/{deployment_run_id}` (SDK: `client.beta.deployment_runs.retrieve(run_id)`) — a `deployment_run.*` webhook event carries the run ID as its `data.id`.

A failed run looks like:

```json
{
  "type": "deployment_run",
  "id": "drun_01abc124",
  "deployment_id": "depl_01xyz",
  "trigger_context": { "type": "schedule", "scheduled_at": "2026-05-09T00:00:00Z" },
  "session_id": null,
  "error": { "type": "environment_archived", "message": "environment `env_01abc` is archived" },
  "agent": { "type": "agent", "id": "agent_01ghi789", "version": 3 },
  "created_at": "2026-05-09T00:00:01Z"
}
```

Error types include `environment_archived`, `agent_archived`, `vault_not_found`, `session_rate_limited`, and `service_unavailable`.

The outcome of each **scheduled** run (started/succeeded/failed) and each deployment lifecycle change (created/updated/paused/unpaused/archived/deleted) is also delivered as a webhook event — see `shared/managed-agents-webhooks.md` for the `deployment.*` and `deployment_run.*` event types — so you can react without polling. Manual runs do **not** emit `deployment_run.*` webhook events.

## Lifecycle: pause / unpause / archive

| Operation | SDK | Effect |
|---|---|---|
| Pause | `client.beta.deployments.pause(id)` | Suppresses scheduled triggers go-forward. Sessions already running continue. **Manual runs are still permitted while paused.** Sets `paused_reason: {"type": "manual"}`. |
| Unpause | `client.beta.deployments.unpause(id)` | Resumes from the next scheduled occurrence. **Missed triggers are not backfilled.** Clears `paused_reason`. |
| Archive | `client.beta.deployments.archive(id)` | **Terminal** — the schedule stops and the deployment can no longer be modified. Use pause for anything reversible. |

Raw HTTP: `POST /v1/deployments/{deployment_id}/pause` (likewise `/unpause`, `/archive`).

### Failure behavior

- **Rate-limited:** recorded immediately as a `session_rate_limited` run, **no retry** — the schedule simply tries again at the next occurrence. (Rate limits on API calls *inside* a session are handled by the session itself.)
- **Other failed runs** (e.g. `environment_archived`, `vault_not_found`, `service_unavailable`): the run records the `error.type` — monitor runs and fix the referenced resource, or pause the deployment.
- **Agent archived or deleted:** the deployment is automatically **archived** (terminal) and no further sessions are created.

## Manual runs

`POST /v1/deployments/{deployment_id}/run` (SDK: `client.beta.deployments.run(id)`) creates a session immediately and writes a run with `trigger_context.type: "manual"`. Use it to **test a deployment before committing to the schedule** — and remember it works even while the deployment is paused.

---

## Bản dịch tiếng Việt

# Managed Agents — Deployment theo Lịch (Scheduled)

Một **scheduled deployment** chạy một agent theo lịch cron lặp lại — mỗi lần kích hoạt sẽ tự động tạo ra một session. Dùng nó cho các công việc có nhịp độ dự đoán được: rà soát (triage) hằng đêm, quét tuân thủ (compliance scan) hằng tuần, giám sát hằng giờ.

Yêu cầu beta header `managed-agents-2026-04-01` (SDK tự động đặt header này cho các lệnh gọi `client.beta.deployments.*` / `client.beta.deployment_runs.*`).

## Tạo một deployment

Một deployment gói gọn mọi thứ mà một session cần (agent, environment, file/GitHub/memory store/vault tùy chọn) cộng với một `schedule` và `initial_events` để khởi động mỗi lần chạy:

- `agent` và `environment_id` là bắt buộc — cùng cấu trúc như `sessions.create` (xem `shared/managed-agents-core.md`).
- `initial_events` phải chứa `user.message` khởi động.
- `schedule` nhận một `expression` cron và một `timezone` theo chuẩn IANA. Độ chi tiết tối đa là theo phút.

```bash
curl -fsSL https://api.anthropic.com/v1/deployments \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d @- <<EOF
{
  "name": "Weekly compliance scan",
  "agent": "$AGENT_ID",
  "environment_id": "$ENVIRONMENT_ID",
  "initial_events": [
    {"type": "user.message", "content": [{"type": "text", "text": "Run the weekly compliance scan."}]}
  ],
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York"
  }
}
EOF
```

```python
deployment = client.beta.deployments.create(
    name="Weekly compliance scan",
    agent=agent.id,
    environment_id=environment.id,
    initial_events=[
        {
            "type": "user.message",
            "content": [{"type": "text", "text": "Run the weekly compliance scan."}],
        },
    ],
    schedule={
        "type": "cron",
        "expression": "0 20 * * 5",
        "timezone": "America/New_York",
    },
)
```

Response là một đối tượng deployment (tiền tố ID `depl_`). Kiểm tra `schedule.upcoming_runs_at` — các thời điểm kích hoạt tiếp theo — để xác nhận lịch được phân tích (parse) đúng như ý bạn:

```json
{
  "id": "depl_01xyz",
  "status": "active",
  "paused_reason": null,
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York",
    "last_run_at": null,
    "upcoming_runs_at": ["2026-05-09T00:00:00Z", "2026-05-16T00:00:00Z", "2026-05-23T00:00:00Z"]
  }
}
```

Deployment có thể áp dụng tối đa **10 giây jitter** để phân tán tải. Tối đa **1000 scheduled deployment mỗi tổ chức** (liên hệ hỗ trợ Anthropic để tăng thêm).

### Ngữ nghĩa cron và timezone

- **Expression:** cron POSIX chuẩn (`minute hour day-of-month month day-of-week`).
- **Timezone:** định danh IANA (ví dụ `"America/Los_Angeles"`).
- **DST:** khớp giờ đồng hồ theo nghĩa đen (literal wall-clock) — `"0 20 * * *"` ở `America/New_York` kích hoạt lúc 8:00 tối giờ địa phương bất kể EST/EDT.

> ⚠️ **Cạnh (edge) của DST:** các thời điểm giờ đồng hồ không tồn tại vào ngày chuyển sang giờ mùa hè (spring-forward, ví dụ 2 giờ sáng) sẽ **bị bỏ qua**; các thời điểm xảy ra hai lần vào ngày chuyển về giờ mùa đông (fall-back) sẽ **kích hoạt hai lần**. Hãy lên lịch ngoài khung giờ 1–3 giờ sáng địa phương, hoặc dùng UTC, khi việc thực thi bị bỏ lỡ hoặc trùng lặp là không thể chấp nhận được.

## Deployment run

Mỗi lần thử kích hoạt — thành công hay không — đều ghi một bản ghi **deployment run** (tiền tố `drun_`), để bạn có thể kiểm toán các thất bại độc lập với vòng đời của session. Một run thành công mang theo `session_id` đã tạo; hãy theo dõi session đó qua event stream (`shared/managed-agents-events.md`) hoặc webhook (`shared/managed-agents-webhooks.md`) như bình thường. Một run thất bại mang theo một `error` với `type` giải thích lý do việc tạo session bị từ chối.

```python
# Tất cả các run của một deployment
for run in client.beta.deployment_runs.list(deployment_id=deployment.id):
    print(run.created_at, run.session_id or run.error.type)

# Chỉ các run thất bại
for run in client.beta.deployment_runs.list(deployment_id=deployment.id, has_error=True):
    print(run.created_at, run.error.type, run.error.message)
```

```typescript
for await (const run of client.beta.deploymentRuns.list({
  deployment_id: deployment.id,
  has_error: true,
})) {
  console.log(run.created_at, run.error?.type, run.error?.message);
}
```

Raw HTTP: `GET /v1/deployment_runs?deployment_id=...&has_error=true`. Để lấy một run đơn lẻ theo ID, `GET /v1/deployment_runs/{deployment_run_id}` (SDK: `client.beta.deployment_runs.retrieve(run_id)`) — một event webhook `deployment_run.*` mang theo ID của run trong `data.id` của nó.

Một run thất bại trông như sau:

```json
{
  "type": "deployment_run",
  "id": "drun_01abc124",
  "deployment_id": "depl_01xyz",
  "trigger_context": { "type": "schedule", "scheduled_at": "2026-05-09T00:00:00Z" },
  "session_id": null,
  "error": { "type": "environment_archived", "message": "environment `env_01abc` is archived" },
  "agent": { "type": "agent", "id": "agent_01ghi789", "version": 3 },
  "created_at": "2026-05-09T00:00:01Z"
}
```

Các loại lỗi bao gồm `environment_archived`, `agent_archived`, `vault_not_found`, `session_rate_limited`, và `service_unavailable`.

Kết quả của mỗi lần chạy **theo lịch** (đã bắt đầu/thành công/thất bại) và mỗi thay đổi vòng đời deployment (đã tạo/đã cập nhật/tạm dừng/bỏ tạm dừng/đã archive/đã xóa) cũng được gửi dưới dạng một event webhook — xem `shared/managed-agents-webhooks.md` để biết các loại event `deployment.*` và `deployment_run.*` — để bạn có thể phản ứng mà không cần polling. Các run thủ công (manual) **không** phát ra event webhook `deployment_run.*`.

## Vòng đời: tạm dừng / bỏ tạm dừng / archive

| Thao tác | SDK | Hiệu ứng |
|---|---|---|
| Tạm dừng (Pause) | `client.beta.deployments.pause(id)` | Ngăn các lần kích hoạt theo lịch từ nay về sau. Các session đang chạy vẫn tiếp tục. **Các run thủ công vẫn được phép trong khi tạm dừng.** Đặt `paused_reason: {"type": "manual"}`. |
| Bỏ tạm dừng (Unpause) | `client.beta.deployments.unpause(id)` | Tiếp tục từ lần xảy ra theo lịch tiếp theo. **Các lần kích hoạt bị bỏ lỡ không được chạy bù (backfill).** Xóa `paused_reason`. |
| Archive | `client.beta.deployments.archive(id)` | **Cuối cùng (terminal)** — lịch dừng lại và deployment không thể sửa đổi thêm. Dùng pause cho bất cứ điều gì có thể đảo ngược. |

Raw HTTP: `POST /v1/deployments/{deployment_id}/pause` (tương tự `/unpause`, `/archive`).

### Hành vi khi thất bại

- **Bị giới hạn tốc độ (rate-limited):** được ghi nhận ngay lập tức như một run `session_rate_limited`, **không retry** — lịch chỉ đơn giản là thử lại vào lần xảy ra tiếp theo. (Rate limit đối với các lệnh gọi API *bên trong* một session được xử lý bởi chính session đó.)
- **Các run thất bại khác** (ví dụ `environment_archived`, `vault_not_found`, `service_unavailable`): run ghi lại `error.type` — hãy giám sát các run và sửa resource được tham chiếu, hoặc tạm dừng deployment.
- **Agent bị archive hoặc xóa:** deployment tự động bị **archive** (cuối cùng) và không có session nào được tạo thêm.

## Run thủ công

`POST /v1/deployments/{deployment_id}/run` (SDK: `client.beta.deployments.run(id)`) tạo ngay một session và ghi một run với `trigger_context.type: "manual"`. Dùng nó để **kiểm tra một deployment trước khi cam kết theo lịch** — và hãy nhớ rằng nó vẫn hoạt động ngay cả khi deployment đang bị tạm dừng.
