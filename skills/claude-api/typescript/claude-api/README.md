# Claude API — TypeScript

| Feature | Namespace | Key types / call |
|---|---|---|
| User profiles | beta | `client.beta.userProfiles.create(...)` / `.retrieve(id)` / `.list()`. Pass the returned profile id on `client.beta.messages.create`. Requires a beta header — check the SDK's beta-headers reference for the current flag. |

## Installation

```bash
npm install @anthropic-ai/sdk
```

> **Reading local files (ESM):** `__dirname` and `__filename` are **undefined** in ES modules — using either throws `ReferenceError: __dirname is not defined` at runtime. For cwd-relative reads, pass the bare relative path (`fs.readFileSync("./sample.png")`). For script-relative paths, derive the directory from `import.meta.url`: `const here = path.dirname(fileURLToPath(import.meta.url))`. Never write `path.join(__dirname, …)` in an ESM `.ts` file.

## Client Initialization

```typescript
import Anthropic from "@anthropic-ai/sdk";

// Default — resolves credentials from the environment:
// ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
// Prefer this for local dev; don't hardcode a key.
const client = new Anthropic();

// Explicit API key (only when you must inject a specific key)
const client = new Anthropic({ apiKey: "your-api-key" });
```

---

## Basic Message Request

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  messages: [{ role: "user", content: "What is the capital of France?" }],
});
// response.content is ContentBlock[] — a discriminated union. Narrow by .type
// before accessing .text (TypeScript will error on content[0].text without this).
for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

---

## System Prompts

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  system:
    "You are a helpful coding assistant. Always provide examples in Python.",
  messages: [{ role: "user", content: "How do I read a JSON file?" }],
});
```

### Mid-conversation system messages (model-gated)

For operator instructions that arrive mid-conversation (mode switches, injected state), append `{role: "system", ...}` to `messages` instead of editing top-level `system` — this preserves the cached prefix and carries operator authority. Must follow a user message (or an `assistant` message ending in server-tool use), and must be either the last entry in `messages` or be followed by an `assistant` turn; cannot be `messages[0]`. Unsupported models return a 400 (`role 'system' is not supported on this model`). See `shared/prompt-caching.md` for when to use this vs. top-level `system`.

```typescript
// No beta header needed — use regular client.messages.create.
const response = await client.messages.create({
  model: MODEL_ID, // must support mid-conversation system messages
  max_tokens: 16000,
  system: [
    { type: "text", text: STABLE_SYSTEM, cache_control: { type: "ephemeral" } },
  ],
  messages: [
    ...history,
    { role: "user", content: userMessage },
    { role: "system", content: "Terse mode enabled — keep responses under 40 words." },
  ],
});
```

---

## Vision (Images)

### URL

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "image",
          source: { type: "url", url: "https://example.com/image.png" },
        },
        { type: "text", text: "Describe this image" },
      ],
    },
  ],
});
```

### Base64

```typescript
import fs from "fs";

const imageData = fs.readFileSync("image.png").toString("base64");

const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "image",
          source: { type: "base64", media_type: "image/png", data: imageData },
        },
        { type: "text", text: "What's in this image?" },
      ],
    },
  ],
});
```

---

## Prompt Caching

**Caching is a prefix match** — any byte change anywhere in the prefix invalidates everything after it. For placement patterns, architectural guidance (frozen system prompt, deterministic tool order, where to put volatile content), and the silent-invalidator audit checklist, read `shared/prompt-caching.md`.

### Automatic Caching (Recommended)

Use top-level `cache_control` to automatically cache the last cacheable block in the request:

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  cache_control: { type: "ephemeral" }, // auto-caches the last cacheable block
  system: "You are an expert on this large document...",
  messages: [{ role: "user", content: "Summarize the key points" }],
});
```

### Manual Cache Control

For fine-grained control, add `cache_control` to specific content blocks:

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  system: [
    {
      type: "text",
      text: "You are an expert on this large document...",
      cache_control: { type: "ephemeral" }, // default TTL is 5 minutes
    },
  ],
  messages: [{ role: "user", content: "Summarize the key points" }],
});

// With explicit TTL (time-to-live)
const response2 = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  system: [
    {
      type: "text",
      text: "You are an expert on this large document...",
      cache_control: { type: "ephemeral", ttl: "1h" }, // 1 hour TTL
    },
  ],
  messages: [{ role: "user", content: "Summarize the key points" }],
});
```

### Verifying Cache Hits

```typescript
console.log(response.usage.cache_creation_input_tokens); // tokens written to cache (~1.25x cost)
console.log(response.usage.cache_read_input_tokens);     // tokens served from cache (~0.1x cost)
console.log(response.usage.input_tokens);                // uncached tokens (full cost)
```

If `cache_read_input_tokens` is zero across repeated identical-prefix requests, a silent invalidator is at work — `Date.now()` or a UUID in the system prompt, non-deterministic key ordering, or a varying tool set. See `shared/prompt-caching.md` for the full audit table.

---

## Extended Thinking

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, and Sonnet 4.6:** Use adaptive thinking. `budget_tokens` is removed on Fable 5, Opus 4.8, and 4.7 (400 if sent); deprecated on Opus 4.6 and Sonnet 4.6.
> **Older models:** Use `thinking: {type: "enabled", budget_tokens: N}` (must be < `max_tokens`, min 1024).

```typescript
// Fable 5 / Opus 4.8 / 4.7 / 4.6: adaptive thinking (recommended)
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  thinking: { type: "adaptive", display: "summarized" }, // display opt-in: default is omitted (empty thinking text) on Fable 5 / Mythos 5 / Opus 4.8 / 4.7
  output_config: { effort: "high" }, // low | medium | high | max
  messages: [
    { role: "user", content: "Solve this math problem step by step..." },
  ],
});

for (const block of response.content) {
  if (block.type === "thinking") {
    console.log("Thinking:", block.thinking);
  } else if (block.type === "text") {
    console.log("Response:", block.text);
  }
}
```

---

## Error Handling

Use the SDK's typed exception classes — never check error messages with string matching:

```typescript
import Anthropic from "@anthropic-ai/sdk";

try {
  const response = await client.messages.create({...});
} catch (error) {
  if (error instanceof Anthropic.BadRequestError) {
    console.error("Bad request:", error.message);
  } else if (error instanceof Anthropic.AuthenticationError) {
    console.error("Invalid API key");
  } else if (error instanceof Anthropic.RateLimitError) {
    console.error("Rate limited - retry later");
  } else if (error instanceof Anthropic.APIError) {
    console.error(`API error ${error.status}:`, error.message);
  }
}
```

All classes extend `Anthropic.APIError` with a typed `status` field. Check from most specific to least specific. See [shared/error-codes.md](../../shared/error-codes.md) for the full error code reference.

---

## Multi-Turn Conversations

The API is stateless — send the full conversation history each time. Use `Anthropic.MessageParam[]` to type the messages array:

```typescript
const messages: Anthropic.MessageParam[] = [
  { role: "user", content: "My name is Alice." },
  { role: "assistant", content: "Hello Alice! Nice to meet you." },
  { role: "user", content: "What's my name?" },
];

const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  messages: messages,
});
```

**Rules:**

- Consecutive same-role messages are allowed — the API combines them into a single turn
- First message must be `user`
- Use SDK types (`Anthropic.MessageParam`, `Anthropic.Message`, `Anthropic.Tool`, etc.) for all API data structures — don't redefine equivalent interfaces

---

### Compaction (long conversations)

> **Beta, Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, and Sonnet 4.6.** When conversations approach the 200K context window, compaction automatically summarizes earlier context server-side. The API returns a `compaction` block; you must pass it back on subsequent requests — append `response.content`, not just the text.

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const messages: Anthropic.Beta.BetaMessageParam[] = [];

async function chat(userMessage: string): Promise<string> {
  messages.push({ role: "user", content: userMessage });

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-4-8",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [{ type: "compact_20260112" }],
    },
  });

  // Append full content — compaction blocks must be preserved
  messages.push({ role: "assistant", content: response.content });

  const textBlock = response.content.find(
    (b): b is Anthropic.Beta.BetaTextBlock => b.type === "text",
  );
  return textBlock?.text ?? "";
}

// Compaction triggers automatically when context grows large
console.log(await chat("Help me build a Python web scraper"));
console.log(await chat("Add support for JavaScript-rendered pages"));
console.log(await chat("Now add rate limiting and error handling"));
```

---

## Stop Reasons

The `stop_reason` field in the response indicates why the model stopped generating:

| Value           | Meaning                                                         |
| --------------- | --------------------------------------------------------------- |
| `end_turn`      | Claude finished its response naturally                          |
| `max_tokens`    | Hit the `max_tokens` limit — increase it or use streaming       |
| `stop_sequence` | Hit a custom stop sequence                                      |
| `tool_use`      | Claude wants to call a tool — execute it and continue           |
| `pause_turn`    | Model paused and can be resumed (agentic flows)                 |
| `refusal`       | Claude refused for safety reasons — check `stop_details`        |

### Structured Stop Details

When `stop_reason` is `"refusal"`, the response includes a `stop_details` object with structured information about the refusal:

```typescript
if (response.stop_reason === "refusal" && response.stop_details) {
  console.log(`Category: ${response.stop_details.category}`); // e.g. "cyber", "bio", "reasoning_extraction", "frontier_llm", or null — see docs for the full set
  console.log(`Explanation: ${response.stop_details.explanation}`);
}
```

### Refusal Fallbacks (Claude Fable 5) — opt in by default

Fallbacks are **opt-in**: without them a refused request simply stops. Include the server-side `fallbacks` parameter in `claude-fable-5` code by default — on a policy decline the API re-runs the same request on the fallback model inside the same call. A decline before any output isn't billed (a mid-stream decline bills the streamed partial); the rescue bills at the fallback model's own rates, with cache repricing applied automatically.

```typescript
const response = await client.beta.messages.create({
  model: "claude-fable-5",
  max_tokens: 16000,
  betas: ["server-side-fallback-2026-06-01"],
  fallbacks: [{ model: "claude-opus-4-8" }],
  messages: [{ role: "user", content: "..." }],
});

// Switch points: one fallback block per model that ran and declined this turn
for (const block of response.content) {
  if (block.type === "fallback") {
    console.log(`${block.from.model} declined; ${block.to.model} continued`);
  }
}

// Served-by signal — covers sticky turns, which carry no fallback block.
// Pair with stop_reason: the fallback model can itself refuse.
const fallbackRan = (response.usage.iterations ?? []).some(
  (entry) => entry.type === "fallback_message",
);
if (fallbackRan && response.stop_reason !== "refusal") {
  console.log(`Served by ${response.model}`);
}
```

A `stop_reason: "refusal"` on the final response means the whole chain refused. The header must be exactly `server-side-fallback-2026-06-01`; the parameter is rejected on the Batches API and unavailable on Amazon Bedrock, Vertex AI, and Microsoft Foundry — register the client-side `betaRefusalFallbackMiddleware` on the client there instead. Full semantics (sticky routing, billing, streaming, echoing fallback turns back): `shared/model-migration.md` → Migrating to Claude Fable 5 → `refusal` stop reason.

---

## Cost Optimization Strategies

### 1. Use Prompt Caching for Repeated Context

```typescript
// Automatic caching (simplest — caches the last cacheable block)
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  cache_control: { type: "ephemeral" },
  system: largeDocumentText, // e.g., 50KB of context
  messages: [{ role: "user", content: "Summarize the key points" }],
});

// First request: full cost
// Subsequent requests: ~90% cheaper for cached portion
```

### 2. Use Token Counting Before Requests

```typescript
const countResponse = await client.messages.countTokens({
  model: "claude-opus-4-8",
  messages: messages,
  system: system,
});

const estimatedInputCost = countResponse.input_tokens * 0.000005; // $5/1M tokens
console.log(`Estimated input cost: $${estimatedInputCost.toFixed(4)}`);
```

---

## Bản dịch tiếng Việt

# Claude API — TypeScript

| Tính năng | Namespace | Kiểu dữ liệu chính / cách gọi |
|---|---|---|
| User profiles | beta | `client.beta.userProfiles.create(...)` / `.retrieve(id)` / `.list()`. Truyền id của profile trả về vào `client.beta.messages.create`. Yêu cầu một beta header — hãy kiểm tra tài liệu tham chiếu beta-headers của SDK để biết flag hiện hành. |

## Cài đặt

```bash
npm install @anthropic-ai/sdk
```

> **Đọc file cục bộ (ESM):** `__dirname` và `__filename` **không được định nghĩa (undefined)** trong ES modules — dùng một trong hai sẽ ném lỗi `ReferenceError: __dirname is not defined` khi chạy. Với việc đọc file tương đối theo cwd, hãy truyền đường dẫn tương đối trần (`fs.readFileSync("./sample.png")`). Với đường dẫn tương đối theo vị trí script, hãy suy ra thư mục từ `import.meta.url`: `const here = path.dirname(fileURLToPath(import.meta.url))`. Không bao giờ viết `path.join(__dirname, …)` trong một file `.ts` dạng ESM.

## Khởi tạo Client

```typescript
import Anthropic from "@anthropic-ai/sdk";

// Mặc định — tự động lấy thông tin xác thực từ môi trường:
// ANTHROPIC_API_KEY, hoặc ANTHROPIC_AUTH_TOKEN, hoặc một profile từ `ant auth login`.
// Nên ưu tiên cách này khi phát triển cục bộ; không hardcode key.
const client = new Anthropic();

// API key tường minh (chỉ dùng khi bắt buộc phải truyền một key cụ thể)
const client = new Anthropic({ apiKey: "your-api-key" });
```

---

## Yêu cầu Message cơ bản

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  messages: [{ role: "user", content: "What is the capital of France?" }],
});
// response.content là ContentBlock[] — một discriminated union. Cần thu hẹp kiểu (narrow) theo .type
// trước khi truy cập .text (TypeScript sẽ báo lỗi khi truy cập content[0].text nếu không làm vậy).
for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

---

## System Prompts

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  system:
    "You are a helpful coding assistant. Always provide examples in Python.",
  messages: [{ role: "user", content: "How do I read a JSON file?" }],
});
```

### System message giữa cuộc hội thoại (tùy theo model)

Với các chỉ dẫn của operator xuất hiện giữa cuộc hội thoại (chuyển mode, chèn state), hãy nối thêm `{role: "system", ...}` vào `messages` thay vì chỉnh sửa `system` ở cấp cao nhất — cách này giữ nguyên phần prefix đã cache và mang theo quyền hạn (authority) của operator. Message này phải theo sau một user message (hoặc một `assistant` message kết thúc bằng việc sử dụng server tool), và phải là entry cuối cùng trong `messages` hoặc được theo sau bởi một lượt `assistant`; không thể là `messages[0]`. Các model không hỗ trợ sẽ trả về lỗi 400 (`role 'system' is not supported on this model`). Xem `shared/prompt-caching.md` để biết khi nào nên dùng cách này thay vì `system` ở cấp cao nhất.

```typescript
// Không cần beta header — dùng client.messages.create thông thường.
const response = await client.messages.create({
  model: MODEL_ID, // phải hỗ trợ system message giữa cuộc hội thoại
  max_tokens: 16000,
  system: [
    { type: "text", text: STABLE_SYSTEM, cache_control: { type: "ephemeral" } },
  ],
  messages: [
    ...history,
    { role: "user", content: userMessage },
    { role: "system", content: "Terse mode enabled — keep responses under 40 words." },
  ],
});
```

---

## Vision (Hình ảnh)

### URL

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "image",
          source: { type: "url", url: "https://example.com/image.png" },
        },
        { type: "text", text: "Describe this image" },
      ],
    },
  ],
});
```

### Base64

```typescript
import fs from "fs";

const imageData = fs.readFileSync("image.png").toString("base64");

const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "image",
          source: { type: "base64", media_type: "image/png", data: imageData },
        },
        { type: "text", text: "What's in this image?" },
      ],
    },
  ],
});
```

---

## Prompt Caching

**Caching hoạt động theo kiểu khớp prefix (prefix match)** — bất kỳ thay đổi byte nào ở bất cứ đâu trong phần prefix sẽ làm mất hiệu lực cache của toàn bộ phần phía sau nó. Về các mẫu bố trí (placement patterns), hướng dẫn kiến trúc (system prompt cố định, thứ tự tool xác định, nơi đặt nội dung dễ biến động), và checklist rà soát các yếu tố âm thầm làm invalid cache, hãy đọc `shared/prompt-caching.md`.

### Caching tự động (Khuyến nghị)

Dùng `cache_control` ở cấp cao nhất để tự động cache block có thể cache cuối cùng trong request:

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  cache_control: { type: "ephemeral" }, // tự động cache block có thể cache cuối cùng
  system: "You are an expert on this large document...",
  messages: [{ role: "user", content: "Summarize the key points" }],
});
```

### Kiểm soát Cache thủ công

Để kiểm soát chi tiết hơn, thêm `cache_control` vào các content block cụ thể:

```typescript
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  system: [
    {
      type: "text",
      text: "You are an expert on this large document...",
      cache_control: { type: "ephemeral" }, // TTL mặc định là 5 phút
    },
  ],
  messages: [{ role: "user", content: "Summarize the key points" }],
});

// Với TTL (time-to-live) tường minh
const response2 = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  system: [
    {
      type: "text",
      text: "You are an expert on this large document...",
      cache_control: { type: "ephemeral", ttl: "1h" }, // TTL 1 giờ
    },
  ],
  messages: [{ role: "user", content: "Summarize the key points" }],
});
```

### Xác minh Cache Hit

```typescript
console.log(response.usage.cache_creation_input_tokens); // số token ghi vào cache (chi phí ~1.25x)
console.log(response.usage.cache_read_input_tokens);     // số token phục vụ từ cache (chi phí ~0.1x)
console.log(response.usage.input_tokens);                // số token không cache (chi phí đầy đủ)
```

Nếu `cache_read_input_tokens` luôn bằng 0 qua các request lặp lại có cùng prefix, thì có một yếu tố đang âm thầm làm invalid cache — có thể là `Date.now()` hoặc một UUID trong system prompt, thứ tự key không xác định, hoặc tập tool luôn thay đổi. Xem `shared/prompt-caching.md` để có bảng rà soát đầy đủ.

---

## Extended Thinking (Suy luận mở rộng)

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, và Sonnet 4.6:** Dùng adaptive thinking. `budget_tokens` đã bị loại bỏ trên Fable 5, Opus 4.8, và 4.7 (trả lỗi 400 nếu gửi); đã deprecated trên Opus 4.6 và Sonnet 4.6.
> **Các model cũ hơn:** Dùng `thinking: {type: "enabled", budget_tokens: N}` (phải nhỏ hơn `max_tokens`, tối thiểu 1024).

```typescript
// Fable 5 / Opus 4.8 / 4.7 / 4.6: adaptive thinking (khuyến nghị)
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  thinking: { type: "adaptive", display: "summarized" }, // display là tùy chọn opt-in: mặc định bị lược bỏ (thinking text rỗng) trên Fable 5 / Mythos 5 / Opus 4.8 / 4.7
  output_config: { effort: "high" }, // low | medium | high | max
  messages: [
    { role: "user", content: "Solve this math problem step by step..." },
  ],
});

for (const block of response.content) {
  if (block.type === "thinking") {
    console.log("Thinking:", block.thinking);
  } else if (block.type === "text") {
    console.log("Response:", block.text);
  }
}
```

---

## Xử lý lỗi

Dùng các lớp exception có kiểu (typed) của SDK — không bao giờ kiểm tra lỗi bằng cách so khớp chuỗi (string matching):

```typescript
import Anthropic from "@anthropic-ai/sdk";

try {
  const response = await client.messages.create({...});
} catch (error) {
  if (error instanceof Anthropic.BadRequestError) {
    console.error("Bad request:", error.message);
  } else if (error instanceof Anthropic.AuthenticationError) {
    console.error("Invalid API key");
  } else if (error instanceof Anthropic.RateLimitError) {
    console.error("Rate limited - retry later");
  } else if (error instanceof Anthropic.APIError) {
    console.error(`API error ${error.status}:`, error.message);
  }
}
```

Tất cả các lớp đều kế thừa từ `Anthropic.APIError` với trường `status` có kiểu. Hãy kiểm tra từ trường hợp cụ thể nhất đến ít cụ thể nhất. Xem [shared/error-codes.md](../../shared/error-codes.md) để có tài liệu tham chiếu đầy đủ về mã lỗi.

---

## Hội thoại nhiều lượt (Multi-Turn)

API này là stateless (không lưu trạng thái) — mỗi lần gọi phải gửi lại toàn bộ lịch sử hội thoại. Dùng `Anthropic.MessageParam[]` để khai báo kiểu cho mảng messages:

```typescript
const messages: Anthropic.MessageParam[] = [
  { role: "user", content: "My name is Alice." },
  { role: "assistant", content: "Hello Alice! Nice to meet you." },
  { role: "user", content: "What's my name?" },
];

const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  messages: messages,
});
```

**Quy tắc:**

- Các message liên tiếp cùng role được cho phép — API sẽ gộp chúng lại thành một lượt (turn) duy nhất
- Message đầu tiên phải là `user`
- Dùng các kiểu của SDK (`Anthropic.MessageParam`, `Anthropic.Message`, `Anthropic.Tool`, v.v.) cho mọi cấu trúc dữ liệu liên quan đến API — không tự định nghĩa lại các interface tương đương

---

### Compaction (hội thoại dài)

> **Beta, Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, và Sonnet 4.6.** Khi hội thoại tiến gần đến giới hạn context window 200K, compaction sẽ tự động tóm tắt phần context trước đó ở phía server. API trả về một block `compaction`; bạn phải truyền lại block này trong các request tiếp theo — hãy nối thêm (append) toàn bộ `response.content`, không chỉ riêng phần text.

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const messages: Anthropic.Beta.BetaMessageParam[] = [];

async function chat(userMessage: string): Promise<string> {
  messages.push({ role: "user", content: userMessage });

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-4-8",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [{ type: "compact_20260112" }],
    },
  });

  // Nối thêm toàn bộ content — các block compaction phải được giữ nguyên
  messages.push({ role: "assistant", content: response.content });

  const textBlock = response.content.find(
    (b): b is Anthropic.Beta.BetaTextBlock => b.type === "text",
  );
  return textBlock?.text ?? "";
}

// Compaction sẽ tự động kích hoạt khi context lớn dần lên
console.log(await chat("Help me build a Python web scraper"));
console.log(await chat("Add support for JavaScript-rendered pages"));
console.log(await chat("Now add rate limiting and error handling"));
```

---

## Stop Reasons (Lý do dừng)

Trường `stop_reason` trong response cho biết lý do model dừng việc sinh nội dung:

| Giá trị           | Ý nghĩa                                                         |
| --------------- | --------------------------------------------------------------- |
| `end_turn`      | Claude đã hoàn thành phản hồi một cách tự nhiên                          |
| `max_tokens`    | Đã đạt giới hạn `max_tokens` — hãy tăng giới hạn hoặc dùng streaming       |
| `stop_sequence` | Đã gặp một stop sequence tùy chỉnh                                      |
| `tool_use`      | Claude muốn gọi một tool — hãy thực thi tool đó rồi tiếp tục           |
| `pause_turn`    | Model tạm dừng và có thể được tiếp tục (agentic flows)                 |
| `refusal`       | Claude từ chối vì lý do an toàn — hãy kiểm tra `stop_details`        |

### Chi tiết Stop có cấu trúc

Khi `stop_reason` là `"refusal"`, response bao gồm một object `stop_details` chứa thông tin có cấu trúc về việc từ chối:

```typescript
if (response.stop_reason === "refusal" && response.stop_details) {
  console.log(`Category: ${response.stop_details.category}`); // ví dụ: "cyber", "bio", "reasoning_extraction", "frontier_llm", hoặc null — xem tài liệu để biết đầy đủ các giá trị
  console.log(`Explanation: ${response.stop_details.explanation}`);
}
```

### Refusal Fallbacks (Claude Fable 5) — mặc định opt-in

Fallback là tính năng **opt-in**: nếu không bật, một request bị từ chối sẽ chỉ đơn giản là dừng lại. Hãy đưa tham số `fallbacks` (chạy phía server) vào code dùng `claude-fable-5` theo mặc định — khi có một quyết định từ chối do chính sách, API sẽ chạy lại cùng request đó trên model fallback trong cùng một lệnh gọi. Một quyết định từ chối trước khi có bất kỳ output nào sẽ không bị tính phí (một quyết định từ chối giữa dòng stream sẽ tính phí phần đã stream); phần "cứu" (rescue) sẽ được tính phí theo đơn giá riêng của model fallback, với việc định giá lại cache được áp dụng tự động.

```typescript
const response = await client.beta.messages.create({
  model: "claude-fable-5",
  max_tokens: 16000,
  betas: ["server-side-fallback-2026-06-01"],
  fallbacks: [{ model: "claude-opus-4-8" }],
  messages: [{ role: "user", content: "..." }],
});

// Điểm chuyển đổi: một fallback block cho mỗi model đã chạy và từ chối trong lượt này
for (const block of response.content) {
  if (block.type === "fallback") {
    console.log(`${block.from.model} declined; ${block.to.model} continued`);
  }
}

// Tín hiệu cho biết model nào đã phục vụ — bao gồm cả các lượt "sticky", vốn không mang fallback block.
// Kết hợp với stop_reason: chính model fallback cũng có thể từ chối.
const fallbackRan = (response.usage.iterations ?? []).some(
  (entry) => entry.type === "fallback_message",
);
if (fallbackRan && response.stop_reason !== "refusal") {
  console.log(`Served by ${response.model}`);
}
```

Một `stop_reason: "refusal"` ở response cuối cùng nghĩa là toàn bộ chuỗi fallback đều bị từ chối. Header phải chính xác là `server-side-fallback-2026-06-01`; tham số này bị từ chối trên Batches API và không khả dụng trên Amazon Bedrock, Vertex AI, và Microsoft Foundry — ở các nền tảng đó, hãy đăng ký `betaRefusalFallbackMiddleware` phía client thay thế. Toàn bộ ngữ nghĩa chi tiết (định tuyến sticky, tính phí, streaming, cách echo lại các lượt fallback): `shared/model-migration.md` → Migrating to Claude Fable 5 → `refusal` stop reason.

---

## Chiến lược tối ưu chi phí

### 1. Dùng Prompt Caching cho context lặp lại

```typescript
// Caching tự động (đơn giản nhất — cache block có thể cache cuối cùng)
const response = await client.messages.create({
  model: "claude-opus-4-8",
  max_tokens: 16000,
  cache_control: { type: "ephemeral" },
  system: largeDocumentText, // ví dụ: 50KB context
  messages: [{ role: "user", content: "Summarize the key points" }],
});

// Request đầu tiên: chi phí đầy đủ
// Các request tiếp theo: rẻ hơn ~90% cho phần đã cache
```

### 2. Dùng Token Counting trước khi gửi request

```typescript
const countResponse = await client.messages.countTokens({
  model: "claude-opus-4-8",
  messages: messages,
  system: system,
});

const estimatedInputCost = countResponse.input_tokens * 0.000005; // $5/1M token
console.log(`Estimated input cost: $${estimatedInputCost.toFixed(4)}`);
```
