# Managed Agents — Webhooks

Anthropic can POST to your HTTPS endpoint when a Managed Agents resource changes state — an alternative to holding an SSE stream or polling. Payloads are **thin** (event type + resource IDs only); on receipt, fetch the resource for current state. Every delivery is HMAC-signed.

> **Direction matters.** This page covers *Anthropic → you* notifications about session/vault state. It does **not** cover *third-party → you* webhooks that *trigger* a session (e.g. a GitHub push handler that calls `sessions.create()`) — that's ordinary application code on your side with no Anthropic-specific wire format.

---

## Register an endpoint (Console only)

Console → **Manage → Webhooks**. There is no programmatic endpoint-management API yet. Secret rotation is supported from the same page.

| Field | Constraint |
|---|---|
| URL | HTTPS on port 443, publicly resolvable hostname |
| Event types | Subscribe per `data.type` — you only receive subscribed types (plus test events) |
| Signing secret | `whsec_`-prefixed, 32 bytes, **shown once at creation** — store it |

---

## Verify the signature

Every delivery is HMAC-signed. **Use the SDK's `client.beta.webhooks.unwrap()`** — it verifies the signature, rejects payloads more than ~5 minutes old, and returns the parsed event. It reads the `whsec_` secret from `ANTHROPIC_WEBHOOK_SIGNING_KEY`.

```python
import anthropic
from flask import Flask, request

client = anthropic.Anthropic()  # reads ANTHROPIC_WEBHOOK_SIGNING_KEY from env
app = Flask(__name__)


@app.route("/webhook", methods=["POST"])
def webhook():
    try:
        event = client.beta.webhooks.unwrap(
            request.get_data(as_text=True),
            headers=dict(request.headers),
        )
    except Exception:
        return "invalid signature", 400

    if event.id in seen_event_ids:  # dedupe retries — id is per-event, not per-delivery
        return "", 204
    seen_event_ids.add(event.id)

    match event.data.type:
        case "session.status_idled":
            session = client.beta.sessions.retrieve(event.data.id)
            notify_user(session)
        case "vault_credential.refresh_failed":
            alert_oncall(event.data.id)

    return "", 204
```

Pass the **raw request body** to `unwrap()` — frameworks that re-serialize JSON (Express `.json()`, Flask `.get_json()`) change the bytes and break the MAC. For other languages, look up the `beta.webhooks.unwrap` binding in the SDK repo (`shared/live-sources.md`); don't hand-roll verification.

---

## Payload envelope

```json
{
  "type": "event",
  "id": "event_01ABC...",
  "created_at": "2026-03-18T14:05:22Z",
  "data": {
    "type": "session.status_idled",
    "id": "session_01XYZ...",
    "organization_id": "8a3d2f1e-...",
    "workspace_id": "c7b0e4d9-..."
  }
}
```

Switch on `data.type`, fetch the resource by `data.id`, return any **2xx** to acknowledge. `created_at` is when the *state transition* happened, not when the webhook fired.

---

## Supported `data.type` values

| `data.type` | Fires when |
|---|---|
| `session.status_scheduled` | Session created and ready to accept events |
| `session.status_run_started` | Agent execution kicked off (every transition to `running`) |
| `session.status_idled` | Agent awaiting input (tool approval, custom tool result, or next message) |
| `session.status_terminated` | Session hit a terminal error |
| `session.thread_created` | Multiagent: coordinator opened a new subagent thread |
| `session.thread_idled` | Multiagent: a subagent thread is waiting for input |
| `session.outcome_evaluation_ended` | Outcome grader finished one iteration |
| `vault.archived` | Vault was archived |
| `vault.created` | Vault was created |
| `vault.deleted` | Vault was deleted |
| `vault_credential.archived` | Vault credential was archived |
| `vault_credential.created` | Vault credential was created |
| `vault_credential.deleted` | Vault credential was deleted |
| `vault_credential.refresh_failed` | MCP OAuth vault credential failed to refresh |
| `agent.created` | Agent created |
| `agent.updated` | A new agent version was published. Updates that do not create a new version do **not** fire this. |
| `agent.archived` | Agent archived |
| `agent.deleted` | Agent permanently deleted — no object left to fetch; treat the event itself as final |
| `deployment.created` | Scheduled deployment created |
| `deployment.updated` | Deployment properties changed (e.g. schedule edited) |
| `deployment.paused` | Deployment paused — by request, or automatically when a scheduled run fails with a **non-recoverable** error (archived agent, missing environment). Recoverable failures, including rate limits, do **not** auto-pause. |
| `deployment.unpaused` | Deployment unpaused; schedule resumes |
| `deployment.archived` | Deployment archived — directly, or as a result of agent archival/deletion |
| `deployment.deleted` | Deployment permanently deleted — no object left to fetch; treat the event itself as final |
| `deployment_run.started` | A **scheduled** run started. Manual runs do **not** emit `deployment_run.*` events. |
| `deployment_run.succeeded` | Scheduled run created its session. Same `data.id` (the run ID) as the run's `.started` event — fetch the deployment run for its `session_id`, then subscribe to the session events to follow the work. |
| `deployment_run.failed` | Scheduled run did not create a session. Same `data.id` as the run's `.started` event — fetch the deployment run for `error.type` / `error.message`. |

> These are **webhook** `data.type` values — a separate namespace from SSE event types (`session.status_idle`, `span.outcome_evaluation_end`, etc. in `shared/managed-agents-events.md`). Don't reuse SSE constants in webhook handlers.

---

## Delivery behavior & pitfalls

- **No ordering guarantee.** `session.status_idled` may arrive before `session.outcome_evaluation_ended` even if the evaluation finished first. Sort by envelope `created_at` if order matters.
- **Retries carry the same `event.id`.** At least one retry on non-2xx. Dedupe on `event.id`.
- **3xx is failure.** Redirects are not followed — update the URL in Console if your endpoint moves.
- **Auto-disable** after ~20 consecutive failed deliveries, or immediately if the hostname resolves to a private IP or returns a redirect. Re-enable manually in Console.
- **Thin payload is intentional.** Don't expect `stop_reason`, `outcome_evaluations`, credential secrets, etc. on the webhook body — fetch the resource.

---

## Bản dịch tiếng Việt

# Managed Agents — Webhook

Anthropic có thể POST tới endpoint HTTPS của bạn khi một resource Managed Agents thay đổi trạng thái — một giải pháp thay thế cho việc giữ một SSE stream hoặc polling. Payload **gọn nhẹ (thin)** (chỉ gồm loại event + ID resource); khi nhận được, hãy fetch resource để lấy trạng thái hiện tại. Mọi lượt gửi (delivery) đều được ký bằng HMAC.

> **Chiều hướng là điều quan trọng.** Trang này đề cập đến các thông báo theo chiều *Anthropic → bạn* về trạng thái session/vault. Nó **không** đề cập đến các webhook theo chiều *bên thứ ba → bạn* dùng để *kích hoạt* một session (ví dụ một handler push GitHub gọi `sessions.create()`) — đó là mã ứng dụng thông thường phía bạn, không có định dạng wire riêng của Anthropic.

---

## Đăng ký một endpoint (chỉ qua Console)

Console → **Manage → Webhooks**. Hiện chưa có API quản lý endpoint theo chương trình (programmatic). Việc xoay vòng secret cũng được hỗ trợ từ cùng trang đó.

| Trường | Ràng buộc |
|---|---|
| URL | HTTPS trên cổng 443, hostname có thể phân giải công khai |
| Loại event | Đăng ký theo `data.type` — bạn chỉ nhận các loại đã đăng ký (cộng với event test) |
| Signing secret | Tiền tố `whsec_`, 32 byte, **chỉ hiển thị một lần lúc tạo** — hãy lưu lại |

---

## Xác minh chữ ký

Mọi lượt gửi đều được ký bằng HMAC. **Hãy dùng `client.beta.webhooks.unwrap()` của SDK** — nó xác minh chữ ký, từ chối các payload cũ hơn ~5 phút, và trả về event đã được parse. Nó đọc secret `whsec_` từ `ANTHROPIC_WEBHOOK_SIGNING_KEY`.

```python
import anthropic
from flask import Flask, request

client = anthropic.Anthropic()  # đọc ANTHROPIC_WEBHOOK_SIGNING_KEY từ env
app = Flask(__name__)


@app.route("/webhook", methods=["POST"])
def webhook():
    try:
        event = client.beta.webhooks.unwrap(
            request.get_data(as_text=True),
            headers=dict(request.headers),
        )
    except Exception:
        return "invalid signature", 400

    if event.id in seen_event_ids:  # loại trùng (dedupe) các lần retry — id theo từng event, không phải theo từng lượt gửi
        return "", 204
    seen_event_ids.add(event.id)

    match event.data.type:
        case "session.status_idled":
            session = client.beta.sessions.retrieve(event.data.id)
            notify_user(session)
        case "vault_credential.refresh_failed":
            alert_oncall(event.data.id)

    return "", 204
```

Hãy truyền **phần thân request thô (raw)** cho `unwrap()` — các framework tái tuần tự hóa (re-serialize) JSON (Express `.json()`, Flask `.get_json()`) sẽ thay đổi các byte và phá vỡ MAC. Đối với các ngôn ngữ khác, hãy tìm binding `beta.webhooks.unwrap` trong repo SDK (`shared/live-sources.md`); đừng tự viết tay việc xác minh.

---

## Envelope của payload

```json
{
  "type": "event",
  "id": "event_01ABC...",
  "created_at": "2026-03-18T14:05:22Z",
  "data": {
    "type": "session.status_idled",
    "id": "session_01XYZ...",
    "organization_id": "8a3d2f1e-...",
    "workspace_id": "c7b0e4d9-..."
  }
}
```

Hãy switch theo `data.type`, fetch resource theo `data.id`, trả về bất kỳ mã **2xx** nào để xác nhận (acknowledge). `created_at` là thời điểm *chuyển trạng thái* xảy ra, không phải thời điểm webhook được gửi.

---

## Các giá trị `data.type` được hỗ trợ

| `data.type` | Kích hoạt khi |
|---|---|
| `session.status_scheduled` | Session được tạo và sẵn sàng nhận event |
| `session.status_run_started` | Việc thực thi agent bắt đầu (mỗi lần chuyển sang `running`) |
| `session.status_idled` | Agent đang chờ input (phê duyệt tool, kết quả custom tool, hoặc message tiếp theo) |
| `session.status_terminated` | Session gặp lỗi cuối cùng (terminal) |
| `session.thread_created` | Multiagent: coordinator mở một thread subagent mới |
| `session.thread_idled` | Multiagent: một thread subagent đang chờ input |
| `session.outcome_evaluation_ended` | Grader outcome hoàn tất một iteration |
| `vault.archived` | Vault đã được archive |
| `vault.created` | Vault đã được tạo |
| `vault.deleted` | Vault đã bị xóa |
| `vault_credential.archived` | Credential vault đã được archive |
| `vault_credential.created` | Credential vault đã được tạo |
| `vault_credential.deleted` | Credential vault đã bị xóa |
| `vault_credential.refresh_failed` | Credential vault OAuth của MCP refresh thất bại |
| `agent.created` | Agent đã được tạo |
| `agent.updated` | Một phiên bản (version) agent mới đã được publish. Các cập nhật không tạo ra phiên bản mới sẽ **không** kích hoạt event này. |
| `agent.archived` | Agent đã được archive |
| `agent.deleted` | Agent đã bị xóa vĩnh viễn — không còn đối tượng nào để fetch; hãy coi chính event này là thông tin cuối cùng |
| `deployment.created` | Scheduled deployment đã được tạo |
| `deployment.updated` | Thuộc tính deployment đã thay đổi (ví dụ lịch bị sửa) |
| `deployment.paused` | Deployment bị tạm dừng — theo yêu cầu, hoặc tự động khi một lần chạy theo lịch thất bại với lỗi **không thể khôi phục** (agent bị archive, environment bị thiếu). Các lỗi có thể khôi phục, bao gồm rate limit, sẽ **không** tự động tạm dừng. |
| `deployment.unpaused` | Deployment được bỏ tạm dừng; lịch tiếp tục |
| `deployment.archived` | Deployment đã được archive — trực tiếp, hoặc do hệ quả của việc agent bị archive/xóa |
| `deployment.deleted` | Deployment đã bị xóa vĩnh viễn — không còn đối tượng nào để fetch; hãy coi chính event này là thông tin cuối cùng |
| `deployment_run.started` | Một lần chạy **theo lịch** đã bắt đầu. Các lần chạy thủ công (manual) sẽ **không** phát ra event `deployment_run.*`. |
| `deployment_run.succeeded` | Lần chạy theo lịch đã tạo session của nó. Cùng `data.id` (ID của run) với event `.started` của run đó — hãy fetch deployment run để lấy `session_id` của nó, sau đó đăng ký các event session để theo dõi công việc. |
| `deployment_run.failed` | Lần chạy theo lịch không tạo được session. Cùng `data.id` với event `.started` của run đó — hãy fetch deployment run để lấy `error.type` / `error.message`. |

> Đây là các giá trị `data.type` của **webhook** — một namespace tách biệt với các loại event SSE (`session.status_idle`, `span.outcome_evaluation_end`, v.v. trong `shared/managed-agents-events.md`). Đừng dùng lẫn các hằng số SSE trong handler webhook.

---

## Hành vi delivery & các cạm bẫy

- **Không đảm bảo thứ tự.** `session.status_idled` có thể đến trước `session.outcome_evaluation_ended` ngay cả khi việc đánh giá đã hoàn tất trước đó. Hãy sắp xếp theo `created_at` của envelope nếu thứ tự quan trọng.
- **Các lần retry mang cùng `event.id`.** Có ít nhất một lần retry khi không nhận được 2xx. Hãy loại trùng (dedupe) theo `event.id`.
- **3xx là thất bại.** Redirect không được theo dõi (follow) — hãy cập nhật URL trong Console nếu endpoint của bạn thay đổi.
- **Tự động vô hiệu hóa (auto-disable)** sau ~20 lần gửi thất bại liên tiếp, hoặc ngay lập tức nếu hostname phân giải ra một IP riêng tư hoặc trả về redirect. Hãy bật lại thủ công trong Console.
- **Payload gọn nhẹ là có chủ đích.** Đừng kỳ vọng `stop_reason`, `outcome_evaluations`, secret credential, v.v. có trong body webhook — hãy fetch resource.
