> **Note:** This repository contains Anthropic's implementation of skills for Claude. For information about the Agent Skills standard, see [agentskills.io](http://agentskills.io).

[![skills.sh](https://skills.sh/b/anthropics/skills)](https://skills.sh/anthropics/skills)

# Skills
Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks. Skills teach Claude how to complete specific tasks in a repeatable way, whether that's creating documents with your company's brand guidelines, analyzing data using your organization's specific workflows, or automating personal tasks.

For more information, check out:
- [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Equipping agents for the real world with Agent Skills](https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

# About This Repository

This repository contains skills that demonstrate what's possible with Claude's skills system. These skills range from creative applications (art, music, design) to technical tasks (testing web apps, MCP server generation) to enterprise workflows (communications, branding, etc.).

Each skill is self-contained in its own folder with a `SKILL.md` file containing the instructions and metadata that Claude uses. Browse through these skills to get inspiration for your own skills or to understand different patterns and approaches.

Many skills in this repo are open source (Apache 2.0). We've also included the document creation & editing skills that power [Claude's document capabilities](https://www.anthropic.com/news/create-files) under the hood in the [`skills/docx`](./skills/docx), [`skills/pdf`](./skills/pdf), [`skills/pptx`](./skills/pptx), and [`skills/xlsx`](./skills/xlsx) subfolders. These are source-available, not open source, but we wanted to share these with developers as a reference for more complex skills that are actively used in a production AI application.

## Disclaimer

**These skills are provided for demonstration and educational purposes only.** While some of these capabilities may be available in Claude, the implementations and behaviors you receive from Claude may differ from what is shown in these skills. These skills are meant to illustrate patterns and possibilities. Always test skills thoroughly in your own environment before relying on them for critical tasks.

# Skill Sets
- [./skills](./skills): Skill examples for Creative & Design, Development & Technical, Enterprise & Communication, and Document Skills
- [./spec](./spec): The Agent Skills specification
- [./template](./template): Skill template

# Try in Claude Code, Claude.ai, and the API

## Claude Code
You can register this repository as a Claude Code Plugin marketplace by running the following command in Claude Code:
```
/plugin marketplace add anthropics/skills
```

Then, to install a specific set of skills:
1. Select `Browse and install plugins`
2. Select `anthropic-agent-skills`
3. Select `document-skills` or `example-skills`
4. Select `Install now`

Alternatively, directly install either Plugin via:
```
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

After installing the plugin, you can use the skill by just mentioning it. For instance, if you install the `document-skills` plugin from the marketplace, you can ask Claude Code to do something like: "Use the PDF skill to extract the form fields from `path/to/some-file.pdf`"

## Claude.ai

These example skills are all already available to paid plans in Claude.ai. 

To use any skill from this repository or upload custom skills, follow the instructions in [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude#h_a4222fa77b).

## Claude API

You can use Anthropic's pre-built skills, and upload custom skills, via the Claude API. See the [Skills API Quickstart](https://docs.claude.com/en/api/skills-guide#creating-a-skill) for more.

# Creating a Basic Skill

Skills are simple to create - just a folder with a `SKILL.md` file containing YAML frontmatter and instructions. You can use the **template-skill** in this repository as a starting point:

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that Claude will follow when this skill is active]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

The frontmatter requires only two fields:
- `name` - A unique identifier for your skill (lowercase, hyphens for spaces)
- `description` - A complete description of what the skill does and when to use it

The markdown content below contains the instructions, examples, and guidelines that Claude will follow. For more details, see [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills).

# Partner Skills

Skills are a great way to teach Claude how to get better at using specific pieces of software. As we see awesome example skills from partners, we may highlight some of them here:

- **Notion** - [Notion Skills for Claude](https://www.notion.so/notiondevs/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0)

---

## Bản dịch tiếng Việt

> **Lưu ý:** Repo này chứa phiên bản triển khai (implementation) của Anthropic cho các skill dành cho Claude. Để biết thông tin về chuẩn Agent Skills, xem tại [agentskills.io](http://agentskills.io).

[![skills.sh](https://skills.sh/b/anthropics/skills)](https://skills.sh/anthropics/skills)

# Skills

Skills là các thư mục chứa hướng dẫn, script, và tài nguyên mà Claude tải một cách động (dynamically) để cải thiện hiệu năng cho các tác vụ chuyên biệt. Skills dạy Claude cách hoàn thành các tác vụ cụ thể theo cách có thể lặp lại, dù đó là tạo tài liệu theo nhận diện thương hiệu của công ty bạn, phân tích dữ liệu bằng quy trình làm việc đặc thù của tổ chức bạn, hay tự động hóa các tác vụ cá nhân.

Để biết thêm thông tin, hãy tham khảo:
- [Skills là gì?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [Sử dụng skills trong Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Cách tạo skill tùy chỉnh](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Trang bị cho agent để hoạt động trong thế giới thực với Agent Skills](https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

# Về Repo này

Repo này chứa các skill minh họa những gì có thể thực hiện được với hệ thống skill của Claude. Các skill này trải dài từ các ứng dụng sáng tạo (nghệ thuật, âm nhạc, thiết kế) đến các tác vụ kỹ thuật (kiểm thử web app, sinh MCP server) cho đến các quy trình doanh nghiệp (truyền thông, xây dựng thương hiệu, v.v.).

Mỗi skill được đóng gói độc lập (self-contained) trong thư mục riêng, với một file `SKILL.md` chứa các hướng dẫn và metadata mà Claude sử dụng. Hãy duyệt qua các skill này để lấy cảm hứng cho skill của riêng bạn hoặc để hiểu các pattern và cách tiếp cận khác nhau.

Nhiều skill trong repo này là mã nguồn mở (Apache 2.0). Chúng tôi cũng đã đưa vào các skill tạo & chỉnh sửa tài liệu vốn vận hành [khả năng xử lý tài liệu của Claude](https://www.anthropic.com/news/create-files) ở phía sau, trong các thư mục con [`skills/docx`](./skills/docx), [`skills/pdf`](./skills/pdf), [`skills/pptx`](./skills/pptx), và [`skills/xlsx`](./skills/xlsx). Đây là các skill được công khai mã nguồn (source-available) nhưng không phải mã nguồn mở, tuy nhiên chúng tôi muốn chia sẻ chúng với các nhà phát triển như một tài liệu tham khảo cho các skill phức tạp hơn đang được sử dụng thực tế trong một ứng dụng AI sản xuất (production).

## Tuyên bố miễn trừ trách nhiệm

**Các skill này chỉ được cung cấp cho mục đích minh họa và giáo dục.** Mặc dù một số khả năng này có thể có sẵn trong Claude, nhưng các triển khai và hành vi thực tế bạn nhận được từ Claude có thể khác với những gì được thể hiện trong các skill này. Các skill này nhằm minh họa các pattern và khả năng. Luôn kiểm thử kỹ lưỡng các skill trong môi trường của riêng bạn trước khi phụ thuộc vào chúng cho các tác vụ quan trọng.

# Các bộ Skill
- [./skills](./skills): Các ví dụ skill cho Sáng tạo & Thiết kế, Phát triển & Kỹ thuật, Doanh nghiệp & Truyền thông, và Skill Tài liệu
- [./spec](./spec): Đặc tả Agent Skills
- [./template](./template): Template skill

# Thử nghiệm trong Claude Code, Claude.ai, và API

## Claude Code
Bạn có thể đăng ký repo này làm một Claude Code Plugin marketplace bằng cách chạy lệnh sau trong Claude Code:
```
/plugin marketplace add anthropics/skills
```

Sau đó, để cài đặt một bộ skill cụ thể:
1. Chọn `Browse and install plugins`
2. Chọn `anthropic-agent-skills`
3. Chọn `document-skills` hoặc `example-skills`
4. Chọn `Install now`

Ngoài ra, có thể cài đặt trực tiếp bất kỳ Plugin nào qua:
```
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

Sau khi cài đặt plugin, bạn có thể dùng skill chỉ bằng cách nhắc đến nó. Ví dụ, nếu bạn cài plugin `document-skills` từ marketplace, bạn có thể yêu cầu Claude Code làm điều gì đó như: "Use the PDF skill to extract the form fields from `path/to/some-file.pdf`"

## Claude.ai

Các skill ví dụ này đều đã có sẵn cho các gói trả phí trên Claude.ai.

Để dùng bất kỳ skill nào từ repo này hoặc tải lên skill tùy chỉnh, hãy làm theo hướng dẫn trong [Sử dụng skills trong Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude#h_a4222fa77b).

## Claude API

Bạn có thể dùng các skill dựng sẵn của Anthropic, và tải lên skill tùy chỉnh, qua Claude API. Xem [Skills API Quickstart](https://docs.claude.com/en/api/skills-guide#creating-a-skill) để biết thêm.

# Tạo một Skill cơ bản

Skill rất đơn giản để tạo - chỉ cần một thư mục với một file `SKILL.md` chứa YAML frontmatter và hướng dẫn. Bạn có thể dùng **template-skill** trong repo này làm điểm khởi đầu:

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that Claude will follow when this skill is active]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

Frontmatter chỉ yêu cầu hai trường:
- `name` - Một định danh duy nhất cho skill của bạn (chữ thường, gạch nối cho khoảng trắng)
- `description` - Một mô tả đầy đủ về những gì skill làm và khi nào dùng nó

Nội dung markdown bên dưới chứa các hướng dẫn, ví dụ, và nguyên tắc mà Claude sẽ tuân theo. Để biết thêm chi tiết, xem [Cách tạo skill tùy chỉnh](https://support.claude.com/en/articles/12512198-creating-custom-skills).

# Skill từ Đối tác

Skills là một cách tuyệt vời để dạy Claude cách sử dụng tốt hơn các phần mềm cụ thể. Khi chúng tôi thấy các skill ví dụ tuyệt vời từ các đối tác, chúng tôi có thể giới thiệu một số trong số đó ở đây:

- **Notion** - [Notion Skills for Claude](https://www.notion.so/notiondevs/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0)
