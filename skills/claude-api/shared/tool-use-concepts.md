# Tool Use Concepts

This file covers the conceptual foundations of tool use with the Claude API. For language-specific code examples, see the `python/`, `typescript/`, or other language folders. For decision heuristics on which tools to expose, how to manage context in long-running agents, and caching strategy, see `agent-design.md`.

## User-Defined Tools

### Tool Definition Structure

> **Note:** When using the Tool Runner (beta), tool schemas are generated automatically from your function signatures (Python), Zod schemas (TypeScript), annotated classes (Java), `jsonschema` struct tags (Go), or `BaseTool` subclasses (Ruby). The raw JSON schema format below is for the manual approach — including PHP's `BetaRunnableTool`, which wraps a run closure around a hand-written schema — or SDKs without tool runner support.

Each tool requires a name, description, and JSON Schema for its inputs:

```json
{
  "name": "get_weather",
  "description": "Get current weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "City and state, e.g., San Francisco, CA"
      },
      "unit": {
        "type": "string",
        "enum": ["celsius", "fahrenheit"],
        "description": "Temperature unit"
      }
    },
    "required": ["location"]
  }
}
```

**Best practices for tool definitions:**

- Use clear, descriptive names (e.g., `get_weather`, `search_database`, `send_email`)
- Write detailed descriptions — Claude uses these to decide when to use the tool. Be **prescriptive about *when* to call it**, not just what it does (e.g. "Call this when the user asks about current prices or recent events"). On recent Opus models, which reach for tools more conservatively, trigger conditions in the description give measurable lift in should-call rate.
- Include descriptions for each property
- Use `enum` for parameters with a fixed set of values
- Mark truly required parameters in `required`; make others optional with defaults

---

### Tool Choice Options

Control when Claude uses tools:

| Value                             | Behavior                                      |
| --------------------------------- | --------------------------------------------- |
| `{"type": "auto"}`                | Claude decides whether to use tools (default) |
| `{"type": "any"}`                 | Claude must use at least one tool             |
| `{"type": "tool", "name": "..."}` | Claude must use the specified tool            |
| `{"type": "none"}`                | Claude cannot use tools                       |

Any `tool_choice` value can also include `"disable_parallel_tool_use": true` to force Claude to use at most one tool per response. By default, Claude may request multiple tool calls in a single response.

---

### Tool Runner vs Manual Loop

**Tool Runner (Recommended):** The SDK's tool runner handles the agentic loop automatically — it calls the API, detects tool use requests, executes your tool functions, feeds results back to Claude, and repeats until Claude stops calling tools. Available in Python, TypeScript, Java, Go, Ruby, and PHP SDKs (beta). The Python SDK also provides MCP conversion helpers (`anthropic.lib.tools.mcp`) to convert MCP tools, prompts, and resources for use with the tool runner — see `python/claude-api/tool-use.md` for details.

**Manual Agentic Loop:** Use when you need fine-grained control over the loop (e.g., custom logging, conditional tool execution, human-in-the-loop approval). Loop until `stop_reason == "end_turn"`, always append the full `response.content` to preserve tool_use blocks, and ensure each `tool_result` includes the matching `tool_use_id`.

**Stop reasons for server-side tools:** When using server-side tools (code execution, web search, etc.), the API runs a server-side sampling loop. If this loop reaches its default limit of 10 iterations, the response will have `stop_reason: "pause_turn"`. To continue, re-send the user message and assistant response and make another API request — the server will resume where it left off. Do NOT add an extra user message like "Continue." — the API detects the trailing `server_tool_use` block and knows to resume automatically.

```python
# Handle pause_turn in your agentic loop
if response.stop_reason == "pause_turn":
    messages = [
        {"role": "user", "content": user_query},
        {"role": "assistant", "content": response.content},
    ]
    # Make another API request — server resumes automatically
    response = client.messages.create(
        model="claude-opus-4-8", messages=messages, tools=tools
    )
```

Set a `max_continuations` limit (e.g., 5) to prevent infinite loops. For the full guide, see: `https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons`

> **Security:** The tool runner executes your tool functions automatically whenever Claude requests them. For tools with side effects (sending emails, modifying databases, financial transactions), validate inputs within your tool functions and consider requiring confirmation for destructive operations. Use the manual agentic loop if you need human-in-the-loop approval before each tool execution.

---

### Handling Tool Results

When Claude uses a tool, the response contains a `tool_use` block. You must:

1. Execute the tool with the provided input
2. Send the result back in a `tool_result` message
3. Continue the conversation

**Error handling in tool results:** When a tool execution fails, set `"is_error": true` and provide an informative error message. Claude will typically acknowledge the error and either try a different approach or ask for clarification.

**Multiple tool calls:** Claude can request multiple tools in a single response. Handle them all before continuing — send all results back in a single `user` message.

---

## Server-Side Tools: Code Execution

The code execution tool lets Claude run code in a secure, sandboxed container. Unlike user-defined tools, server-side tools run on Anthropic's infrastructure — you don't execute anything client-side. Just include the tool definition and Claude handles the rest.

### Key Facts

- Runs in an isolated container (1 CPU, 5 GiB RAM, 5 GiB disk)
- No internet access (fully sandboxed)
- Python 3.11 with data science libraries pre-installed
- Containers persist for 30 days and can be reused across requests
- Free when used with web search/web fetch tools; otherwise $0.05/hour after 1,550 free hours/month per organization

### Tool Definition

The tool requires no schema — just declare it in the `tools` array:

```json
{
  "type": "code_execution_20260120",
  "name": "code_execution"
}
```

Claude automatically gains access to `bash_code_execution` (run shell commands) and `text_editor_code_execution` (create/view/edit files).

### Pre-installed Python Libraries

- **Data science**: pandas, numpy, scipy, scikit-learn, statsmodels
- **Visualization**: matplotlib, seaborn
- **File processing**: openpyxl, xlsxwriter, pillow, pypdf, pdfplumber, python-docx, python-pptx
- **Math**: sympy, mpmath
- **Utilities**: tqdm, python-dateutil, pytz, sqlite3

Additional packages can be installed at runtime via `pip install`.

### Supported File Types for Upload

| Type   | Extensions                         |
| ------ | ---------------------------------- |
| Data   | CSV, Excel (.xlsx/.xls), JSON, XML |
| Images | JPEG, PNG, GIF, WebP               |
| Text   | .txt, .md, .py, .js, etc.          |

### Container Reuse

Reuse containers across requests to maintain state (files, installed packages, variables). Extract the `container_id` from the first response and pass it to subsequent requests.

### Response Structure

The response contains interleaved text and tool result blocks:

- `text` — Claude's explanation
- `server_tool_use` — What Claude is doing
- `bash_code_execution_tool_result` — Code execution output (check `return_code` for success/failure)
- `text_editor_code_execution_tool_result` — File operation results

> **Security:** Always sanitize filenames with `os.path.basename()` / `path.basename()` before writing downloaded files to disk to prevent path traversal attacks. Write files to a dedicated output directory.

---

## Server-Side Tools: Web Search and Web Fetch

Web search and web fetch let Claude search the web and retrieve page content. They run server-side — just include the tool definitions and Claude handles queries, fetching, and result processing automatically.

### Tool Definitions

```json
[
  { "type": "web_search_20260209", "name": "web_search" },
  { "type": "web_fetch_20260209", "name": "web_fetch" }
]
```

### Dynamic Filtering (Fable 5 / Opus 4.8 / Opus 4.7 / Opus 4.6 / Sonnet 4.6)

The `web_search_20260209` and `web_fetch_20260209` versions support **dynamic filtering** — Claude writes and executes code to filter search results before they reach the context window, improving accuracy and token efficiency. Dynamic filtering is built into these tool versions and activates automatically; you do not need to separately declare the `code_execution` tool or pass any beta header.

```json
{
  "tools": [
    { "type": "web_search_20260209", "name": "web_search" },
    { "type": "web_fetch_20260209", "name": "web_fetch" }
  ]
}
```

Without dynamic filtering, the previous `web_search_20250305` version is also available.

> **Note:** Only include the standalone `code_execution` tool when your application needs code execution for its own purposes (data analysis, file processing, visualization) independent of web search. Including it alongside `_20260209` web tools creates a second execution environment that can confuse the model.

---

## Server-Side Tools: Programmatic Tool Calling

With standard tool use, each tool call is a round trip: Claude calls, the result enters Claude's context, Claude reasons, then calls the next tool. Chained calls accumulate latency and tokens — most of that intermediate data is never needed again.

Programmatic tool calling lets Claude compose those calls into a script. The script runs in the code execution container; when it invokes a tool, the container pauses, the call executes, and the result returns to the running code (not to Claude's context). The script processes it with normal control flow. Only the final output returns to Claude. Use it when chaining many tool calls or when intermediate results are large and should be filtered before reaching the context window.

For full documentation, use WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling`

---

## Server-Side Tools: Tool Search

The tool search tool lets Claude dynamically discover tools from large libraries without loading all definitions into the context window. Use it when you have many tools but only a few are relevant to any given request. Discovered tool schemas are appended to the request, not swapped in — this preserves the prompt cache (see `agent-design.md` §Caching for Agents).

For full documentation, use WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool`

---

## Agent Skills (Messages API)

Agent Skills package task-specific instructions and files that Claude loads when relevant (e.g., the Anthropic pre-built `pptx`, `xlsx`, `pdf`, `docx` skills). On the **Messages API**, skills are enabled via the `container` parameter alongside the code-execution tool — this is **not** the Managed Agents surface and does **not** use `client.beta.agents` / `sessions` / `environments`. Availability: see `shared/platform-availability.md`.

Required on each request:

1. `client.beta.messages.create(...)` with **both** beta flags: `code-execution-2025-08-25` **and** `skills-2025-10-02`.
2. `container={"skills": [{"type": "anthropic", "skill_id": "<id>", "version": "latest"}]}` — the skills list selects which skills are available inside the execution container.
3. `tools=[{"type": "code_execution_20260521", "name": "code_execution"}]` — skills execute via code execution in the container.

```python
response = client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=16000,
    betas=["code-execution-2025-08-25", "skills-2025-10-02"],
    container={"skills": [{"type": "anthropic", "skill_id": "pptx", "version": "latest"}]},
    tools=[{"type": "code_execution_20260521", "name": "code_execution"}],
    messages=[{"role": "user", "content": "Create a 3-slide presentation on X"}],
)
```

Generated files (`.pptx`, `.xlsx`, …) are written inside the container; the response carries a file ID for each. Download by passing that ID to the Files API (`client.beta.files.download(file_id)` / `GET /v1/files/{id}/content` with `anthropic-beta: files-api-2025-04-14`).

List available skills via `GET /v1/skills` (requires `anthropic-beta: skills-2025-10-02`).

---

## MCP Connector (Beta)

The MCP connector lets Claude call tools hosted on a remote MCP server directly from the Messages API — Anthropic makes the MCP connection server-side. Requires beta flag `mcp-client-2025-11-20` on `client.beta.messages.create(...)`. Availability: see `shared/platform-availability.md`.

**Two parameters are required together:**

- `mcp_servers` — array of server connection definitions: `[{"type": "url", "url": "<server URL>", "name": "<server-name>", "authorization_token": "<optional>"}]`
- `tools` — must include an `mcp_toolset` entry that references the server by name: `[{"type": "mcp_toolset", "mcp_server_name": "<server-name>"}]`

The `mcp_server_name` in the toolset must match a `name` in `mcp_servers`. Omitting the `mcp_toolset` entry is rejected as a validation error — every server in `mcp_servers` must be referenced by exactly one toolset.

```python
client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=1024,
    betas=["mcp-client-2025-11-20"],
    mcp_servers=[{"type": "url", "url": "https://example/sse", "name": "example-mcp"}],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "example-mcp"}],
    messages=[...],
)
```

Go uses the typed constant `anthropic.AnthropicBetaMCPClient2025_11_20`; the older `…2025_04_04` constant is deprecated.

Optional toolset fields: `default_config` (defaults for all tools, e.g. `{"enabled": false}` for allowlist mode) and `configs` (per-tool overrides keyed by tool name).

---

## Tool Use Examples

You can provide sample tool calls directly in your tool definitions to demonstrate usage patterns and reduce parameter errors. This helps Claude understand how to correctly format tool inputs, especially for tools with complex schemas.

For full documentation, use WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use`

---

## Client-Side Tools: Computer Use

Computer use lets Claude interact with a desktop environment (screenshots, mouse, keyboard). It is a client-side tool — your application provides the environment and executes the actions Claude requests; Anthropic processes the screenshots and action requests in real time but does not host the environment or retain the data.

For full documentation, use WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/computer-use/overview`

---

## Context Editing

Context editing clears stale tool results and thinking blocks from the transcript as a long-running agent accumulates turns. Unlike compaction (which summarizes), context editing prunes — the cleared content is removed, not replaced. Use it when old tool outputs are no longer relevant and you want to keep the transcript lean without losing the conversation structure.

**Beta.** Use `client.beta.messages.*` with beta `context-management-2025-06-27`. Configure via `context_management.edits` with a strategy type of `clear_tool_uses_20250919` (clear old tool results; optional `clear_tool_inputs: true` also clears the tool_use params) or `clear_thinking_20251015` (clear thinking blocks). These are **not** the compaction types — `compact_20260112` with beta `compact-2026-01-12` is the separate compaction feature.

For full documentation, use WebFetch:

- URL: `https://platform.claude.com/docs/en/build-with-claude/context-editing`

---

## Server-Side Tools: Advisor (Beta)

The advisor tool pairs a faster, lower-cost **executor** model (the top-level `model` on the request) with a higher-intelligence **advisor** model (the `model` field inside the tool definition) that provides strategic guidance mid-generation. The executor does most of the token generation; the advisor is consulted for planning. Availability: see `shared/platform-availability.md`.

### Tool Definition

```json
{
  "type": "advisor_20260301",
  "name": "advisor",
  "model": "claude-opus-4-8"
}
```

**The advisor model must be at least as capable as the executor.** An invalid pairing returns `400 invalid_request_error`. Valid pairs:

| Executor (request `model`) | Valid advisor (tool `model`) |
|---|---|
| `claude-haiku-4-5` / `claude-sonnet-4-6` / `claude-sonnet-5` / `claude-opus-4-6` / `claude-opus-4-7` | `claude-opus-4-8` or `claude-opus-4-7` |
| `claude-opus-4-8` | `claude-opus-4-8` only |

Call via `client.beta.messages.create(...)` with `betas=["advisor-tool-2026-03-01"]` (or the `anthropic-beta: advisor-tool-2026-03-01` header). In multi-turn conversations, append the full `response.content` — including any `advisor_tool_result` blocks — back to `messages` on the next turn. If you remove the advisor tool from `tools` on a later turn while the history still contains `advisor_tool_result` blocks, the API returns a 400.

---

## Client-Side Tools: Memory

The memory tool enables Claude to store and retrieve information across conversations through a memory file directory. Claude can create, read, update, and delete files that persist between sessions.

### Key Facts

- Client-side tool — you control storage via your implementation
- Supports commands: `view`, `create`, `str_replace`, `insert`, `delete`, `rename`
- Operates on files in a `/memories` directory
- The Python, TypeScript, and Java SDKs provide helper classes/functions for implementing the memory backend

> **Security:** Never store API keys, passwords, tokens, or other secrets in memory files. Be cautious with personally identifiable information (PII) — check data privacy regulations (GDPR, CCPA) before persisting user data. The reference implementations have no built-in access control; in multi-user systems, implement per-user memory directories and authentication in your tool handlers.

For full implementation examples, use WebFetch:

- Docs: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool.md`

---

## Client-Side Tools: Bash and Text Editor

The bash and text editor tools are **Anthropic-defined, schema-less** tools. Declare them by `type` and `name` only — the input schema is built into the model and cannot be modified. **Do not pass an `input_schema`**, and do not define a custom tool that happens to be named `"bash"` — that creates a user-defined tool without the built-in behavior.

Both are **client-executed**: Claude returns a `tool_use` block, your code performs the action locally, and you send back a `tool_result`. The API is stateless; your application maintains the shell session or filesystem between turns.

### Bash tool declaration

```json
{"type": "bash_20250124", "name": "bash"}
```

| Language | Declaration |
|---|---|
| Python / TypeScript / Ruby / cURL | plain object `{"type": "bash_20250124", "name": "bash"}` |
| Go | `anthropic.ToolUnionParam{OfBashTool20250124: &anthropic.ToolBash20250124Param{}}` |
| Java | `.addTool(ToolBash20250124.builder().build())` from `com.anthropic.models.messages` |
| C# | `Tools = [new ToolBash20250124()]` from `Anthropic.Models.Messages` |
| PHP | `tools: [new \Anthropic\Messages\ToolBash20250124()]` |

Claude's `tool_use.input` contains either `{"command": "<string>"}` or `{"restart": true}`. Check for `restart` first (reset the session, return a confirmation string); otherwise run `command` and return combined stdout + stderr.

> **Security — commands are untrusted model output.** Run in an isolated environment (container, VM, or restricted user); apply an **allowlist** of permitted executables and reject shell operators (`&&`, `|`, `;`, `` ` ``, `$()`); set timeouts and resource limits; log every command. A blocklist is not sufficient.

### Text editor tool declaration

```json
{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}
```

Optional field: `max_characters` to cap `view` output. Java exposes a typed `ToolTextEditor20250728` builder (`com.anthropic.models.messages`); other statically-typed SDKs follow the same naming pattern — see the Anthropic-Defined Tools section in `{lang}/claude-api/tool-use.md` for the exact class.

> **Security — `path` is untrusted model output. Confine every file operation to a fixed project root.** Before executing any command, resolve the model-supplied `path` to its canonical form and verify it remains within your project root; reject the request if it escapes (`..`, symlinks, absolute paths outside the root, URL-encoded traversal like `%2e%2e%2f`). Use your language's built-in path utilities (e.g., Python `pathlib.Path.resolve()` then check `.is_relative_to(root)`). Never call `open()` / `writeFile` / `unlink` directly on the raw `path` value.

`tool_use.input.command` is one of:

| `command` | Other inputs | Action |
|---|---|---|
| `view` | `path`, optional `view_range` | Return file contents or directory listing |
| `create` | `path`, `file_text` | Create/overwrite file with `file_text`. Create a backup if the file already exists. |
| `str_replace` | `path`, `old_str`, `new_str` | Replace exactly one occurrence; error if 0 or >1 matches |
| `insert` | `path`, `insert_line`, `insert_text` | Insert `insert_text` after line `insert_line` (0 = beginning of file) |

For both tools, on error return `{"type": "tool_result", "tool_use_id": "…", "content": "<error text>", "is_error": true}` so Claude can recover.

---

## Structured Outputs

Structured outputs constrain Claude's responses to follow a specific JSON schema, guaranteeing valid, parseable output. This is not a separate tool — it enhances the Messages API response format and/or tool parameter validation.

Two features are available:

- **JSON outputs** (`output_config.format`): Control Claude's response format
- **Strict tool use** (`strict: true`): Guarantee valid tool parameter schemas

**Supported models:** Claude Fable 5, Claude Opus 4.8, Claude Sonnet 5, and Claude Haiku 4.5. Legacy models (Claude Opus 4.5, Claude Opus 4.1) also support structured outputs.

> **Recommended:** Use `client.messages.parse()` which automatically validates responses against your schema. When using `messages.create()` directly, use `output_config: {format: {...}}`. The `output_format` convenience parameter is also accepted by some SDK methods (e.g., `.parse()`), but `output_config.format` is the canonical API-level parameter.

### JSON Schema Limitations

**Supported:**

- Basic types: object, array, string, integer, number, boolean, null
- `enum`, `const`, `anyOf`, `allOf`, `$ref`/`$def`
- String formats: `date-time`, `time`, `date`, `duration`, `email`, `hostname`, `uri`, `ipv4`, `ipv6`, `uuid`
- `additionalProperties: false` (required for all objects)

**Not supported:**

- Recursive schemas
- Numerical constraints (`minimum`, `maximum`, `multipleOf`)
- String constraints (`minLength`, `maxLength`)
- Complex array constraints
- `additionalProperties` set to anything other than `false`

The Python and TypeScript SDKs automatically handle unsupported constraints by removing them from the schema sent to the API and validating them client-side.

### Important Notes

- **First request latency**: New schemas incur a one-time compilation cost. Subsequent requests with the same schema use a 24-hour cache.
- **Refusals**: If Claude refuses for safety reasons (`stop_reason: "refusal"`), the output may not match your schema.
- **Token limits**: If `stop_reason: "max_tokens"`, output may be incomplete. Increase `max_tokens`.
- **Incompatible with**: Citations (returns 400 error), message prefilling.
- **Works with**: Batches API, streaming, token counting, extended thinking.

---

## Tips for Effective Tool Use

1. **Provide detailed descriptions**: Claude relies heavily on descriptions to understand when and how to use tools
2. **Use specific tool names**: `get_current_weather` is better than `weather`
3. **Validate inputs**: Always validate tool inputs before execution
4. **Handle errors gracefully**: Return informative error messages so Claude can adapt
5. **Limit tool count**: Too many tools can confuse the model — keep the set focused
6. **Test tool interactions**: Verify Claude uses tools correctly in various scenarios

For detailed tool use documentation, use WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview`

---

## Bản dịch tiếng Việt

# Khái niệm Tool Use

File này trình bày các khái niệm nền tảng về tool use với Claude API. Để xem ví dụ code theo từng ngôn ngữ cụ thể, xem các thư mục `python/`, `typescript/`, hoặc các ngôn ngữ khác. Để biết các nguyên tắc quyết định nên expose tool nào, cách quản lý context trong các agent chạy dài hạn, và chiến lược caching, xem `agent-design.md`.

## Tool do người dùng định nghĩa (User-Defined Tools)

### Cấu trúc định nghĩa Tool

> **Lưu ý:** Khi sử dụng Tool Runner (beta), tool schema được tự động sinh ra từ function signature của bạn (Python), Zod schema (TypeScript), annotated class (Java), `jsonschema` struct tag (Go), hoặc `BaseTool` subclass (Ruby). Định dạng JSON schema thô bên dưới dành cho cách tiếp cận thủ công — bao gồm cả `BetaRunnableTool` của PHP, vốn bọc một run closure quanh một schema viết tay — hoặc cho các SDK không hỗ trợ tool runner.

Mỗi tool cần có tên (name), mô tả (description), và JSON Schema cho input của nó:

```json
{
  "name": "get_weather",
  "description": "Get current weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "City and state, e.g., San Francisco, CA"
      },
      "unit": {
        "type": "string",
        "enum": ["celsius", "fahrenheit"],
        "description": "Temperature unit"
      }
    },
    "required": ["location"]
  }
}
```

**Các thực hành tốt nhất khi định nghĩa tool:**

- Sử dụng tên rõ ràng, mô tả cụ thể (ví dụ: `get_weather`, `search_database`, `send_email`)
- Viết mô tả chi tiết — Claude dựa vào những mô tả này để quyết định khi nào dùng tool. Hãy **mang tính chỉ dẫn về *thời điểm* gọi tool**, không chỉ mô tả tool làm gì (ví dụ: "Call this when the user asks about current prices or recent events"). Trên các model Opus gần đây, vốn thận trọng hơn khi quyết định dùng tool, các điều kiện kích hoạt (trigger conditions) trong mô tả mang lại mức cải thiện đáng kể về tỷ lệ gọi tool đúng lúc.
- Bao gồm mô tả cho từng property
- Sử dụng `enum` cho các tham số có tập giá trị cố định
- Đánh dấu các tham số thực sự bắt buộc trong `required`; các tham số khác nên có giá trị mặc định (optional)

---

### Các tùy chọn Tool Choice

Kiểm soát thời điểm Claude sử dụng tool:

| Giá trị                           | Hành vi                                       |
| --------------------------------- | --------------------------------------------- |
| `{"type": "auto"}`                | Claude tự quyết định có dùng tool hay không (mặc định) |
| `{"type": "any"}`                 | Claude bắt buộc phải dùng ít nhất một tool     |
| `{"type": "tool", "name": "..."}` | Claude bắt buộc phải dùng tool được chỉ định   |
| `{"type": "none"}`                | Claude không được dùng tool                    |

Bất kỳ giá trị `tool_choice` nào cũng có thể kèm thêm `"disable_parallel_tool_use": true` để ép Claude chỉ dùng tối đa một tool cho mỗi response. Theo mặc định, Claude có thể yêu cầu gọi nhiều tool trong cùng một response.

---

### Tool Runner so với Manual Loop

**Tool Runner (Khuyến nghị):** Tool runner của SDK tự động xử lý agentic loop — nó gọi API, phát hiện các yêu cầu tool use, thực thi các hàm tool của bạn, đưa kết quả trở lại cho Claude, và lặp lại cho đến khi Claude ngừng gọi tool. Có sẵn trong các SDK Python, TypeScript, Java, Go, Ruby, và PHP (beta). Python SDK còn cung cấp các hàm hỗ trợ chuyển đổi MCP (`anthropic.lib.tools.mcp`) để chuyển đổi MCP tool, prompt, và resource sang dùng với tool runner — xem `python/claude-api/tool-use.md` để biết chi tiết.

**Manual Agentic Loop:** Sử dụng khi bạn cần kiểm soát chi tiết vòng lặp (ví dụ: logging tùy chỉnh, thực thi tool có điều kiện, phê duyệt human-in-the-loop). Lặp cho đến khi `stop_reason == "end_turn"`, luôn append toàn bộ `response.content` để giữ lại các tool_use block, và đảm bảo mỗi `tool_result` có kèm `tool_use_id` tương ứng.

**Stop reason cho các server-side tool:** Khi dùng server-side tool (code execution, web search, v.v.), API chạy một sampling loop phía server. Nếu vòng lặp này đạt giới hạn mặc định là 10 lần lặp, response sẽ có `stop_reason: "pause_turn"`. Để tiếp tục, gửi lại user message và assistant response rồi thực hiện thêm một request API — server sẽ tiếp tục từ điểm dừng. KHÔNG thêm một user message kiểu "Continue." — API tự phát hiện `server_tool_use` block ở cuối và biết cách tự động tiếp tục.

```python
# Handle pause_turn in your agentic loop
if response.stop_reason == "pause_turn":
    messages = [
        {"role": "user", "content": user_query},
        {"role": "assistant", "content": response.content},
    ]
    # Make another API request — server resumes automatically
    response = client.messages.create(
        model="claude-opus-4-8", messages=messages, tools=tools
    )
```

Đặt giới hạn `max_continuations` (ví dụ: 5) để tránh vòng lặp vô hạn. Xem hướng dẫn đầy đủ tại: `https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons`

> **Bảo mật:** Tool runner tự động thực thi các hàm tool của bạn bất cứ khi nào Claude yêu cầu. Đối với các tool có tác dụng phụ (gửi email, chỉnh sửa database, giao dịch tài chính), hãy validate input bên trong hàm tool của bạn và cân nhắc yêu cầu xác nhận cho các thao tác có tính phá hủy (destructive). Sử dụng manual agentic loop nếu bạn cần phê duyệt human-in-the-loop trước mỗi lần thực thi tool.

---

### Xử lý kết quả Tool

Khi Claude sử dụng một tool, response sẽ chứa một `tool_use` block. Bạn phải:

1. Thực thi tool với input được cung cấp
2. Gửi kết quả trở lại trong một `tool_result` message
3. Tiếp tục cuộc hội thoại

**Xử lý lỗi trong tool result:** Khi việc thực thi tool thất bại, đặt `"is_error": true` và cung cấp thông báo lỗi rõ ràng. Claude thường sẽ ghi nhận lỗi và hoặc thử cách tiếp cận khác hoặc hỏi thêm để làm rõ.

**Nhiều lệnh gọi tool:** Claude có thể yêu cầu nhiều tool trong cùng một response. Xử lý tất cả trước khi tiếp tục — gửi tất cả kết quả trở lại trong một `user` message duy nhất.

---

## Server-Side Tools: Code Execution

Tool code execution cho phép Claude chạy code trong một container sandbox an toàn. Khác với các tool do người dùng định nghĩa, các server-side tool chạy trên hạ tầng của Anthropic — bạn không cần thực thi bất cứ điều gì ở phía client. Chỉ cần khai báo tool definition và Claude sẽ tự xử lý phần còn lại.

### Thông tin chính

- Chạy trong một container biệt lập (1 CPU, 5 GiB RAM, 5 GiB disk)
- Không có truy cập internet (sandbox hoàn toàn)
- Python 3.11 với các thư viện khoa học dữ liệu được cài sẵn
- Container tồn tại trong 30 ngày và có thể tái sử dụng qua các request
- Miễn phí khi dùng cùng với web search/web fetch tool; nếu không thì $0.05/giờ sau 1.550 giờ miễn phí/tháng cho mỗi tổ chức

### Định nghĩa Tool

Tool này không cần schema — chỉ cần khai báo trong mảng `tools`:

```json
{
  "type": "code_execution_20260120",
  "name": "code_execution"
}
```

Claude tự động có quyền truy cập `bash_code_execution` (chạy shell command) và `text_editor_code_execution` (tạo/xem/sửa file).

### Các thư viện Python được cài sẵn

- **Khoa học dữ liệu**: pandas, numpy, scipy, scikit-learn, statsmodels
- **Trực quan hóa**: matplotlib, seaborn
- **Xử lý file**: openpyxl, xlsxwriter, pillow, pypdf, pdfplumber, python-docx, python-pptx
- **Toán học**: sympy, mpmath
- **Tiện ích**: tqdm, python-dateutil, pytz, sqlite3

Các package bổ sung có thể được cài đặt tại runtime thông qua `pip install`.

### Các loại file được hỗ trợ để upload

| Loại       | Phần mở rộng                        |
| ---------- | ------------------------------------ |
| Dữ liệu    | CSV, Excel (.xlsx/.xls), JSON, XML   |
| Hình ảnh   | JPEG, PNG, GIF, WebP                 |
| Văn bản    | .txt, .md, .py, .js, v.v.            |

### Tái sử dụng Container

Tái sử dụng container qua các request để duy trì trạng thái (file, package đã cài, biến). Trích xuất `container_id` từ response đầu tiên và truyền vào các request tiếp theo.

### Cấu trúc Response

Response chứa các block text và tool result xen kẽ nhau:

- `text` — Lời giải thích của Claude
- `server_tool_use` — Những gì Claude đang thực hiện
- `bash_code_execution_tool_result` — Kết quả thực thi code (kiểm tra `return_code` để biết thành công/thất bại)
- `text_editor_code_execution_tool_result` — Kết quả thao tác file

> **Bảo mật:** Luôn làm sạch (sanitize) tên file bằng `os.path.basename()` / `path.basename()` trước khi ghi các file đã tải xuống vào đĩa để ngăn chặn tấn công path traversal. Ghi file vào một thư mục output riêng biệt.

---

## Server-Side Tools: Web Search và Web Fetch

Web search và web fetch cho phép Claude tìm kiếm trên web và truy xuất nội dung trang. Chúng chạy phía server — chỉ cần khai báo tool definition và Claude sẽ tự động xử lý truy vấn, việc fetch, và xử lý kết quả.

### Định nghĩa Tool

```json
[
  { "type": "web_search_20260209", "name": "web_search" },
  { "type": "web_fetch_20260209", "name": "web_fetch" }
]
```

### Dynamic Filtering (Fable 5 / Opus 4.8 / Opus 4.7 / Opus 4.6 / Sonnet 4.6)

Các phiên bản `web_search_20260209` và `web_fetch_20260209` hỗ trợ **dynamic filtering** — Claude viết và thực thi code để lọc kết quả tìm kiếm trước khi chúng đến context window, giúp cải thiện độ chính xác và hiệu quả sử dụng token. Dynamic filtering được tích hợp sẵn trong các phiên bản tool này và tự động kích hoạt; bạn không cần khai báo riêng tool `code_execution` hay truyền bất kỳ beta header nào.

```json
{
  "tools": [
    { "type": "web_search_20260209", "name": "web_search" },
    { "type": "web_fetch_20260209", "name": "web_fetch" }
  ]
}
```

Nếu không cần dynamic filtering, phiên bản `web_search_20250305` trước đó vẫn khả dụng.

> **Lưu ý:** Chỉ nên khai báo thêm tool `code_execution` độc lập khi ứng dụng của bạn cần code execution cho mục đích riêng (phân tích dữ liệu, xử lý file, trực quan hóa) độc lập với web search. Nếu khai báo nó cùng với các web tool `_20260209` sẽ tạo ra một môi trường thực thi thứ hai, có thể gây nhầm lẫn cho model.

---

## Server-Side Tools: Programmatic Tool Calling

Với cách dùng tool use thông thường, mỗi lần gọi tool là một round trip: Claude gọi, kết quả đi vào context của Claude, Claude suy luận, rồi gọi tool tiếp theo. Các lệnh gọi liên tiếp (chained calls) tích lũy độ trễ và token — hầu hết dữ liệu trung gian đó không bao giờ cần dùng lại.

Programmatic tool calling cho phép Claude soạn các lệnh gọi đó thành một script. Script chạy trong container code execution; khi nó gọi một tool, container sẽ tạm dừng, lệnh gọi được thực thi, và kết quả trả về cho code đang chạy (chứ không phải context của Claude). Script xử lý kết quả đó bằng luồng điều khiển (control flow) thông thường. Chỉ có output cuối cùng mới trả về cho Claude. Sử dụng tính năng này khi cần chain nhiều lệnh gọi tool hoặc khi kết quả trung gian lớn và cần được lọc trước khi đến context window.

Để xem tài liệu đầy đủ, dùng WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling`

---

## Server-Side Tools: Tool Search

Tool tool search cho phép Claude khám phá tool một cách động từ các thư viện lớn mà không cần tải toàn bộ định nghĩa vào context window. Sử dụng khi bạn có nhiều tool nhưng chỉ một vài trong số đó liên quan đến một request cụ thể. Các tool schema được khám phá sẽ được nối thêm vào request, không phải thay thế — điều này giúp bảo toàn prompt cache (xem `agent-design.md` §Caching for Agents).

Để xem tài liệu đầy đủ, dùng WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool`

---

## Agent Skills (Messages API)

Agent Skills đóng gói các hướng dẫn (instructions) và file dành riêng cho từng tác vụ mà Claude sẽ tải khi cần thiết (ví dụ: các skill dựng sẵn của Anthropic `pptx`, `xlsx`, `pdf`, `docx`). Trên **Messages API**, skill được kích hoạt thông qua tham số `container` cùng với tool code-execution — đây **không phải** là bề mặt Managed Agents và **không** sử dụng `client.beta.agents` / `sessions` / `environments`. Về mức độ khả dụng: xem `shared/platform-availability.md`.

Bắt buộc trên mỗi request:

1. `client.beta.messages.create(...)` với **cả hai** beta flag: `code-execution-2025-08-25` **và** `skills-2025-10-02`.
2. `container={"skills": [{"type": "anthropic", "skill_id": "<id>", "version": "latest"}]}` — danh sách skills chọn ra những skill khả dụng bên trong container thực thi.
3. `tools=[{"type": "code_execution_20260521", "name": "code_execution"}]` — skill thực thi thông qua code execution trong container.

```python
response = client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=16000,
    betas=["code-execution-2025-08-25", "skills-2025-10-02"],
    container={"skills": [{"type": "anthropic", "skill_id": "pptx", "version": "latest"}]},
    tools=[{"type": "code_execution_20260521", "name": "code_execution"}],
    messages=[{"role": "user", "content": "Create a 3-slide presentation on X"}],
)
```

Các file được tạo ra (`.pptx`, `.xlsx`, …) được ghi bên trong container; response mang theo một file ID cho mỗi file. Tải xuống bằng cách truyền ID đó vào Files API (`client.beta.files.download(file_id)` / `GET /v1/files/{id}/content` kèm `anthropic-beta: files-api-2025-04-14`).

Liệt kê các skill khả dụng qua `GET /v1/skills` (yêu cầu `anthropic-beta: skills-2025-10-02`).

---

## MCP Connector (Beta)

MCP connector cho phép Claude gọi trực tiếp các tool được host trên một MCP server từ xa thông qua Messages API — Anthropic thực hiện kết nối MCP phía server. Yêu cầu beta flag `mcp-client-2025-11-20` trên `client.beta.messages.create(...)`. Về mức độ khả dụng: xem `shared/platform-availability.md`.

**Hai tham số bắt buộc phải đi cùng nhau:**

- `mcp_servers` — mảng các định nghĩa kết nối server: `[{"type": "url", "url": "<server URL>", "name": "<server-name>", "authorization_token": "<optional>"}]`
- `tools` — phải bao gồm một mục `mcp_toolset` tham chiếu đến server theo tên: `[{"type": "mcp_toolset", "mcp_server_name": "<server-name>"}]`

`mcp_server_name` trong toolset phải khớp với một `name` trong `mcp_servers`. Việc bỏ qua mục `mcp_toolset` sẽ bị từ chối như một lỗi validation — mỗi server trong `mcp_servers` phải được tham chiếu bởi đúng một toolset.

```python
client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=1024,
    betas=["mcp-client-2025-11-20"],
    mcp_servers=[{"type": "url", "url": "https://example/sse", "name": "example-mcp"}],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "example-mcp"}],
    messages=[...],
)
```

Go sử dụng hằng số có kiểu (typed constant) `anthropic.AnthropicBetaMCPClient2025_11_20`; hằng số `…2025_04_04` cũ hơn đã bị deprecated.

Các trường tùy chọn của toolset: `default_config` (giá trị mặc định cho tất cả tool, ví dụ `{"enabled": false}` cho chế độ allowlist) và `configs` (ghi đè theo từng tool, được đánh khóa theo tên tool).

---

## Ví dụ Tool Use

Bạn có thể cung cấp các mẫu lệnh gọi tool (sample tool calls) trực tiếp trong tool definition để minh họa các mẫu sử dụng (usage pattern) và giảm lỗi tham số. Điều này giúp Claude hiểu cách định dạng tool input đúng cách, đặc biệt với các tool có schema phức tạp.

Để xem tài liệu đầy đủ, dùng WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use`

---

## Client-Side Tools: Computer Use

Computer use cho phép Claude tương tác với một môi trường desktop (chụp ảnh màn hình, chuột, bàn phím). Đây là một client-side tool — ứng dụng của bạn cung cấp môi trường và thực thi các hành động Claude yêu cầu; Anthropic xử lý ảnh chụp màn hình và các yêu cầu hành động theo thời gian thực nhưng không host môi trường hay lưu giữ dữ liệu.

Để xem tài liệu đầy đủ, dùng WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/computer-use/overview`

---

## Context Editing

Context editing xóa các tool result và thinking block đã cũ khỏi transcript khi một agent chạy dài hạn tích lũy ngày càng nhiều turn. Khác với compaction (vốn tóm tắt), context editing cắt tỉa (prunes) — nội dung bị xóa sẽ bị loại bỏ hẳn, không được thay thế. Sử dụng tính năng này khi các tool output cũ không còn liên quan và bạn muốn giữ transcript gọn nhẹ mà không làm mất cấu trúc hội thoại.

**Beta.** Sử dụng `client.beta.messages.*` với beta `context-management-2025-06-27`. Cấu hình thông qua `context_management.edits` với loại strategy là `clear_tool_uses_20250919` (xóa các tool result cũ; tùy chọn `clear_tool_inputs: true` cũng xóa luôn các tham số tool_use) hoặc `clear_thinking_20251015` (xóa các thinking block). Đây **không phải** là các loại compaction — `compact_20260112` với beta `compact-2026-01-12` là tính năng compaction riêng biệt.

Để xem tài liệu đầy đủ, dùng WebFetch:

- URL: `https://platform.claude.com/docs/en/build-with-claude/context-editing`

---

## Server-Side Tools: Advisor (Beta)

Tool advisor kết hợp một model **executor** nhanh hơn, chi phí thấp hơn (tham số `model` ở cấp cao nhất của request) với một model **advisor** thông minh hơn (trường `model` bên trong tool definition) cung cấp hướng dẫn chiến lược giữa lúc sinh (mid-generation). Executor thực hiện phần lớn việc sinh token; advisor được tham vấn để lập kế hoạch. Về mức độ khả dụng: xem `shared/platform-availability.md`.

### Định nghĩa Tool

```json
{
  "type": "advisor_20260301",
  "name": "advisor",
  "model": "claude-opus-4-8"
}
```

**Model advisor phải có năng lực ít nhất bằng model executor.** Một cặp kết hợp không hợp lệ sẽ trả về `400 invalid_request_error`. Các cặp hợp lệ:

| Executor (`model` của request) | Advisor hợp lệ (`model` của tool) |
|---|---|
| `claude-haiku-4-5` / `claude-sonnet-4-6` / `claude-sonnet-5` / `claude-opus-4-6` / `claude-opus-4-7` | `claude-opus-4-8` hoặc `claude-opus-4-7` |
| `claude-opus-4-8` | chỉ `claude-opus-4-8` |

Gọi thông qua `client.beta.messages.create(...)` với `betas=["advisor-tool-2026-03-01"]` (hoặc header `anthropic-beta: advisor-tool-2026-03-01`). Trong các hội thoại nhiều lượt, hãy nối toàn bộ `response.content` — bao gồm cả các block `advisor_tool_result` — trở lại vào `messages` ở lượt tiếp theo. Nếu bạn loại bỏ tool advisor khỏi `tools` ở một lượt sau trong khi lịch sử vẫn còn chứa các block `advisor_tool_result`, API sẽ trả về lỗi 400.

---

## Client-Side Tools: Memory

Tool memory cho phép Claude lưu trữ và truy xuất thông tin xuyên suốt các cuộc hội thoại thông qua một thư mục file memory. Claude có thể tạo, đọc, cập nhật, và xóa các file được duy trì (persist) giữa các phiên (session).

### Thông tin chính

- Là một client-side tool — bạn kiểm soát việc lưu trữ thông qua implementation của mình
- Hỗ trợ các lệnh: `view`, `create`, `str_replace`, `insert`, `delete`, `rename`
- Thao tác trên các file trong thư mục `/memories`
- Các SDK Python, TypeScript, và Java cung cấp các class/hàm hỗ trợ để triển khai backend cho memory

> **Bảo mật:** Không bao giờ lưu API key, mật khẩu, token, hay các bí mật khác trong file memory. Cẩn trọng với thông tin nhận dạng cá nhân (PII) — kiểm tra các quy định về quyền riêng tư dữ liệu (GDPR, CCPA) trước khi lưu trữ dữ liệu người dùng. Các bản triển khai tham khảo (reference implementations) không có kiểm soát truy cập tích hợp sẵn; trong các hệ thống nhiều người dùng, hãy triển khai thư mục memory riêng theo từng người dùng và xác thực trong các tool handler của bạn.

Để xem các ví dụ triển khai đầy đủ, dùng WebFetch:

- Docs: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool.md`

---

## Client-Side Tools: Bash và Text Editor

Các tool bash và text editor là các tool **do Anthropic định nghĩa, không có schema** (schema-less). Khai báo chúng chỉ bằng `type` và `name` — input schema đã được tích hợp sẵn trong model và không thể sửa đổi. **Không truyền `input_schema`**, và không định nghĩa một tool tùy chỉnh (custom tool) trùng tên `"bash"` — việc đó sẽ tạo ra một user-defined tool mà không có hành vi tích hợp sẵn.

Cả hai tool đều **thực thi phía client**: Claude trả về một `tool_use` block, code của bạn thực hiện hành động cục bộ, và bạn gửi lại một `tool_result`. API là stateless; ứng dụng của bạn duy trì phiên shell hoặc filesystem giữa các lượt (turn).

### Khai báo bash tool

```json
{"type": "bash_20250124", "name": "bash"}
```

| Ngôn ngữ | Khai báo |
|---|---|
| Python / TypeScript / Ruby / cURL | object thuần `{"type": "bash_20250124", "name": "bash"}` |
| Go | `anthropic.ToolUnionParam{OfBashTool20250124: &anthropic.ToolBash20250124Param{}}` |
| Java | `.addTool(ToolBash20250124.builder().build())` từ `com.anthropic.models.messages` |
| C# | `Tools = [new ToolBash20250124()]` từ `Anthropic.Models.Messages` |
| PHP | `tools: [new \Anthropic\Messages\ToolBash20250124()]` |

`tool_use.input` của Claude chứa hoặc `{"command": "<string>"}` hoặc `{"restart": true}`. Kiểm tra `restart` trước tiên (reset phiên, trả về một chuỗi xác nhận); nếu không thì chạy `command` và trả về stdout + stderr gộp lại.

> **Bảo mật — các lệnh (command) là output không đáng tin cậy từ model.** Chạy trong một môi trường biệt lập (container, VM, hoặc user bị giới hạn quyền); áp dụng một **allowlist** các executable được phép và từ chối các toán tử shell (`&&`, `|`, `;`, `` ` ``, `$()`); đặt timeout và giới hạn tài nguyên; ghi log mọi lệnh. Một blocklist là không đủ.

### Khai báo text editor tool

```json
{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}
```

Trường tùy chọn: `max_characters` để giới hạn output của `view`. Java cung cấp một builder có kiểu `ToolTextEditor20250728` (`com.anthropic.models.messages`); các SDK có kiểu tĩnh (statically-typed) khác tuân theo cùng quy ước đặt tên — xem phần Anthropic-Defined Tools trong `{lang}/claude-api/tool-use.md` để biết class chính xác.

> **Bảo mật — `path` là output không đáng tin cậy từ model. Giới hạn mọi thao tác file trong một project root cố định.** Trước khi thực thi bất kỳ lệnh nào, hãy resolve `path` do model cung cấp về dạng chuẩn tắc (canonical form) và xác minh nó vẫn nằm trong project root; từ chối request nếu nó vượt ra ngoài (`..`, symlink, đường dẫn tuyệt đối nằm ngoài root, path traversal được URL-encode như `%2e%2e%2f`). Sử dụng các tiện ích xử lý đường dẫn có sẵn của ngôn ngữ bạn (ví dụ: Python `pathlib.Path.resolve()` rồi kiểm tra `.is_relative_to(root)`). Không bao giờ gọi trực tiếp `open()` / `writeFile` / `unlink` trên giá trị `path` thô.

`tool_use.input.command` là một trong các giá trị sau:

| `command` | Input khác | Hành động |
|---|---|---|
| `view` | `path`, tùy chọn `view_range` | Trả về nội dung file hoặc danh sách thư mục |
| `create` | `path`, `file_text` | Tạo/ghi đè file với `file_text`. Tạo bản sao lưu (backup) nếu file đã tồn tại. |
| `str_replace` | `path`, `old_str`, `new_str` | Thay thế đúng một lần xuất hiện; báo lỗi nếu có 0 hoặc >1 kết quả khớp |
| `insert` | `path`, `insert_line`, `insert_text` | Chèn `insert_text` sau dòng `insert_line` (0 = đầu file) |

Đối với cả hai tool, khi có lỗi hãy trả về `{"type": "tool_result", "tool_use_id": "…", "content": "<error text>", "is_error": true}` để Claude có thể khắc phục.

---

## Structured Outputs (Đầu ra có cấu trúc)

Structured outputs ràng buộc response của Claude phải tuân theo một JSON schema cụ thể, đảm bảo output hợp lệ và có thể parse được. Đây không phải là một tool riêng biệt — nó nâng cao định dạng response của Messages API và/hoặc việc validate tham số tool.

Có hai tính năng khả dụng:

- **JSON outputs** (`output_config.format`): Kiểm soát định dạng response của Claude
- **Strict tool use** (`strict: true`): Đảm bảo schema tham số tool hợp lệ

**Các model được hỗ trợ:** Claude Fable 5, Claude Opus 4.8, Claude Sonnet 5, và Claude Haiku 4.5. Các model cũ (Claude Opus 4.5, Claude Opus 4.1) cũng hỗ trợ structured outputs.

> **Khuyến nghị:** Sử dụng `client.messages.parse()`, hàm này tự động validate response theo schema của bạn. Khi dùng trực tiếp `messages.create()`, hãy dùng `output_config: {format: {...}}`. Tham số tiện ích `output_format` cũng được một số phương thức SDK chấp nhận (ví dụ: `.parse()`), nhưng `output_config.format` mới là tham số chuẩn ở cấp API.

### Giới hạn của JSON Schema

**Được hỗ trợ:**

- Các kiểu cơ bản: object, array, string, integer, number, boolean, null
- `enum`, `const`, `anyOf`, `allOf`, `$ref`/`$def`
- Các định dạng chuỗi: `date-time`, `time`, `date`, `duration`, `email`, `hostname`, `uri`, `ipv4`, `ipv6`, `uuid`
- `additionalProperties: false` (bắt buộc đối với mọi object)

**Không được hỗ trợ:**

- Schema đệ quy (recursive schemas)
- Ràng buộc số (`minimum`, `maximum`, `multipleOf`)
- Ràng buộc chuỗi (`minLength`, `maxLength`)
- Các ràng buộc mảng phức tạp
- `additionalProperties` được đặt bằng bất kỳ giá trị nào khác ngoài `false`

Các SDK Python và TypeScript tự động xử lý các ràng buộc không được hỗ trợ bằng cách loại bỏ chúng khỏi schema gửi tới API và validate chúng ở phía client.

### Các lưu ý quan trọng

- **Độ trễ của request đầu tiên**: Các schema mới sẽ phát sinh một khoản chi phí biên dịch (compilation cost) một lần. Các request tiếp theo dùng cùng schema sẽ sử dụng cache trong 24 giờ.
- **Từ chối (Refusals)**: Nếu Claude từ chối vì lý do an toàn (`stop_reason: "refusal"`), output có thể không khớp với schema của bạn.
- **Giới hạn token**: Nếu `stop_reason: "max_tokens"`, output có thể chưa hoàn chỉnh. Hãy tăng `max_tokens`.
- **Không tương thích với**: Citations (trả về lỗi 400), message prefilling.
- **Hoạt động cùng với**: Batches API, streaming, token counting, extended thinking.

---

## Mẹo để sử dụng Tool hiệu quả

1. **Cung cấp mô tả chi tiết**: Claude phụ thuộc rất nhiều vào mô tả để hiểu khi nào và cách nào sử dụng tool
2. **Sử dụng tên tool cụ thể**: `get_current_weather` tốt hơn `weather`
3. **Validate input**: Luôn validate tool input trước khi thực thi
4. **Xử lý lỗi một cách linh hoạt**: Trả về thông báo lỗi rõ ràng để Claude có thể thích ứng
5. **Giới hạn số lượng tool**: Quá nhiều tool có thể gây nhầm lẫn cho model — giữ tập tool tập trung, gọn gàng
6. **Kiểm thử tương tác của tool**: Xác minh Claude sử dụng tool đúng cách trong nhiều tình huống khác nhau

Để xem tài liệu chi tiết về tool use, dùng WebFetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview`
