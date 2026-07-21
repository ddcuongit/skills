# MCP Server Best Practices

## Quick Reference

### Server Naming
- **Python**: `{service}_mcp` (e.g., `slack_mcp`)
- **Node/TypeScript**: `{service}-mcp-server` (e.g., `slack-mcp-server`)

### Tool Naming
- Use snake_case with service prefix
- Format: `{service}_{action}_{resource}`
- Example: `slack_send_message`, `github_create_issue`

### Response Formats
- Support both JSON and Markdown formats
- JSON for programmatic processing
- Markdown for human readability

### Pagination
- Always respect `limit` parameter
- Return `has_more`, `next_offset`, `total_count`
- Default to 20-50 items

### Transport
- **Streamable HTTP**: For remote servers, multi-client scenarios
- **stdio**: For local integrations, command-line tools
- Avoid SSE (deprecated in favor of streamable HTTP)

---

## Server Naming Conventions

Follow these standardized naming patterns:

**Python**: Use format `{service}_mcp` (lowercase with underscores)
- Examples: `slack_mcp`, `github_mcp`, `jira_mcp`

**Node/TypeScript**: Use format `{service}-mcp-server` (lowercase with hyphens)
- Examples: `slack-mcp-server`, `github-mcp-server`, `jira-mcp-server`

The name should be general, descriptive of the service being integrated, easy to infer from the task description, and without version numbers.

---

## Tool Naming and Design

### Tool Naming

1. **Use snake_case**: `search_users`, `create_project`, `get_channel_info`
2. **Include service prefix**: Anticipate that your MCP server may be used alongside other MCP servers
   - Use `slack_send_message` instead of just `send_message`
   - Use `github_create_issue` instead of just `create_issue`
3. **Be action-oriented**: Start with verbs (get, list, search, create, etc.)
4. **Be specific**: Avoid generic names that could conflict with other servers

### Tool Design

- Tool descriptions must narrowly and unambiguously describe functionality
- Descriptions must precisely match actual functionality
- Provide tool annotations (readOnlyHint, destructiveHint, idempotentHint, openWorldHint)
- Keep tool operations focused and atomic

---

## Response Formats

All tools that return data should support multiple formats:

### JSON Format (`response_format="json"`)
- Machine-readable structured data
- Include all available fields and metadata
- Consistent field names and types
- Use for programmatic processing

### Markdown Format (`response_format="markdown"`, typically default)
- Human-readable formatted text
- Use headers, lists, and formatting for clarity
- Convert timestamps to human-readable format
- Show display names with IDs in parentheses
- Omit verbose metadata

---

## Pagination

For tools that list resources:

- **Always respect the `limit` parameter**
- **Implement pagination**: Use `offset` or cursor-based pagination
- **Return pagination metadata**: Include `has_more`, `next_offset`/`next_cursor`, `total_count`
- **Never load all results into memory**: Especially important for large datasets
- **Default to reasonable limits**: 20-50 items is typical

Example pagination response:
```json
{
  "total": 150,
  "count": 20,
  "offset": 0,
  "items": [...],
  "has_more": true,
  "next_offset": 20
}
```

---

## Transport Options

### Streamable HTTP

**Best for**: Remote servers, web services, multi-client scenarios

**Characteristics**:
- Bidirectional communication over HTTP
- Supports multiple simultaneous clients
- Can be deployed as a web service
- Enables server-to-client notifications

**Use when**:
- Serving multiple clients simultaneously
- Deploying as a cloud service
- Integration with web applications

### stdio

**Best for**: Local integrations, command-line tools

**Characteristics**:
- Standard input/output stream communication
- Simple setup, no network configuration needed
- Runs as a subprocess of the client

**Use when**:
- Building tools for local development environments
- Integrating with desktop applications
- Single-user, single-session scenarios

**Note**: stdio servers should NOT log to stdout (use stderr for logging)

### Transport Selection

| Criterion | stdio | Streamable HTTP |
|-----------|-------|-----------------|
| **Deployment** | Local | Remote |
| **Clients** | Single | Multiple |
| **Complexity** | Low | Medium |
| **Real-time** | No | Yes |

---

## Security Best Practices

### Authentication and Authorization

**OAuth 2.1**:
- Use secure OAuth 2.1 with certificates from recognized authorities
- Validate access tokens before processing requests
- Only accept tokens specifically intended for your server

**API Keys**:
- Store API keys in environment variables, never in code
- Validate keys on server startup
- Provide clear error messages when authentication fails

### Input Validation

- Sanitize file paths to prevent directory traversal
- Validate URLs and external identifiers
- Check parameter sizes and ranges
- Prevent command injection in system calls
- Use schema validation (Pydantic/Zod) for all inputs

### Error Handling

- Don't expose internal errors to clients
- Log security-relevant errors server-side
- Provide helpful but not revealing error messages
- Clean up resources after errors

### DNS Rebinding Protection

For streamable HTTP servers running locally:
- Enable DNS rebinding protection
- Validate the `Origin` header on all incoming connections
- Bind to `127.0.0.1` rather than `0.0.0.0`

---

## Tool Annotations

Provide annotations to help clients understand tool behavior:

| Annotation | Type | Default | Description |
|-----------|------|---------|-------------|
| `readOnlyHint` | boolean | false | Tool does not modify its environment |
| `destructiveHint` | boolean | true | Tool may perform destructive updates |
| `idempotentHint` | boolean | false | Repeated calls with same args have no additional effect |
| `openWorldHint` | boolean | true | Tool interacts with external entities |

**Important**: Annotations are hints, not security guarantees. Clients should not make security-critical decisions based solely on annotations.

---

## Error Handling

- Use standard JSON-RPC error codes
- Report tool errors within result objects (not protocol-level errors)
- Provide helpful, specific error messages with suggested next steps
- Don't expose internal implementation details
- Clean up resources properly on errors

Example error handling:
```typescript
try {
  const result = performOperation();
  return { content: [{ type: "text", text: result }] };
} catch (error) {
  return {
    isError: true,
    content: [{
      type: "text",
      text: `Error: ${error.message}. Try using filter='active_only' to reduce results.`
    }]
  };
}
```

---

## Testing Requirements

Comprehensive testing should cover:

- **Functional testing**: Verify correct execution with valid/invalid inputs
- **Integration testing**: Test interaction with external systems
- **Security testing**: Validate auth, input sanitization, rate limiting
- **Performance testing**: Check behavior under load, timeouts
- **Error handling**: Ensure proper error reporting and cleanup

---

## Documentation Requirements

- Provide clear documentation of all tools and capabilities
- Include working examples (at least 3 per major feature)
- Document security considerations
- Specify required permissions and access levels
- Document rate limits and performance characteristics

---

## Bản dịch tiếng Việt

# Các Thực hành Tốt nhất cho MCP Server

## Tham khảo nhanh

### Đặt tên server
- **Python**: `{service}_mcp` (ví dụ: `slack_mcp`)
- **Node/TypeScript**: `{service}-mcp-server` (ví dụ: `slack-mcp-server`)

### Đặt tên tool
- Dùng snake_case với tiền tố tên service
- Định dạng: `{service}_{action}_{resource}`
- Ví dụ: `slack_send_message`, `github_create_issue`

### Định dạng phản hồi
- Hỗ trợ cả định dạng JSON và Markdown
- JSON để xử lý bằng chương trình (programmatic processing)
- Markdown để con người dễ đọc

### Phân trang (Pagination)
- Luôn tôn trọng tham số `limit`
- Trả về `has_more`, `next_offset`, `total_count`
- Mặc định 20-50 mục

### Transport
- **Streamable HTTP**: Dành cho server từ xa, kịch bản đa client
- **stdio**: Dành cho tích hợp cục bộ, công cụ dòng lệnh
- Tránh dùng SSE (đã lỗi thời, thay bằng streamable HTTP)

---

## Quy ước đặt tên server

Tuân theo các mẫu đặt tên chuẩn hóa sau:

**Python**: Dùng định dạng `{service}_mcp` (chữ thường với dấu gạch dưới)
- Ví dụ: `slack_mcp`, `github_mcp`, `jira_mcp`

**Node/TypeScript**: Dùng định dạng `{service}-mcp-server` (chữ thường với dấu gạch ngang)
- Ví dụ: `slack-mcp-server`, `github-mcp-server`, `jira-mcp-server`

Tên nên mang tính tổng quát, mô tả rõ service được tích hợp, dễ suy ra từ mô tả tác vụ, và không kèm số phiên bản.

---

## Đặt tên và thiết kế tool

### Đặt tên tool

1. **Dùng snake_case**: `search_users`, `create_project`, `get_channel_info`
2. **Kèm tiền tố tên service**: Dự đoán trước rằng MCP server của bạn có thể được dùng cùng với các MCP server khác
   - Dùng `slack_send_message` thay vì chỉ `send_message`
   - Dùng `github_create_issue` thay vì chỉ `create_issue`
3. **Hướng theo hành động**: Bắt đầu bằng động từ (get, list, search, create, v.v.)
4. **Cụ thể**: Tránh các tên chung chung có thể xung đột với server khác

### Thiết kế tool

- Mô tả tool phải mô tả chức năng một cách hẹp và không mơ hồ
- Mô tả phải khớp chính xác với chức năng thực tế
- Cung cấp các annotation cho tool (readOnlyHint, destructiveHint, idempotentHint, openWorldHint)
- Giữ các thao tác của tool tập trung và nguyên tử (atomic)

---

## Định dạng phản hồi

Tất cả các tool trả về dữ liệu nên hỗ trợ nhiều định dạng:

### Định dạng JSON (`response_format="json"`)
- Dữ liệu có cấu trúc, máy đọc được
- Bao gồm tất cả các trường và metadata có sẵn
- Tên trường và kiểu dữ liệu nhất quán
- Dùng để xử lý bằng chương trình

### Định dạng Markdown (`response_format="markdown"`, thường là mặc định)
- Văn bản định dạng, dễ đọc đối với con người
- Dùng heading, danh sách, và định dạng để rõ ràng hơn
- Chuyển timestamp sang định dạng dễ đọc đối với con người
- Hiển thị tên hiển thị (display name) kèm ID trong ngoặc đơn
- Lược bỏ metadata dài dòng

---

## Phân trang (Pagination)

Đối với các tool liệt kê tài nguyên:

- **Luôn tôn trọng tham số `limit`**
- **Triển khai phân trang**: Dùng phân trang kiểu `offset` hoặc cursor-based
- **Trả về metadata phân trang**: Bao gồm `has_more`, `next_offset`/`next_cursor`, `total_count`
- **Không bao giờ tải toàn bộ kết quả vào bộ nhớ**: Đặc biệt quan trọng với tập dữ liệu lớn
- **Mặc định các giới hạn hợp lý**: Thường là 20-50 mục

Ví dụ phản hồi phân trang:
```json
{
  "total": 150,
  "count": 20,
  "offset": 0,
  "items": [...],
  "has_more": true,
  "next_offset": 20
}
```

---

## Các tùy chọn Transport

### Streamable HTTP

**Phù hợp nhất cho**: Server từ xa, dịch vụ web, kịch bản đa client

**Đặc điểm**:
- Giao tiếp hai chiều qua HTTP
- Hỗ trợ nhiều client đồng thời
- Có thể triển khai như một dịch vụ web
- Cho phép server gửi thông báo đến client

**Sử dụng khi**:
- Phục vụ nhiều client cùng lúc
- Triển khai như một dịch vụ cloud
- Tích hợp với các ứng dụng web

### stdio

**Phù hợp nhất cho**: Tích hợp cục bộ, công cụ dòng lệnh

**Đặc điểm**:
- Giao tiếp qua luồng input/output chuẩn
- Thiết lập đơn giản, không cần cấu hình mạng
- Chạy như một subprocess của client

**Sử dụng khi**:
- Xây dựng công cụ cho môi trường phát triển cục bộ
- Tích hợp với ứng dụng desktop
- Kịch bản đơn người dùng, đơn phiên (single-session)

**Lưu ý**: Server stdio KHÔNG được ghi log ra stdout (dùng stderr để ghi log)

### Lựa chọn Transport

| Tiêu chí | stdio | Streamable HTTP |
|-----------|-------|-----------------|
| **Triển khai** | Cục bộ | Từ xa |
| **Client** | Đơn | Nhiều |
| **Độ phức tạp** | Thấp | Trung bình |
| **Thời gian thực** | Không | Có |

---

## Các thực hành tốt nhất về bảo mật

### Xác thực và Ủy quyền (Authentication and Authorization)

**OAuth 2.1**:
- Sử dụng OAuth 2.1 an toàn với chứng chỉ từ các nhà cung cấp uy tín
- Xác thực access token trước khi xử lý request
- Chỉ chấp nhận token được cấp riêng cho server của bạn

**API Key**:
- Lưu API key trong biến môi trường, không bao giờ lưu trong code
- Xác thực key khi server khởi động
- Cung cấp thông báo lỗi rõ ràng khi xác thực thất bại

### Xác thực đầu vào (Input Validation)

- Làm sạch (sanitize) đường dẫn file để tránh directory traversal
- Xác thực URL và các định danh bên ngoài
- Kiểm tra kích thước và phạm vi tham số
- Ngăn chặn command injection trong các lệnh gọi hệ thống
- Dùng schema validation (Pydantic/Zod) cho tất cả input

### Xử lý lỗi

- Không để lộ lỗi nội bộ cho client
- Ghi log các lỗi liên quan đến bảo mật ở phía server
- Cung cấp thông báo lỗi hữu ích nhưng không tiết lộ thông tin nhạy cảm
- Dọn dẹp tài nguyên sau khi xảy ra lỗi

### Chống DNS Rebinding

Đối với các server streamable HTTP chạy cục bộ:
- Bật tính năng chống DNS rebinding
- Xác thực header `Origin` trên mọi kết nối đến
- Bind vào `127.0.0.1` thay vì `0.0.0.0`

---

## Annotation của tool

Cung cấp các annotation để giúp client hiểu hành vi của tool:

| Annotation | Kiểu | Mặc định | Mô tả |
|-----------|------|---------|-------------|
| `readOnlyHint` | boolean | false | Tool không làm thay đổi môi trường của nó |
| `destructiveHint` | boolean | true | Tool có thể thực hiện cập nhật mang tính phá hủy |
| `idempotentHint` | boolean | false | Gọi lặp lại với cùng tham số không gây thêm hiệu ứng phụ |
| `openWorldHint` | boolean | true | Tool tương tác với các thực thể bên ngoài |

**Quan trọng**: Các annotation chỉ là gợi ý (hint), không phải đảm bảo về bảo mật. Client không nên đưa ra các quyết định quan trọng về bảo mật chỉ dựa trên annotation.

---

## Xử lý lỗi

- Sử dụng mã lỗi JSON-RPC chuẩn
- Báo cáo lỗi của tool trong các đối tượng kết quả (result object) (không phải lỗi ở cấp giao thức)
- Cung cấp thông báo lỗi hữu ích, cụ thể kèm gợi ý bước tiếp theo
- Không để lộ chi tiết triển khai nội bộ
- Dọn dẹp tài nguyên đúng cách khi có lỗi

Ví dụ về xử lý lỗi:
```typescript
try {
  const result = performOperation();
  return { content: [{ type: "text", text: result }] };
} catch (error) {
  return {
    isError: true,
    content: [{
      type: "text",
      text: `Error: ${error.message}. Try using filter='active_only' to reduce results.`
    }]
  };
}
```

---

## Yêu cầu kiểm thử

Việc kiểm thử toàn diện nên bao gồm:

- **Kiểm thử chức năng (Functional testing)**: Xác minh thực thi đúng với input hợp lệ/không hợp lệ
- **Kiểm thử tích hợp (Integration testing)**: Kiểm tra tương tác với hệ thống bên ngoài
- **Kiểm thử bảo mật (Security testing)**: Xác thực auth, làm sạch input, giới hạn tốc độ (rate limiting)
- **Kiểm thử hiệu năng (Performance testing)**: Kiểm tra hành vi dưới tải, timeout
- **Xử lý lỗi**: Đảm bảo báo cáo lỗi và dọn dẹp đúng cách

---

## Yêu cầu tài liệu

- Cung cấp tài liệu rõ ràng về tất cả tool và khả năng
- Bao gồm các ví dụ hoạt động được (ít nhất 3 ví dụ cho mỗi tính năng chính)
- Ghi lại các cân nhắc về bảo mật
- Xác định rõ các quyền và mức truy cập cần thiết
- Ghi lại rate limit và đặc điểm hiệu năng
