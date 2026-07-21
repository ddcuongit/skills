# Token Counting

Use the `count_tokens` endpoint (`POST /v1/messages/count_tokens`) for accurate
token counts against Claude models. Token counts are **model-specific** — pass
the same model ID you'll use for inference.

**Do not use `tiktoken`.** It's OpenAI's tokenizer. It undercounts Claude
tokens by ~15–20% on typical text, and by much more on code or non-English
input. Any estimate from `tiktoken`, `gpt-tokenizer`, or similar is wrong for
Claude.

## Count a file or string

```python
from anthropic import Anthropic

client = Anthropic()
resp = client.messages.count_tokens(
    model="claude-opus-4-8",
    messages=[{"role": "user", "content": open("CLAUDE.md").read()}],
)
print(resp.input_tokens)
```

TypeScript: `await client.messages.countTokens({model, messages})` →
`.input_tokens`. See `{lang}/claude-api/README.md` for other SDKs.

## CLI

```sh
ant messages count-tokens --model claude-opus-4-8 \
  --message '{role: user, content: "@./CLAUDE.md"}' \
  --transform input_tokens -r
```

## Diffing a file across two versions

The endpoint is stateless — count each version separately and subtract:

```python
from anthropic import Anthropic
import subprocess

client = Anthropic()
def count(text: str) -> int:
    return client.messages.count_tokens(
        model="claude-opus-4-8",
        messages=[{"role": "user", "content": text}],
    ).input_tokens

before = subprocess.check_output(["git", "show", "HEAD:CLAUDE.md"], text=True)
after = open("CLAUDE.md").read()
print(count(after) - count(before))
```

Full docs: see the Token Counting entry in `shared/live-sources.md`.

---

## Bản dịch tiếng Việt

# Đếm Token

Dùng endpoint `count_tokens` (`POST /v1/messages/count_tokens`) để đếm chính xác
số lượng token đối với các model Claude. Số lượng token là **theo từng model** —
hãy truyền đúng model ID mà bạn sẽ dùng để inference.

**Không dùng `tiktoken`.** Đây là tokenizer của OpenAI. Nó đếm thiếu token của
Claude khoảng ~15–20% với văn bản thông thường, và sai lệch nhiều hơn nữa với
code hoặc văn bản không phải tiếng Anh. Bất kỳ ước tính nào từ `tiktoken`,
`gpt-tokenizer`, hoặc công cụ tương tự đều không chính xác đối với Claude.

## Đếm token của một file hoặc chuỗi

```python
from anthropic import Anthropic

client = Anthropic()
resp = client.messages.count_tokens(
    model="claude-opus-4-8",
    messages=[{"role": "user", "content": open("CLAUDE.md").read()}],
)
print(resp.input_tokens)
```

TypeScript: `await client.messages.countTokens({model, messages})` →
`.input_tokens`. Xem `{lang}/claude-api/README.md` để biết các SDK khác.

## CLI

```sh
ant messages count-tokens --model claude-opus-4-8 \
  --message '{role: user, content: "@./CLAUDE.md"}' \
  --transform input_tokens -r
```

## So sánh (diff) một file giữa hai phiên bản

Endpoint này là stateless (không lưu trạng thái) — hãy đếm riêng từng phiên bản
rồi lấy hiệu số:

```python
from anthropic import Anthropic
import subprocess

client = Anthropic()
def count(text: str) -> int:
    return client.messages.count_tokens(
        model="claude-opus-4-8",
        messages=[{"role": "user", "content": text}],
    ).input_tokens

before = subprocess.check_output(["git", "show", "HEAD:CLAUDE.md"], text=True)
after = open("CLAUDE.md").read()
print(count(after) - count(before))
```

Tài liệu đầy đủ: xem mục Token Counting trong `shared/live-sources.md`.
