---
name: mcp-builder
description: Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. Use when building MCP servers to integrate external APIs or services, whether in Python (FastMCP) or Node/TypeScript (MCP SDK).
license: Complete terms in LICENSE.txt
---

# MCP Server Development Guide

## Overview

Create MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. The quality of an MCP server is measured by how well it enables LLMs to accomplish real-world tasks.

---

# Process

## 🚀 High-Level Workflow

Creating a high-quality MCP server involves four main phases:

### Phase 1: Deep Research and Planning

#### 1.1 Understand Modern MCP Design

**API Coverage vs. Workflow Tools:**
Balance comprehensive API endpoint coverage with specialized workflow tools. Workflow tools can be more convenient for specific tasks, while comprehensive coverage gives agents flexibility to compose operations. Performance varies by client—some clients benefit from code execution that combines basic tools, while others work better with higher-level workflows. When uncertain, prioritize comprehensive API coverage.

**Tool Naming and Discoverability:**
Clear, descriptive tool names help agents find the right tools quickly. Use consistent prefixes (e.g., `github_create_issue`, `github_list_repos`) and action-oriented naming.

**Context Management:**
Agents benefit from concise tool descriptions and the ability to filter/paginate results. Design tools that return focused, relevant data. Some clients support code execution which can help agents filter and process data efficiently.

**Actionable Error Messages:**
Error messages should guide agents toward solutions with specific suggestions and next steps.

#### 1.2 Study MCP Protocol Documentation

**Navigate the MCP specification:**

Start with the sitemap to find relevant pages: `https://modelcontextprotocol.io/sitemap.xml`

Then fetch specific pages with `.md` suffix for markdown format (e.g., `https://modelcontextprotocol.io/specification/draft.md`).

Key pages to review:
- Specification overview and architecture
- Transport mechanisms (streamable HTTP, stdio)
- Tool, resource, and prompt definitions

#### 1.3 Study Framework Documentation

**Recommended stack:**
- **Language**: TypeScript (high-quality SDK support and good compatibility in many execution environments e.g. MCPB. Plus AI models are good at generating TypeScript code, benefiting from its broad usage, static typing and good linting tools)
- **Transport**: Streamable HTTP for remote servers, using stateless JSON (simpler to scale and maintain, as opposed to stateful sessions and streaming responses). stdio for local servers.

**Load framework documentation:**

- **MCP Best Practices**: [📋 View Best Practices](./reference/mcp_best_practices.md) - Core guidelines

**For TypeScript (recommended):**
- **TypeScript SDK**: Use WebFetch to load `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`
- [⚡ TypeScript Guide](./reference/node_mcp_server.md) - TypeScript patterns and examples

**For Python:**
- **Python SDK**: Use WebFetch to load `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- [🐍 Python Guide](./reference/python_mcp_server.md) - Python patterns and examples

#### 1.4 Plan Your Implementation

**Understand the API:**
Review the service's API documentation to identify key endpoints, authentication requirements, and data models. Use web search and WebFetch as needed.

**Tool Selection:**
Prioritize comprehensive API coverage. List endpoints to implement, starting with the most common operations.

---

### Phase 2: Implementation

#### 2.1 Set Up Project Structure

See language-specific guides for project setup:
- [⚡ TypeScript Guide](./reference/node_mcp_server.md) - Project structure, package.json, tsconfig.json
- [🐍 Python Guide](./reference/python_mcp_server.md) - Module organization, dependencies

#### 2.2 Implement Core Infrastructure

Create shared utilities:
- API client with authentication
- Error handling helpers
- Response formatting (JSON/Markdown)
- Pagination support

#### 2.3 Implement Tools

For each tool:

**Input Schema:**
- Use Zod (TypeScript) or Pydantic (Python)
- Include constraints and clear descriptions
- Add examples in field descriptions

**Output Schema:**
- Define `outputSchema` where possible for structured data
- Use `structuredContent` in tool responses (TypeScript SDK feature)
- Helps clients understand and process tool outputs

**Tool Description:**
- Concise summary of functionality
- Parameter descriptions
- Return type schema

**Implementation:**
- Async/await for I/O operations
- Proper error handling with actionable messages
- Support pagination where applicable
- Return both text content and structured data when using modern SDKs

**Annotations:**
- `readOnlyHint`: true/false
- `destructiveHint`: true/false
- `idempotentHint`: true/false
- `openWorldHint`: true/false

---

### Phase 3: Review and Test

#### 3.1 Code Quality

Review for:
- No duplicated code (DRY principle)
- Consistent error handling
- Full type coverage
- Clear tool descriptions

#### 3.2 Build and Test

**TypeScript:**
- Run `npm run build` to verify compilation
- Test with MCP Inspector: `npx @modelcontextprotocol/inspector`

**Python:**
- Verify syntax: `python -m py_compile your_server.py`
- Test with MCP Inspector

See language-specific guides for detailed testing approaches and quality checklists.

---

### Phase 4: Create Evaluations

After implementing your MCP server, create comprehensive evaluations to test its effectiveness.

**Load [✅ Evaluation Guide](./reference/evaluation.md) for complete evaluation guidelines.**

#### 4.1 Understand Evaluation Purpose

Use evaluations to test whether LLMs can effectively use your MCP server to answer realistic, complex questions.

#### 4.2 Create 10 Evaluation Questions

To create effective evaluations, follow the process outlined in the evaluation guide:

1. **Tool Inspection**: List available tools and understand their capabilities
2. **Content Exploration**: Use READ-ONLY operations to explore available data
3. **Question Generation**: Create 10 complex, realistic questions
4. **Answer Verification**: Solve each question yourself to verify answers

#### 4.3 Evaluation Requirements

Ensure each question is:
- **Independent**: Not dependent on other questions
- **Read-only**: Only non-destructive operations required
- **Complex**: Requiring multiple tool calls and deep exploration
- **Realistic**: Based on real use cases humans would care about
- **Verifiable**: Single, clear answer that can be verified by string comparison
- **Stable**: Answer won't change over time

#### 4.4 Output Format

Create an XML file with this structure:

```xml
<evaluation>
  <qa_pair>
    <question>Find discussions about AI model launches with animal codenames. One model needed a specific safety designation that uses the format ASL-X. What number X was being determined for the model named after a spotted wild cat?</question>
    <answer>3</answer>
  </qa_pair>
<!-- More qa_pairs... -->
</evaluation>
```

---

# Reference Files

## 📚 Documentation Library

Load these resources as needed during development:

### Core MCP Documentation (Load First)
- **MCP Protocol**: Start with sitemap at `https://modelcontextprotocol.io/sitemap.xml`, then fetch specific pages with `.md` suffix
- [📋 MCP Best Practices](./reference/mcp_best_practices.md) - Universal MCP guidelines including:
  - Server and tool naming conventions
  - Response format guidelines (JSON vs Markdown)
  - Pagination best practices
  - Transport selection (streamable HTTP vs stdio)
  - Security and error handling standards

### SDK Documentation (Load During Phase 1/2)
- **Python SDK**: Fetch from `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- **TypeScript SDK**: Fetch from `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`

### Language-Specific Implementation Guides (Load During Phase 2)
- [🐍 Python Implementation Guide](./reference/python_mcp_server.md) - Complete Python/FastMCP guide with:
  - Server initialization patterns
  - Pydantic model examples
  - Tool registration with `@mcp.tool`
  - Complete working examples
  - Quality checklist

- [⚡ TypeScript Implementation Guide](./reference/node_mcp_server.md) - Complete TypeScript guide with:
  - Project structure
  - Zod schema patterns
  - Tool registration with `server.registerTool`
  - Complete working examples
  - Quality checklist

### Evaluation Guide (Load During Phase 4)
- [✅ Evaluation Guide](./reference/evaluation.md) - Complete evaluation creation guide with:
  - Question creation guidelines
  - Answer verification strategies
  - XML format specifications
  - Example questions and answers
  - Running an evaluation with the provided scripts

---

## Bản dịch tiếng Việt

# Hướng dẫn phát triển MCP Server

## Tổng quan

Tạo các MCP (Model Context Protocol) server giúp LLM tương tác với các dịch vụ bên ngoài thông qua các tool được thiết kế tốt. Chất lượng của một MCP server được đo bằng việc nó hỗ trợ LLM hoàn thành các tác vụ thực tế tốt đến đâu.

---

# Quy trình

## 🚀 Quy trình làm việc tổng quan

Tạo một MCP server chất lượng cao bao gồm bốn giai đoạn chính:

### Giai đoạn 1: Nghiên cứu sâu và Lập kế hoạch

#### 1.1 Hiểu về Thiết kế MCP hiện đại

**Độ bao phủ API so với Tool quy trình làm việc (Workflow Tools):**
Cân bằng giữa việc bao phủ toàn diện các endpoint API với các tool quy trình chuyên biệt. Tool quy trình có thể tiện lợi hơn cho các tác vụ cụ thể, trong khi độ bao phủ toàn diện mang lại sự linh hoạt cho agent để kết hợp các thao tác. Hiệu năng khác nhau tùy theo client — một số client hưởng lợi từ việc thực thi code kết hợp các tool cơ bản, trong khi số khác hoạt động tốt hơn với các quy trình cấp cao hơn. Khi không chắc chắn, hãy ưu tiên độ bao phủ API toàn diện.

**Đặt tên Tool và Khả năng khám phá:**
Tên tool rõ ràng, mô tả đầy đủ giúp agent tìm đúng tool nhanh chóng. Dùng tiền tố nhất quán (ví dụ: `github_create_issue`, `github_list_repos`) và cách đặt tên hướng hành động.

**Quản lý Context:**
Agent hưởng lợi từ các mô tả tool ngắn gọn và khả năng lọc/phân trang kết quả. Thiết kế các tool trả về dữ liệu tập trung, liên quan. Một số client hỗ trợ thực thi code, giúp agent lọc và xử lý dữ liệu hiệu quả hơn.

**Thông báo lỗi có thể hành động:**
Thông báo lỗi nên hướng dẫn agent đến giải pháp với các đề xuất cụ thể và bước tiếp theo.

#### 1.2 Nghiên cứu tài liệu Giao thức MCP

**Điều hướng đặc tả MCP:**

Bắt đầu với sitemap để tìm các trang liên quan: `https://modelcontextprotocol.io/sitemap.xml`

Sau đó tải các trang cụ thể với hậu tố `.md` để lấy định dạng markdown (ví dụ: `https://modelcontextprotocol.io/specification/draft.md`).

Các trang quan trọng cần xem:
- Tổng quan đặc tả và kiến trúc
- Cơ chế transport (streamable HTTP, stdio)
- Định nghĩa tool, resource, và prompt

#### 1.3 Nghiên cứu tài liệu Framework

**Stack được khuyến nghị:**
- **Ngôn ngữ**: TypeScript (hỗ trợ SDK chất lượng cao và khả năng tương thích tốt trong nhiều môi trường thực thi, ví dụ MCPB. Ngoài ra, các model AI giỏi sinh code TypeScript, hưởng lợi từ mức độ sử dụng rộng rãi, kiểu tĩnh (static typing) và các công cụ linting tốt)
- **Transport**: Streamable HTTP cho server từ xa, dùng JSON không trạng thái (stateless) (đơn giản hơn để mở rộng và bảo trì, so với phiên có trạng thái và phản hồi dạng streaming). stdio cho server cục bộ.

**Tải tài liệu framework:**

- **Thực hành tốt nhất cho MCP**: [📋 Xem Best Practices](./reference/mcp_best_practices.md) - Hướng dẫn cốt lõi

**Đối với TypeScript (khuyến nghị):**
- **TypeScript SDK**: Dùng WebFetch để tải `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`
- [⚡ Hướng dẫn TypeScript](./reference/node_mcp_server.md) - Các pattern và ví dụ TypeScript

**Đối với Python:**
- **Python SDK**: Dùng WebFetch để tải `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- [🐍 Hướng dẫn Python](./reference/python_mcp_server.md) - Các pattern và ví dụ Python

#### 1.4 Lập kế hoạch triển khai

**Hiểu về API:**
Xem tài liệu API của dịch vụ để xác định các endpoint chính, yêu cầu xác thực, và các mô hình dữ liệu. Dùng tìm kiếm web và WebFetch khi cần.

**Lựa chọn Tool:**
Ưu tiên độ bao phủ API toàn diện. Liệt kê các endpoint cần triển khai, bắt đầu từ các thao tác phổ biến nhất.

---

### Giai đoạn 2: Triển khai

#### 2.1 Thiết lập cấu trúc dự án

Xem hướng dẫn theo từng ngôn ngữ để thiết lập dự án:
- [⚡ Hướng dẫn TypeScript](./reference/node_mcp_server.md) - Cấu trúc dự án, package.json, tsconfig.json
- [🐍 Hướng dẫn Python](./reference/python_mcp_server.md) - Tổ chức module, các phụ thuộc

#### 2.2 Triển khai hạ tầng lõi

Tạo các tiện ích dùng chung:
- API client có xác thực
- Các hàm hỗ trợ xử lý lỗi
- Định dạng phản hồi (JSON/Markdown)
- Hỗ trợ phân trang

#### 2.3 Triển khai các Tool

Với mỗi tool:

**Schema đầu vào:**
- Dùng Zod (TypeScript) hoặc Pydantic (Python)
- Bao gồm các ràng buộc và mô tả rõ ràng
- Thêm ví dụ trong mô tả trường

**Schema đầu ra:**
- Định nghĩa `outputSchema` khi có thể cho dữ liệu có cấu trúc
- Dùng `structuredContent` trong phản hồi tool (tính năng của TypeScript SDK)
- Giúp client hiểu và xử lý đầu ra của tool

**Mô tả Tool:**
- Tóm tắt ngắn gọn về chức năng
- Mô tả tham số
- Schema kiểu trả về

**Triển khai:**
- Dùng Async/await cho các thao tác I/O
- Xử lý lỗi đúng cách với thông báo có thể hành động
- Hỗ trợ phân trang khi phù hợp
- Trả về cả nội dung text và dữ liệu có cấu trúc khi dùng SDK hiện đại

**Chú thích (Annotations):**
- `readOnlyHint`: true/false
- `destructiveHint`: true/false
- `idempotentHint`: true/false
- `openWorldHint`: true/false

---

### Giai đoạn 3: Review và Kiểm thử

#### 3.1 Chất lượng Code

Review để đảm bảo:
- Không có code trùng lặp (nguyên tắc DRY)
- Xử lý lỗi nhất quán
- Độ bao phủ kiểu (type) đầy đủ
- Mô tả tool rõ ràng

#### 3.2 Build và Kiểm thử

**TypeScript:**
- Chạy `npm run build` để xác minh việc biên dịch
- Kiểm thử với MCP Inspector: `npx @modelcontextprotocol/inspector`

**Python:**
- Xác minh cú pháp: `python -m py_compile your_server.py`
- Kiểm thử với MCP Inspector

Xem hướng dẫn theo từng ngôn ngữ để biết chi tiết về cách kiểm thử và checklist chất lượng.

---

### Giai đoạn 4: Tạo bộ đánh giá (Evaluations)

Sau khi triển khai MCP server, hãy tạo các bộ đánh giá toàn diện để kiểm tra tính hiệu quả của nó.

**Tải [✅ Evaluation Guide](./reference/evaluation.md) để biết đầy đủ hướng dẫn đánh giá.**

#### 4.1 Hiểu mục đích của việc đánh giá

Dùng các bộ đánh giá để kiểm tra xem LLM có thể sử dụng hiệu quả MCP server của bạn để trả lời các câu hỏi thực tế, phức tạp hay không.

#### 4.2 Tạo 10 câu hỏi đánh giá

Để tạo các bộ đánh giá hiệu quả, làm theo quy trình được nêu trong hướng dẫn đánh giá:

1. **Kiểm tra Tool**: Liệt kê các tool có sẵn và hiểu khả năng của chúng
2. **Khám phá Nội dung**: Dùng các thao tác CHỈ ĐỌC (READ-ONLY) để khám phá dữ liệu có sẵn
3. **Tạo Câu hỏi**: Tạo 10 câu hỏi phức tạp, thực tế
4. **Xác minh Câu trả lời**: Tự giải từng câu hỏi để xác minh đáp án

#### 4.3 Yêu cầu đối với bộ đánh giá

Đảm bảo mỗi câu hỏi đều:
- **Độc lập**: Không phụ thuộc vào các câu hỏi khác
- **Chỉ đọc**: Chỉ cần các thao tác không phá hủy dữ liệu
- **Phức tạp**: Yêu cầu nhiều lệnh gọi tool và khám phá sâu
- **Thực tế**: Dựa trên các trường hợp sử dụng thực tế mà con người quan tâm
- **Có thể xác minh**: Có một đáp án duy nhất, rõ ràng, có thể xác minh bằng so sánh chuỗi
- **Ổn định**: Đáp án không thay đổi theo thời gian

#### 4.4 Định dạng đầu ra

Tạo một file XML với cấu trúc sau:

```xml
<evaluation>
  <qa_pair>
    <question>Find discussions about AI model launches with animal codenames. One model needed a specific safety designation that uses the format ASL-X. What number X was being determined for the model named after a spotted wild cat?</question>
    <answer>3</answer>
  </qa_pair>
<!-- More qa_pairs... -->
</evaluation>
```

---

# Các file tham khảo

## 📚 Thư viện tài liệu

Tải các tài nguyên này khi cần trong quá trình phát triển:

### Tài liệu MCP cốt lõi (Tải trước tiên)
- **Giao thức MCP**: Bắt đầu với sitemap tại `https://modelcontextprotocol.io/sitemap.xml`, sau đó tải các trang cụ thể với hậu tố `.md`
- [📋 MCP Best Practices](./reference/mcp_best_practices.md) - Hướng dẫn MCP phổ quát bao gồm:
  - Quy ước đặt tên server và tool
  - Hướng dẫn định dạng phản hồi (JSON so với Markdown)
  - Thực hành tốt nhất cho phân trang
  - Lựa chọn transport (streamable HTTP so với stdio)
  - Tiêu chuẩn bảo mật và xử lý lỗi

### Tài liệu SDK (Tải trong Giai đoạn 1/2)
- **Python SDK**: Tải từ `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- **TypeScript SDK**: Tải từ `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`

### Hướng dẫn triển khai theo từng ngôn ngữ (Tải trong Giai đoạn 2)
- [🐍 Hướng dẫn triển khai Python](./reference/python_mcp_server.md) - Hướng dẫn Python/FastMCP đầy đủ với:
  - Các pattern khởi tạo server
  - Ví dụ model Pydantic
  - Đăng ký tool với `@mcp.tool`
  - Các ví dụ hoạt động hoàn chỉnh
  - Checklist chất lượng

- [⚡ Hướng dẫn triển khai TypeScript](./reference/node_mcp_server.md) - Hướng dẫn TypeScript đầy đủ với:
  - Cấu trúc dự án
  - Các pattern schema Zod
  - Đăng ký tool với `server.registerTool`
  - Các ví dụ hoạt động hoàn chỉnh
  - Checklist chất lượng

### Hướng dẫn đánh giá (Tải trong Giai đoạn 4)
- [✅ Evaluation Guide](./reference/evaluation.md) - Hướng dẫn tạo bộ đánh giá đầy đủ với:
  - Hướng dẫn tạo câu hỏi
  - Chiến lược xác minh câu trả lời
  - Đặc tả định dạng XML
  - Ví dụ câu hỏi và câu trả lời
  - Chạy một bộ đánh giá với các script được cung cấp
