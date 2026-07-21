# MCP Server Evaluation Guide

## Overview

This document provides guidance on creating comprehensive evaluations for MCP servers. Evaluations test whether LLMs can effectively use your MCP server to answer realistic, complex questions using only the tools provided.

---

## Quick Reference

### Evaluation Requirements
- Create 10 human-readable questions
- Questions must be READ-ONLY, INDEPENDENT, NON-DESTRUCTIVE
- Each question requires multiple tool calls (potentially dozens)
- Answers must be single, verifiable values
- Answers must be STABLE (won't change over time)

### Output Format
```xml
<evaluation>
   <qa_pair>
      <question>Your question here</question>
      <answer>Single verifiable answer</answer>
   </qa_pair>
</evaluation>
```

---

## Purpose of Evaluations

The measure of quality of an MCP server is NOT how well or comprehensively the server implements tools, but how well these implementations (input/output schemas, docstrings/descriptions, functionality) enable LLMs with no other context and access ONLY to the MCP servers to answer realistic and difficult questions.

## Evaluation Overview

Create 10 human-readable questions requiring ONLY READ-ONLY, INDEPENDENT, NON-DESTRUCTIVE, and IDEMPOTENT operations to answer. Each question should be:
- Realistic
- Clear and concise
- Unambiguous
- Complex, requiring potentially dozens of tool calls or steps
- Answerable with a single, verifiable value that you identify in advance

## Question Guidelines

### Core Requirements

1. **Questions MUST be independent**
   - Each question should NOT depend on the answer to any other question
   - Should not assume prior write operations from processing another question

2. **Questions MUST require ONLY NON-DESTRUCTIVE AND IDEMPOTENT tool use**
   - Should not instruct or require modifying state to arrive at the correct answer

3. **Questions must be REALISTIC, CLEAR, CONCISE, and COMPLEX**
   - Must require another LLM to use multiple (potentially dozens of) tools or steps to answer

### Complexity and Depth

4. **Questions must require deep exploration**
   - Consider multi-hop questions requiring multiple sub-questions and sequential tool calls
   - Each step should benefit from information found in previous questions

5. **Questions may require extensive paging**
   - May need paging through multiple pages of results
   - May require querying old data (1-2 years out-of-date) to find niche information
   - The questions must be DIFFICULT

6. **Questions must require deep understanding**
   - Rather than surface-level knowledge
   - May pose complex ideas as True/False questions requiring evidence
   - May use multiple-choice format where LLM must search different hypotheses

7. **Questions must not be solvable with straightforward keyword search**
   - Do not include specific keywords from the target content
   - Use synonyms, related concepts, or paraphrases
   - Require multiple searches, analyzing multiple related items, extracting context, then deriving the answer

### Tool Testing

8. **Questions should stress-test tool return values**
   - May elicit tools returning large JSON objects or lists, overwhelming the LLM
   - Should require understanding multiple modalities of data:
     - IDs and names
     - Timestamps and datetimes (months, days, years, seconds)
     - File IDs, names, extensions, and mimetypes
     - URLs, GIDs, etc.
   - Should probe the tool's ability to return all useful forms of data

9. **Questions should MOSTLY reflect real human use cases**
   - The kinds of information retrieval tasks that HUMANS assisted by an LLM would care about

10. **Questions may require dozens of tool calls**
    - This challenges LLMs with limited context
    - Encourages MCP server tools to reduce information returned

11. **Include ambiguous questions**
    - May be ambiguous OR require difficult decisions on which tools to call
    - Force the LLM to potentially make mistakes or misinterpret
    - Ensure that despite AMBIGUITY, there is STILL A SINGLE VERIFIABLE ANSWER

### Stability

12. **Questions must be designed so the answer DOES NOT CHANGE**
    - Do not ask questions that rely on "current state" which is dynamic
    - For example, do not count:
      - Number of reactions to a post
      - Number of replies to a thread
      - Number of members in a channel

13. **DO NOT let the MCP server RESTRICT the kinds of questions you create**
    - Create challenging and complex questions
    - Some may not be solvable with the available MCP server tools
    - Questions may require specific output formats (datetime vs. epoch time, JSON vs. MARKDOWN)
    - Questions may require dozens of tool calls to complete

## Answer Guidelines

### Verification

1. **Answers must be VERIFIABLE via direct string comparison**
   - If the answer can be re-written in many formats, clearly specify the output format in the QUESTION
   - Examples: "Use YYYY/MM/DD.", "Respond True or False.", "Answer A, B, C, or D and nothing else."
   - Answer should be a single VERIFIABLE value such as:
     - User ID, user name, display name, first name, last name
     - Channel ID, channel name
     - Message ID, string
     - URL, title
     - Numerical quantity
     - Timestamp, datetime
     - Boolean (for True/False questions)
     - Email address, phone number
     - File ID, file name, file extension
     - Multiple choice answer
   - Answers must not require special formatting or complex, structured output
   - Answer will be verified using DIRECT STRING COMPARISON

### Readability

2. **Answers should generally prefer HUMAN-READABLE formats**
   - Examples: names, first name, last name, datetime, file name, message string, URL, yes/no, true/false, a/b/c/d
   - Rather than opaque IDs (though IDs are acceptable)
   - The VAST MAJORITY of answers should be human-readable

### Stability

3. **Answers must be STABLE/STATIONARY**
   - Look at old content (e.g., conversations that have ended, projects that have launched, questions answered)
   - Create QUESTIONS based on "closed" concepts that will always return the same answer
   - Questions may ask to consider a fixed time window to insulate from non-stationary answers
   - Rely on context UNLIKELY to change
   - Example: if finding a paper name, be SPECIFIC enough so answer is not confused with papers published later

4. **Answers must be CLEAR and UNAMBIGUOUS**
   - Questions must be designed so there is a single, clear answer
   - Answer can be derived from using the MCP server tools

### Diversity

5. **Answers must be DIVERSE**
   - Answer should be a single VERIFIABLE value in diverse modalities and formats
   - User concept: user ID, user name, display name, first name, last name, email address, phone number
   - Channel concept: channel ID, channel name, channel topic
   - Message concept: message ID, message string, timestamp, month, day, year

6. **Answers must NOT be complex structures**
   - Not a list of values
   - Not a complex object
   - Not a list of IDs or strings
   - Not natural language text
   - UNLESS the answer can be straightforwardly verified using DIRECT STRING COMPARISON
   - And can be realistically reproduced
   - It should be unlikely that an LLM would return the same list in any other order or format

## Evaluation Process

### Step 1: Documentation Inspection

Read the documentation of the target API to understand:
- Available endpoints and functionality
- If ambiguity exists, fetch additional information from the web
- Parallelize this step AS MUCH AS POSSIBLE
- Ensure each subagent is ONLY examining documentation from the file system or on the web

### Step 2: Tool Inspection

List the tools available in the MCP server:
- Inspect the MCP server directly
- Understand input/output schemas, docstrings, and descriptions
- WITHOUT calling the tools themselves at this stage

### Step 3: Developing Understanding

Repeat steps 1 & 2 until you have a good understanding:
- Iterate multiple times
- Think about the kinds of tasks you want to create
- Refine your understanding
- At NO stage should you READ the code of the MCP server implementation itself
- Use your intuition and understanding to create reasonable, realistic, but VERY challenging tasks

### Step 4: Read-Only Content Inspection

After understanding the API and tools, USE the MCP server tools:
- Inspect content using READ-ONLY and NON-DESTRUCTIVE operations ONLY
- Goal: identify specific content (e.g., users, channels, messages, projects, tasks) for creating realistic questions
- Should NOT call any tools that modify state
- Will NOT read the code of the MCP server implementation itself
- Parallelize this step with individual sub-agents pursuing independent explorations
- Ensure each subagent is only performing READ-ONLY, NON-DESTRUCTIVE, and IDEMPOTENT operations
- BE CAREFUL: SOME TOOLS may return LOTS OF DATA which would cause you to run out of CONTEXT
- Make INCREMENTAL, SMALL, AND TARGETED tool calls for exploration
- In all tool call requests, use the `limit` parameter to limit results (<10)
- Use pagination

### Step 5: Task Generation

After inspecting the content, create 10 human-readable questions:
- An LLM should be able to answer these with the MCP server
- Follow all question and answer guidelines above

## Output Format

Each QA pair consists of a question and an answer. The output should be an XML file with this structure:

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
   <qa_pair>
      <question>Look for pull requests that modified files in the /api directory and were merged between January 1 and January 31, 2024. How many different contributors worked on these PRs?</question>
      <answer>7</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the repository with the most stars that was created before 2023. What is the repository name?</question>
      <answer>data-pipeline</answer>
   </qa_pair>
</evaluation>
```

## Evaluation Examples

### Good Questions

**Example 1: Multi-hop question requiring deep exploration (GitHub MCP)**
```xml
<qa_pair>
   <question>Find the repository that was archived in Q3 2023 and had previously been the most forked project in the organization. What was the primary programming language used in that repository?</question>
   <answer>Python</answer>
</qa_pair>
```

This question is good because:
- Requires multiple searches to find archived repositories
- Needs to identify which had the most forks before archival
- Requires examining repository details for the language
- Answer is a simple, verifiable value
- Based on historical (closed) data that won't change

**Example 2: Requires understanding context without keyword matching (Project Management MCP)**
```xml
<qa_pair>
   <question>Locate the initiative focused on improving customer onboarding that was completed in late 2023. The project lead created a retrospective document after completion. What was the lead's role title at that time?</question>
   <answer>Product Manager</answer>
</qa_pair>
```

This question is good because:
- Doesn't use specific project name ("initiative focused on improving customer onboarding")
- Requires finding completed projects from specific timeframe
- Needs to identify the project lead and their role
- Requires understanding context from retrospective documents
- Answer is human-readable and stable
- Based on completed work (won't change)

**Example 3: Complex aggregation requiring multiple steps (Issue Tracker MCP)**
```xml
<qa_pair>
   <question>Among all bugs reported in January 2024 that were marked as critical priority, which assignee resolved the highest percentage of their assigned bugs within 48 hours? Provide the assignee's username.</question>
   <answer>alex_eng</answer>
</qa_pair>
```

This question is good because:
- Requires filtering bugs by date, priority, and status
- Needs to group by assignee and calculate resolution rates
- Requires understanding timestamps to determine 48-hour windows
- Tests pagination (potentially many bugs to process)
- Answer is a single username
- Based on historical data from specific time period

**Example 4: Requires synthesis across multiple data types (CRM MCP)**
```xml
<qa_pair>
   <question>Find the account that upgraded from the Starter to Enterprise plan in Q4 2023 and had the highest annual contract value. What industry does this account operate in?</question>
   <answer>Healthcare</answer>
</qa_pair>
```

This question is good because:
- Requires understanding subscription tier changes
- Needs to identify upgrade events in specific timeframe
- Requires comparing contract values
- Must access account industry information
- Answer is simple and verifiable
- Based on completed historical transactions

### Poor Questions

**Example 1: Answer changes over time**
```xml
<qa_pair>
   <question>How many open issues are currently assigned to the engineering team?</question>
   <answer>47</answer>
</qa_pair>
```

This question is poor because:
- The answer will change as issues are created, closed, or reassigned
- Not based on stable/stationary data
- Relies on "current state" which is dynamic

**Example 2: Too easy with keyword search**
```xml
<qa_pair>
   <question>Find the pull request with title "Add authentication feature" and tell me who created it.</question>
   <answer>developer123</answer>
</qa_pair>
```

This question is poor because:
- Can be solved with a straightforward keyword search for exact title
- Doesn't require deep exploration or understanding
- No synthesis or analysis needed

**Example 3: Ambiguous answer format**
```xml
<qa_pair>
   <question>List all the repositories that have Python as their primary language.</question>
   <answer>repo1, repo2, repo3, data-pipeline, ml-tools</answer>
</qa_pair>
```

This question is poor because:
- Answer is a list that could be returned in any order
- Difficult to verify with direct string comparison
- LLM might format differently (JSON array, comma-separated, newline-separated)
- Better to ask for a specific aggregate (count) or superlative (most stars)

## Verification Process

After creating evaluations:

1. **Examine the XML file** to understand the schema
2. **Load each task instruction** and in parallel using the MCP server and tools, identify the correct answer by attempting to solve the task YOURSELF
3. **Flag any operations** that require WRITE or DESTRUCTIVE operations
4. **Accumulate all CORRECT answers** and replace any incorrect answers in the document
5. **Remove any `<qa_pair>`** that require WRITE or DESTRUCTIVE operations

Remember to parallelize solving tasks to avoid running out of context, then accumulate all answers and make changes to the file at the end.

## Tips for Creating Quality Evaluations

1. **Think Hard and Plan Ahead** before generating tasks
2. **Parallelize Where Opportunity Arises** to speed up the process and manage context
3. **Focus on Realistic Use Cases** that humans would actually want to accomplish
4. **Create Challenging Questions** that test the limits of the MCP server's capabilities
5. **Ensure Stability** by using historical data and closed concepts
6. **Verify Answers** by solving the questions yourself using the MCP server tools
7. **Iterate and Refine** based on what you learn during the process

---

# Running Evaluations

After creating your evaluation file, you can use the provided evaluation harness to test your MCP server.

## Setup

1. **Install Dependencies**

   ```bash
   pip install -r scripts/requirements.txt
   ```

   Or install manually:
   ```bash
   pip install anthropic mcp
   ```

2. **Set API Key**

   ```bash
   export ANTHROPIC_API_KEY=your_api_key_here
   ```

## Evaluation File Format

Evaluation files use XML format with `<qa_pair>` elements:

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
</evaluation>
```

## Running Evaluations

The evaluation script (`scripts/evaluation.py`) supports three transport types:

**Important:**
- **stdio transport**: The evaluation script automatically launches and manages the MCP server process for you. Do not run the server manually.
- **sse/http transports**: You must start the MCP server separately before running the evaluation. The script connects to the already-running server at the specified URL.

### 1. Local STDIO Server

For locally-run MCP servers (script launches the server automatically):

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  evaluation.xml
```

With environment variables:
```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  -e API_KEY=abc123 \
  -e DEBUG=true \
  evaluation.xml
```

### 2. Server-Sent Events (SSE)

For SSE-based MCP servers (you must start the server first):

```bash
python scripts/evaluation.py \
  -t sse \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  -H "X-Custom-Header: value" \
  evaluation.xml
```

### 3. HTTP (Streamable HTTP)

For HTTP-based MCP servers (you must start the server first):

```bash
python scripts/evaluation.py \
  -t http \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  evaluation.xml
```

## Command-Line Options

```
usage: evaluation.py [-h] [-t {stdio,sse,http}] [-m MODEL] [-c COMMAND]
                     [-a ARGS [ARGS ...]] [-e ENV [ENV ...]] [-u URL]
                     [-H HEADERS [HEADERS ...]] [-o OUTPUT]
                     eval_file

positional arguments:
  eval_file             Path to evaluation XML file

optional arguments:
  -h, --help            Show help message
  -t, --transport       Transport type: stdio, sse, or http (default: stdio)
  -m, --model           Claude model to use (default: claude-3-7-sonnet-20250219)
  -o, --output          Output file for report (default: print to stdout)

stdio options:
  -c, --command         Command to run MCP server (e.g., python, node)
  -a, --args            Arguments for the command (e.g., server.py)
  -e, --env             Environment variables in KEY=VALUE format

sse/http options:
  -u, --url             MCP server URL
  -H, --header          HTTP headers in 'Key: Value' format
```

## Output

The evaluation script generates a detailed report including:

- **Summary Statistics**:
  - Accuracy (correct/total)
  - Average task duration
  - Average tool calls per task
  - Total tool calls

- **Per-Task Results**:
  - Prompt and expected response
  - Actual response from the agent
  - Whether the answer was correct (✅/❌)
  - Duration and tool call details
  - Agent's summary of its approach
  - Agent's feedback on the tools

### Save Report to File

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_server.py \
  -o evaluation_report.md \
  evaluation.xml
```

## Complete Example Workflow

Here's a complete example of creating and running an evaluation:

1. **Create your evaluation file** (`my_evaluation.xml`):

```xml
<evaluation>
   <qa_pair>
      <question>Find the user who created the most issues in January 2024. What is their username?</question>
      <answer>alice_developer</answer>
   </qa_pair>
   <qa_pair>
      <question>Among all pull requests merged in Q1 2024, which repository had the highest number? Provide the repository name.</question>
      <answer>backend-api</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the project that was completed in December 2023 and had the longest duration from start to finish. How many days did it take?</question>
      <answer>127</answer>
   </qa_pair>
</evaluation>
```

2. **Install dependencies**:

```bash
pip install -r scripts/requirements.txt
export ANTHROPIC_API_KEY=your_api_key
```

3. **Run evaluation**:

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a github_mcp_server.py \
  -e GITHUB_TOKEN=ghp_xxx \
  -o github_eval_report.md \
  my_evaluation.xml
```

4. **Review the report** in `github_eval_report.md` to:
   - See which questions passed/failed
   - Read the agent's feedback on your tools
   - Identify areas for improvement
   - Iterate on your MCP server design

## Troubleshooting

### Connection Errors

If you get connection errors:
- **STDIO**: Verify the command and arguments are correct
- **SSE/HTTP**: Check the URL is accessible and headers are correct
- Ensure any required API keys are set in environment variables or headers

### Low Accuracy

If many evaluations fail:
- Review the agent's feedback for each task
- Check if tool descriptions are clear and comprehensive
- Verify input parameters are well-documented
- Consider whether tools return too much or too little data
- Ensure error messages are actionable

### Timeout Issues

If tasks are timing out:
- Use a more capable model (e.g., `claude-3-7-sonnet-20250219`)
- Check if tools are returning too much data
- Verify pagination is working correctly
- Consider simplifying complex questions

---

## Bản dịch tiếng Việt

# Hướng dẫn Đánh giá MCP Server

## Tổng quan

Tài liệu này cung cấp hướng dẫn về cách tạo các bộ đánh giá (evaluation) toàn diện cho MCP server. Các đánh giá kiểm tra xem LLM có thể sử dụng hiệu quả MCP server của bạn để trả lời các câu hỏi thực tế, phức tạp chỉ bằng các tool được cung cấp hay không.

---

## Tham khảo nhanh

### Yêu cầu đối với đánh giá
- Tạo 10 câu hỏi dễ đọc đối với con người (human-readable)
- Câu hỏi phải là READ-ONLY (chỉ đọc), INDEPENDENT (độc lập), NON-DESTRUCTIVE (không phá hủy)
- Mỗi câu hỏi yêu cầu nhiều lần gọi tool (có thể lên đến hàng chục lần)
- Câu trả lời phải là một giá trị đơn, có thể xác minh được
- Câu trả lời phải ỔN ĐỊNH (STABLE) (không thay đổi theo thời gian)

### Định dạng đầu ra
```xml
<evaluation>
   <qa_pair>
      <question>Câu hỏi của bạn ở đây</question>
      <answer>Câu trả lời đơn, có thể xác minh</answer>
   </qa_pair>
</evaluation>
```

---

## Mục đích của việc đánh giá

Thước đo chất lượng của một MCP server KHÔNG phải là server đó triển khai các tool tốt và toàn diện đến đâu, mà là các phần triển khai này (input/output schema, docstring/mô tả, chức năng) giúp LLM — không có ngữ cảnh nào khác và chỉ được truy cập vào MCP server — trả lời các câu hỏi thực tế và khó đến mức nào.

## Tổng quan về đánh giá

Tạo 10 câu hỏi dễ đọc đối với con người, chỉ yêu cầu các thao tác READ-ONLY, INDEPENDENT, NON-DESTRUCTIVE, và IDEMPOTENT (bất biến khi lặp lại) để trả lời. Mỗi câu hỏi nên:
- Thực tế
- Rõ ràng và súc tích
- Không mơ hồ (unambiguous)
- Phức tạp, yêu cầu có thể hàng chục lần gọi tool hoặc bước xử lý
- Có thể trả lời bằng một giá trị đơn, có thể xác minh mà bạn đã xác định trước

## Hướng dẫn về câu hỏi

### Yêu cầu cốt lõi

1. **Câu hỏi PHẢI độc lập**
   - Mỗi câu hỏi KHÔNG được phụ thuộc vào câu trả lời của câu hỏi khác
   - Không được giả định rằng đã có các thao tác ghi (write) trước đó từ việc xử lý câu hỏi khác

2. **Câu hỏi PHẢI chỉ yêu cầu sử dụng tool KHÔNG PHÁ HỦY VÀ BẤT BIẾN (IDEMPOTENT)**
   - Không được hướng dẫn hoặc yêu cầu thay đổi trạng thái (state) để đi đến câu trả lời đúng

3. **Câu hỏi phải THỰC TẾ, RÕ RÀNG, SÚC TÍCH, và PHỨC TẠP**
   - Phải yêu cầu một LLM khác sử dụng nhiều (có thể hàng chục) tool hoặc bước để trả lời

### Độ phức tạp và chiều sâu

4. **Câu hỏi phải yêu cầu khám phá sâu**
   - Cân nhắc các câu hỏi đa chặng (multi-hop) yêu cầu nhiều câu hỏi con và các lần gọi tool tuần tự
   - Mỗi bước nên tận dụng thông tin tìm được từ các câu hỏi trước đó

5. **Câu hỏi có thể yêu cầu phân trang (paging) sâu rộng**
   - Có thể cần lật qua nhiều trang kết quả
   - Có thể yêu cầu truy vấn dữ liệu cũ (lỗi thời 1-2 năm) để tìm thông tin hiếm/ngách
   - Câu hỏi phải KHÓ

6. **Câu hỏi phải yêu cầu hiểu biết sâu**
   - Thay vì kiến thức bề mặt
   - Có thể đặt các ý tưởng phức tạp dưới dạng câu hỏi Đúng/Sai yêu cầu bằng chứng
   - Có thể dùng định dạng trắc nghiệm mà LLM phải tìm kiếm các giả thuyết khác nhau

7. **Câu hỏi không được giải được chỉ bằng tìm kiếm từ khóa đơn giản**
   - Không đưa các từ khóa cụ thể từ nội dung mục tiêu vào câu hỏi
   - Sử dụng từ đồng nghĩa, khái niệm liên quan, hoặc diễn đạt lại
   - Yêu cầu nhiều lần tìm kiếm, phân tích nhiều mục liên quan, trích xuất ngữ cảnh, rồi mới suy ra câu trả lời

### Kiểm thử tool

8. **Câu hỏi nên stress-test (kiểm thử áp lực) giá trị trả về của tool**
   - Có thể khiến tool trả về các đối tượng JSON hoặc danh sách lớn, gây quá tải cho LLM
   - Nên yêu cầu hiểu nhiều dạng dữ liệu (modalities) khác nhau:
     - ID và tên
     - Timestamp và datetime (tháng, ngày, năm, giây)
     - File ID, tên file, phần mở rộng, và mimetype
     - URL, GID, v.v.
   - Nên kiểm tra khả năng của tool trong việc trả về mọi dạng dữ liệu hữu ích

9. **Câu hỏi nên PHẦN LỚN phản ánh các use case thực tế của con người**
   - Các loại tác vụ truy xuất thông tin mà CON NGƯỜI được LLM hỗ trợ sẽ quan tâm

10. **Câu hỏi có thể yêu cầu hàng chục lần gọi tool**
    - Điều này thách thức các LLM có context hạn chế
    - Khuyến khích các tool của MCP server giảm bớt lượng thông tin trả về

11. **Bao gồm các câu hỏi mơ hồ**
    - Có thể mơ hồ HOẶC yêu cầu quyết định khó về việc nên gọi tool nào
    - Buộc LLM có khả năng mắc lỗi hoặc hiểu sai
    - Đảm bảo rằng dù có SỰ MƠ HỒ, VẪN CÓ MỘT CÂU TRẢ LỜI DUY NHẤT CÓ THỂ XÁC MINH

### Tính ổn định

12. **Câu hỏi phải được thiết kế sao cho câu trả lời KHÔNG THAY ĐỔI**
    - Không đặt câu hỏi phụ thuộc vào "trạng thái hiện tại" vốn mang tính động
    - Ví dụ, không đếm:
      - Số lượng reaction của một bài đăng
      - Số lượng reply của một thread
      - Số lượng thành viên trong một channel

13. **KHÔNG để MCP server GIỚI HẠN loại câu hỏi bạn tạo ra**
    - Tạo các câu hỏi thách thức và phức tạp
    - Một số câu hỏi có thể không giải được bằng các tool hiện có của MCP server
    - Câu hỏi có thể yêu cầu định dạng đầu ra cụ thể (datetime hay epoch time, JSON hay MARKDOWN)
    - Câu hỏi có thể yêu cầu hàng chục lần gọi tool để hoàn thành

## Hướng dẫn về câu trả lời

### Xác minh

1. **Câu trả lời phải CÓ THỂ XÁC MINH qua so sánh chuỗi trực tiếp (direct string comparison)**
   - Nếu câu trả lời có thể được viết lại theo nhiều định dạng, hãy nêu rõ định dạng đầu ra trong CÂU HỎI
   - Ví dụ: "Dùng định dạng YYYY/MM/DD.", "Trả lời True hoặc False.", "Trả lời A, B, C, hoặc D và không gì khác."
   - Câu trả lời nên là một giá trị đơn CÓ THỂ XÁC MINH, chẳng hạn:
     - User ID, tên người dùng, tên hiển thị, tên, họ
     - Channel ID, tên channel
     - Message ID, chuỗi
     - URL, tiêu đề
     - Số lượng
     - Timestamp, datetime
     - Boolean (cho câu hỏi Đúng/Sai)
     - Email, số điện thoại
     - File ID, tên file, phần mở rộng file
     - Câu trả lời trắc nghiệm
   - Câu trả lời không được yêu cầu định dạng đặc biệt hoặc đầu ra có cấu trúc phức tạp
   - Câu trả lời sẽ được xác minh bằng SO SÁNH CHUỖI TRỰC TIẾP

### Khả năng đọc

2. **Câu trả lời nên ưu tiên các định dạng DỄ ĐỌC ĐỐI VỚI CON NGƯỜI**
   - Ví dụ: tên, tên riêng, họ, datetime, tên file, chuỗi message, URL, yes/no, true/false, a/b/c/d
   - Thay vì các ID không rõ ràng (mặc dù ID vẫn chấp nhận được)
   - PHẦN LỚN câu trả lời nên dễ đọc đối với con người

### Tính ổn định

3. **Câu trả lời phải ỔN ĐỊNH/BẤT BIẾN**
   - Xem xét nội dung cũ (ví dụ: cuộc trò chuyện đã kết thúc, dự án đã ra mắt, câu hỏi đã được trả lời)
   - Tạo CÂU HỎI dựa trên các khái niệm "đã đóng" (closed) để luôn trả về cùng một câu trả lời
   - Câu hỏi có thể yêu cầu xem xét một khung thời gian cố định để tránh câu trả lời không ổn định
   - Dựa vào ngữ cảnh KHÔNG CÓ KHẢ NĂNG thay đổi
   - Ví dụ: nếu tìm tên một bài báo, hãy CỤ THỂ đủ để câu trả lời không bị nhầm với các bài báo xuất bản sau đó

4. **Câu trả lời phải RÕ RÀNG và KHÔNG MƠ HỒ**
   - Câu hỏi phải được thiết kế sao cho chỉ có một câu trả lời duy nhất, rõ ràng
   - Câu trả lời có thể được suy ra bằng cách sử dụng các tool của MCP server

### Tính đa dạng

5. **Câu trả lời phải ĐA DẠNG**
   - Câu trả lời nên là một giá trị đơn CÓ THỂ XÁC MINH ở nhiều dạng và định dạng khác nhau
   - Khái niệm user: user ID, tên người dùng, tên hiển thị, tên, họ, email, số điện thoại
   - Khái niệm channel: channel ID, tên channel, chủ đề channel
   - Khái niệm message: message ID, chuỗi message, timestamp, tháng, ngày, năm

6. **Câu trả lời KHÔNG ĐƯỢC là cấu trúc phức tạp**
   - Không phải danh sách giá trị
   - Không phải đối tượng phức tạp
   - Không phải danh sách ID hoặc chuỗi
   - Không phải văn bản tự nhiên
   - TRỪ KHI câu trả lời có thể được xác minh một cách đơn giản bằng SO SÁNH CHUỖI TRỰC TIẾP
   - Và có thể được tái tạo lại một cách thực tế
   - Cần đảm bảo LLM khó có khả năng trả về cùng danh sách đó theo thứ tự hoặc định dạng khác

## Quy trình đánh giá

### Bước 1: Kiểm tra tài liệu (Documentation Inspection)

Đọc tài liệu của API mục tiêu để hiểu:
- Các endpoint và chức năng có sẵn
- Nếu có sự mơ hồ, hãy lấy thêm thông tin từ web
- Song song hóa (parallelize) bước này CÀNG NHIỀU CÀNG TỐT
- Đảm bảo mỗi subagent CHỈ xem xét tài liệu từ hệ thống file hoặc trên web

### Bước 2: Kiểm tra tool (Tool Inspection)

Liệt kê các tool có sẵn trong MCP server:
- Kiểm tra trực tiếp MCP server
- Hiểu input/output schema, docstring, và mô tả
- KHÔNG gọi các tool ở giai đoạn này

### Bước 3: Xây dựng hiểu biết (Developing Understanding)

Lặp lại bước 1 & 2 cho đến khi bạn có hiểu biết tốt:
- Lặp lại nhiều lần
- Suy nghĩ về các loại tác vụ bạn muốn tạo
- Tinh chỉnh hiểu biết của bạn
- Ở BẤT KỲ giai đoạn nào, bạn KHÔNG được ĐỌC mã nguồn triển khai của MCP server
- Sử dụng trực giác và hiểu biết của bạn để tạo ra các tác vụ hợp lý, thực tế, nhưng RẤT thách thức

### Bước 4: Kiểm tra nội dung chỉ đọc (Read-Only Content Inspection)

Sau khi hiểu API và các tool, SỬ DỤNG các tool của MCP server:
- Kiểm tra nội dung CHỈ bằng các thao tác READ-ONLY và NON-DESTRUCTIVE
- Mục tiêu: xác định nội dung cụ thể (ví dụ: người dùng, channel, message, dự án, task) để tạo câu hỏi thực tế
- KHÔNG được gọi bất kỳ tool nào làm thay đổi trạng thái
- SẼ KHÔNG đọc mã nguồn triển khai của MCP server
- Song song hóa bước này với các subagent riêng biệt thực hiện các khám phá độc lập
- Đảm bảo mỗi subagent chỉ thực hiện các thao tác READ-ONLY, NON-DESTRUCTIVE, và IDEMPOTENT
- HÃY CẨN THẬN: MỘT SỐ TOOL có thể trả về LƯỢNG DỮ LIỆU LỚN khiến bạn hết CONTEXT
- Thực hiện các lần gọi tool NHỎ, TĂNG DẦN, và CÓ MỤC TIÊU để khám phá
- Trong mọi yêu cầu gọi tool, dùng tham số `limit` để giới hạn kết quả (<10)
- Sử dụng phân trang (pagination)

### Bước 5: Tạo tác vụ (Task Generation)

Sau khi kiểm tra nội dung, tạo 10 câu hỏi dễ đọc đối với con người:
- Một LLM khác phải có thể trả lời những câu hỏi này bằng MCP server
- Tuân theo tất cả hướng dẫn về câu hỏi và câu trả lời ở trên

## Định dạng đầu ra

Mỗi cặp QA gồm một câu hỏi và một câu trả lời. Đầu ra nên là một file XML với cấu trúc này:

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
   <qa_pair>
      <question>Look for pull requests that modified files in the /api directory and were merged between January 1 and January 31, 2024. How many different contributors worked on these PRs?</question>
      <answer>7</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the repository with the most stars that was created before 2023. What is the repository name?</question>
      <answer>data-pipeline</answer>
   </qa_pair>
</evaluation>
```

## Ví dụ đánh giá

### Câu hỏi tốt

**Ví dụ 1: Câu hỏi đa chặng yêu cầu khám phá sâu (GitHub MCP)**
```xml
<qa_pair>
   <question>Find the repository that was archived in Q3 2023 and had previously been the most forked project in the organization. What was the primary programming language used in that repository?</question>
   <answer>Python</answer>
</qa_pair>
```

Câu hỏi này tốt vì:
- Yêu cầu nhiều lần tìm kiếm để tìm các repository đã lưu trữ (archived)
- Cần xác định repository nào có nhiều fork nhất trước khi lưu trữ
- Yêu cầu xem chi tiết repository để biết ngôn ngữ lập trình
- Câu trả lời là một giá trị đơn giản, có thể xác minh
- Dựa trên dữ liệu lịch sử (đã đóng) sẽ không thay đổi

**Ví dụ 2: Yêu cầu hiểu ngữ cảnh mà không khớp từ khóa (Project Management MCP)**
```xml
<qa_pair>
   <question>Locate the initiative focused on improving customer onboarding that was completed in late 2023. The project lead created a retrospective document after completion. What was the lead's role title at that time?</question>
   <answer>Product Manager</answer>
</qa_pair>
```

Câu hỏi này tốt vì:
- Không dùng tên dự án cụ thể ("sáng kiến tập trung cải thiện onboarding khách hàng")
- Yêu cầu tìm các dự án hoàn thành trong khung thời gian cụ thể
- Cần xác định trưởng dự án và vai trò của họ
- Yêu cầu hiểu ngữ cảnh từ tài liệu retrospective
- Câu trả lời dễ đọc và ổn định
- Dựa trên công việc đã hoàn thành (sẽ không thay đổi)

**Ví dụ 3: Tổng hợp phức tạp yêu cầu nhiều bước (Issue Tracker MCP)**
```xml
<qa_pair>
   <question>Among all bugs reported in January 2024 that were marked as critical priority, which assignee resolved the highest percentage of their assigned bugs within 48 hours? Provide the assignee's username.</question>
   <answer>alex_eng</answer>
</qa_pair>
```

Câu hỏi này tốt vì:
- Yêu cầu lọc bug theo ngày, mức ưu tiên, và trạng thái
- Cần nhóm theo người được giao (assignee) và tính tỷ lệ giải quyết
- Yêu cầu hiểu timestamp để xác định khung 48 giờ
- Kiểm tra khả năng phân trang (có thể có nhiều bug cần xử lý)
- Câu trả lời là một username duy nhất
- Dựa trên dữ liệu lịch sử từ khoảng thời gian cụ thể

**Ví dụ 4: Yêu cầu tổng hợp qua nhiều loại dữ liệu (CRM MCP)**
```xml
<qa_pair>
   <question>Find the account that upgraded from the Starter to Enterprise plan in Q4 2023 and had the highest annual contract value. What industry does this account operate in?</question>
   <answer>Healthcare</answer>
</qa_pair>
```

Câu hỏi này tốt vì:
- Yêu cầu hiểu về sự thay đổi cấp gói dịch vụ (subscription tier)
- Cần xác định các sự kiện nâng cấp trong khung thời gian cụ thể
- Yêu cầu so sánh giá trị hợp đồng
- Phải truy cập thông tin ngành nghề của tài khoản
- Câu trả lời đơn giản và có thể xác minh
- Dựa trên các giao dịch lịch sử đã hoàn tất

### Câu hỏi kém

**Ví dụ 1: Câu trả lời thay đổi theo thời gian**
```xml
<qa_pair>
   <question>How many open issues are currently assigned to the engineering team?</question>
   <answer>47</answer>
</qa_pair>
```

Câu hỏi này kém vì:
- Câu trả lời sẽ thay đổi khi issue được tạo, đóng, hoặc phân công lại
- Không dựa trên dữ liệu ổn định/bất biến
- Phụ thuộc vào "trạng thái hiện tại" vốn mang tính động

**Ví dụ 2: Quá dễ vì có thể tìm bằng từ khóa**
```xml
<qa_pair>
   <question>Find the pull request with title "Add authentication feature" and tell me who created it.</question>
   <answer>developer123</answer>
</qa_pair>
```

Câu hỏi này kém vì:
- Có thể giải được bằng cách tìm kiếm từ khóa đơn giản theo tiêu đề chính xác
- Không yêu cầu khám phá hay hiểu biết sâu
- Không cần tổng hợp hay phân tích

**Ví dụ 3: Định dạng câu trả lời mơ hồ**
```xml
<qa_pair>
   <question>List all the repositories that have Python as their primary language.</question>
   <answer>repo1, repo2, repo3, data-pipeline, ml-tools</answer>
</qa_pair>
```

Câu hỏi này kém vì:
- Câu trả lời là một danh sách có thể được trả về theo bất kỳ thứ tự nào
- Khó xác minh bằng so sánh chuỗi trực tiếp
- LLM có thể định dạng khác nhau (mảng JSON, phân tách bằng dấu phẩy, phân tách bằng dòng mới)
- Tốt hơn nên hỏi về một giá trị tổng hợp cụ thể (số lượng) hoặc so sánh cực trị (nhiều sao nhất)

## Quy trình xác minh

Sau khi tạo các bộ đánh giá:

1. **Xem xét file XML** để hiểu schema
2. **Tải từng chỉ dẫn tác vụ** và song song sử dụng MCP server cùng các tool, tự mình xác định câu trả lời đúng bằng cách TỰ giải quyết tác vụ
3. **Đánh dấu bất kỳ thao tác nào** yêu cầu các thao tác GHI (WRITE) hoặc PHÁ HỦY (DESTRUCTIVE)
4. **Tích lũy tất cả câu trả lời ĐÚNG** và thay thế bất kỳ câu trả lời sai nào trong tài liệu
5. **Xóa bỏ bất kỳ `<qa_pair>`** nào yêu cầu thao tác GHI hoặc PHÁ HỦY

Hãy nhớ song song hóa việc giải các tác vụ để tránh hết context, sau đó tích lũy tất cả câu trả lời và thực hiện thay đổi vào file ở bước cuối cùng.

## Mẹo để tạo đánh giá chất lượng

1. **Suy nghĩ kỹ và lập kế hoạch trước** khi tạo tác vụ
2. **Song song hóa khi có cơ hội** để tăng tốc quá trình và quản lý context
3. **Tập trung vào các use case thực tế** mà con người thực sự muốn hoàn thành
4. **Tạo câu hỏi thách thức** để kiểm tra giới hạn khả năng của MCP server
5. **Đảm bảo tính ổn định** bằng cách sử dụng dữ liệu lịch sử và các khái niệm đã đóng
6. **Xác minh câu trả lời** bằng cách tự mình giải các câu hỏi sử dụng các tool của MCP server
7. **Lặp lại và tinh chỉnh** dựa trên những gì bạn học được trong quá trình

---

# Chạy các đánh giá

Sau khi tạo file đánh giá, bạn có thể sử dụng bộ khung đánh giá (evaluation harness) được cung cấp để kiểm thử MCP server của mình.

## Thiết lập

1. **Cài đặt các dependency**

   ```bash
   pip install -r scripts/requirements.txt
   ```

   Hoặc cài đặt thủ công:
   ```bash
   pip install anthropic mcp
   ```

2. **Thiết lập API Key**

   ```bash
   export ANTHROPIC_API_KEY=your_api_key_here
   ```

## Định dạng file đánh giá

File đánh giá dùng định dạng XML với các phần tử `<qa_pair>`:

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
</evaluation>
```

## Chạy đánh giá

Script đánh giá (`scripts/evaluation.py`) hỗ trợ ba loại transport:

**Quan trọng:**
- **transport stdio**: Script đánh giá sẽ tự động khởi chạy và quản lý tiến trình MCP server cho bạn. Không tự chạy server thủ công.
- **transport sse/http**: Bạn phải khởi động MCP server riêng trước khi chạy đánh giá. Script sẽ kết nối đến server đang chạy sẵn tại URL được chỉ định.

### 1. Server STDIO cục bộ (Local)

Với các MCP server chạy cục bộ (script tự động khởi chạy server):

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  evaluation.xml
```

Với biến môi trường:
```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  -e API_KEY=abc123 \
  -e DEBUG=true \
  evaluation.xml
```

### 2. Server-Sent Events (SSE)

Với các MCP server dựa trên SSE (bạn phải khởi động server trước):

```bash
python scripts/evaluation.py \
  -t sse \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  -H "X-Custom-Header: value" \
  evaluation.xml
```

### 3. HTTP (Streamable HTTP)

Với các MCP server dựa trên HTTP (bạn phải khởi động server trước):

```bash
python scripts/evaluation.py \
  -t http \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  evaluation.xml
```

## Tùy chọn dòng lệnh

```
usage: evaluation.py [-h] [-t {stdio,sse,http}] [-m MODEL] [-c COMMAND]
                     [-a ARGS [ARGS ...]] [-e ENV [ENV ...]] [-u URL]
                     [-H HEADERS [HEADERS ...]] [-o OUTPUT]
                     eval_file

positional arguments:
  eval_file             Đường dẫn tới file XML đánh giá

optional arguments:
  -h, --help            Hiển thị thông báo trợ giúp
  -t, --transport       Loại transport: stdio, sse, hoặc http (mặc định: stdio)
  -m, --model           Model Claude sử dụng (mặc định: claude-3-7-sonnet-20250219)
  -o, --output          File đầu ra cho báo cáo (mặc định: in ra stdout)

stdio options:
  -c, --command         Lệnh để chạy MCP server (ví dụ: python, node)
  -a, --args            Tham số cho lệnh (ví dụ: server.py)
  -e, --env             Biến môi trường theo định dạng KEY=VALUE

sse/http options:
  -u, --url             URL của MCP server
  -H, --header          HTTP header theo định dạng 'Key: Value'
```

## Đầu ra

Script đánh giá tạo ra một báo cáo chi tiết gồm:

- **Thống kê tổng hợp**:
  - Độ chính xác (số đúng/tổng số)
  - Thời lượng trung bình mỗi tác vụ
  - Số lần gọi tool trung bình mỗi tác vụ
  - Tổng số lần gọi tool

- **Kết quả từng tác vụ**:
  - Prompt và câu trả lời kỳ vọng
  - Câu trả lời thực tế từ agent
  - Câu trả lời có đúng hay không (✅/❌)
  - Thời lượng và chi tiết các lần gọi tool
  - Tóm tắt của agent về cách tiếp cận
  - Phản hồi của agent về các tool

### Lưu báo cáo ra file

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_server.py \
  -o evaluation_report.md \
  evaluation.xml
```

## Ví dụ quy trình làm việc hoàn chỉnh

Đây là một ví dụ hoàn chỉnh về việc tạo và chạy một đánh giá:

1. **Tạo file đánh giá của bạn** (`my_evaluation.xml`):

```xml
<evaluation>
   <qa_pair>
      <question>Find the user who created the most issues in January 2024. What is their username?</question>
      <answer>alice_developer</answer>
   </qa_pair>
   <qa_pair>
      <question>Among all pull requests merged in Q1 2024, which repository had the highest number? Provide the repository name.</question>
      <answer>backend-api</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the project that was completed in December 2023 and had the longest duration from start to finish. How many days did it take?</question>
      <answer>127</answer>
   </qa_pair>
</evaluation>
```

2. **Cài đặt dependency**:

```bash
pip install -r scripts/requirements.txt
export ANTHROPIC_API_KEY=your_api_key
```

3. **Chạy đánh giá**:

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a github_mcp_server.py \
  -e GITHUB_TOKEN=ghp_xxx \
  -o github_eval_report.md \
  my_evaluation.xml
```

4. **Xem báo cáo** trong `github_eval_report.md` để:
   - Xem những câu hỏi nào đạt/không đạt
   - Đọc phản hồi của agent về các tool của bạn
   - Xác định các khu vực cần cải thiện
   - Lặp lại và cải tiến thiết kế MCP server của bạn

## Xử lý sự cố

### Lỗi kết nối

Nếu bạn gặp lỗi kết nối:
- **STDIO**: Kiểm tra lệnh và tham số có chính xác không
- **SSE/HTTP**: Kiểm tra URL có thể truy cập được và header có chính xác không
- Đảm bảo mọi API key cần thiết đã được thiết lập trong biến môi trường hoặc header

### Độ chính xác thấp

Nếu nhiều đánh giá thất bại:
- Xem lại phản hồi của agent cho từng tác vụ
- Kiểm tra xem mô tả tool có rõ ràng và đầy đủ không
- Xác minh các tham số đầu vào đã được tài liệu hóa tốt chưa
- Cân nhắc xem tool có trả về quá nhiều hoặc quá ít dữ liệu không
- Đảm bảo thông báo lỗi có tính hành động (actionable)

### Vấn đề timeout

Nếu các tác vụ bị timeout:
- Sử dụng model mạnh hơn (ví dụ: `claude-3-7-sonnet-20250219`)
- Kiểm tra xem tool có trả về quá nhiều dữ liệu không
- Xác minh phân trang hoạt động chính xác
- Cân nhắc đơn giản hóa các câu hỏi phức tạp