# Claude Platform on AWS

**Anthropic-operated** access to the Claude Developer Platform through AWS infrastructure — SigV4 authentication, AWS IAM access control, and AWS Marketplace billing. Because Anthropic operates it, **the API surface matches first-party with same-day parity** — for per-feature exceptions, see `shared/platform-availability.md` (the single source of truth; do not rely on an inline exception list here). Model IDs are the bare first-party strings (`claude-opus-4-8`, `claude-sonnet-5`) — **no provider prefix**.

> **Not the same as Amazon Bedrock.** Bedrock is partner-operated (AWS runs the service; release schedules vary, feature subset, `anthropic.`-prefixed model IDs). Claude Platform on AWS and Bedrock coexist; pick by whether you need AWS-native IAM/billing with full Anthropic API parity (this page) vs. Bedrock's own ecosystem.

---

## Client & install

| Language | Install | Client |
|---|---|---|
| Python | `pip install -U "anthropic[aws]"` | `from anthropic import AnthropicAWS` → `AnthropicAWS()` |
| TypeScript | `npm install @anthropic-ai/aws-sdk` | `import AnthropicAws from "@anthropic-ai/aws-sdk"` → `new AnthropicAws()` |
| Go | `go get github.com/anthropics/anthropic-sdk-go` | `import anthropicaws "github.com/anthropics/anthropic-sdk-go/aws"` → `anthropicaws.NewClient(ctx, anthropicaws.ClientConfig{})` |
| C# | `dotnet add package Anthropic.Aws` | `new AnthropicAwsClient()` |
| Java | See SDK repo in `shared/live-sources.md` | See SDK repo in `shared/live-sources.md` |
| Ruby | `gem install anthropic aws-sdk-core` | See SDK repo in `shared/live-sources.md` |
| PHP | `composer require anthropic-ai/sdk aws/aws-sdk-php` | See SDK repo in `shared/live-sources.md` |

After construction, **use the client exactly as you would `Anthropic()`** — `client.messages.create(...)`, `client.beta.sessions.*`, etc., with bare model IDs.

```python
from anthropic import AnthropicAWS

client = AnthropicAWS()  # region + workspace_id from env; see below
client.messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
```

---

## Required configuration

Two values must be available (constructor args or environment) — **there is no default fallback** for either:

| Value | Env var | Notes |
|---|---|---|
| AWS region | `AWS_REGION` | Required. Unlike `AnthropicBedrock`, there is no `us-east-1` fallback. |
| Workspace ID | `ANTHROPIC_AWS_WORKSPACE_ID` | Required. Routes requests to your Claude workspace. |

Endpoint pattern: `https://aws-external-anthropic.{region}.api.aws/v1/...`. Requests are SigV4-signed with service name `aws-external-anthropic`.

## Authentication

The client resolves AWS credentials via the standard precedence chain: explicit constructor args → environment (`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`/`AWS_SESSION_TOKEN`) → shared profile → assumed role / instance metadata.

**Short-term API keys** are also supported for cases where SigV4 isn't practical (e.g., browser, simple scripts). Mint one with the per-language token-generator package; pass it as `api_key` on the client. Lifetime is the **lesser of** the requested duration, the underlying credential's expiry, and **12 hours**. For package names and IAM details, WebFetch the Claude Platform on AWS page in `shared/live-sources.md`.

---

## What to tell users

- Treat it as first-party: every section of this skill applies unchanged. Do **not** apply Bedrock's feature-availability mask.
- Model IDs are bare (`claude-opus-4-8`). Do **not** add an `anthropic.` prefix.
- A missing region or `workspace_id` throws at client-construction time (no request is sent). A **403** means the request reached the server — check for a **wrong** `workspace_id` or a missing IAM action on the principal. See the IAM actions reference in `shared/live-sources.md`.

---

## Bản dịch tiếng Việt

# Claude Platform trên AWS

Truy cập **do Anthropic vận hành** vào Claude Developer Platform thông qua hạ tầng AWS — xác thực SigV4, kiểm soát truy cập bằng AWS IAM, và thanh toán qua AWS Marketplace. Vì Anthropic là bên vận hành, **bề mặt API khớp với first-party với mức độ ngang bằng ngay trong ngày (same-day parity)** — với các ngoại lệ theo từng tính năng, xem `shared/platform-availability.md` (nguồn thông tin duy nhất đáng tin cậy; đừng dựa vào danh sách ngoại lệ nội tuyến ở đây). Model ID là các chuỗi first-party thuần túy (`claude-opus-4-8`, `claude-sonnet-5`) — **không có tiền tố nhà cung cấp**.

> **Không giống với Amazon Bedrock.** Bedrock do đối tác vận hành (AWS chạy dịch vụ; lịch phát hành khác nhau, tập hợp con tính năng, model ID có tiền tố `anthropic.`). Claude Platform on AWS và Bedrock cùng tồn tại song song; chọn dựa trên việc bạn cần IAM/billing gốc của AWS với sự tương đồng API đầy đủ với Anthropic (trang này) hay hệ sinh thái riêng của Bedrock.

---

## Client & cài đặt

| Ngôn ngữ | Cài đặt | Client |
|---|---|---|
| Python | `pip install -U "anthropic[aws]"` | `from anthropic import AnthropicAWS` → `AnthropicAWS()` |
| TypeScript | `npm install @anthropic-ai/aws-sdk` | `import AnthropicAws from "@anthropic-ai/aws-sdk"` → `new AnthropicAws()` |
| Go | `go get github.com/anthropics/anthropic-sdk-go` | `import anthropicaws "github.com/anthropics/anthropic-sdk-go/aws"` → `anthropicaws.NewClient(ctx, anthropicaws.ClientConfig{})` |
| C# | `dotnet add package Anthropic.Aws` | `new AnthropicAwsClient()` |
| Java | Xem SDK repo trong `shared/live-sources.md` | Xem SDK repo trong `shared/live-sources.md` |
| Ruby | `gem install anthropic aws-sdk-core` | Xem SDK repo trong `shared/live-sources.md` |
| PHP | `composer require anthropic-ai/sdk aws/aws-sdk-php` | Xem SDK repo trong `shared/live-sources.md` |

Sau khi khởi tạo, **hãy dùng client y hệt như `Anthropic()`** — `client.messages.create(...)`, `client.beta.sessions.*`, v.v., với model ID thuần túy.

```python
from anthropic import AnthropicAWS

client = AnthropicAWS()  # region + workspace_id lấy từ env; xem bên dưới
client.messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
```

---

## Cấu hình bắt buộc

Hai giá trị phải được cung cấp (qua tham số constructor hoặc biến môi trường) — **không có giá trị mặc định dự phòng** cho cả hai:

| Giá trị | Biến môi trường | Ghi chú |
|---|---|---|
| AWS region | `AWS_REGION` | Bắt buộc. Không giống `AnthropicBedrock`, không có giá trị dự phòng `us-east-1`. |
| Workspace ID | `ANTHROPIC_AWS_WORKSPACE_ID` | Bắt buộc. Định tuyến request đến workspace Claude của bạn. |

Mẫu endpoint: `https://aws-external-anthropic.{region}.api.aws/v1/...`. Request được ký bằng SigV4 với tên dịch vụ `aws-external-anthropic`.

## Xác thực (Authentication)

Client xác định thông tin xác thực AWS theo chuỗi thứ tự ưu tiên chuẩn: tham số constructor tường minh → biến môi trường (`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`/`AWS_SESSION_TOKEN`) → shared profile → assumed role / instance metadata.

**API key ngắn hạn** cũng được hỗ trợ cho các trường hợp SigV4 không khả thi (ví dụ: trình duyệt, script đơn giản). Tạo một key bằng package token-generator theo từng ngôn ngữ; truyền vào làm `api_key` trên client. Thời hạn sử dụng là **giá trị nhỏ hơn trong số** thời lượng yêu cầu, thời hạn hết hạn của credential gốc, và **12 giờ**. Để biết tên package và chi tiết IAM, dùng WebFetch trang Claude Platform on AWS trong `shared/live-sources.md`.

---

## Những điều cần nói với người dùng

- Coi đây như first-party: mọi phần trong skill này áp dụng không thay đổi. **Không** áp dụng bộ lọc tính năng khả dụng của Bedrock.
- Model ID là thuần túy (`claude-opus-4-8`). **Không** thêm tiền tố `anthropic.`.
- Thiếu region hoặc `workspace_id` sẽ ném lỗi ngay tại thời điểm khởi tạo client (không có request nào được gửi đi). Lỗi **403** nghĩa là request đã đến được server — hãy kiểm tra `workspace_id` có **sai** hay thiếu một hành động IAM nào đó trên principal. Xem tài liệu tham khảo các hành động IAM trong `shared/live-sources.md`.
