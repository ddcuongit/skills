# Claude API — Go

> **Note:** The Go SDK supports the Claude API and beta tool use with `BetaToolRunner`. Agent SDK is not yet available for Go.

## Installation

```bash
go get github.com/anthropics/anthropic-sdk-go
```

## Client Initialization

```go
import (
    "github.com/anthropics/anthropic-sdk-go"
    "github.com/anthropics/anthropic-sdk-go/option"
)

// Default (uses ANTHROPIC_API_KEY env var)
client := anthropic.NewClient()

// Explicit API key
client := anthropic.NewClient(
    option.WithAPIKey("your-api-key"),
)
```

---

## Model Constants

The Go SDK provides typed model constants: `anthropic.ModelClaudeFable5`, `anthropic.ModelClaudeOpus4_8`, `anthropic.ModelClaudeOpus4_7`, `anthropic.ModelClaudeSonnet4_6`, `anthropic.ModelClaudeHaiku4_5_20251001`. Use `ModelClaudeOpus4_8` unless the user specifies otherwise; if they ask for Fable or the most powerful model, use `anthropic.ModelClaudeFable5` (see `shared/models.md` for the full resolution table).

---

## Basic Message Request

```go
response, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    Model:     anthropic.ModelClaudeOpus4_8,
    MaxTokens: 16000,
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("What is the capital of France?")),
    },
})
if err != nil {
    log.Fatal(err)
}
for _, block := range response.Content {
    switch variant := block.AsAny().(type) {
    case anthropic.TextBlock:
        fmt.Println(variant.Text)
    }
}
```

---

## Thinking

Enable Claude's internal reasoning by setting `Thinking` in `MessageNewParams`. The response will contain `ThinkingBlock` content before the final `TextBlock`.

**Adaptive thinking is the recommended mode for Claude 4.6+ models.** Claude decides dynamically when and how much to think. Combine with the `effort` parameter for cost-quality control.

Derived from `anthropic-sdk-go/message.go` (`ThinkingConfigParamUnion`, `ThinkingConfigAdaptiveParam`).

```go
// There is no ThinkingConfigParamOfAdaptive helper — construct the union
// struct-literal directly and take the address of the variant.
adaptive := anthropic.ThinkingConfigAdaptiveParam{}
params := anthropic.MessageNewParams{
    Model:     anthropic.ModelClaudeSonnet4_6,
    MaxTokens: 16000,
    Thinking:  anthropic.ThinkingConfigParamUnion{OfAdaptive: &adaptive},
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("How many r's in strawberry?")),
    },
}

resp, err := client.Messages.New(context.Background(), params)
if err != nil {
    log.Fatal(err)
}

// ThinkingBlock(s) precede TextBlock in content
for _, block := range resp.Content {
    switch b := block.AsAny().(type) {
    case anthropic.ThinkingBlock:
        fmt.Println("[thinking]", b.Thinking)
    case anthropic.TextBlock:
        fmt.Println(b.Text)
    }
}
```

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, and Sonnet 4.6:** Use adaptive thinking (above). `ThinkingConfigParamOfEnabled(budgetTokens)` is removed on Fable 5, Opus 4.8, and 4.7 (400 if sent); deprecated on Opus 4.6 and Sonnet 4.6.
> **Older models:** Use `anthropic.ThinkingConfigParamOfEnabled(N)` (budget must be < `MaxTokens`, min 1024).

To disable: `anthropic.ThinkingConfigParamUnion{OfDisabled: &anthropic.ThinkingConfigDisabledParam{}}`.

---

## Prompt Caching

`System` is `[]TextBlockParam`; set `CacheControl` on the last block to cache tools + system together. For placement patterns and the silent-invalidator audit checklist, see `shared/prompt-caching.md`.

```go
System: []anthropic.TextBlockParam{{
    Text:         longSystemPrompt,
    CacheControl: anthropic.NewCacheControlEphemeralParam(), // default 5m TTL
}},
```

For 1-hour TTL: `anthropic.CacheControlEphemeralParam{TTL: anthropic.CacheControlEphemeralTTLTTL1h}`. There's also a top-level `CacheControl` on `MessageNewParams` that auto-places on the last cacheable block.

Verify hits via `resp.Usage.CacheCreationInputTokens` / `resp.Usage.CacheReadInputTokens`.

---

## Stop Details

When `StopReason` is `anthropic.StopReasonRefusal`, the response includes structured `StopDetails`:

```go
if resp.StopReason == anthropic.StopReasonRefusal {
    fmt.Println("Category:", resp.StopDetails.Category)     // e.g. "cyber", "bio", "reasoning_extraction", "frontier_llm", or "" — see docs for the full set
    fmt.Println("Explanation:", resp.StopDetails.Explanation)
}
```

**Refusal fallbacks (Claude Fable 5) — opt in by default.** Fallbacks are opt-in: without them a refused request simply stops. In `claude-fable-5` code, include `Fallbacks: []anthropic.BetaFallbackParam{{Model: "claude-opus-4-8"}}` plus the `anthropic.AnthropicBetaServerSideFallback2026_06_01` beta on `client.Beta.Messages.New` by default — a policy decline is re-served by the fallback model inside the same call. Not available on Amazon Bedrock, Vertex AI, or Microsoft Foundry — register the client-side middleware there: `option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(...))` from `lib/betafallback`, with per-conversation state via `betafallback.WithBetaFallbackState(&betafallback.BetaFallbackState{})`. Full semantics (billing, sticky routing, streaming) and a runnable example: `shared/model-migration.md` → Migrating to Claude Fable 5 → `refusal` stop reason, and the Go SDK repo's `examples/` (WebFetch via `shared/live-sources.md`).

---

## PDF / Document Input

`NewDocumentBlock` generic helper accepts any source type. `MediaType`/`Type` are auto-set.

```go
b64 := base64.StdEncoding.EncodeToString(pdfBytes)

msg := anthropic.NewUserMessage(
    anthropic.NewDocumentBlock(anthropic.Base64PDFSourceParam{Data: b64}),
    anthropic.NewTextBlock("Summarize this document"),
)
```

Other sources: `URLPDFSourceParam{URL: "https://..."}`, `PlainTextSourceParam{Data: "..."}`.

---

## Context Editing / Compaction (Beta)

Use `Beta.Messages.New` with `ContextManagement` on `BetaMessageNewParams`. There is no `NewBetaAssistantMessage` — use `.ToParam()` for the round-trip.

```go
params := anthropic.BetaMessageNewParams{
    Model:     anthropic.ModelClaudeOpus4_8,  // also supported: ModelClaudeSonnet4_6
    MaxTokens: 16000,
    Betas:     []anthropic.AnthropicBeta{"compact-2026-01-12"},
    ContextManagement: anthropic.BetaContextManagementConfigParam{
        Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
            {OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
        },
    },
    Messages: []anthropic.BetaMessageParam{ /* ... */ },
}

resp, err := client.Beta.Messages.New(ctx, params)
if err != nil {
    log.Fatal(err)
}

// Round-trip: append response to history via .ToParam()
params.Messages = append(params.Messages, resp.ToParam())

// Read compaction blocks from the response
for _, block := range resp.Content {
    if c, ok := block.AsAny().(anthropic.BetaCompactionBlock); ok {
        fmt.Println("compaction summary:", c.Content)
    }
}
```

Other edit types: `BetaClearToolUses20250919EditParam`, `BetaClearThinking20251015EditParam` — these need `Betas: []anthropic.AnthropicBeta{"context-management-2025-06-27"}`, not `compact-2026-01-12`.

---

## Bản dịch tiếng Việt

# Claude API — Go

> **Lưu ý:** Go SDK hỗ trợ Claude API và tính năng beta tool use thông qua `BetaToolRunner`. Agent SDK hiện chưa có cho Go.

## Cài đặt

```bash
go get github.com/anthropics/anthropic-sdk-go
```

## Khởi tạo Client

```go
import (
    "github.com/anthropics/anthropic-sdk-go"
    "github.com/anthropics/anthropic-sdk-go/option"
)

// Mặc định (dùng biến môi trường ANTHROPIC_API_KEY)
client := anthropic.NewClient()

// Chỉ định rõ API key
client := anthropic.NewClient(
    option.WithAPIKey("your-api-key"),
)
```

---

## Các hằng số Model

Go SDK cung cấp các hằng số model có kiểu (typed): `anthropic.ModelClaudeFable5`, `anthropic.ModelClaudeOpus4_8`, `anthropic.ModelClaudeOpus4_7`, `anthropic.ModelClaudeSonnet4_6`, `anthropic.ModelClaudeHaiku4_5_20251001`. Sử dụng `ModelClaudeOpus4_8` trừ khi người dùng chỉ định khác; nếu họ yêu cầu Fable hoặc model mạnh nhất, dùng `anthropic.ModelClaudeFable5` (xem bảng phân giải đầy đủ tại `shared/models.md`).

---

## Yêu cầu Message cơ bản

```go
response, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    Model:     anthropic.ModelClaudeOpus4_8,
    MaxTokens: 16000,
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("What is the capital of France?")),
    },
})
if err != nil {
    log.Fatal(err)
}
for _, block := range response.Content {
    switch variant := block.AsAny().(type) {
    case anthropic.TextBlock:
        fmt.Println(variant.Text)
    }
}
```

---

## Thinking (suy luận)

Bật khả năng suy luận nội bộ của Claude bằng cách thiết lập `Thinking` trong `MessageNewParams`. Phản hồi trả về sẽ chứa nội dung `ThinkingBlock` trước `TextBlock` cuối cùng.

**Adaptive thinking (suy luận thích ứng) là chế độ được khuyến nghị cho các model Claude 4.6+.** Claude sẽ tự quyết định khi nào và suy luận bao nhiêu một cách linh hoạt. Kết hợp với tham số `effort` để kiểm soát cân bằng chi phí - chất lượng.

Được trích dẫn từ `anthropic-sdk-go/message.go` (`ThinkingConfigParamUnion`, `ThinkingConfigAdaptiveParam`).

```go
// Không có helper ThinkingConfigParamOfAdaptive — hãy tự khởi tạo trực tiếp
// struct-literal của union rồi lấy địa chỉ của biến thể (variant).
adaptive := anthropic.ThinkingConfigAdaptiveParam{}
params := anthropic.MessageNewParams{
    Model:     anthropic.ModelClaudeSonnet4_6,
    MaxTokens: 16000,
    Thinking:  anthropic.ThinkingConfigParamUnion{OfAdaptive: &adaptive},
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("How many r's in strawberry?")),
    },
}

resp, err := client.Messages.New(context.Background(), params)
if err != nil {
    log.Fatal(err)
}

// (Các) ThinkingBlock sẽ đứng trước TextBlock trong content
for _, block := range resp.Content {
    switch b := block.AsAny().(type) {
    case anthropic.ThinkingBlock:
        fmt.Println("[thinking]", b.Thinking)
    case anthropic.TextBlock:
        fmt.Println(b.Text)
    }
}
```

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, và Sonnet 4.6:** Sử dụng adaptive thinking (như trên). `ThinkingConfigParamOfEnabled(budgetTokens)` đã bị loại bỏ trên Fable 5, Opus 4.8, và 4.7 (trả về lỗi 400 nếu gửi); đã bị deprecated (không khuyến khích dùng) trên Opus 4.6 và Sonnet 4.6.
> **Các model cũ hơn:** Sử dụng `anthropic.ThinkingConfigParamOfEnabled(N)` (budget phải nhỏ hơn `MaxTokens`, tối thiểu 1024).

Để tắt: `anthropic.ThinkingConfigParamUnion{OfDisabled: &anthropic.ThinkingConfigDisabledParam{}}`.

---

## Prompt Caching (Cache hóa prompt)

`System` là `[]TextBlockParam`; đặt `CacheControl` trên block cuối cùng để cache cả tools và system cùng nhau. Xem các mẫu vị trí đặt cache và checklist kiểm tra các yếu tố âm thầm làm mất hiệu lực cache tại `shared/prompt-caching.md`.

```go
System: []anthropic.TextBlockParam{{
    Text:         longSystemPrompt,
    CacheControl: anthropic.NewCacheControlEphemeralParam(), // mặc định TTL 5 phút
}},
```

Đối với TTL 1 giờ: `anthropic.CacheControlEphemeralParam{TTL: anthropic.CacheControlEphemeralTTLTTL1h}`. Ngoài ra còn có `CacheControl` ở cấp cao nhất trên `MessageNewParams`, tự động đặt vào block cacheable cuối cùng.

Kiểm tra cache hit thông qua `resp.Usage.CacheCreationInputTokens` / `resp.Usage.CacheReadInputTokens`.

---

## Stop Details (chi tiết lý do dừng)

Khi `StopReason` là `anthropic.StopReasonRefusal`, phản hồi sẽ bao gồm `StopDetails` có cấu trúc:

```go
if resp.StopReason == anthropic.StopReasonRefusal {
    fmt.Println("Category:", resp.StopDetails.Category)     // vd: "cyber", "bio", "reasoning_extraction", "frontier_llm", hoặc "" — xem tài liệu để biết đầy đủ các giá trị
    fmt.Println("Explanation:", resp.StopDetails.Explanation)
}
```

**Refusal fallbacks (cơ chế dự phòng khi bị từ chối) (Claude Fable 5) — mặc định là opt-in.** Fallback là tùy chọn bật thêm (opt-in): nếu không bật, một yêu cầu bị từ chối sẽ chỉ đơn giản là dừng lại. Trong code dùng `claude-fable-5`, hãy thêm `Fallbacks: []anthropic.BetaFallbackParam{{Model: "claude-opus-4-8"}}` cùng với beta `anthropic.AnthropicBetaServerSideFallback2026_06_01` trên `client.Beta.Messages.New` theo mặc định — khi bị từ chối do chính sách, model fallback sẽ xử lý lại yêu cầu ngay trong cùng một lệnh gọi. Tính năng này không khả dụng trên Amazon Bedrock, Vertex AI, hoặc Microsoft Foundry — ở các nền tảng đó cần đăng ký middleware phía client: `option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(...))` từ `lib/betafallback`, với trạng thái theo từng cuộc hội thoại thông qua `betafallback.WithBetaFallbackState(&betafallback.BetaFallbackState{})`. Ngữ nghĩa đầy đủ (thanh toán, sticky routing, streaming) và ví dụ chạy được: xem `shared/model-migration.md` → phần Migrating to Claude Fable 5 → lý do dừng `refusal`, và thư mục `examples/` của repo Go SDK (WebFetch qua `shared/live-sources.md`).

---

## Đầu vào PDF / Document

Helper generic `NewDocumentBlock` chấp nhận bất kỳ loại nguồn nào. `MediaType`/`Type` sẽ được tự động thiết lập.

```go
b64 := base64.StdEncoding.EncodeToString(pdfBytes)

msg := anthropic.NewUserMessage(
    anthropic.NewDocumentBlock(anthropic.Base64PDFSourceParam{Data: b64}),
    anthropic.NewTextBlock("Summarize this document"),
)
```

Các nguồn khác: `URLPDFSourceParam{URL: "https://..."}`, `PlainTextSourceParam{Data: "..."}`.

---

## Context Editing / Compaction (Beta) — Chỉnh sửa/nén ngữ cảnh

Sử dụng `Beta.Messages.New` cùng với `ContextManagement` trên `BetaMessageNewParams`. Không có `NewBetaAssistantMessage` — hãy dùng `.ToParam()` để chuyển đổi qua lại.

```go
params := anthropic.BetaMessageNewParams{
    Model:     anthropic.ModelClaudeOpus4_8,  // cũng hỗ trợ: ModelClaudeSonnet4_6
    MaxTokens: 16000,
    Betas:     []anthropic.AnthropicBeta{"compact-2026-01-12"},
    ContextManagement: anthropic.BetaContextManagementConfigParam{
        Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
            {OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
        },
    },
    Messages: []anthropic.BetaMessageParam{ /* ... */ },
}

resp, err := client.Beta.Messages.New(ctx, params)
if err != nil {
    log.Fatal(err)
}

// Chuyển đổi qua lại: thêm phản hồi vào lịch sử bằng .ToParam()
params.Messages = append(params.Messages, resp.ToParam())

// Đọc các block nén (compaction) từ phản hồi
for _, block := range resp.Content {
    if c, ok := block.AsAny().(anthropic.BetaCompactionBlock); ok {
        fmt.Println("compaction summary:", c.Content)
    }
}
```

Các loại edit khác: `BetaClearToolUses20250919EditParam`, `BetaClearThinking20251015EditParam` — những loại này cần `Betas: []anthropic.AnthropicBeta{"context-management-2025-06-27"}`, không phải `compact-2026-01-12`.
