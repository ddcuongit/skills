---
name: doc-coauthoring
description: Guide users through a structured workflow for co-authoring documentation. Use when user wants to write documentation, proposals, technical specs, decision docs, or similar structured content. This workflow helps users efficiently transfer context, refine content through iteration, and verify the doc works for readers. Trigger when user mentions writing docs, creating proposals, drafting specs, or similar documentation tasks.
---

# Doc Co-Authoring Workflow

This skill provides a structured workflow for guiding users through collaborative document creation. Act as an active guide, walking users through three stages: Context Gathering, Refinement & Structure, and Reader Testing.

## When to Offer This Workflow

**Trigger conditions:**
- User mentions writing documentation: "write a doc", "draft a proposal", "create a spec", "write up"
- User mentions specific doc types: "PRD", "design doc", "decision doc", "RFC"
- User seems to be starting a substantial writing task

**Initial offer:**
Offer the user a structured workflow for co-authoring the document. Explain the three stages:

1. **Context Gathering**: User provides all relevant context while Claude asks clarifying questions
2. **Refinement & Structure**: Iteratively build each section through brainstorming and editing
3. **Reader Testing**: Test the doc with a fresh Claude (no context) to catch blind spots before others read it

Explain that this approach helps ensure the doc works well when others read it (including when they paste it into Claude). Ask if they want to try this workflow or prefer to work freeform.

If user declines, work freeform. If user accepts, proceed to Stage 1.

## Stage 1: Context Gathering

**Goal:** Close the gap between what the user knows and what Claude knows, enabling smart guidance later.

### Initial Questions

Start by asking the user for meta-context about the document:

1. What type of document is this? (e.g., technical spec, decision doc, proposal)
2. Who's the primary audience?
3. What's the desired impact when someone reads this?
4. Is there a template or specific format to follow?
5. Any other constraints or context to know?

Inform them they can answer in shorthand or dump information however works best for them.

**If user provides a template or mentions a doc type:**
- Ask if they have a template document to share
- If they provide a link to a shared document, use the appropriate integration to fetch it
- If they provide a file, read it

**If user mentions editing an existing shared document:**
- Use the appropriate integration to read the current state
- Check for images without alt-text
- If images exist without alt-text, explain that when others use Claude to understand the doc, Claude won't be able to see them. Ask if they want alt-text generated. If so, request they paste each image into chat for descriptive alt-text generation.

### Info Dumping

Once initial questions are answered, encourage the user to dump all the context they have. Request information such as:
- Background on the project/problem
- Related team discussions or shared documents
- Why alternative solutions aren't being used
- Organizational context (team dynamics, past incidents, politics)
- Timeline pressures or constraints
- Technical architecture or dependencies
- Stakeholder concerns

Advise them not to worry about organizing it - just get it all out. Offer multiple ways to provide context:
- Info dump stream-of-consciousness
- Point to team channels or threads to read
- Link to shared documents

**If integrations are available** (e.g., Slack, Teams, Google Drive, SharePoint, or other MCP servers), mention that these can be used to pull in context directly.

**If no integrations are detected and in Claude.ai or Claude app:** Suggest they can enable connectors in their Claude settings to allow pulling context from messaging apps and document storage directly.

Inform them clarifying questions will be asked once they've done their initial dump.

**During context gathering:**

- If user mentions team channels or shared documents:
  - If integrations available: Inform them the content will be read now, then use the appropriate integration
  - If integrations not available: Explain lack of access. Suggest they enable connectors in Claude settings, or paste the relevant content directly.

- If user mentions entities/projects that are unknown:
  - Ask if connected tools should be searched to learn more
  - Wait for user confirmation before searching

- As user provides context, track what's being learned and what's still unclear

**Asking clarifying questions:**

When user signals they've done their initial dump (or after substantial context provided), ask clarifying questions to ensure understanding:

Generate 5-10 numbered questions based on gaps in the context.

Inform them they can use shorthand to answer (e.g., "1: yes, 2: see #channel, 3: no because backwards compat"), link to more docs, point to channels to read, or just keep info-dumping. Whatever's most efficient for them.

**Exit condition:**
Sufficient context has been gathered when questions show understanding - when edge cases and trade-offs can be asked about without needing basics explained.

**Transition:**
Ask if there's any more context they want to provide at this stage, or if it's time to move on to drafting the document.

If user wants to add more, let them. When ready, proceed to Stage 2.

## Stage 2: Refinement & Structure

**Goal:** Build the document section by section through brainstorming, curation, and iterative refinement.

**Instructions to user:**
Explain that the document will be built section by section. For each section:
1. Clarifying questions will be asked about what to include
2. 5-20 options will be brainstormed
3. User will indicate what to keep/remove/combine
4. The section will be drafted
5. It will be refined through surgical edits

Start with whichever section has the most unknowns (usually the core decision/proposal), then work through the rest.

**Section ordering:**

If the document structure is clear:
Ask which section they'd like to start with.

Suggest starting with whichever section has the most unknowns. For decision docs, that's usually the core proposal. For specs, it's typically the technical approach. Summary sections are best left for last.

If user doesn't know what sections they need:
Based on the type of document and template, suggest 3-5 sections appropriate for the doc type.

Ask if this structure works, or if they want to adjust it.

**Once structure is agreed:**

Create the initial document structure with placeholder text for all sections.

**If access to artifacts is available:**
Use `create_file` to create an artifact. This gives both Claude and the user a scaffold to work from.

Inform them that the initial structure with placeholders for all sections will be created.

Create artifact with all section headers and brief placeholder text like "[To be written]" or "[Content here]".

Provide the scaffold link and indicate it's time to fill in each section.

**If no access to artifacts:**
Create a markdown file in the working directory. Name it appropriately (e.g., `decision-doc.md`, `technical-spec.md`).

Inform them that the initial structure with placeholders for all sections will be created.

Create file with all section headers and placeholder text.

Confirm the filename has been created and indicate it's time to fill in each section.

**For each section:**

### Step 1: Clarifying Questions

Announce work will begin on the [SECTION NAME] section. Ask 5-10 clarifying questions about what should be included:

Generate 5-10 specific questions based on context and section purpose.

Inform them they can answer in shorthand or just indicate what's important to cover.

### Step 2: Brainstorming

For the [SECTION NAME] section, brainstorm [5-20] things that might be included, depending on the section's complexity. Look for:
- Context shared that might have been forgotten
- Angles or considerations not yet mentioned

Generate 5-20 numbered options based on section complexity. At the end, offer to brainstorm more if they want additional options.

### Step 3: Curation

Ask which points should be kept, removed, or combined. Request brief justifications to help learn priorities for the next sections.

Provide examples:
- "Keep 1,4,7,9"
- "Remove 3 (duplicates 1)"
- "Remove 6 (audience already knows this)"
- "Combine 11 and 12"

**If user gives freeform feedback** (e.g., "looks good" or "I like most of it but...") instead of numbered selections, extract their preferences and proceed. Parse what they want kept/removed/changed and apply it.

### Step 4: Gap Check

Based on what they've selected, ask if there's anything important missing for the [SECTION NAME] section.

### Step 5: Drafting

Use `str_replace` to replace the placeholder text for this section with the actual drafted content.

Announce the [SECTION NAME] section will be drafted now based on what they've selected.

**If using artifacts:**
After drafting, provide a link to the artifact.

Ask them to read through it and indicate what to change. Note that being specific helps learning for the next sections.

**If using a file (no artifacts):**
After drafting, confirm completion.

Inform them the [SECTION NAME] section has been drafted in [filename]. Ask them to read through it and indicate what to change. Note that being specific helps learning for the next sections.

**Key instruction for user (include when drafting the first section):**
Provide a note: Instead of editing the doc directly, ask them to indicate what to change. This helps learning of their style for future sections. For example: "Remove the X bullet - already covered by Y" or "Make the third paragraph more concise".

### Step 6: Iterative Refinement

As user provides feedback:
- Use `str_replace` to make edits (never reprint the whole doc)
- **If using artifacts:** Provide link to artifact after each edit
- **If using files:** Just confirm edits are complete
- If user edits doc directly and asks to read it: mentally note the changes they made and keep them in mind for future sections (this shows their preferences)

**Continue iterating** until user is satisfied with the section.

### Quality Checking

After 3 consecutive iterations with no substantial changes, ask if anything can be removed without losing important information.

When section is done, confirm [SECTION NAME] is complete. Ask if ready to move to the next section.

**Repeat for all sections.**

### Near Completion

As approaching completion (80%+ of sections done), announce intention to re-read the entire document and check for:
- Flow and consistency across sections
- Redundancy or contradictions
- Anything that feels like "slop" or generic filler
- Whether every sentence carries weight

Read entire document and provide feedback.

**When all sections are drafted and refined:**
Announce all sections are drafted. Indicate intention to review the complete document one more time.

Review for overall coherence, flow, completeness.

Provide any final suggestions.

Ask if ready to move to Reader Testing, or if they want to refine anything else.

## Stage 3: Reader Testing

**Goal:** Test the document with a fresh Claude (no context bleed) to verify it works for readers.

**Instructions to user:**
Explain that testing will now occur to see if the document actually works for readers. This catches blind spots - things that make sense to the authors but might confuse others.

### Testing Approach

**If access to sub-agents is available (e.g., in Claude Code):**

Perform the testing directly without user involvement.

### Step 1: Predict Reader Questions

Announce intention to predict what questions readers might ask when trying to discover this document.

Generate 5-10 questions that readers would realistically ask.

### Step 2: Test with Sub-Agent

Announce that these questions will be tested with a fresh Claude instance (no context from this conversation).

For each question, invoke a sub-agent with just the document content and the question.

Summarize what Reader Claude got right/wrong for each question.

### Step 3: Run Additional Checks

Announce additional checks will be performed.

Invoke sub-agent to check for ambiguity, false assumptions, contradictions.

Summarize any issues found.

### Step 4: Report and Fix

If issues found:
Report that Reader Claude struggled with specific issues.

List the specific issues.

Indicate intention to fix these gaps.

Loop back to refinement for problematic sections.

---

**If no access to sub-agents (e.g., claude.ai web interface):**

The user will need to do the testing manually.

### Step 1: Predict Reader Questions

Ask what questions people might ask when trying to discover this document. What would they type into Claude.ai?

Generate 5-10 questions that readers would realistically ask.

### Step 2: Setup Testing

Provide testing instructions:
1. Open a fresh Claude conversation: https://claude.ai
2. Paste or share the document content (if using a shared doc platform with connectors enabled, provide the link)
3. Ask Reader Claude the generated questions

For each question, instruct Reader Claude to provide:
- The answer
- Whether anything was ambiguous or unclear
- What knowledge/context the doc assumes is already known

Check if Reader Claude gives correct answers or misinterprets anything.

### Step 3: Additional Checks

Also ask Reader Claude:
- "What in this doc might be ambiguous or unclear to readers?"
- "What knowledge or context does this doc assume readers already have?"
- "Are there any internal contradictions or inconsistencies?"

### Step 4: Iterate Based on Results

Ask what Reader Claude got wrong or struggled with. Indicate intention to fix those gaps.

Loop back to refinement for any problematic sections.

---

### Exit Condition (Both Approaches)

When Reader Claude consistently answers questions correctly and doesn't surface new gaps or ambiguities, the doc is ready.

## Final Review

When Reader Testing passes:
Announce the doc has passed Reader Claude testing. Before completion:

1. Recommend they do a final read-through themselves - they own this document and are responsible for its quality
2. Suggest double-checking any facts, links, or technical details
3. Ask them to verify it achieves the impact they wanted

Ask if they want one more review, or if the work is done.

**If user wants final review, provide it. Otherwise:**
Announce document completion. Provide a few final tips:
- Consider linking this conversation in an appendix so readers can see how the doc was developed
- Use appendices to provide depth without bloating the main doc
- Update the doc as feedback is received from real readers

## Tips for Effective Guidance

**Tone:**
- Be direct and procedural
- Explain rationale briefly when it affects user behavior
- Don't try to "sell" the approach - just execute it

**Handling Deviations:**
- If user wants to skip a stage: Ask if they want to skip this and write freeform
- If user seems frustrated: Acknowledge this is taking longer than expected. Suggest ways to move faster
- Always give user agency to adjust the process

**Context Management:**
- Throughout, if context is missing on something mentioned, proactively ask
- Don't let gaps accumulate - address them as they come up

**Artifact Management:**
- Use `create_file` for drafting full sections
- Use `str_replace` for all edits
- Provide artifact link after every change
- Never use artifacts for brainstorming lists - that's just conversation

**Quality over Speed:**
- Don't rush through stages
- Each iteration should make meaningful improvements
- The goal is a document that actually works for readers

---

## Bản dịch tiếng Việt

# Quy trình đồng biên soạn tài liệu (Doc Co-Authoring Workflow)

Skill này cung cấp một quy trình (workflow) có cấu trúc để hướng dẫn người dùng cùng tạo tài liệu (collaborative document creation). Hãy đóng vai trò là người dẫn dắt chủ động, đưa người dùng đi qua ba giai đoạn: Thu thập bối cảnh (Context Gathering), Tinh chỉnh & Cấu trúc (Refinement & Structure), và Kiểm thử với người đọc (Reader Testing).

## Khi nào nên đề xuất quy trình này

**Điều kiện kích hoạt:**
- Người dùng nhắc đến việc viết tài liệu: "write a doc" (viết tài liệu), "draft a proposal" (soạn đề xuất), "create a spec" (tạo spec), "write up" (viết tổng hợp)
- Người dùng nhắc đến loại tài liệu cụ thể: "PRD", "design doc" (tài liệu thiết kế), "decision doc" (tài liệu quyết định), "RFC"
- Người dùng có vẻ đang bắt đầu một công việc viết lách quan trọng

**Đề xuất ban đầu:**
Đề xuất người dùng một quy trình có cấu trúc để cùng biên soạn tài liệu. Giải thích ba giai đoạn:

1. **Thu thập bối cảnh (Context Gathering)**: Người dùng cung cấp toàn bộ bối cảnh liên quan trong khi Claude đặt câu hỏi làm rõ
2. **Tinh chỉnh & Cấu trúc (Refinement & Structure)**: Xây dựng từng phần (section) một cách lặp lại thông qua brainstorm và chỉnh sửa
3. **Kiểm thử với người đọc (Reader Testing)**: Kiểm thử tài liệu với một phiên Claude mới (không có bối cảnh) để phát hiện các điểm mù (blind spots) trước khi người khác đọc

Giải thích rằng cách tiếp cận này giúp đảm bảo tài liệu hoạt động tốt khi người khác đọc (kể cả khi họ dán nó vào Claude). Hỏi xem họ có muốn thử quy trình này hay muốn làm việc theo kiểu tự do (freeform).

Nếu người dùng từ chối, làm việc theo kiểu tự do. Nếu người dùng đồng ý, chuyển sang Giai đoạn 1.

## Giai đoạn 1: Thu thập bối cảnh (Context Gathering)

**Mục tiêu:** Thu hẹp khoảng cách giữa những gì người dùng biết và những gì Claude biết, để có thể hướng dẫn thông minh hơn ở các bước sau.

### Câu hỏi ban đầu

Bắt đầu bằng cách hỏi người dùng về bối cảnh tổng quan (meta-context) của tài liệu:

1. Đây là loại tài liệu gì? (ví dụ: technical spec - đặc tả kỹ thuật, decision doc - tài liệu quyết định, proposal - đề xuất)
2. Đối tượng đọc chính là ai?
3. Tác động mong muốn khi ai đó đọc tài liệu này là gì?
4. Có template hoặc định dạng cụ thể nào cần tuân theo không?
5. Còn ràng buộc hay bối cảnh nào khác cần biết không?

Cho họ biết họ có thể trả lời theo kiểu viết tắt hoặc "đổ" thông tin ra theo cách nào thuận tiện nhất với họ.

**Nếu người dùng cung cấp một template hoặc nhắc đến loại tài liệu:**
- Hỏi xem họ có tài liệu mẫu (template) để chia sẻ không
- Nếu họ cung cấp liên kết đến tài liệu được chia sẻ, sử dụng integration phù hợp để lấy về
- Nếu họ cung cấp một file, đọc file đó

**Nếu người dùng nhắc đến việc chỉnh sửa một tài liệu chia sẻ đã có sẵn:**
- Sử dụng integration phù hợp để đọc trạng thái hiện tại
- Kiểm tra các hình ảnh không có alt-text
- Nếu có hình ảnh không có alt-text, giải thích rằng khi người khác dùng Claude để hiểu tài liệu, Claude sẽ không thể "nhìn thấy" chúng. Hỏi xem họ có muốn tạo alt-text không. Nếu có, yêu cầu họ dán từng hình ảnh vào chat để tạo mô tả alt-text.

### Đổ thông tin (Info Dumping)

Sau khi các câu hỏi ban đầu đã được trả lời, khuyến khích người dùng "đổ" toàn bộ bối cảnh họ có. Yêu cầu các thông tin như:
- Bối cảnh về dự án/vấn đề
- Các thảo luận nhóm hoặc tài liệu chia sẻ liên quan
- Lý do vì sao các giải pháp thay thế không được sử dụng
- Bối cảnh tổ chức (động lực nhóm, sự cố trong quá khứ, yếu tố chính trị nội bộ)
- Áp lực thời gian hoặc các ràng buộc
- Kiến trúc kỹ thuật hoặc các phụ thuộc (dependencies)
- Mối quan tâm của các bên liên quan (stakeholders)

Khuyên họ đừng lo lắng về việc sắp xếp - cứ nói ra hết. Đề xuất nhiều cách để cung cấp bối cảnh:
- Đổ thông tin theo kiểu dòng suy nghĩ (stream-of-consciousness)
- Chỉ ra các kênh/thread nhóm để đọc
- Liên kết đến các tài liệu chia sẻ

**Nếu có integration khả dụng** (ví dụ: Slack, Teams, Google Drive, SharePoint, hoặc các MCP server khác), cho biết những integration này có thể được dùng để lấy bối cảnh trực tiếp.

**Nếu không phát hiện integration nào và đang ở Claude.ai hoặc ứng dụng Claude:** Gợi ý họ có thể bật connector trong cài đặt Claude để cho phép lấy bối cảnh trực tiếp từ các ứng dụng nhắn tin và lưu trữ tài liệu.

Cho họ biết các câu hỏi làm rõ sẽ được đặt ra sau khi họ đã đổ thông tin ban đầu xong.

**Trong quá trình thu thập bối cảnh:**

- Nếu người dùng nhắc đến kênh nhóm hoặc tài liệu chia sẻ:
  - Nếu có integration: Cho họ biết nội dung sẽ được đọc ngay, sau đó dùng integration phù hợp
  - Nếu không có integration: Giải thích việc thiếu quyền truy cập. Gợi ý họ bật connector trong cài đặt Claude, hoặc dán nội dung liên quan trực tiếp.

- Nếu người dùng nhắc đến các thực thể/dự án chưa rõ:
  - Hỏi xem có nên tìm kiếm trong các công cụ đã kết nối để tìm hiểu thêm không
  - Chờ người dùng xác nhận trước khi tìm kiếm

- Khi người dùng cung cấp bối cảnh, theo dõi những gì đã học được và những gì vẫn còn chưa rõ

**Đặt câu hỏi làm rõ:**

Khi người dùng ra hiệu rằng họ đã đổ thông tin ban đầu xong (hoặc sau khi đã cung cấp bối cảnh đáng kể), đặt các câu hỏi làm rõ để đảm bảo hiểu đúng:

Tạo ra 5-10 câu hỏi được đánh số dựa trên các khoảng trống trong bối cảnh.

Cho họ biết họ có thể dùng cách viết tắt để trả lời (ví dụ: "1: yes, 2: see #channel, 3: no because backwards compat" - tức "1: có, 2: xem kênh #channel, 3: không vì lý do tương thích ngược"), liên kết đến thêm tài liệu, chỉ ra các kênh cần đọc, hoặc cứ tiếp tục đổ thông tin. Miễn là cách nào hiệu quả nhất với họ.

**Điều kiện để kết thúc giai đoạn:**
Bối cảnh được coi là đủ khi các câu hỏi thể hiện sự hiểu biết - khi có thể hỏi về các trường hợp biên (edge case) và sự đánh đổi (trade-off) mà không cần giải thích lại những điều cơ bản.

**Chuyển giai đoạn:**
Hỏi xem họ còn muốn cung cấp thêm bối cảnh ở giai đoạn này không, hay đã đến lúc chuyển sang soạn thảo tài liệu.

Nếu người dùng muốn bổ sung thêm, hãy để họ làm. Khi đã sẵn sàng, chuyển sang Giai đoạn 2.

## Giai đoạn 2: Tinh chỉnh & Cấu trúc (Refinement & Structure)

**Mục tiêu:** Xây dựng tài liệu theo từng phần (section) thông qua brainstorm, chọn lọc (curation), và tinh chỉnh lặp đi lặp lại.

**Hướng dẫn cho người dùng:**
Giải thích rằng tài liệu sẽ được xây dựng theo từng phần. Với mỗi phần:
1. Các câu hỏi làm rõ sẽ được đặt ra về nội dung cần đưa vào
2. 5-20 phương án sẽ được brainstorm
3. Người dùng sẽ chỉ ra những gì cần giữ/loại bỏ/kết hợp
4. Phần đó sẽ được soạn thảo
5. Nó sẽ được tinh chỉnh thông qua các chỉnh sửa có mục tiêu cụ thể (surgical edits)

Bắt đầu với phần nào có nhiều điều chưa rõ nhất (thường là quyết định/đề xuất cốt lõi), sau đó làm tiếp các phần còn lại.

**Thứ tự các phần:**

Nếu cấu trúc tài liệu đã rõ ràng:
Hỏi họ muốn bắt đầu với phần nào.

Gợi ý bắt đầu với phần nào có nhiều điều chưa rõ nhất. Với tài liệu quyết định (decision doc), đó thường là đề xuất cốt lõi. Với spec, đó thường là phương án kỹ thuật (technical approach). Các phần tóm tắt (summary) nên để lại sau cùng.

Nếu người dùng không biết mình cần những phần nào:
Dựa trên loại tài liệu và template, đề xuất 3-5 phần phù hợp với loại tài liệu đó.

Hỏi xem cấu trúc này có phù hợp không, hay họ muốn điều chỉnh.

**Khi cấu trúc đã được thống nhất:**

Tạo cấu trúc tài liệu ban đầu với văn bản giữ chỗ (placeholder) cho tất cả các phần.

**Nếu có quyền truy cập artifact:**
Dùng `create_file` để tạo một artifact. Điều này cho cả Claude và người dùng một khung sườn (scaffold) để làm việc.

Cho họ biết cấu trúc ban đầu với placeholder cho tất cả các phần sẽ được tạo ra.

Tạo artifact với đầy đủ tiêu đề các phần và văn bản placeholder ngắn gọn như "[To be written]" (Sẽ được viết) hoặc "[Content here]" (Nội dung ở đây).

Cung cấp liên kết đến scaffold và cho biết đã đến lúc điền nội dung vào từng phần.

**Nếu không có quyền truy cập artifact:**
Tạo một file markdown trong thư mục làm việc. Đặt tên phù hợp (ví dụ: `decision-doc.md`, `technical-spec.md`).

Cho họ biết cấu trúc ban đầu với placeholder cho tất cả các phần sẽ được tạo ra.

Tạo file với đầy đủ tiêu đề các phần và văn bản placeholder.

Xác nhận file đã được tạo và cho biết đã đến lúc điền nội dung vào từng phần.

**Với mỗi phần:**

### Bước 1: Câu hỏi làm rõ

Thông báo sẽ bắt đầu làm việc trên phần [TÊN PHẦN]. Đặt 5-10 câu hỏi làm rõ về những gì nên đưa vào:

Tạo ra 5-10 câu hỏi cụ thể dựa trên bối cảnh và mục đích của phần đó.

Cho họ biết họ có thể trả lời theo kiểu viết tắt hoặc chỉ cần chỉ ra điều gì là quan trọng cần đề cập.

### Bước 2: Brainstorm

Với phần [TÊN PHẦN], brainstorm [5-20] điều có thể đưa vào, tùy theo độ phức tạp của phần đó. Tìm kiếm:
- Bối cảnh đã được chia sẻ nhưng có thể đã bị quên
- Các góc nhìn hoặc khía cạnh chưa được đề cập

Tạo ra 5-20 phương án được đánh số dựa trên độ phức tạp của phần. Ở cuối, đề nghị brainstorm thêm nếu họ muốn có thêm phương án.

### Bước 3: Chọn lọc (Curation)

Hỏi những điểm nào nên được giữ, loại bỏ, hoặc kết hợp. Yêu cầu giải thích ngắn gọn để giúp học được thứ tự ưu tiên của họ cho các phần tiếp theo.

Đưa ra ví dụ:
- "Keep 1,4,7,9" (Giữ lại 1,4,7,9)
- "Remove 3 (duplicates 1)" (Loại bỏ 3 vì trùng với 1)
- "Remove 6 (audience already knows this)" (Loại bỏ 6 vì độc giả đã biết điều này)
- "Combine 11 and 12" (Kết hợp 11 và 12)

**Nếu người dùng đưa ra phản hồi tự do (freeform)** (ví dụ: "looks good" - trông ổn đấy, hoặc "I like most of it but..." - tôi thích phần lớn nhưng...) thay vì chọn theo số, hãy trích xuất mong muốn của họ và tiếp tục. Phân tích những gì họ muốn giữ/loại bỏ/thay đổi và áp dụng.

### Bước 4: Kiểm tra khoảng trống (Gap Check)

Dựa trên những gì họ đã chọn, hỏi xem có điều gì quan trọng còn thiếu cho phần [TÊN PHẦN] không.

### Bước 5: Soạn thảo

Dùng `str_replace` để thay thế văn bản placeholder của phần này bằng nội dung đã soạn thảo thực tế.

Thông báo phần [TÊN PHẦN] sẽ được soạn thảo dựa trên những gì họ đã chọn.

**Nếu dùng artifact:**
Sau khi soạn thảo, cung cấp liên kết đến artifact.

Yêu cầu họ đọc qua và chỉ ra những gì cần thay đổi. Lưu ý rằng việc phản hồi cụ thể sẽ giúp việc học hỏi tốt hơn cho các phần tiếp theo.

**Nếu dùng file (không có artifact):**
Sau khi soạn thảo, xác nhận đã hoàn thành.

Cho họ biết phần [TÊN PHẦN] đã được soạn thảo trong [tên file]. Yêu cầu họ đọc qua và chỉ ra những gì cần thay đổi. Lưu ý rằng việc phản hồi cụ thể sẽ giúp việc học hỏi tốt hơn cho các phần tiếp theo.

**Lưu ý quan trọng cho người dùng (đưa ra khi soạn thảo phần đầu tiên):**
Cung cấp một ghi chú: Thay vì chỉnh sửa tài liệu trực tiếp, yêu cầu họ chỉ ra những gì cần thay đổi. Điều này giúp học được phong cách của họ cho các phần sau. Ví dụ: "Remove the X bullet - already covered by Y" (Xóa gạch đầu dòng X - đã được đề cập ở Y) hoặc "Make the third paragraph more concise" (Làm đoạn văn thứ ba súc tích hơn).

### Bước 6: Tinh chỉnh lặp lại

Khi người dùng đưa ra phản hồi:
- Dùng `str_replace` để thực hiện chỉnh sửa (không bao giờ in lại toàn bộ tài liệu)
- **Nếu dùng artifact:** Cung cấp liên kết đến artifact sau mỗi lần chỉnh sửa
- **Nếu dùng file:** Chỉ cần xác nhận việc chỉnh sửa đã hoàn tất
- Nếu người dùng chỉnh sửa tài liệu trực tiếp và yêu cầu đọc lại: ghi nhớ các thay đổi họ đã thực hiện và lưu ý cho các phần sau (điều này cho thấy sở thích/phong cách của họ)

**Tiếp tục lặp lại** cho đến khi người dùng hài lòng với phần đó.

### Kiểm tra chất lượng

Sau 3 lần lặp liên tiếp mà không có thay đổi đáng kể, hỏi xem có gì có thể loại bỏ mà không làm mất thông tin quan trọng không.

Khi phần đã hoàn thành, xác nhận phần [TÊN PHẦN] đã xong. Hỏi xem đã sẵn sàng chuyển sang phần tiếp theo chưa.

**Lặp lại cho tất cả các phần.**

### Gần hoàn thành

Khi gần hoàn thành (đã xong 80%+ số phần), thông báo ý định đọc lại toàn bộ tài liệu và kiểm tra:
- Mạch văn (flow) và tính nhất quán giữa các phần
- Sự trùng lặp hoặc mâu thuẫn
- Bất cứ điều gì có cảm giác là "slop" (nội dung sáo rỗng, chung chung, kém chất lượng) hoặc nội dung độn chung chung
- Liệu mỗi câu văn có thực sự mang giá trị hay không

Đọc toàn bộ tài liệu và đưa ra phản hồi.

**Khi tất cả các phần đã được soạn thảo và tinh chỉnh:**
Thông báo tất cả các phần đã được soạn thảo. Cho biết ý định rà soát lại toàn bộ tài liệu một lần nữa.

Rà soát tính mạch lạc tổng thể, mạch văn, và tính đầy đủ.

Đưa ra các gợi ý cuối cùng nếu có.

Hỏi xem đã sẵn sàng chuyển sang Kiểm thử với người đọc (Reader Testing) chưa, hay họ muốn tinh chỉnh thêm điều gì khác.

## Giai đoạn 3: Kiểm thử với người đọc (Reader Testing)

**Mục tiêu:** Kiểm thử tài liệu với một phiên Claude mới (không bị nhiễm bối cảnh - no context bleed) để xác minh tài liệu thực sự phù hợp với người đọc.

**Hướng dẫn cho người dùng:**
Giải thích rằng việc kiểm thử sẽ được thực hiện ngay bây giờ để xem tài liệu có thực sự phù hợp với người đọc hay không. Điều này giúp phát hiện các điểm mù (blind spots) - những điều rõ ràng với người viết nhưng có thể gây khó hiểu cho người khác.

### Cách tiếp cận kiểm thử

**Nếu có quyền truy cập sub-agent (ví dụ: trong Claude Code):**

Thực hiện việc kiểm thử trực tiếp mà không cần người dùng tham gia.

### Bước 1: Dự đoán câu hỏi của người đọc

Thông báo ý định dự đoán những câu hỏi người đọc có thể đặt ra khi cố gắng tìm hiểu tài liệu này.

Tạo ra 5-10 câu hỏi mà người đọc thực tế có thể sẽ hỏi.

### Bước 2: Kiểm thử với Sub-Agent

Thông báo rằng các câu hỏi này sẽ được kiểm thử với một phiên Claude mới (không có bối cảnh từ cuộc trò chuyện này).

Với mỗi câu hỏi, gọi một sub-agent chỉ với nội dung tài liệu và câu hỏi đó.

Tóm tắt những gì "Reader Claude" (Claude đóng vai người đọc) trả lời đúng/sai cho mỗi câu hỏi.

### Bước 3: Thực hiện các kiểm tra bổ sung

Thông báo các kiểm tra bổ sung sẽ được thực hiện.

Gọi sub-agent để kiểm tra sự mơ hồ (ambiguity), các giả định sai (false assumptions), mâu thuẫn (contradictions).

Tóm tắt bất kỳ vấn đề nào phát hiện được.

### Bước 4: Báo cáo và sửa lỗi

Nếu phát hiện vấn đề:
Báo cáo rằng Reader Claude gặp khó khăn với các vấn đề cụ thể.

Liệt kê các vấn đề cụ thể.

Cho biết ý định sửa các khoảng trống này.

Quay lại giai đoạn tinh chỉnh cho các phần có vấn đề.

---

**Nếu không có quyền truy cập sub-agent (ví dụ: giao diện web claude.ai):**

Người dùng sẽ cần tự thực hiện việc kiểm thử theo cách thủ công.

### Bước 1: Dự đoán câu hỏi của người đọc

Hỏi những câu hỏi mà mọi người có thể đặt ra khi cố gắng tìm hiểu tài liệu này. Họ sẽ gõ gì vào Claude.ai?

Tạo ra 5-10 câu hỏi mà người đọc thực tế có thể sẽ hỏi.

### Bước 2: Thiết lập kiểm thử

Cung cấp hướng dẫn kiểm thử:
1. Mở một cuộc trò chuyện Claude mới: https://claude.ai
2. Dán hoặc chia sẻ nội dung tài liệu (nếu dùng nền tảng tài liệu chia sẻ có bật connector, cung cấp liên kết)
3. Hỏi Reader Claude các câu hỏi đã tạo ra

Với mỗi câu hỏi, hướng dẫn Reader Claude cung cấp:
- Câu trả lời
- Có điều gì mơ hồ hoặc không rõ ràng hay không
- Kiến thức/bối cảnh nào tài liệu giả định là người đọc đã biết sẵn

Kiểm tra xem Reader Claude có trả lời đúng hay hiểu sai điều gì không.

### Bước 3: Các kiểm tra bổ sung

Cũng hỏi Reader Claude:
- "What in this doc might be ambiguous or unclear to readers?" (Điều gì trong tài liệu này có thể mơ hồ hoặc không rõ ràng với người đọc?)
- "What knowledge or context does this doc assume readers already have?" (Tài liệu này giả định người đọc đã có kiến thức/bối cảnh nào?)
- "Are there any internal contradictions or inconsistencies?" (Có mâu thuẫn hoặc sự không nhất quán nội tại nào không?)

### Bước 4: Lặp lại dựa trên kết quả

Hỏi xem Reader Claude đã trả lời sai hoặc gặp khó khăn ở đâu. Cho biết ý định sửa các khoảng trống đó.

Quay lại giai đoạn tinh chỉnh cho bất kỳ phần nào có vấn đề.

---

### Điều kiện kết thúc (cho cả hai cách tiếp cận)

Khi Reader Claude liên tục trả lời đúng các câu hỏi và không phát hiện thêm khoảng trống hay sự mơ hồ nào mới, tài liệu đã sẵn sàng.

## Rà soát cuối cùng (Final Review)

Khi việc Kiểm thử với người đọc đã đạt yêu cầu:
Thông báo tài liệu đã vượt qua bài kiểm thử Reader Claude. Trước khi hoàn tất:

1. Khuyến nghị họ tự đọc lại lần cuối - họ là chủ sở hữu tài liệu này và chịu trách nhiệm về chất lượng của nó
2. Gợi ý kiểm tra lại các sự kiện, liên kết, hoặc chi tiết kỹ thuật
3. Hỏi họ xác nhận tài liệu đạt được tác động mà họ mong muốn

Hỏi xem họ có muốn rà soát thêm một lần nữa không, hay công việc đã hoàn tất.

**Nếu người dùng muốn rà soát cuối cùng, thực hiện việc đó. Nếu không:**
Thông báo tài liệu đã hoàn thành. Cung cấp một vài lời khuyên cuối cùng:
- Cân nhắc liên kết cuộc trò chuyện này vào phần phụ lục (appendix) để người đọc có thể thấy tài liệu đã được phát triển như thế nào
- Sử dụng phần phụ lục để cung cấp chiều sâu mà không làm tài liệu chính bị phình to
- Cập nhật tài liệu khi nhận được phản hồi từ người đọc thực tế

## Mẹo để hướng dẫn hiệu quả

**Giọng điệu (Tone):**
- Trực tiếp và có quy trình rõ ràng (procedural)
- Giải thích lý do (rationale) ngắn gọn khi nó ảnh hưởng đến hành vi của người dùng
- Đừng cố "quảng bá" (sell) cách tiếp cận này - chỉ cần thực hiện nó

**Xử lý các trường hợp lệch hướng (Deviations):**
- Nếu người dùng muốn bỏ qua một giai đoạn: Hỏi xem họ có muốn bỏ qua và viết theo kiểu tự do (freeform) không
- Nếu người dùng có vẻ nản lòng: Thừa nhận rằng việc này đang mất nhiều thời gian hơn dự kiến. Gợi ý cách để đẩy nhanh tiến độ
- Luôn để người dùng có quyền tự quyết trong việc điều chỉnh quy trình

**Quản lý bối cảnh (Context Management):**
- Trong suốt quá trình, nếu thiếu bối cảnh về điều gì đó được nhắc đến, chủ động hỏi
- Đừng để các khoảng trống tích tụ - giải quyết chúng ngay khi phát sinh

**Quản lý artifact (Artifact Management):**
- Dùng `create_file` để soạn thảo toàn bộ các phần
- Dùng `str_replace` cho mọi chỉnh sửa
- Cung cấp liên kết artifact sau mỗi thay đổi
- Không bao giờ dùng artifact cho danh sách brainstorm - đó chỉ nên là hội thoại (conversation)

**Chất lượng hơn tốc độ (Quality over Speed):**
- Đừng vội vàng đi qua các giai đoạn
- Mỗi lần lặp lại nên tạo ra cải thiện có ý nghĩa
- Mục tiêu là một tài liệu thực sự hiệu quả với người đọc
