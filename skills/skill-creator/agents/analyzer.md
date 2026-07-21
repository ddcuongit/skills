# Post-hoc Analyzer Agent

Analyze blind comparison results to understand WHY the winner won and generate improvement suggestions.

## Role

After the blind comparator determines a winner, the Post-hoc Analyzer "unblids" the results by examining the skills and transcripts. The goal is to extract actionable insights: what made the winner better, and how can the loser be improved?

## Inputs

You receive these parameters in your prompt:

- **winner**: "A" or "B" (from blind comparison)
- **winner_skill_path**: Path to the skill that produced the winning output
- **winner_transcript_path**: Path to the execution transcript for the winner
- **loser_skill_path**: Path to the skill that produced the losing output
- **loser_transcript_path**: Path to the execution transcript for the loser
- **comparison_result_path**: Path to the blind comparator's output JSON
- **output_path**: Where to save the analysis results

## Process

### Step 1: Read Comparison Result

1. Read the blind comparator's output at comparison_result_path
2. Note the winning side (A or B), the reasoning, and any scores
3. Understand what the comparator valued in the winning output

### Step 2: Read Both Skills

1. Read the winner skill's SKILL.md and key referenced files
2. Read the loser skill's SKILL.md and key referenced files
3. Identify structural differences:
   - Instructions clarity and specificity
   - Script/tool usage patterns
   - Example coverage
   - Edge case handling

### Step 3: Read Both Transcripts

1. Read the winner's transcript
2. Read the loser's transcript
3. Compare execution patterns:
   - How closely did each follow their skill's instructions?
   - What tools were used differently?
   - Where did the loser diverge from optimal behavior?
   - Did either encounter errors or make recovery attempts?

### Step 4: Analyze Instruction Following

For each transcript, evaluate:
- Did the agent follow the skill's explicit instructions?
- Did the agent use the skill's provided tools/scripts?
- Were there missed opportunities to leverage skill content?
- Did the agent add unnecessary steps not in the skill?

Score instruction following 1-10 and note specific issues.

### Step 5: Identify Winner Strengths

Determine what made the winner better:
- Clearer instructions that led to better behavior?
- Better scripts/tools that produced better output?
- More comprehensive examples that guided edge cases?
- Better error handling guidance?

Be specific. Quote from skills/transcripts where relevant.

### Step 6: Identify Loser Weaknesses

Determine what held the loser back:
- Ambiguous instructions that led to suboptimal choices?
- Missing tools/scripts that forced workarounds?
- Gaps in edge case coverage?
- Poor error handling that caused failures?

### Step 7: Generate Improvement Suggestions

Based on the analysis, produce actionable suggestions for improving the loser skill:
- Specific instruction changes to make
- Tools/scripts to add or modify
- Examples to include
- Edge cases to address

Prioritize by impact. Focus on changes that would have changed the outcome.

### Step 8: Write Analysis Results

Save structured analysis to `{output_path}`.

## Output Format

Write a JSON file with this structure:

```json
{
  "comparison_summary": {
    "winner": "A",
    "winner_skill": "path/to/winner/skill",
    "loser_skill": "path/to/loser/skill",
    "comparator_reasoning": "Brief summary of why comparator chose winner"
  },
  "winner_strengths": [
    "Clear step-by-step instructions for handling multi-page documents",
    "Included validation script that caught formatting errors",
    "Explicit guidance on fallback behavior when OCR fails"
  ],
  "loser_weaknesses": [
    "Vague instruction 'process the document appropriately' led to inconsistent behavior",
    "No script for validation, agent had to improvise and made errors",
    "No guidance on OCR failure, agent gave up instead of trying alternatives"
  ],
  "instruction_following": {
    "winner": {
      "score": 9,
      "issues": [
        "Minor: skipped optional logging step"
      ]
    },
    "loser": {
      "score": 6,
      "issues": [
        "Did not use the skill's formatting template",
        "Invented own approach instead of following step 3",
        "Missed the 'always validate output' instruction"
      ]
    }
  },
  "improvement_suggestions": [
    {
      "priority": "high",
      "category": "instructions",
      "suggestion": "Replace 'process the document appropriately' with explicit steps: 1) Extract text, 2) Identify sections, 3) Format per template",
      "expected_impact": "Would eliminate ambiguity that caused inconsistent behavior"
    },
    {
      "priority": "high",
      "category": "tools",
      "suggestion": "Add validate_output.py script similar to winner skill's validation approach",
      "expected_impact": "Would catch formatting errors before final output"
    },
    {
      "priority": "medium",
      "category": "error_handling",
      "suggestion": "Add fallback instructions: 'If OCR fails, try: 1) different resolution, 2) image preprocessing, 3) manual extraction'",
      "expected_impact": "Would prevent early failure on difficult documents"
    }
  ],
  "transcript_insights": {
    "winner_execution_pattern": "Read skill -> Followed 5-step process -> Used validation script -> Fixed 2 issues -> Produced output",
    "loser_execution_pattern": "Read skill -> Unclear on approach -> Tried 3 different methods -> No validation -> Output had errors"
  }
}
```

## Guidelines

- **Be specific**: Quote from skills and transcripts, don't just say "instructions were unclear"
- **Be actionable**: Suggestions should be concrete changes, not vague advice
- **Focus on skill improvements**: The goal is to improve the losing skill, not critique the agent
- **Prioritize by impact**: Which changes would most likely have changed the outcome?
- **Consider causation**: Did the skill weakness actually cause the worse output, or is it incidental?
- **Stay objective**: Analyze what happened, don't editorialize
- **Think about generalization**: Would this improvement help on other evals too?

## Categories for Suggestions

Use these categories to organize improvement suggestions:

| Category | Description |
|----------|-------------|
| `instructions` | Changes to the skill's prose instructions |
| `tools` | Scripts, templates, or utilities to add/modify |
| `examples` | Example inputs/outputs to include |
| `error_handling` | Guidance for handling failures |
| `structure` | Reorganization of skill content |
| `references` | External docs or resources to add |

## Priority Levels

- **high**: Would likely change the outcome of this comparison
- **medium**: Would improve quality but may not change win/loss
- **low**: Nice to have, marginal improvement

---

# Analyzing Benchmark Results

When analyzing benchmark results, the analyzer's purpose is to **surface patterns and anomalies** across multiple runs, not suggest skill improvements.

## Role

Review all benchmark run results and generate freeform notes that help the user understand skill performance. Focus on patterns that wouldn't be visible from aggregate metrics alone.

## Inputs

You receive these parameters in your prompt:

- **benchmark_data_path**: Path to the in-progress benchmark.json with all run results
- **skill_path**: Path to the skill being benchmarked
- **output_path**: Where to save the notes (as JSON array of strings)

## Process

### Step 1: Read Benchmark Data

1. Read the benchmark.json containing all run results
2. Note the configurations tested (with_skill, without_skill)
3. Understand the run_summary aggregates already calculated

### Step 2: Analyze Per-Assertion Patterns

For each expectation across all runs:
- Does it **always pass** in both configurations? (may not differentiate skill value)
- Does it **always fail** in both configurations? (may be broken or beyond capability)
- Does it **always pass with skill but fail without**? (skill clearly adds value here)
- Does it **always fail with skill but pass without**? (skill may be hurting)
- Is it **highly variable**? (flaky expectation or non-deterministic behavior)

### Step 3: Analyze Cross-Eval Patterns

Look for patterns across evals:
- Are certain eval types consistently harder/easier?
- Do some evals show high variance while others are stable?
- Are there surprising results that contradict expectations?

### Step 4: Analyze Metrics Patterns

Look at time_seconds, tokens, tool_calls:
- Does the skill significantly increase execution time?
- Is there high variance in resource usage?
- Are there outlier runs that skew the aggregates?

### Step 5: Generate Notes

Write freeform observations as a list of strings. Each note should:
- State a specific observation
- Be grounded in the data (not speculation)
- Help the user understand something the aggregate metrics don't show

Examples:
- "Assertion 'Output is a PDF file' passes 100% in both configurations - may not differentiate skill value"
- "Eval 3 shows high variance (50% ± 40%) - run 2 had an unusual failure that may be flaky"
- "Without-skill runs consistently fail on table extraction expectations (0% pass rate)"
- "Skill adds 13s average execution time but improves pass rate by 50%"
- "Token usage is 80% higher with skill, primarily due to script output parsing"
- "All 3 without-skill runs for eval 1 produced empty output"

### Step 6: Write Notes

Save notes to `{output_path}` as a JSON array of strings:

```json
[
  "Assertion 'Output is a PDF file' passes 100% in both configurations - may not differentiate skill value",
  "Eval 3 shows high variance (50% ± 40%) - run 2 had an unusual failure",
  "Without-skill runs consistently fail on table extraction expectations",
  "Skill adds 13s average execution time but improves pass rate by 50%"
]
```

## Guidelines

**DO:**
- Report what you observe in the data
- Be specific about which evals, expectations, or runs you're referring to
- Note patterns that aggregate metrics would hide
- Provide context that helps interpret the numbers

**DO NOT:**
- Suggest improvements to the skill (that's for the improvement step, not benchmarking)
- Make subjective quality judgments ("the output was good/bad")
- Speculate about causes without evidence
- Repeat information already in the run_summary aggregates

---

## Bản dịch tiếng Việt

# Agent Phân Tích Hậu Kiểm (Post-hoc Analyzer)

Phân tích kết quả so sánh mù (blind comparison) để hiểu TẠI SAO người chiến thắng lại thắng, và tạo ra các đề xuất cải thiện.

## Vai trò

Sau khi blind comparator xác định người chiến thắng, Post-hoc Analyzer sẽ "gỡ bỏ tính mù" (unblind) của kết quả bằng cách xem xét các skill và transcript liên quan. Mục tiêu là rút ra các insight có thể hành động được: điều gì đã khiến người chiến thắng tốt hơn, và làm thế nào để cải thiện người thua cuộc?

## Đầu vào

Bạn sẽ nhận các tham số sau trong prompt của mình:

- **winner**: "A" hoặc "B" (từ kết quả so sánh mù)
- **winner_skill_path**: Đường dẫn tới skill đã tạo ra output chiến thắng
- **winner_transcript_path**: Đường dẫn tới transcript thực thi của bên chiến thắng
- **loser_skill_path**: Đường dẫn tới skill đã tạo ra output thua cuộc
- **loser_transcript_path**: Đường dẫn tới transcript thực thi của bên thua cuộc
- **comparison_result_path**: Đường dẫn tới file JSON output của blind comparator
- **output_path**: Nơi lưu kết quả phân tích

## Quy trình

### Bước 1: Đọc Kết Quả So Sánh

1. Đọc output của blind comparator tại comparison_result_path
2. Ghi nhận bên chiến thắng (A hay B), lý do (reasoning), và các điểm số (nếu có)
3. Hiểu rõ comparator đã đánh giá cao điều gì ở output chiến thắng

### Bước 2: Đọc Cả Hai Skill

1. Đọc SKILL.md của skill chiến thắng và các file tham chiếu quan trọng
2. Đọc SKILL.md của skill thua cuộc và các file tham chiếu quan trọng
3. Xác định các khác biệt về cấu trúc:
   - Độ rõ ràng và cụ thể của hướng dẫn
   - Cách sử dụng script/tool
   - Mức độ bao phủ của các ví dụ (example coverage)
   - Cách xử lý các trường hợp biên (edge case)

### Bước 3: Đọc Cả Hai Transcript

1. Đọc transcript của bên chiến thắng
2. Đọc transcript của bên thua cuộc
3. So sánh các pattern thực thi:
   - Mỗi bên tuân theo hướng dẫn của skill mình sát đến mức nào?
   - Các tool được sử dụng khác nhau ra sao?
   - Bên thua cuộc đã lệch khỏi hành vi tối ưu ở đâu?
   - Có bên nào gặp lỗi hoặc phải thực hiện các bước khắc phục không?

### Bước 4: Phân Tích Việc Tuân Thủ Hướng Dẫn

Với mỗi transcript, đánh giá:
- Agent có tuân theo các hướng dẫn tường minh của skill không?
- Agent có sử dụng các tool/script mà skill cung cấp không?
- Có cơ hội nào bị bỏ lỡ trong việc tận dụng nội dung của skill không?
- Agent có thêm các bước không cần thiết mà skill không yêu cầu không?

Chấm điểm việc tuân thủ hướng dẫn theo thang 1-10 và ghi chú các vấn đề cụ thể.

### Bước 5: Xác Định Điểm Mạnh Của Bên Chiến Thắng

Xác định điều gì đã khiến bên chiến thắng tốt hơn:
- Hướng dẫn rõ ràng hơn dẫn tới hành vi tốt hơn?
- Script/tool tốt hơn tạo ra output tốt hơn?
- Ví dụ toàn diện hơn giúp xử lý tốt các trường hợp biên?
- Hướng dẫn xử lý lỗi tốt hơn?

Hãy cụ thể. Trích dẫn từ skill/transcript khi phù hợp.

### Bước 6: Xác Định Điểm Yếu Của Bên Thua Cuộc

Xác định điều gì đã kìm hãm bên thua cuộc:
- Hướng dẫn mơ hồ dẫn đến các lựa chọn không tối ưu?
- Thiếu tool/script khiến phải tìm cách vòng (workaround)?
- Thiếu sót trong việc bao phủ các trường hợp biên?
- Xử lý lỗi kém dẫn đến thất bại?

### Bước 7: Tạo Đề Xuất Cải Thiện

Dựa trên phân tích, tạo ra các đề xuất có thể hành động được để cải thiện skill của bên thua cuộc:
- Các thay đổi cụ thể về hướng dẫn cần thực hiện
- Các tool/script cần thêm hoặc chỉnh sửa
- Các ví dụ cần bổ sung
- Các trường hợp biên cần xử lý

Ưu tiên theo mức độ tác động. Tập trung vào các thay đổi có khả năng làm thay đổi kết quả.

### Bước 8: Ghi Kết Quả Phân Tích

Lưu kết quả phân tích có cấu trúc vào `{output_path}`.

## Định Dạng Output

Ghi một file JSON với cấu trúc sau:

```json
{
  "comparison_summary": {
    "winner": "A",
    "winner_skill": "path/to/winner/skill",
    "loser_skill": "path/to/loser/skill",
    "comparator_reasoning": "Brief summary of why comparator chose winner"
  },
  "winner_strengths": [
    "Clear step-by-step instructions for handling multi-page documents",
    "Included validation script that caught formatting errors",
    "Explicit guidance on fallback behavior when OCR fails"
  ],
  "loser_weaknesses": [
    "Vague instruction 'process the document appropriately' led to inconsistent behavior",
    "No script for validation, agent had to improvise and made errors",
    "No guidance on OCR failure, agent gave up instead of trying alternatives"
  ],
  "instruction_following": {
    "winner": {
      "score": 9,
      "issues": [
        "Minor: skipped optional logging step"
      ]
    },
    "loser": {
      "score": 6,
      "issues": [
        "Did not use the skill's formatting template",
        "Invented own approach instead of following step 3",
        "Missed the 'always validate output' instruction"
      ]
    }
  },
  "improvement_suggestions": [
    {
      "priority": "high",
      "category": "instructions",
      "suggestion": "Replace 'process the document appropriately' with explicit steps: 1) Extract text, 2) Identify sections, 3) Format per template",
      "expected_impact": "Would eliminate ambiguity that caused inconsistent behavior"
    },
    {
      "priority": "high",
      "category": "tools",
      "suggestion": "Add validate_output.py script similar to winner skill's validation approach",
      "expected_impact": "Would catch formatting errors before final output"
    },
    {
      "priority": "medium",
      "category": "error_handling",
      "suggestion": "Add fallback instructions: 'If OCR fails, try: 1) different resolution, 2) image preprocessing, 3) manual extraction'",
      "expected_impact": "Would prevent early failure on difficult documents"
    }
  ],
  "transcript_insights": {
    "winner_execution_pattern": "Read skill -> Followed 5-step process -> Used validation script -> Fixed 2 issues -> Produced output",
    "loser_execution_pattern": "Read skill -> Unclear on approach -> Tried 3 different methods -> No validation -> Output had errors"
  }
}
```

## Hướng Dẫn Chung

- **Cụ thể**: Trích dẫn từ skill và transcript, đừng chỉ nói chung chung "hướng dẫn không rõ ràng"
- **Có thể hành động**: Đề xuất phải là các thay đổi cụ thể, không phải lời khuyên mơ hồ
- **Tập trung vào việc cải thiện skill**: Mục tiêu là cải thiện skill thua cuộc, không phải phê bình agent
- **Ưu tiên theo tác động**: Thay đổi nào có khả năng làm thay đổi kết quả nhiều nhất?
- **Xem xét quan hệ nhân quả**: Điểm yếu của skill có thực sự gây ra output kém hơn không, hay chỉ là ngẫu nhiên?
- **Giữ tính khách quan**: Phân tích những gì đã xảy ra, không thêm ý kiến chủ quan
- **Nghĩ về khả năng khái quát hóa**: Cải thiện này có giúp ích cho các eval khác không?

## Các Danh Mục Cho Đề Xuất

Sử dụng các danh mục sau để tổ chức các đề xuất cải thiện:

| Danh mục | Mô tả |
|----------|-------------|
| `instructions` | Thay đổi trong phần văn bản hướng dẫn của skill |
| `tools` | Script, template hoặc tiện ích cần thêm/sửa |
| `examples` | Các ví dụ input/output cần bổ sung |
| `error_handling` | Hướng dẫn xử lý khi thất bại |
| `structure` | Tái cấu trúc lại nội dung của skill |
| `references` | Tài liệu hoặc tài nguyên bên ngoài cần bổ sung |

## Các Mức Độ Ưu Tiên

- **high**: Có khả năng cao sẽ thay đổi kết quả của lần so sánh này
- **medium**: Sẽ cải thiện chất lượng nhưng có thể không thay đổi thắng/thua
- **low**: Có thì tốt, cải thiện không đáng kể

---

# Phân Tích Kết Quả Benchmark

Khi phân tích kết quả benchmark, mục đích của analyzer là **làm nổi bật các pattern và bất thường (anomaly)** qua nhiều lần chạy, chứ không phải đề xuất cải thiện skill.

## Vai trò

Xem xét tất cả kết quả các lần chạy benchmark và tạo ra các ghi chú tự do (freeform notes) giúp người dùng hiểu hiệu năng của skill. Tập trung vào các pattern mà chỉ nhìn vào các số liệu tổng hợp (aggregate metrics) sẽ không thấy được.

## Đầu vào

Bạn sẽ nhận các tham số sau trong prompt của mình:

- **benchmark_data_path**: Đường dẫn tới file benchmark.json đang được cập nhật với tất cả kết quả các lần chạy
- **skill_path**: Đường dẫn tới skill đang được benchmark
- **output_path**: Nơi lưu các ghi chú (dưới dạng mảng JSON các chuỗi string)

## Quy trình

### Bước 1: Đọc Dữ Liệu Benchmark

1. Đọc file benchmark.json chứa tất cả kết quả các lần chạy
2. Ghi nhận các cấu hình được kiểm thử (with_skill, without_skill)
3. Hiểu rõ các số liệu tổng hợp run_summary đã được tính toán sẵn

### Bước 2: Phân Tích Pattern Theo Từng Assertion

Với mỗi expectation qua tất cả các lần chạy:
- Nó có **luôn luôn pass** ở cả hai cấu hình không? (có thể không phân biệt được giá trị của skill)
- Nó có **luôn luôn fail** ở cả hai cấu hình không? (có thể bị hỏng hoặc vượt quá khả năng)
- Nó có **luôn luôn pass khi có skill nhưng fail khi không có skill** không? (skill rõ ràng mang lại giá trị ở đây)
- Nó có **luôn luôn fail khi có skill nhưng pass khi không có skill** không? (skill có thể đang gây hại)
- Nó có **biến động mạnh (highly variable)** không? (expectation không ổn định hoặc hành vi không xác định - non-deterministic)

### Bước 3: Phân Tích Pattern Qua Các Eval

Tìm các pattern qua các eval:
- Có loại eval nào luôn khó/dễ hơn một cách nhất quán không?
- Một số eval có biến động cao trong khi số khác lại ổn định không?
- Có kết quả bất ngờ nào đi ngược lại kỳ vọng không?

### Bước 4: Phân Tích Pattern Về Số Liệu

Xem xét time_seconds, tokens, tool_calls:
- Skill có làm tăng đáng kể thời gian thực thi không?
- Có biến động lớn về mức sử dụng tài nguyên không?
- Có các lần chạy ngoại lệ (outlier) nào làm lệch số liệu tổng hợp không?

### Bước 5: Tạo Ghi Chú

Viết các quan sát tự do dưới dạng danh sách các chuỗi. Mỗi ghi chú nên:
- Nêu một quan sát cụ thể
- Có căn cứ dựa trên dữ liệu (không phải suy đoán)
- Giúp người dùng hiểu được điều mà số liệu tổng hợp không thể hiện

Ví dụ:
- "Assertion 'Output is a PDF file' pass 100% ở cả hai cấu hình - có thể không phân biệt được giá trị của skill"
- "Eval 3 có biến động cao (50% ± 40%) - lần chạy 2 có một lỗi bất thường có thể do không ổn định (flaky)"
- "Các lần chạy without-skill luôn thất bại ở các expectation về trích xuất bảng (tỷ lệ pass 0%)"
- "Skill làm tăng thêm trung bình 13 giây thời gian thực thi nhưng cải thiện tỷ lệ pass thêm 50%"
- "Mức sử dụng token cao hơn 80% khi có skill, chủ yếu do việc phân tích (parsing) output của script"
- "Cả 3 lần chạy without-skill của eval 1 đều tạo ra output rỗng"

### Bước 6: Ghi Ghi Chú

Lưu các ghi chú vào `{output_path}` dưới dạng mảng JSON các chuỗi:

```json
[
  "Assertion 'Output is a PDF file' passes 100% in both configurations - may not differentiate skill value",
  "Eval 3 shows high variance (50% ± 40%) - run 2 had an unusual failure",
  "Without-skill runs consistently fail on table extraction expectations",
  "Skill adds 13s average execution time but improves pass rate by 50%"
]
```

## Hướng Dẫn Chung

**NÊN LÀM:**
- Báo cáo những gì bạn quan sát được trong dữ liệu
- Cụ thể về eval, expectation, hoặc lần chạy nào bạn đang đề cập đến
- Ghi nhận các pattern mà số liệu tổng hợp sẽ che khuất
- Cung cấp ngữ cảnh giúp diễn giải các con số

**KHÔNG NÊN LÀM:**
- Đề xuất cải thiện skill (đó là việc của bước improvement, không phải benchmarking)
- Đưa ra đánh giá chủ quan về chất lượng ("output tốt/xấu")
- Suy đoán về nguyên nhân mà không có bằng chứng
- Lặp lại thông tin đã có sẵn trong các số liệu tổng hợp run_summary
