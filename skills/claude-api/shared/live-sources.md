# Live Documentation Sources

This file contains WebFetch URLs for fetching current information from platform.claude.com and Agent SDK repositories. Use these when users need the latest data that may have changed since the cached content was last updated.

## When to Use WebFetch

- User explicitly asks for "latest" or "current" information
- Cached data seems incorrect
- User asks about features not covered in cached content
- User needs specific API details or examples

## Claude API Documentation URLs

### Models & Pricing

| Topic           | URL                                                                          | Extraction Prompt                                                               |
| --------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Models Overview | `https://platform.claude.com/docs/en/about-claude/models/overview.md`        | "Extract current model IDs, context windows, and pricing for all Claude models" |
| Migration Guide | `https://platform.claude.com/docs/en/about-claude/models/migration-guide.md` | "Extract breaking changes, deprecated parameters, and per-model migration steps when moving to a newer Claude model" |
| Introducing Claude Fable 5 | `https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5.md` | "Extract capabilities, API changes, and availability stages for Claude Fable 5 and Claude Mythos 5" |
| Pricing         | `https://platform.claude.com/docs/en/pricing.md`                             | "Extract current pricing per million tokens for input and output"               |

### Core Features

| Topic             | URL                                                                          | Extraction Prompt                                                                      |
| ----------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Extended Thinking | `https://platform.claude.com/docs/en/build-with-claude/extended-thinking.md` | "Extract extended thinking parameters, budget_tokens requirements, and usage examples" |
| Adaptive Thinking | `https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking.md` | "Extract adaptive thinking setup, effort levels, and Claude Opus 4.8 usage examples"         |
| Effort Parameter  | `https://platform.claude.com/docs/en/build-with-claude/effort.md`            | "Extract effort levels, cost-quality tradeoffs, and interaction with thinking"        |
| Tool Use          | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview.md`  | "Extract tool definition schema, tool_choice options, and handling tool results"       |
| Streaming         | `https://platform.claude.com/docs/en/build-with-claude/streaming.md`         | "Extract streaming event types, SDK examples, and best practices"                      |
| Prompt Caching    | `https://platform.claude.com/docs/en/build-with-claude/prompt-caching.md`    | "Extract cache_control usage, pricing benefits, and implementation examples"           |

### Media & Files

| Topic       | URL                                                                    | Extraction Prompt                                                 |
| ----------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Vision      | `https://platform.claude.com/docs/en/build-with-claude/vision.md`      | "Extract supported image formats, size limits, and code examples" |
| PDF Support | `https://platform.claude.com/docs/en/build-with-claude/pdf-support.md` | "Extract PDF handling capabilities, limits, and examples"         |

### API Operations

| Topic            | URL                                                                         | Extraction Prompt                                                                                       |
| ---------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Batch Processing | `https://platform.claude.com/docs/en/build-with-claude/batch-processing.md` | "Extract batch API endpoints, request format, and polling for results"                                  |
| Files API        | `https://platform.claude.com/docs/en/build-with-claude/files.md`            | "Extract file upload, download, and referencing in messages, including supported types and beta header" |
| Token Counting   | `https://platform.claude.com/docs/en/build-with-claude/token-counting.md`   | "Extract token counting API usage and examples"                                                         |
| Rate Limits      | `https://platform.claude.com/docs/en/api/rate-limits.md`                    | "Extract current rate limits by tier and model"                                                         |
| Errors           | `https://platform.claude.com/docs/en/api/errors.md`                         | "Extract HTTP error codes, meanings, and retry guidance"                                                |
| Amazon Bedrock   | `https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock.md` | "Extract the AnthropicBedrockMantle client per language, `anthropic.`-prefixed model IDs, auth paths, feature availability, and regions" |
| Claude Platform on AWS | `https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws.md` | "Extract the AnthropicAWS client per language, SigV4 auth, credential precedence, short-term API keys, workspace_id, and region requirements" |
| Claude Platform on AWS — IAM actions | `https://platform.claude.com/docs/en/api/claude-platform-on-aws-iam-actions.md` | "Extract the IAM action names, resource ARNs, and policy examples required for each API capability" |

### Tools

| Topic          | URL                                                                                    | Extraction Prompt                                                                        |
| -------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Code Execution | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool.md` | "Extract code execution tool setup, file upload, container reuse, and response handling" |
| Computer Use   | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use.md`        | "Extract computer use tool setup, capabilities, and implementation examples"             |
| Bash Tool      | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool.md`           | "Extract bash tool schema, reference implementation, and security considerations"        |
| Text Editor    | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/text-editor-tool.md`    | "Extract text editor tool commands, schema, and reference implementation"                |
| Memory Tool    | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool.md`         | "Extract memory tool commands, directory structure, and implementation patterns"         |
| Tool Search    | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool.md`    | "Extract tool search setup, when to use, and cache interaction"                          |
| Programmatic Tool Calling | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling.md` | "Extract PTC setup, script execution model, and tool invocation from code"    |
| Skills         | `https://platform.claude.com/docs/en/agents-and-tools/skills.md`                       | "Extract skill folder structure, SKILL.md format, and loading behavior"                  |

### Advanced Features

| Topic              | URL                                                                           | Extraction Prompt                                   |
| ------------------ | ----------------------------------------------------------------------------- | --------------------------------------------------- |
| Structured Outputs | `https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md` | "Extract output_config.format usage and schema enforcement"                           |
| Compaction         | `https://platform.claude.com/docs/en/build-with-claude/compaction.md`         | "Extract compaction setup, trigger config, and streaming with compaction"             |
| Context Editing    | `https://platform.claude.com/docs/en/build-with-claude/context-editing.md`    | "Extract context editing thresholds, what gets cleared, and configuration"            |
| Citations          | `https://platform.claude.com/docs/en/build-with-claude/citations.md`          | "Extract citation format and implementation"        |
| Context Windows    | `https://platform.claude.com/docs/en/build-with-claude/context-windows.md`    | "Extract context window sizes and token management" |

### Managed Agents

Use these when a managed-agents binding, behavior, or wire-level detail isn't covered in the cached `shared/managed-agents-*.md` concept files or in `{lang}/managed-agents/README.md`.

| Topic                 | URL                                                                              | Extraction Prompt                                                                               |
| --------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Overview              | `https://platform.claude.com/docs/en/managed-agents/overview.md`                 | "Extract the high-level architecture and how agents/sessions/environments/vaults fit together" |
| Quickstart            | `https://platform.claude.com/docs/en/managed-agents/quickstart.md`               | "Extract the minimal end-to-end agent → environment → session → stream code path"              |
| Agent Setup           | `https://platform.claude.com/docs/en/managed-agents/agent-setup.md`              | "Extract agent create/update/list-versions/archive lifecycle and parameters"                   |
| Define Outcomes       | `https://platform.claude.com/docs/en/managed-agents/define-outcomes.md`          | "Extract outcome definitions, evaluation hooks, and success criteria configuration"             |
| Sessions              | `https://platform.claude.com/docs/en/managed-agents/sessions.md`                 | "Extract session lifecycle, status transitions, idle/terminated semantics, and resume rules"    |
| Environments          | `https://platform.claude.com/docs/en/managed-agents/environments.md`             | "Extract environment config (cloud/networking), management endpoints, and reuse model"          |
| Self-Hosted Sandboxes | `https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes.md`    | "Extract config:{type:self_hosted}, ANTHROPIC_ENVIRONMENT_KEY, EnvironmentWorker.run/run_one, beta_agent_toolset, ant beta:worker poll/run, webhook-driven wake" |
| Self-Hosted Sandboxes — Security | `https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes-security.md` | "Extract what the customer owns (hardening, egress, key custody, trust boundaries) vs what Anthropic cannot do" |
| Events and Streaming  | `https://platform.claude.com/docs/en/managed-agents/events-and-streaming.md`     | "Extract event stream types, stream-first ordering, reconnect/dedupe, and steering patterns"    |
| Tools                 | `https://platform.claude.com/docs/en/managed-agents/tools.md`                    | "Extract built-in toolset, custom tool definitions, and tool result wire format"                |
| Files                 | `https://platform.claude.com/docs/en/managed-agents/files.md`                    | "Extract file upload, mount paths, session resources, and listing/downloading session outputs"  |
| Permission Policies   | `https://platform.claude.com/docs/en/managed-agents/permission-policies.md`      | "Extract permission policy types (allow/deny/confirm) and per-tool config"                     |
| Multi-Agent           | `https://platform.claude.com/docs/en/managed-agents/multi-agent.md`              | "Extract multi-agent composition patterns, sub-agent invocation, and result handoff"            |
| Observability         | `https://platform.claude.com/docs/en/managed-agents/observability.md`            | "Extract logging, tracing, and usage telemetry exposed by managed agents"                       |
| Webhooks              | `https://platform.claude.com/docs/en/managed-agents/webhooks.md`                 | "Extract webhook endpoint registration, HMAC signature verification, supported event types, and delivery semantics" |
| GitHub                | `https://platform.claude.com/docs/en/managed-agents/github.md`                   | "Extract github_repository resource shape, multi-repo mounting, and token rotation"             |
| MCP Connector         | `https://platform.claude.com/docs/en/managed-agents/mcp-connector.md`            | "Extract MCP server declaration on agents and vault-based credential injection at session"     |
| Vaults                | `https://platform.claude.com/docs/en/managed-agents/vaults.md`                   | "Extract vault create, credential add/rotate, OAuth refresh shape, and archive"                 |
| Skills                | `https://platform.claude.com/docs/en/managed-agents/skills.md`                   | "Extract skill packaging and loading model for managed agents"                                  |
| Memory                | `https://platform.claude.com/docs/en/managed-agents/memory.md`                   | "Extract memory resource shape, scoping, and lifecycle"                                         |
| Onboarding            | `https://platform.claude.com/docs/en/managed-agents/onboarding.md`               | "Extract first-run setup, prerequisites, and account/region requirements"                      |
| Cloud Containers      | `https://platform.claude.com/docs/en/managed-agents/cloud-containers.md`         | "Extract cloud container runtime, image config, and network/storage knobs"                     |
| Migration             | `https://platform.claude.com/docs/en/managed-agents/migration.md`                | "Extract migration paths from earlier APIs/preview shapes to GA managed agents"                 |

### Anthropic CLI

The `ant` CLI provides terminal access to the Claude API. Every API resource is exposed as a subcommand. It is one convenient way to create agents, environments, sessions, and other resources from version-controlled YAML, and to inspect responses interactively.

| Topic         | URL                                                     | Extraction Prompt                                                                                  |
| ------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Anthropic CLI | `https://platform.claude.com/docs/en/api/sdks/cli.md`   | "Extract CLI install, authentication, command structure, and the beta:agents/environments/sessions commands" |
| Authentication overview | `https://platform.claude.com/docs/en/manage-claude/authentication.md` | "Extract the credential options (API keys, interactive OAuth login, Workload Identity Federation) and when to use each" |
| WIF reference | `https://platform.claude.com/docs/en/manage-claude/wif-reference.md`  | "Extract credential precedence order, the profile configuration file schema, and the configuration directory layout" |

---

## Claude API SDK Repositories

WebFetch these when a binding (class, method, namespace, field) isn't covered in the cached `{lang}/` skill files or in the managed-agents docs above. The SDKs include beta managed-agents support for `/v1/agents`, `/v1/sessions`, `/v1/environments`, and related resources — search the repo for `BetaManagedAgents`, `beta.agents`, `beta.sessions`, or the equivalent namespace for that language.

| SDK        | URL                                                      | Extraction Prompt                                                                                                       |
| ---------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Python     | `https://github.com/anthropics/anthropic-sdk-python`     | "Extract beta managed-agents namespaces, classes, and method signatures (`client.beta.agents`, `client.beta.sessions`)" |
| TypeScript | `https://github.com/anthropics/anthropic-sdk-typescript` | "Extract beta managed-agents namespaces, classes, and method signatures (`client.beta.agents`, `client.beta.sessions`)" |
| Java       | `https://github.com/anthropics/anthropic-sdk-java`       | "Extract beta managed-agents classes, builders, and method signatures (`client.beta().agents()`, `BetaManagedAgents*`)" |
| Go         | `https://github.com/anthropics/anthropic-sdk-go`         | "Extract beta managed-agents types and method signatures (`client.Beta.Agents`, `BetaManagedAgents*` event types)"      |
| Ruby       | `https://github.com/anthropics/anthropic-sdk-ruby`       | "Extract beta managed-agents methods and parameter shapes (`client.beta.agents`, `client.beta.sessions`)"               |
| C#         | `https://github.com/anthropics/anthropic-sdk-csharp`     | "Extract beta managed-agents classes and method signatures (NuGet package, `BetaManagedAgents*` types)"                 |
| PHP        | `https://github.com/anthropics/anthropic-sdk-php`        | "Extract beta managed-agents classes and method signatures (`$client->beta->agents`, `BetaManagedAgents*` params)"      |

Each SDK repo also ships runnable programs under `examples/` — including the refusal-fallback / `fallbacks` examples (client-side middleware registration, fallback state, server-side `fallbacks` param). Fetch those for exact per-language syntax instead of translating another language's example.

---

## Fallback Strategy

If WebFetch fails (network issues, URL changed):

1. Use cached content from the language-specific files (note the cache date)
2. Inform user the data may be outdated
3. Suggest they check platform.claude.com or the GitHub repos directly

---

## Bản dịch tiếng Việt

# Các Nguồn Tài liệu Trực tuyến (Live)

File này chứa các URL WebFetch để lấy thông tin hiện tại từ platform.claude.com và các repository Agent SDK. Hãy dùng những URL này khi người dùng cần dữ liệu **mới nhất** có thể đã thay đổi kể từ lần cập nhật cache gần nhất.

## Khi nào nên dùng WebFetch

- Người dùng yêu cầu tường minh thông tin "mới nhất" hoặc "hiện tại"
- Dữ liệu cache có vẻ không chính xác
- Người dùng hỏi về các tính năng chưa được đề cập trong nội dung đã cache
- Người dùng cần chi tiết hoặc ví dụ API cụ thể

## URL Tài liệu Claude API

### Model & Giá cả

| Chủ đề           | URL                                                                          | Prompt Trích xuất                                                               |
| --------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Tổng quan Model | `https://platform.claude.com/docs/en/about-claude/models/overview.md`        | "Trích xuất ID model hiện tại, context window, và giá cho tất cả model Claude" |
| Hướng dẫn Migration | `https://platform.claude.com/docs/en/about-claude/models/migration-guide.md` | "Trích xuất các breaking change, tham số đã deprecated, và các bước migration theo từng model khi chuyển sang model Claude mới hơn" |
| Giới thiệu Claude Fable 5 | `https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5.md` | "Trích xuất năng lực, thay đổi API, và các giai đoạn khả dụng cho Claude Fable 5 và Claude Mythos 5" |
| Giá cả         | `https://platform.claude.com/docs/en/pricing.md`                             | "Trích xuất giá hiện tại theo mỗi triệu token cho input và output"               |

### Tính năng Cốt lõi

| Chủ đề             | URL                                                                          | Prompt Trích xuất                                                                      |
| ----------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Extended Thinking | `https://platform.claude.com/docs/en/build-with-claude/extended-thinking.md` | "Trích xuất tham số extended thinking, yêu cầu budget_tokens, và các ví dụ sử dụng" |
| Adaptive Thinking | `https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking.md` | "Trích xuất cách thiết lập adaptive thinking, các mức effort, và ví dụ sử dụng Claude Opus 4.8"         |
| Tham số Effort  | `https://platform.claude.com/docs/en/build-with-claude/effort.md`            | "Trích xuất các mức effort, đánh đổi chi phí-chất lượng, và tương tác với thinking"        |
| Tool Use          | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview.md`  | "Trích xuất schema định nghĩa tool, các tùy chọn tool_choice, và cách xử lý kết quả tool"       |
| Streaming         | `https://platform.claude.com/docs/en/build-with-claude/streaming.md`         | "Trích xuất các loại event streaming, ví dụ SDK, và các best practice"                      |
| Prompt Caching    | `https://platform.claude.com/docs/en/build-with-claude/prompt-caching.md`    | "Trích xuất cách dùng cache_control, lợi ích về giá, và ví dụ triển khai"           |

### Media & File

| Chủ đề       | URL                                                                    | Prompt Trích xuất                                                 |
| ----------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Vision      | `https://platform.claude.com/docs/en/build-with-claude/vision.md`      | "Trích xuất định dạng ảnh được hỗ trợ, giới hạn kích thước, và ví dụ mã" |
| Hỗ trợ PDF | `https://platform.claude.com/docs/en/build-with-claude/pdf-support.md` | "Trích xuất năng lực xử lý PDF, giới hạn, và ví dụ"         |

### Thao tác API

| Chủ đề            | URL                                                                         | Prompt Trích xuất                                                                                       |
| ---------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Batch Processing | `https://platform.claude.com/docs/en/build-with-claude/batch-processing.md` | "Trích xuất các endpoint batch API, định dạng request, và cách polling để lấy kết quả"                                  |
| Files API        | `https://platform.claude.com/docs/en/build-with-claude/files.md`            | "Trích xuất cách upload file, tải về, và tham chiếu trong message, bao gồm các loại được hỗ trợ và beta header" |
| Đếm Token   | `https://platform.claude.com/docs/en/build-with-claude/token-counting.md`   | "Trích xuất cách dùng API đếm token và ví dụ"                                                         |
| Rate Limit      | `https://platform.claude.com/docs/en/api/rate-limits.md`                    | "Trích xuất rate limit hiện tại theo tier và model"                                                       |
| Lỗi           | `https://platform.claude.com/docs/en/api/errors.md`                         | "Trích xuất mã lỗi HTTP, ý nghĩa, và hướng dẫn retry"                                                |
| Amazon Bedrock   | `https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock.md` | "Trích xuất client AnthropicBedrockMantle theo từng ngôn ngữ, ID model có tiền tố `anthropic.`, các đường xác thực, tính khả dụng của tính năng, và các region" |
| Claude Platform trên AWS | `https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws.md` | "Trích xuất client AnthropicAWS theo từng ngôn ngữ, xác thực SigV4, thứ tự ưu tiên credential, API key ngắn hạn, workspace_id, và yêu cầu về region" |
| Claude Platform trên AWS — hành động IAM | `https://platform.claude.com/docs/en/api/claude-platform-on-aws-iam-actions.md` | "Trích xuất tên hành động IAM, ARN của resource, và ví dụ policy cần cho mỗi năng lực API" |

### Tool

| Chủ đề          | URL                                                                                    | Prompt Trích xuất                                                                        |
| -------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Code Execution | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool.md` | "Trích xuất cách thiết lập tool code execution, upload file, tái sử dụng container, và xử lý response" |
| Computer Use   | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use.md`        | "Trích xuất cách thiết lập tool computer use, năng lực, và ví dụ triển khai"             |
| Bash Tool      | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool.md`           | "Trích xuất schema tool bash, triển khai tham chiếu, và các lưu ý bảo mật"        |
| Text Editor    | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/text-editor-tool.md`    | "Trích xuất các lệnh của tool text editor, schema, và triển khai tham chiếu"                |
| Memory Tool    | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool.md`         | "Trích xuất các lệnh của memory tool, cấu trúc thư mục, và các khuôn mẫu triển khai"         |
| Tool Search    | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool.md`    | "Trích xuất cách thiết lập tool search, khi nào nên dùng, và tương tác với cache"                          |
| Programmatic Tool Calling | `https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling.md` | "Trích xuất cách thiết lập PTC, mô hình thực thi script, và cách gọi tool từ mã"    |
| Skills         | `https://platform.claude.com/docs/en/agents-and-tools/skills.md`                       | "Trích xuất cấu trúc thư mục skill, định dạng SKILL.md, và hành vi tải (loading)"                  |

### Tính năng Nâng cao

| Chủ đề              | URL                                                                           | Prompt Trích xuất                                   |
| ------------------ | ----------------------------------------------------------------------------- | --------------------------------------------------- |
| Structured Outputs | `https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md` | "Trích xuất cách dùng output_config.format và cách thực thi schema"                           |
| Compaction         | `https://platform.claude.com/docs/en/build-with-claude/compaction.md`         | "Trích xuất cách thiết lập compaction, cấu hình trigger, và streaming với compaction"             |
| Context Editing    | `https://platform.claude.com/docs/en/build-with-claude/context-editing.md`    | "Trích xuất các ngưỡng context editing, những gì bị xóa, và cấu hình"            |
| Citations          | `https://platform.claude.com/docs/en/build-with-claude/citations.md`          | "Trích xuất định dạng citation và cách triển khai"        |
| Context Windows    | `https://platform.claude.com/docs/en/build-with-claude/context-windows.md`    | "Trích xuất kích thước context window và cách quản lý token" |

### Managed Agents

Dùng những URL này khi một binding, hành vi, hoặc chi tiết ở tầng wire của managed-agents không được đề cập trong các file khái niệm `shared/managed-agents-*.md` đã cache, hoặc trong `{lang}/managed-agents/README.md`.

| Chủ đề                 | URL                                                                              | Prompt Trích xuất                                                                               |
| --------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Tổng quan              | `https://platform.claude.com/docs/en/managed-agents/overview.md`                 | "Trích xuất kiến trúc cấp cao và cách agent/session/environment/vault kết hợp với nhau" |
| Quickstart            | `https://platform.claude.com/docs/en/managed-agents/quickstart.md`               | "Trích xuất đường dẫn mã tối thiểu từ agent → environment → session → stream"              |
| Thiết lập Agent           | `https://platform.claude.com/docs/en/managed-agents/agent-setup.md`              | "Trích xuất vòng đời create/update/list-versions/archive của agent và các tham số"                   |
| Định nghĩa Outcome       | `https://platform.claude.com/docs/en/managed-agents/define-outcomes.md`          | "Trích xuất định nghĩa outcome, các hook đánh giá, và cấu hình tiêu chí thành công"             |
| Session              | `https://platform.claude.com/docs/en/managed-agents/sessions.md`                 | "Trích xuất vòng đời session, các chuyển trạng thái, ngữ nghĩa idle/terminated, và quy tắc resume"    |
| Environment          | `https://platform.claude.com/docs/en/managed-agents/environments.md`             | "Trích xuất cấu hình environment (cloud/networking), các endpoint quản lý, và mô hình tái sử dụng"          |
| Sandbox Tự host | `https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes.md`    | "Trích xuất config:{type:self_hosted}, ANTHROPIC_ENVIRONMENT_KEY, EnvironmentWorker.run/run_one, beta_agent_toolset, ant beta:worker poll/run, đánh thức bằng webhook" |
| Sandbox Tự host — Bảo mật | `https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes-security.md` | "Trích xuất những gì khách hàng sở hữu (hardening, egress, giữ key, ranh giới tin cậy) so với những gì Anthropic không thể làm" |
| Event và Streaming  | `https://platform.claude.com/docs/en/managed-agents/events-and-streaming.md`     | "Trích xuất các loại event stream, thứ tự stream-first, kết nối lại/dedupe, và các khuôn mẫu điều hướng (steering)"    |
| Tool                 | `https://platform.claude.com/docs/en/managed-agents/tools.md`                    | "Trích xuất bộ toolset dựng sẵn, định nghĩa custom tool, và định dạng wire của kết quả tool"                |
| File                 | `https://platform.claude.com/docs/en/managed-agents/files.md`                    | "Trích xuất cách upload file, mount path, session resource, và việc liệt kê/tải về session output"  |
| Permission Policy   | `https://platform.claude.com/docs/en/managed-agents/permission-policies.md`      | "Trích xuất các loại permission policy (allow/deny/confirm) và cấu hình theo từng tool"                     |
| Multi-Agent           | `https://platform.claude.com/docs/en/managed-agents/multi-agent.md`              | "Trích xuất các khuôn mẫu kết hợp multi-agent, cách gọi sub-agent, và xử lý bàn giao kết quả"            |
| Observability         | `https://platform.claude.com/docs/en/managed-agents/observability.md`            | "Trích xuất logging, tracing, và telemetry sử dụng được phơi bày bởi managed agent"                       |
| Webhooks              | `https://platform.claude.com/docs/en/managed-agents/webhooks.md`                 | "Trích xuất cách đăng ký endpoint webhook, xác minh chữ ký HMAC, các loại event được hỗ trợ, và ngữ nghĩa delivery" |
| GitHub                | `https://platform.claude.com/docs/en/managed-agents/github.md`                   | "Trích xuất cấu trúc resource github_repository, mount nhiều repo, và xoay vòng token"             |
| MCP Connector         | `https://platform.claude.com/docs/en/managed-agents/mcp-connector.md`            | "Trích xuất cách khai báo MCP server trên agent và cách chèn credential dựa trên vault tại session"     |
| Vaults                | `https://platform.claude.com/docs/en/managed-agents/vaults.md`                   | "Trích xuất cách tạo vault, thêm/xoay vòng credential, cấu trúc refresh OAuth, và archive"                 |
| Skills                | `https://platform.claude.com/docs/en/managed-agents/skills.md`                   | "Trích xuất mô hình đóng gói và tải skill cho managed agent"                                  |
| Memory                | `https://platform.claude.com/docs/en/managed-agents/memory.md`                   | "Trích xuất cấu trúc resource memory, phạm vi (scoping), và vòng đời"                                         |
| Onboarding            | `https://platform.claude.com/docs/en/managed-agents/onboarding.md`               | "Trích xuất cách thiết lập lần đầu, các điều kiện tiên quyết, và yêu cầu về tài khoản/region"                      |
| Cloud Containers      | `https://platform.claude.com/docs/en/managed-agents/cloud-containers.md`         | "Trích xuất runtime của cloud container, cấu hình image, và các tùy chọn network/storage"                     |
| Migration             | `https://platform.claude.com/docs/en/managed-agents/migration.md`                | "Trích xuất các đường migration từ API/cấu trúc preview trước đó sang managed agent GA"                 |

### Anthropic CLI

CLI `ant` cung cấp quyền truy cập terminal vào Claude API. Mọi resource API đều được phơi bày dưới dạng một subcommand. Đây là một cách thuận tiện để tạo agent, environment, session, và các resource khác từ YAML được quản lý phiên bản, và để kiểm tra response một cách tương tác.

| Chủ đề         | URL                                                     | Prompt Trích xuất                                                                                  |
| ------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Anthropic CLI | `https://platform.claude.com/docs/en/api/sdks/cli.md`   | "Trích xuất cách cài đặt CLI, xác thực, cấu trúc lệnh, và các lệnh beta:agents/environments/sessions" |
| Tổng quan Xác thực | `https://platform.claude.com/docs/en/manage-claude/authentication.md` | "Trích xuất các tùy chọn credential (API key, đăng nhập OAuth tương tác, Workload Identity Federation) và khi nào nên dùng từng loại" |
| Tham chiếu WIF | `https://platform.claude.com/docs/en/manage-claude/wif-reference.md`  | "Trích xuất thứ tự ưu tiên credential, schema file cấu hình profile, và cấu trúc thư mục cấu hình" |

---

## Repository SDK của Claude API

Hãy WebFetch những URL này khi một binding (class, method, namespace, field) không được đề cập trong các file skill `{lang}/` đã cache hoặc trong tài liệu managed-agents ở trên. Các SDK bao gồm hỗ trợ managed-agents dạng beta cho `/v1/agents`, `/v1/sessions`, `/v1/environments`, và các resource liên quan — hãy tìm trong repo các từ khóa `BetaManagedAgents`, `beta.agents`, `beta.sessions`, hoặc namespace tương đương cho ngôn ngữ đó.

| SDK        | URL                                                      | Prompt Trích xuất                                                                                                       |
| ---------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Python     | `https://github.com/anthropics/anthropic-sdk-python`     | "Trích xuất các namespace, class, và chữ ký phương thức managed-agents beta (`client.beta.agents`, `client.beta.sessions`)" |
| TypeScript | `https://github.com/anthropics/anthropic-sdk-typescript` | "Trích xuất các namespace, class, và chữ ký phương thức managed-agents beta (`client.beta.agents`, `client.beta.sessions`)" |
| Java       | `https://github.com/anthropics/anthropic-sdk-java`       | "Trích xuất các class, builder, và chữ ký phương thức managed-agents beta (`client.beta().agents()`, `BetaManagedAgents*`)" |
| Go         | `https://github.com/anthropics/anthropic-sdk-go`         | "Trích xuất các type và chữ ký phương thức managed-agents beta (`client.Beta.Agents`, các loại event `BetaManagedAgents*`)"      |
| Ruby       | `https://github.com/anthropics/anthropic-sdk-ruby`       | "Trích xuất các phương thức và cấu trúc tham số managed-agents beta (`client.beta.agents`, `client.beta.sessions`)"               |
| C#         | `https://github.com/anthropics/anthropic-sdk-csharp`     | "Trích xuất các class và chữ ký phương thức managed-agents beta (gói NuGet, các type `BetaManagedAgents*`)"                 |
| PHP        | `https://github.com/anthropics/anthropic-sdk-php`        | "Trích xuất các class và chữ ký phương thức managed-agents beta (`$client->beta->agents`, các tham số `BetaManagedAgents*`)"      |

Mỗi repo SDK cũng đi kèm các chương trình chạy được dưới `examples/` — bao gồm các ví dụ refusal-fallback / `fallbacks` (đăng ký middleware phía client, trạng thái fallback, tham số `fallbacks` phía server). Hãy fetch những ví dụ đó để có cú pháp chính xác theo từng ngôn ngữ thay vì dịch lại ví dụ của một ngôn ngữ khác.

---

## Chiến lược Dự phòng (Fallback)

Nếu WebFetch thất bại (vấn đề mạng, URL đã thay đổi):

1. Dùng nội dung đã cache từ các file riêng theo ngôn ngữ (lưu ý ngày cache)
2. Thông báo cho người dùng rằng dữ liệu có thể đã lỗi thời
3. Đề xuất họ kiểm tra trực tiếp trên platform.claude.com hoặc các repo GitHub
