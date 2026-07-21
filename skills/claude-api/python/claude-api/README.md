# Claude API — Python

## Installation

```bash
pip install anthropic
```

## Client Initialization

```python
import anthropic

# Default — resolves credentials from the environment:
# ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
# Prefer this for local dev; don't hardcode a key.
client = anthropic.Anthropic()

# Explicit API key (only when you must inject a specific key)
client = anthropic.Anthropic(api_key="your-api-key")

# Async client
async_client = anthropic.AsyncAnthropic()
```

---

## Client Configuration

### Per-request overrides

Use `with_options()` to override client settings for a single call without mutating the client:

```python
client.with_options(timeout=5.0, max_retries=5).messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
```

### Timeouts

Default request timeout is 10 minutes. Pass a float (seconds) or an `httpx.Timeout` for granular control. On timeout the SDK raises `anthropic.APITimeoutError` (and retries per `max_retries`).

```python
import httpx

client = anthropic.Anthropic(timeout=20.0)
client = anthropic.Anthropic(
    timeout=httpx.Timeout(60.0, read=5.0, write=10.0, connect=2.0),
)
```

### Retries

The SDK auto-retries connection errors, 408, 409, 429, and ≥500 with exponential backoff (default 2 retries). Set `max_retries` on the client or via `with_options()`; `max_retries=0` disables.

### Async performance (aiohttp backend)

For high-concurrency async workloads, install `anthropic[aiohttp]` and pass `DefaultAioHttpClient` instead of the default httpx backend:

```python
from anthropic import AsyncAnthropic, DefaultAioHttpClient

async with AsyncAnthropic(http_client=DefaultAioHttpClient()) as client:
    ...
```

### Custom HTTP client (proxy, base URL)

Use `DefaultHttpxClient` / `DefaultAsyncHttpxClient` — not raw `httpx.Client` — so the SDK's default timeouts and connection limits are preserved:

```python
from anthropic import Anthropic, DefaultHttpxClient

client = Anthropic(
    base_url="http://my.test.server.example.com:8083",  # or ANTHROPIC_BASE_URL env var
    http_client=DefaultHttpxClient(proxy="http://my.test.proxy.example.com"),
)
```

### Logging

Set `ANTHROPIC_LOG=debug` (or `info`) to enable SDK logging via the standard `logging` module.

---

## Basic Message Request

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    messages=[
        {"role": "user", "content": "What is the capital of France?"}
    ]
)
# response.content is a list of content block objects (TextBlock, ThinkingBlock,
# ToolUseBlock, ...). Check .type before accessing .text.
for block in response.content:
    if block.type == "text":
        print(block.text)
```

---

## System Prompts

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    system="You are a helpful coding assistant. Always provide examples in Python.",
    messages=[{"role": "user", "content": "How do I read a JSON file?"}]
)
```

### Mid-conversation system messages (model-gated)

For operator instructions that arrive mid-conversation (mode switches, injected state), append `{"role": "system", ...}` to `messages` instead of editing top-level `system` — this preserves the cached prefix and carries operator authority. Must follow a user message (or an `assistant` message ending in server-tool use), and must be either the last entry in `messages` or be followed by an `assistant` turn; cannot be `messages[0]`. Unsupported models return a 400 (`role 'system' is not supported on this model`). See `shared/prompt-caching.md` for when to use this vs. top-level `system`.

```python
response = client.messages.create(
    model=MODEL_ID,  # must support mid-conversation system messages
    max_tokens=16000,
    system=[{"type": "text", "text": STABLE_SYSTEM, "cache_control": {"type": "ephemeral"}}],
    messages=history + [
        {"role": "user", "content": user_message},
        {"role": "system", "content": "Terse mode enabled — keep responses under 40 words."},
    ],
)  # No beta header needed — use regular client.messages.create
```

---

## Vision (Images)

### Base64

```python
import base64

with open("image.png", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {
                "type": "image",
                "source": {
                    "type": "base64",
                    "media_type": "image/png",
                    "data": image_data
                }
            },
            {"type": "text", "text": "What's in this image?"}
        ]
    }]
)
```

### URL

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {
                "type": "image",
                "source": {
                    "type": "url",
                    "url": "https://example.com/image.png"
                }
            },
            {"type": "text", "text": "Describe this image"}
        ]
    }]
)
```

---

## Prompt Caching

Cache large context to reduce costs (up to 90% savings). **Caching is a prefix match** — any byte change anywhere in the prefix invalidates everything after it. For placement patterns, architectural guidance (frozen system prompt, deterministic tool order, where to put volatile content), and the silent-invalidator audit checklist, read `shared/prompt-caching.md`.

### Automatic Caching (Recommended)

Use top-level `cache_control` to automatically cache the last cacheable block in the request — no need to annotate individual content blocks:

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    cache_control={"type": "ephemeral"},  # auto-caches the last cacheable block
    system="You are an expert on this large document...",
    messages=[{"role": "user", "content": "Summarize the key points"}]
)
```

### Manual Cache Control

For fine-grained control, add `cache_control` to specific content blocks:

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    system=[{
        "type": "text",
        "text": "You are an expert on this large document...",
        "cache_control": {"type": "ephemeral"}  # default TTL is 5 minutes
    }],
    messages=[{"role": "user", "content": "Summarize the key points"}]
)

# With explicit TTL (time-to-live)
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    system=[{
        "type": "text",
        "text": "You are an expert on this large document...",
        "cache_control": {"type": "ephemeral", "ttl": "1h"}  # 1 hour TTL
    }],
    messages=[{"role": "user", "content": "Summarize the key points"}]
)
```

### Verifying Cache Hits

```python
print(response.usage.cache_creation_input_tokens)  # tokens written to cache (~1.25x cost)
print(response.usage.cache_read_input_tokens)      # tokens served from cache (~0.1x cost)
print(response.usage.input_tokens)                 # uncached tokens (full cost)
```

If `cache_read_input_tokens` is zero across repeated identical-prefix requests, a silent invalidator is at work — `datetime.now()` or a UUID in the system prompt, unsorted `json.dumps()`, or a varying tool set. See `shared/prompt-caching.md` for the full audit table.

---

## Extended Thinking

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, and Sonnet 4.6:** Use adaptive thinking. `budget_tokens` is removed on Fable 5, Opus 4.8, and 4.7 (400 if sent); deprecated on Opus 4.6 and Sonnet 4.6.
> **Older models:** Use `thinking: {type: "enabled", budget_tokens: N}` (must be < `max_tokens`, min 1024).

```python
# Fable 5 / Opus 4.8 / 4.7 / 4.6: adaptive thinking (recommended)
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},  # display opt-in: default is omitted (empty thinking text) on Fable 5 / Mythos 5 / Opus 4.8 / 4.7
    output_config={"effort": "high"},  # low | medium | high | max
    messages=[{"role": "user", "content": "Solve this step by step..."}]
)

# Access thinking and response
for block in response.content:
    if block.type == "thinking":
        print(f"Thinking: {block.thinking}")
    elif block.type == "text":
        print(f"Response: {block.text}")
```

---

## Error Handling

```python
import anthropic

try:
    response = client.messages.create(...)
except anthropic.BadRequestError as e:
    print(f"Bad request: {e.message}")
except anthropic.AuthenticationError:
    print("Invalid API key")
except anthropic.PermissionDeniedError:
    print("API key lacks required permissions")
except anthropic.NotFoundError:
    print("Invalid model or endpoint")
except anthropic.RateLimitError as e:
    retry_after = int(e.response.headers.get("retry-after", "60"))
    print(f"Rate limited. Retry after {retry_after}s.")
except anthropic.APIStatusError as e:
    if e.status_code >= 500:
        print(f"Server error ({e.status_code}). Retry later.")
    else:
        print(f"API error: {e.message}")
except anthropic.APIConnectionError:
    print("Network error. Check internet connection.")
```

---

## Response Helpers

Every response object exposes `_request_id` (populated from the `request-id` header) — log it when reporting failures to Anthropic. Despite the underscore prefix, this property is public.

```python
message = client.messages.create(...)
print(message._request_id)       # req_018EeWyXxfu5pfWkrYcMdjWG
print(message.to_json())          # serialize the Pydantic model
print(message.to_dict())          # plain dict
```

To access raw headers or other response metadata, use `.with_raw_response`:

```python
raw = client.messages.with_raw_response.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
print(raw.headers.get("request-id"))
message = raw.parse()  # the Message object messages.create() would have returned
```

---

## Multi-Turn Conversations

The API is stateless — send the full conversation history each time.

```python
class ConversationManager:
    """Manage multi-turn conversations with the Claude API."""

    def __init__(self, client: anthropic.Anthropic, model: str, system: str = None):
        self.client = client
        self.model = model
        self.system = system
        self.messages = []

    def send(self, user_message: str, **kwargs) -> str:
        """Send a message and get a response."""
        self.messages.append({"role": "user", "content": user_message})

        response = self.client.messages.create(
            model=self.model,
            max_tokens=kwargs.get("max_tokens", 16000),
            system=self.system,
            messages=self.messages,
            **kwargs
        )

        assistant_message = next(
            (b.text for b in response.content if b.type == "text"), ""
        )
        self.messages.append({"role": "assistant", "content": assistant_message})

        return assistant_message

# Usage
conversation = ConversationManager(
    client=anthropic.Anthropic(),
    model="claude-opus-4-8",
    system="You are a helpful assistant."
)

response1 = conversation.send("My name is Alice.")
response2 = conversation.send("What's my name?")  # Claude remembers "Alice"
```

**Rules:**

- Consecutive same-role messages are allowed — the API combines them into a single turn
- First message must be `user`
- `role: "system"` messages are allowed mid-conversation on supporting models (no beta header needed) — see § Mid-conversation system messages above

---

### Compaction (long conversations)

> **Beta, Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, and Sonnet 4.6.** When conversations approach the 200K context window, compaction automatically summarizes earlier context server-side. The API returns a `compaction` block; you must pass it back on subsequent requests — append `response.content`, not just the text.

```python
import anthropic

client = anthropic.Anthropic()
messages = []

def chat(user_message: str) -> str:
    messages.append({"role": "user", "content": user_message})

    response = client.beta.messages.create(
        betas=["compact-2026-01-12"],
        model="claude-opus-4-8",
        max_tokens=16000,
        messages=messages,
        context_management={
            "edits": [{"type": "compact_20260112"}]
        }
    )

    # Append full content — compaction blocks must be preserved
    messages.append({"role": "assistant", "content": response.content})

    return next(block.text for block in response.content if block.type == "text")

# Compaction triggers automatically when context grows large
print(chat("Help me build a Python web scraper"))
print(chat("Add support for JavaScript-rendered pages"))
print(chat("Now add rate limiting and error handling"))
```

---

## Stop Reasons

The `stop_reason` field in the response indicates why the model stopped generating:

| Value | Meaning |
|-------|---------|
| `end_turn` | Claude finished its response naturally |
| `max_tokens` | Hit the `max_tokens` limit — increase it or use streaming |
| `stop_sequence` | Hit a custom stop sequence |
| `tool_use` | Claude wants to call a tool — execute it and continue |
| `pause_turn` | Model paused and can be resumed (agentic flows) |
| `refusal` | Claude refused for safety reasons — check `stop_details` |

### Structured Stop Details

When `stop_reason` is `"refusal"`, the response includes a `stop_details` object with structured information about the refusal:

```python
if response.stop_reason == "refusal" and response.stop_details:
    print(f"Category: {response.stop_details.category}")   # e.g. "cyber", "bio", "reasoning_extraction", "frontier_llm", or None — see docs for the full set
    print(f"Explanation: {response.stop_details.explanation}")
```

### Refusal Fallbacks (Claude Fable 5) — opt in by default

Fallbacks are **opt-in**: without them a refused request simply stops. Include the server-side `fallbacks` parameter in `claude-fable-5` code by default — on a policy decline the API re-runs the same request on the fallback model inside the same call. A decline before any output isn't billed (a mid-stream decline bills the streamed partial); the rescue bills at the fallback model's own rates, with cache repricing applied automatically.

```python
response = client.beta.messages.create(
    model="claude-fable-5",
    max_tokens=16000,
    betas=["server-side-fallback-2026-06-01"],
    fallbacks=[{"model": "claude-opus-4-8"}],
    messages=[{"role": "user", "content": "..."}],
)

# Switch points: one fallback block per model that ran and declined this turn
for block in response.content:
    if block.type == "fallback":
        print(f"{block.from_.model} declined; {block.to.model} continued")

# Served-by signal — covers sticky turns, which carry no fallback block.
# Pair with stop_reason: the fallback model can itself refuse.
fallback_ran = any(
    entry.type == "fallback_message" for entry in response.usage.iterations or []
)
if fallback_ran and response.stop_reason != "refusal":
    print(f"Served by {response.model}")
```

A `stop_reason: "refusal"` on the final response means the whole chain refused. The header must be exactly `server-side-fallback-2026-06-01`; the parameter is rejected on the Batches API and unavailable on Amazon Bedrock, Vertex AI, and Microsoft Foundry — register the client-side `BetaRefusalFallbackMiddleware` on the client there instead. Full semantics (sticky routing, billing, streaming, echoing fallback turns back): `shared/model-migration.md` → Migrating to Claude Fable 5 → `refusal` stop reason.

---

## Cost Optimization Strategies

### 1. Use Prompt Caching for Repeated Context

```python
# Automatic caching (simplest — caches the last cacheable block)
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    cache_control={"type": "ephemeral"},
    system=large_document_text,  # e.g., 50KB of context
    messages=[{"role": "user", "content": "Summarize the key points"}]
)

# First request: full cost
# Subsequent requests: ~90% cheaper for cached portion
```

### 2. Choose the Right Model

```python
# Default to Opus for most tasks
response = client.messages.create(
    model="claude-opus-4-8",  # $5.00/$25.00 per 1M tokens
    max_tokens=16000,
    messages=[{"role": "user", "content": "Explain quantum computing"}]
)

# Use Sonnet for high-volume production workloads
standard_response = client.messages.create(
    model="claude-sonnet-5",  # $3.00/$15.00 per 1M tokens
    max_tokens=16000,
    messages=[{"role": "user", "content": "Summarize this document"}]
)

# Use Haiku only for simple, speed-critical tasks
simple_response = client.messages.create(
    model="claude-haiku-4-5",  # $1.00/$5.00 per 1M tokens
    max_tokens=256,
    messages=[{"role": "user", "content": "Classify this as positive or negative"}]
)
```

### 3. Use Token Counting Before Requests

```python
count_response = client.messages.count_tokens(
    model="claude-opus-4-8",
    messages=messages,
    system=system
)

estimated_input_cost = count_response.input_tokens * 0.000005  # $5/1M tokens
print(f"Estimated input cost: ${estimated_input_cost:.4f}")
```

---

## Retry with Exponential Backoff

> **Note:** The Anthropic SDK automatically retries rate limit (429) and server errors (5xx) with exponential backoff. You can configure this with `max_retries` (default: 2). Only implement custom retry logic if you need behavior beyond what the SDK provides.

```python
import time
import random
import anthropic

def call_with_retry(
    client: anthropic.Anthropic,
    max_retries: int = 5,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
    **kwargs
):
    """Call the API with exponential backoff retry."""
    last_exception = None

    for attempt in range(max_retries):
        try:
            return client.messages.create(**kwargs)
        except anthropic.RateLimitError as e:
            last_exception = e
        except anthropic.APIStatusError as e:
            if e.status_code >= 500:
                last_exception = e
            else:
                raise  # Client errors (4xx except 429) should not be retried

        delay = min(base_delay * (2 ** attempt) + random.uniform(0, 1), max_delay)
        print(f"Retry {attempt + 1}/{max_retries} after {delay:.1f}s")
        time.sleep(delay)

    raise last_exception
```

---

## Bản dịch tiếng Việt

# Claude API — Python

## Cài đặt

```bash
pip install anthropic
```

## Khởi tạo Client

```python
import anthropic

# Mặc định — tự động lấy thông tin xác thực từ môi trường:
# ANTHROPIC_API_KEY, hoặc ANTHROPIC_AUTH_TOKEN, hoặc profile từ `ant auth login`.
# Ưu tiên dùng cách này khi phát triển local; không hardcode key.
client = anthropic.Anthropic()

# Chỉ định API key rõ ràng (chỉ dùng khi bắt buộc phải truyền một key cụ thể)
client = anthropic.Anthropic(api_key="your-api-key")

# Client bất đồng bộ (async)
async_client = anthropic.AsyncAnthropic()
```

---

## Cấu hình Client

### Ghi đè cấu hình cho từng request

Dùng `with_options()` để ghi đè cấu hình client cho một lệnh gọi duy nhất mà không làm thay đổi client gốc:

```python
client.with_options(timeout=5.0, max_retries=5).messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
```

### Timeout

Timeout mặc định cho request là 10 phút. Truyền một số float (giây) hoặc một `httpx.Timeout` để kiểm soát chi tiết hơn. Khi hết thời gian chờ, SDK sẽ raise `anthropic.APITimeoutError` (và tự động retry theo `max_retries`).

```python
import httpx

client = anthropic.Anthropic(timeout=20.0)
client = anthropic.Anthropic(
    timeout=httpx.Timeout(60.0, read=5.0, write=10.0, connect=2.0),
)
```

### Retry (thử lại)

SDK tự động retry các lỗi kết nối, 408, 409, 429 và ≥500 với cơ chế exponential backoff (mặc định 2 lần retry). Đặt `max_retries` trên client hoặc thông qua `with_options()`; `max_retries=0` sẽ tắt tính năng này.

### Hiệu năng async (aiohttp backend)

Với các workload async có độ đồng thời cao, hãy cài `anthropic[aiohttp]` và truyền `DefaultAioHttpClient` thay cho backend httpx mặc định:

```python
from anthropic import AsyncAnthropic, DefaultAioHttpClient

async with AsyncAnthropic(http_client=DefaultAioHttpClient()) as client:
    ...
```

### HTTP client tùy chỉnh (proxy, base URL)

Dùng `DefaultHttpxClient` / `DefaultAsyncHttpxClient` — không dùng `httpx.Client` thô — để giữ nguyên các timeout và giới hạn kết nối mặc định của SDK:

```python
from anthropic import Anthropic, DefaultHttpxClient

client = Anthropic(
    base_url="http://my.test.server.example.com:8083",  # hoặc biến môi trường ANTHROPIC_BASE_URL
    http_client=DefaultHttpxClient(proxy="http://my.test.proxy.example.com"),
)
```

### Logging

Đặt `ANTHROPIC_LOG=debug` (hoặc `info`) để bật ghi log của SDK thông qua module `logging` chuẩn.

---

## Gửi Message cơ bản

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    messages=[
        {"role": "user", "content": "What is the capital of France?"}
    ]
)
# response.content là một danh sách các đối tượng content block (TextBlock, ThinkingBlock,
# ToolUseBlock, ...). Kiểm tra .type trước khi truy cập .text.
for block in response.content:
    if block.type == "text":
        print(block.text)
```

---

## System Prompt

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    system="You are a helpful coding assistant. Always provide examples in Python.",
    messages=[{"role": "user", "content": "How do I read a JSON file?"}]
)
```

### System message giữa cuộc hội thoại (tùy theo model)

Đối với các chỉ dẫn của operator xuất hiện giữa cuộc hội thoại (chuyển chế độ, chèn trạng thái), hãy thêm `{"role": "system", ...}` vào `messages` thay vì sửa `system` ở cấp cao nhất — cách này giữ nguyên phần prefix đã được cache và mang theo quyền hạn của operator. Message này phải theo sau một message của `user` (hoặc một message `assistant` kết thúc bằng server-tool use), và phải là entry cuối cùng trong `messages` hoặc được theo sau bởi một lượt `assistant`; không thể là `messages[0]`. Các model không hỗ trợ sẽ trả về lỗi 400 (`role 'system' is not supported on this model`). Xem `shared/prompt-caching.md` để biết khi nào nên dùng cách này thay vì `system` ở cấp cao nhất.

```python
response = client.messages.create(
    model=MODEL_ID,  # phải hỗ trợ system message giữa cuộc hội thoại
    max_tokens=16000,
    system=[{"type": "text", "text": STABLE_SYSTEM, "cache_control": {"type": "ephemeral"}}],
    messages=history + [
        {"role": "user", "content": user_message},
        {"role": "system", "content": "Terse mode enabled — keep responses under 40 words."},
    ],
)  # Không cần beta header — dùng client.messages.create thông thường
```

---

## Vision (Hình ảnh)

### Base64

```python
import base64

with open("image.png", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {
                "type": "image",
                "source": {
                    "type": "base64",
                    "media_type": "image/png",
                    "data": image_data
                }
            },
            {"type": "text", "text": "What's in this image?"}
        ]
    }]
)
```

### URL

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {
                "type": "image",
                "source": {
                    "type": "url",
                    "url": "https://example.com/image.png"
                }
            },
            {"type": "text", "text": "Describe this image"}
        ]
    }]
)
```

---

## Prompt Caching (Cache Prompt)

Cache ngữ cảnh lớn để giảm chi phí (tiết kiệm tới 90%). **Caching hoạt động theo kiểu khớp tiền tố (prefix match)** — bất kỳ thay đổi byte nào ở bất cứ đâu trong phần tiền tố đều làm mất hiệu lực cache của toàn bộ phần phía sau. Để biết các mẫu bố trí (placement pattern), hướng dẫn kiến trúc (system prompt cố định, thứ tự tool xác định, nơi đặt nội dung dễ thay đổi), và checklist kiểm tra các nguyên nhân âm thầm làm mất hiệu lực cache, hãy đọc `shared/prompt-caching.md`.

### Caching tự động (Khuyến nghị)

Dùng `cache_control` ở cấp cao nhất để tự động cache block cuối cùng có thể cache được trong request — không cần đánh dấu từng content block riêng lẻ:

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    cache_control={"type": "ephemeral"},  # tự động cache block cuối cùng có thể cache được
    system="You are an expert on this large document...",
    messages=[{"role": "user", "content": "Summarize the key points"}]
)
```

### Kiểm soát Cache thủ công

Để kiểm soát chi tiết hơn, thêm `cache_control` vào các content block cụ thể:

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    system=[{
        "type": "text",
        "text": "You are an expert on this large document...",
        "cache_control": {"type": "ephemeral"}  # TTL mặc định là 5 phút
    }],
    messages=[{"role": "user", "content": "Summarize the key points"}]
)

# Với TTL (thời gian sống) tùy chỉnh
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    system=[{
        "type": "text",
        "text": "You are an expert on this large document...",
        "cache_control": {"type": "ephemeral", "ttl": "1h"}  # TTL 1 giờ
    }],
    messages=[{"role": "user", "content": "Summarize the key points"}]
)
```

### Kiểm tra Cache Hit

```python
print(response.usage.cache_creation_input_tokens)  # số token được ghi vào cache (chi phí ~1.25x)
print(response.usage.cache_read_input_tokens)      # số token được phục vụ từ cache (chi phí ~0.1x)
print(response.usage.input_tokens)                 # số token không được cache (chi phí đầy đủ)
```

Nếu `cache_read_input_tokens` bằng 0 qua nhiều request có cùng tiền tố giống hệt nhau, thì có một yếu tố âm thầm đang làm mất hiệu lực cache — chẳng hạn `datetime.now()` hoặc một UUID trong system prompt, `json.dumps()` không sắp xếp thứ tự, hoặc tập tool bị thay đổi. Xem `shared/prompt-caching.md` để có bảng kiểm tra đầy đủ.

---

## Extended Thinking (Suy luận mở rộng)

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, và Sonnet 4.6:** Sử dụng adaptive thinking (suy luận thích ứng). `budget_tokens` đã bị loại bỏ trên Fable 5, Opus 4.8, và 4.7 (trả về lỗi 400 nếu vẫn gửi); đã bị deprecated trên Opus 4.6 và Sonnet 4.6.
> **Các model cũ hơn:** Dùng `thinking: {type: "enabled", budget_tokens: N}` (phải nhỏ hơn `max_tokens`, tối thiểu 1024).

```python
# Fable 5 / Opus 4.8 / 4.7 / 4.6: adaptive thinking (khuyến nghị)
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},  # display là tùy chọn opt-in: mặc định sẽ bị bỏ qua (không có nội dung thinking) trên Fable 5 / Mythos 5 / Opus 4.8 / 4.7
    output_config={"effort": "high"},  # low | medium | high | max
    messages=[{"role": "user", "content": "Solve this step by step..."}]
)

# Truy cập phần thinking và phần response
for block in response.content:
    if block.type == "thinking":
        print(f"Thinking: {block.thinking}")
    elif block.type == "text":
        print(f"Response: {block.text}")
```

---

## Xử lý lỗi

```python
import anthropic

try:
    response = client.messages.create(...)
except anthropic.BadRequestError as e:
    print(f"Bad request: {e.message}")
except anthropic.AuthenticationError:
    print("Invalid API key")
except anthropic.PermissionDeniedError:
    print("API key lacks required permissions")
except anthropic.NotFoundError:
    print("Invalid model or endpoint")
except anthropic.RateLimitError as e:
    retry_after = int(e.response.headers.get("retry-after", "60"))
    print(f"Rate limited. Retry after {retry_after}s.")
except anthropic.APIStatusError as e:
    if e.status_code >= 500:
        print(f"Server error ({e.status_code}). Retry later.")
    else:
        print(f"API error: {e.message}")
except anthropic.APIConnectionError:
    print("Network error. Check internet connection.")
```

---

## Các hàm hỗ trợ Response

Mỗi đối tượng response đều có thuộc tính `_request_id` (được lấy từ header `request-id`) — hãy ghi log giá trị này khi báo lỗi cho Anthropic. Mặc dù có tiền tố gạch dưới, thuộc tính này vẫn là public.

```python
message = client.messages.create(...)
print(message._request_id)       # req_018EeWyXxfu5pfWkrYcMdjWG
print(message.to_json())          # serialize đối tượng Pydantic model
print(message.to_dict())          # dict thông thường
```

Để truy cập header thô hoặc các metadata khác của response, dùng `.with_raw_response`:

```python
raw = client.messages.with_raw_response.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
print(raw.headers.get("request-id"))
message = raw.parse()  # đối tượng Message mà messages.create() lẽ ra sẽ trả về
```

---

## Hội thoại nhiều lượt (Multi-Turn)

API không lưu trạng thái (stateless) — mỗi lần gọi phải gửi lại toàn bộ lịch sử hội thoại.

```python
class ConversationManager:
    """Manage multi-turn conversations with the Claude API."""

    def __init__(self, client: anthropic.Anthropic, model: str, system: str = None):
        self.client = client
        self.model = model
        self.system = system
        self.messages = []

    def send(self, user_message: str, **kwargs) -> str:
        """Send a message and get a response."""
        self.messages.append({"role": "user", "content": user_message})

        response = self.client.messages.create(
            model=self.model,
            max_tokens=kwargs.get("max_tokens", 16000),
            system=self.system,
            messages=self.messages,
            **kwargs
        )

        assistant_message = next(
            (b.text for b in response.content if b.type == "text"), ""
        )
        self.messages.append({"role": "assistant", "content": assistant_message})

        return assistant_message

# Cách dùng
conversation = ConversationManager(
    client=anthropic.Anthropic(),
    model="claude-opus-4-8",
    system="You are a helpful assistant."
)

response1 = conversation.send("My name is Alice.")
response2 = conversation.send("What's my name?")  # Claude nhớ tên "Alice"
```

**Quy tắc:**

- Các message liên tiếp cùng role được phép — API sẽ gộp chúng lại thành một lượt duy nhất
- Message đầu tiên phải là `user`
- Message với `role: "system"` được phép xuất hiện giữa cuộc hội thoại trên các model hỗ trợ (không cần beta header) — xem mục § System message giữa cuộc hội thoại ở trên

---

### Compaction (nén ngữ cảnh cho hội thoại dài)

> **Beta, Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, và Sonnet 4.6.** Khi cuộc hội thoại tiến gần đến giới hạn cửa sổ ngữ cảnh 200K, compaction sẽ tự động tóm tắt ngữ cảnh trước đó ở phía server. API trả về một block `compaction`; bạn phải gửi lại block này trong các request tiếp theo — hãy append toàn bộ `response.content`, không chỉ phần text.

```python
import anthropic

client = anthropic.Anthropic()
messages = []

def chat(user_message: str) -> str:
    messages.append({"role": "user", "content": user_message})

    response = client.beta.messages.create(
        betas=["compact-2026-01-12"],
        model="claude-opus-4-8",
        max_tokens=16000,
        messages=messages,
        context_management={
            "edits": [{"type": "compact_20260112"}]
        }
    )

    # Append toàn bộ content — các block compaction phải được giữ lại
    messages.append({"role": "assistant", "content": response.content})

    return next(block.text for block in response.content if block.type == "text")

# Compaction tự động kích hoạt khi ngữ cảnh trở nên lớn
print(chat("Help me build a Python web scraper"))
print(chat("Add support for JavaScript-rendered pages"))
print(chat("Now add rate limiting and error handling"))
```

---

## Stop Reason (Lý do dừng)

Trường `stop_reason` trong response cho biết lý do model dừng sinh nội dung:

| Giá trị | Ý nghĩa |
|-------|---------|
| `end_turn` | Claude hoàn thành phản hồi một cách tự nhiên |
| `max_tokens` | Đã đạt giới hạn `max_tokens` — hãy tăng giới hạn hoặc dùng streaming |
| `stop_sequence` | Đã gặp một stop sequence tùy chỉnh |
| `tool_use` | Claude muốn gọi một tool — hãy thực thi tool đó rồi tiếp tục |
| `pause_turn` | Model tạm dừng và có thể tiếp tục lại (các luồng agentic) |
| `refusal` | Claude từ chối vì lý do an toàn — kiểm tra `stop_details` |

### Thông tin chi tiết về Stop (Structured Stop Details)

Khi `stop_reason` là `"refusal"`, response sẽ bao gồm một đối tượng `stop_details` chứa thông tin có cấu trúc về việc từ chối:

```python
if response.stop_reason == "refusal" and response.stop_details:
    print(f"Category: {response.stop_details.category}")   # ví dụ: "cyber", "bio", "reasoning_extraction", "frontier_llm", hoặc None — xem tài liệu để biết đầy đủ các giá trị
    print(f"Explanation: {response.stop_details.explanation}")
```

### Refusal Fallback (Claude Fable 5) — mặc định nên bật (opt in)

Fallback là tính năng **opt-in**: nếu không bật, một request bị từ chối sẽ đơn giản là dừng lại. Mặc định hãy đưa tham số `fallbacks` phía server vào code dùng `claude-fable-5` — khi có một quyết định từ chối theo chính sách, API sẽ tự động chạy lại cùng request đó trên model fallback trong cùng một lệnh gọi. Một lượt từ chối trước khi có bất kỳ output nào thì không bị tính phí (một lượt từ chối giữa chừng khi đang stream sẽ tính phí phần đã stream); phần "cứu" (rescue) sẽ được tính phí theo đơn giá riêng của model fallback, kèm áp dụng lại giá cache tự động.

```python
response = client.beta.messages.create(
    model="claude-fable-5",
    max_tokens=16000,
    betas=["server-side-fallback-2026-06-01"],
    fallbacks=[{"model": "claude-opus-4-8"}],
    messages=[{"role": "user", "content": "..."}],
)

# Các điểm chuyển đổi: một block fallback cho mỗi model đã chạy và từ chối trong lượt này
for block in response.content:
    if block.type == "fallback":
        print(f"{block.from_.model} declined; {block.to.model} continued")

# Tín hiệu "served-by" — bao gồm cả các lượt sticky, vốn không mang block fallback.
# Kết hợp với stop_reason: bản thân model fallback cũng có thể từ chối.
fallback_ran = any(
    entry.type == "fallback_message" for entry in response.usage.iterations or []
)
if fallback_ran and response.stop_reason != "refusal":
    print(f"Served by {response.model}")
```

Nếu `stop_reason: "refusal"` xuất hiện ở response cuối cùng nghĩa là toàn bộ chuỗi fallback đều đã từ chối. Header phải chính xác là `server-side-fallback-2026-06-01`; tham số này bị từ chối trên Batches API và không khả dụng trên Amazon Bedrock, Vertex AI, và Microsoft Foundry — ở những nền tảng đó, hãy đăng ký `BetaRefusalFallbackMiddleware` phía client thay thế. Ngữ nghĩa đầy đủ (sticky routing, tính phí, streaming, cách phản hồi lại các lượt fallback): xem `shared/model-migration.md` → Migrating to Claude Fable 5 → mục `refusal` stop reason.

---

## Chiến lược tối ưu chi phí

### 1. Dùng Prompt Caching cho ngữ cảnh lặp lại

```python
# Caching tự động (đơn giản nhất — cache block cuối cùng có thể cache được)
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    cache_control={"type": "ephemeral"},
    system=large_document_text,  # ví dụ: 50KB ngữ cảnh
    messages=[{"role": "user", "content": "Summarize the key points"}]
)

# Request đầu tiên: chi phí đầy đủ
# Các request sau: rẻ hơn ~90% cho phần được cache
```

### 2. Chọn đúng Model

```python
# Mặc định dùng Opus cho hầu hết các tác vụ
response = client.messages.create(
    model="claude-opus-4-8",  # $5.00/$25.00 trên 1 triệu token
    max_tokens=16000,
    messages=[{"role": "user", "content": "Explain quantum computing"}]
)

# Dùng Sonnet cho các workload production có khối lượng lớn
standard_response = client.messages.create(
    model="claude-sonnet-5",  # $3.00/$15.00 trên 1 triệu token
    max_tokens=16000,
    messages=[{"role": "user", "content": "Summarize this document"}]
)

# Chỉ dùng Haiku cho các tác vụ đơn giản, cần tốc độ cao
simple_response = client.messages.create(
    model="claude-haiku-4-5",  # $1.00/$5.00 trên 1 triệu token
    max_tokens=256,
    messages=[{"role": "user", "content": "Classify this as positive or negative"}]
)
```

### 3. Đếm token trước khi gửi request

```python
count_response = client.messages.count_tokens(
    model="claude-opus-4-8",
    messages=messages,
    system=system
)

estimated_input_cost = count_response.input_tokens * 0.000005  # $5/1 triệu token
print(f"Estimated input cost: ${estimated_input_cost:.4f}")
```

---

## Retry với Exponential Backoff

> **Lưu ý:** SDK của Anthropic đã tự động retry lỗi rate limit (429) và lỗi server (5xx) với cơ chế exponential backoff. Bạn có thể cấu hình việc này bằng `max_retries` (mặc định: 2). Chỉ nên tự triển khai logic retry riêng nếu bạn cần hành vi vượt ra ngoài những gì SDK đã cung cấp.

```python
import time
import random
import anthropic

def call_with_retry(
    client: anthropic.Anthropic,
    max_retries: int = 5,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
    **kwargs
):
    """Call the API with exponential backoff retry."""
    last_exception = None

    for attempt in range(max_retries):
        try:
            return client.messages.create(**kwargs)
        except anthropic.RateLimitError as e:
            last_exception = e
        except anthropic.APIStatusError as e:
            if e.status_code >= 500:
                last_exception = e
            else:
                raise  # Lỗi phía client (4xx trừ 429) không nên được retry

        delay = min(base_delay * (2 ** attempt) + random.uniform(0, 1), max_delay)
        print(f"Retry {attempt + 1}/{max_retries} after {delay:.1f}s")
        time.sleep(delay)

    raise last_exception
```
