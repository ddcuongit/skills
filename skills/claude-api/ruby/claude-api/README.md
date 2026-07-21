# Claude API — Ruby

> **Note:** The Ruby SDK supports the Claude API. A tool runner is available in beta via `client.beta.messages.tool_runner()`. Agent SDK is not yet available for Ruby.

## Installation

```bash
gem install anthropic
```

## Client Initialization

```ruby
require "anthropic"

# Default (uses ANTHROPIC_API_KEY env var)
client = Anthropic::Client.new

# Explicit API key
client = Anthropic::Client.new(api_key: "your-api-key")
```

---

## Basic Message Request

```ruby
message = client.messages.create(
  model: :"claude-opus-4-8",
  max_tokens: 16000,
  messages: [
    { role: "user", content: "What is the capital of France?" }
  ]
)
# content is an array of polymorphic block objects (TextBlock, ThinkingBlock,
# ToolUseBlock, ...). .type is a Symbol — compare with :text, not "text".
# .text raises NoMethodError on non-TextBlock entries.
message.content.each do |block|
  puts block.text if block.type == :text
end
```

---

## Extended Thinking

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, and Sonnet 4.6:** Use adaptive thinking. `budget_tokens` is removed on Fable 5, Opus 4.8, and 4.7 (400 if sent); deprecated on Opus 4.6 and Sonnet 4.6.
> **Older models:** Use `thinking: { type: "enabled", budget_tokens: N }` (must be < `max_tokens`, min 1024).

```ruby
message = client.messages.create(
  model: :"claude-opus-4-8",
  max_tokens: 16000,
  thinking: { type: "adaptive" },
  messages: [{ role: "user", content: "Solve: 27 * 453" }]
)

message.content.each do |block|
  case block.type
  when :thinking then puts "Thinking: #{block.thinking}"
  when :text then puts "Response: #{block.text}"
  end
end
```

---

## Prompt Caching

`system_:` (trailing underscore — avoids shadowing `Kernel#system`) takes an array of text blocks; set `cache_control` on the last block. Plain hashes work via the `OrHash` type alias. For placement patterns and the silent-invalidator audit checklist, see `shared/prompt-caching.md`.

```ruby
message = client.messages.create(
  model: :"claude-opus-4-8",
  max_tokens: 16000,
  system_: [
    { type: "text", text: long_system_prompt, cache_control: { type: "ephemeral" } }
  ],
  messages: [{ role: "user", content: "Summarize the key points" }]
)
```

For 1-hour TTL: `cache_control: { type: "ephemeral", ttl: "1h" }`. There's also a top-level `cache_control:` on `messages.create` that auto-places on the last cacheable block.

Verify hits via `message.usage.cache_creation_input_tokens` / `message.usage.cache_read_input_tokens`.

---

## Stop Details

When `stop_reason` is `:refusal`, the response includes structured `stop_details`:

```ruby
if message.stop_reason == :refusal && message.stop_details
  puts "Category: #{message.stop_details.category}"     # e.g. :cyber, :bio, :reasoning_extraction, :frontier_llm, or nil — see docs for the full set
  puts "Explanation: #{message.stop_details.explanation}"
end
```

**Refusal fallbacks (Claude Fable 5) — opt in by default.** Fallbacks are opt-in: without them a refused request simply stops. New `claude-fable-5` code should include the server-side `fallbacks` parameter (beta header `server-side-fallback-2026-06-01`, `fallbacks: [{model: "claude-opus-4-8"}]` on the beta messages call) by default. The exact Ruby binding (and the client-side middleware for providers without server-side support) is not documented here — WebFetch the Ruby SDK repo's `examples/` from `shared/live-sources.md`; full semantics in `shared/model-migration.md` → Migrating to Claude Fable 5 → `refusal` stop reason.

---

## Beta Features

`betas:` is only valid on `client.beta.messages.create`, not the non-beta path.

### Task budgets

```ruby
response = client.beta.messages.create(
  model: :"claude-opus-4-8",
  max_tokens: 16000,
  output_config: { task_budget: { type: :tokens, total: 64_000 } },
  tools: [...],
  messages: [...],
  betas: ["task-budgets-2026-03-13"]
)
```

---

## Error Type

`APIStatusError` exposes a `.type` field for programmatic error classification:

```ruby
begin
  client.messages.create(...)
rescue Anthropic::Errors::APIStatusError => e
  puts e.type  # :rate_limit_error, :overloaded_error, etc.
end
```

---

## Bản dịch tiếng Việt

> **Lưu ý:** Ruby SDK hỗ trợ Claude API. Có một tool runner ở dạng beta thông qua `client.beta.messages.tool_runner()`. Agent SDK hiện chưa có sẵn cho Ruby.

## Cài đặt

```bash
gem install anthropic
```

## Khởi tạo Client

```ruby
require "anthropic"

# Mặc định (dùng biến môi trường ANTHROPIC_API_KEY)
client = Anthropic::Client.new

# Chỉ định rõ API key
client = Anthropic::Client.new(api_key: "your-api-key")
```

---

## Yêu cầu Message cơ bản

```ruby
message = client.messages.create(
  model: :"claude-opus-4-8",
  max_tokens: 16000,
  messages: [
    { role: "user", content: "What is the capital of France?" }
  ]
)
# content là một mảng các đối tượng block đa hình (TextBlock, ThinkingBlock,
# ToolUseBlock, ...). .type là một Symbol — so sánh với :text, không phải "text".
# .text sẽ ném lỗi NoMethodError trên các entry không phải TextBlock.
message.content.each do |block|
  puts block.text if block.type == :text
end
```

---

## Extended Thinking (Suy luận mở rộng)

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, và Sonnet 4.6:** Sử dụng adaptive thinking (suy luận thích ứng). `budget_tokens` đã bị loại bỏ trên Fable 5, Opus 4.8, và 4.7 (trả về 400 nếu gửi lên); đã deprecated trên Opus 4.6 và Sonnet 4.6.
> **Các model cũ hơn:** Dùng `thinking: { type: "enabled", budget_tokens: N }` (phải nhỏ hơn `max_tokens`, tối thiểu 1024).

```ruby
message = client.messages.create(
  model: :"claude-opus-4-8",
  max_tokens: 16000,
  thinking: { type: "adaptive" },
  messages: [{ role: "user", content: "Solve: 27 * 453" }]
)

message.content.each do |block|
  case block.type
  when :thinking then puts "Thinking: #{block.thinking}"
  when :text then puts "Response: #{block.text}"
  end
end
```

---

## Prompt Caching (Đệm prompt)

`system_:` (có dấu gạch dưới ở cuối — để tránh che khuất `Kernel#system`) nhận vào một mảng các text block; đặt `cache_control` trên block cuối cùng. Các plain hash vẫn hoạt động thông qua type alias `OrHash`. Để biết các pattern đặt vị trí cache và checklist kiểm tra các yếu tố âm thầm làm mất hiệu lực cache, xem `shared/prompt-caching.md`.

```ruby
message = client.messages.create(
  model: :"claude-opus-4-8",
  max_tokens: 16000,
  system_: [
    { type: "text", text: long_system_prompt, cache_control: { type: "ephemeral" } }
  ],
  messages: [{ role: "user", content: "Summarize the key points" }]
)
```

Để dùng TTL 1 giờ: `cache_control: { type: "ephemeral", ttl: "1h" }`. Cũng có một `cache_control:` cấp cao nhất trên `messages.create` tự động đặt vào block cacheable cuối cùng.

Kiểm tra cache hit thông qua `message.usage.cache_creation_input_tokens` / `message.usage.cache_read_input_tokens`.

---

## Chi tiết lý do dừng (Stop Details)

Khi `stop_reason` là `:refusal`, phản hồi sẽ bao gồm `stop_details` có cấu trúc:

```ruby
if message.stop_reason == :refusal && message.stop_details
  puts "Category: #{message.stop_details.category}"     # ví dụ: :cyber, :bio, :reasoning_extraction, :frontier_llm, hoặc nil — xem tài liệu để biết đầy đủ các giá trị
  puts "Explanation: #{message.stop_details.explanation}"
end
```

**Refusal fallback (Claude Fable 5) — mặc định là opt-in.** Fallback là opt-in: nếu không bật, một yêu cầu bị từ chối sẽ đơn giản là dừng lại. Code mới dùng `claude-fable-5` nên đưa vào tham số `fallbacks` phía server (beta header `server-side-fallback-2026-06-01`, `fallbacks: [{model: "claude-opus-4-8"}]` trên lời gọi beta messages) theo mặc định. Binding Ruby chính xác (và middleware phía client cho các nhà cung cấp không hỗ trợ server-side) không được tài liệu hóa ở đây — hãy WebFetch phần `examples/` trong repo Ruby SDK từ `shared/live-sources.md`; xem đầy đủ ngữ nghĩa tại `shared/model-migration.md` → Migrating to Claude Fable 5 → lý do dừng `refusal`.

---

## Tính năng Beta

`betas:` chỉ hợp lệ trên `client.beta.messages.create`, không áp dụng cho đường dẫn non-beta.

### Ngân sách tác vụ (Task budgets)

```ruby
response = client.beta.messages.create(
  model: :"claude-opus-4-8",
  max_tokens: 16000,
  output_config: { task_budget: { type: :tokens, total: 64_000 } },
  tools: [...],
  messages: [...],
  betas: ["task-budgets-2026-03-13"]
)
```

---

## Loại lỗi (Error Type)

`APIStatusError` cung cấp trường `.type` để phân loại lỗi theo chương trình:

```ruby
begin
  client.messages.create(...)
rescue Anthropic::Errors::APIStatusError => e
  puts e.type  # :rate_limit_error, :overloaded_error, etc.
end
```
