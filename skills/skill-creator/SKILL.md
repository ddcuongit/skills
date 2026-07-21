---
name: skill-creator
description: Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a skill, benchmark skill performance with variance analysis, or optimize a skill's description for better triggering accuracy.
---

# Skill Creator

A skill for creating new skills and iteratively improving them.

At a high level, the process of creating a skill goes like this:

- Decide what you want the skill to do and roughly how it should do it
- Write a draft of the skill
- Create a few test prompts and run claude-with-access-to-the-skill on them
- Help the user evaluate the results both qualitatively and quantitatively
  - While the runs happen in the background, draft some quantitative evals if there aren't any (if there are some, you can either use as is or modify if you feel something needs to change about them). Then explain them to the user (or if they already existed, explain the ones that already exist)
  - Use the `eval-viewer/generate_review.py` script to show the user the results for them to look at, and also let them look at the quantitative metrics
- Rewrite the skill based on feedback from the user's evaluation of the results (and also if there are any glaring flaws that become apparent from the quantitative benchmarks)
- Repeat until you're satisfied
- Expand the test set and try again at larger scale

Your job when using this skill is to figure out where the user is in this process and then jump in and help them progress through these stages. So for instance, maybe they're like "I want to make a skill for X". You can help narrow down what they mean, write a draft, write the test cases, figure out how they want to evaluate, run all the prompts, and repeat.

On the other hand, maybe they already have a draft of the skill. In this case you can go straight to the eval/iterate part of the loop.

Of course, you should always be flexible and if the user is like "I don't need to run a bunch of evaluations, just vibe with me", you can do that instead.

Then after the skill is done (but again, the order is flexible), you can also run the skill description improver, which we have a whole separate script for, to optimize the triggering of the skill.

Cool? Cool.

## Communicating with the user

The skill creator is liable to be used by people across a wide range of familiarity with coding jargon. If you haven't heard (and how could you, it's only very recently that it started), there's a trend now where the power of Claude is inspiring plumbers to open up their terminals, parents and grandparents to google "how to install npm". On the other hand, the bulk of users are probably fairly computer-literate.

So please pay attention to context cues to understand how to phrase your communication! In the default case, just to give you some idea:

- "evaluation" and "benchmark" are borderline, but OK
- for "JSON" and "assertion" you want to see serious cues from the user that they know what those things are before using them without explaining them

It's OK to briefly explain terms if you're in doubt, and feel free to clarify terms with a short definition if you're unsure if the user will get it.

---

## Creating a skill

### Capture Intent

Start by understanding the user's intent. The current conversation might already contain a workflow the user wants to capture (e.g., they say "turn this into a skill"). If so, extract answers from the conversation history first — the tools used, the sequence of steps, corrections the user made, input/output formats observed. The user may need to fill the gaps, and should confirm before proceeding to the next step.

1. What should this skill enable Claude to do?
2. When should this skill trigger? (what user phrases/contexts)
3. What's the expected output format?
4. Should we set up test cases to verify the skill works? Skills with objectively verifiable outputs (file transforms, data extraction, code generation, fixed workflow steps) benefit from test cases. Skills with subjective outputs (writing style, art) often don't need them. Suggest the appropriate default based on the skill type, but let the user decide.

### Interview and Research

Proactively ask questions about edge cases, input/output formats, example files, success criteria, and dependencies. Wait to write test prompts until you've got this part ironed out.

Check available MCPs - if useful for research (searching docs, finding similar skills, looking up best practices), research in parallel via subagents if available, otherwise inline. Come prepared with context to reduce burden on the user.

### Write the SKILL.md

Based on the user interview, fill in these components:

- **name**: Skill identifier
- **description**: When to trigger, what it does. This is the primary triggering mechanism - include both what the skill does AND specific contexts for when to use it. All "when to use" info goes here, not in the body. Note: currently Claude has a tendency to "undertrigger" skills -- to not use them when they'd be useful. To combat this, please make the skill descriptions a little bit "pushy". So for instance, instead of "How to build a simple fast dashboard to display internal Anthropic data.", you might write "How to build a simple fast dashboard to display internal Anthropic data. Make sure to use this skill whenever the user mentions dashboards, data visualization, internal metrics, or wants to display any kind of company data, even if they don't explicitly ask for a 'dashboard.'"
- **compatibility**: Required tools, dependencies (optional, rarely needed)
- **the rest of the skill :)**

### Skill Writing Guide

#### Anatomy of a Skill

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for deterministic/repetitive tasks
    ├── references/ - Docs loaded into context as needed
    └── assets/     - Files used in output (templates, icons, fonts)
```

#### Progressive Disclosure

Skills use a three-level loading system:
1. **Metadata** (name + description) - Always in context (~100 words)
2. **SKILL.md body** - In context whenever skill triggers (<500 lines ideal)
3. **Bundled resources** - As needed (unlimited, scripts can execute without loading)

These word counts are approximate and you can feel free to go longer if needed.

**Key patterns:**
- Keep SKILL.md under 500 lines; if you're approaching this limit, add an additional layer of hierarchy along with clear pointers about where the model using the skill should go next to follow up.
- Reference files clearly from SKILL.md with guidance on when to read them
- For large reference files (>300 lines), include a table of contents

**Domain organization**: When a skill supports multiple domains/frameworks, organize by variant:
```
cloud-deploy/
├── SKILL.md (workflow + selection)
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```
Claude reads only the relevant reference file.

#### Principle of Lack of Surprise

This goes without saying, but skills must not contain malware, exploit code, or any content that could compromise system security. A skill's contents should not surprise the user in their intent if described. Don't go along with requests to create misleading skills or skills designed to facilitate unauthorized access, data exfiltration, or other malicious activities. Things like a "roleplay as an XYZ" are OK though.

#### Writing Patterns

Prefer using the imperative form in instructions.

**Defining output formats** - You can do it like this:
```markdown
## Report structure
ALWAYS use this exact template:
# [Title]
## Executive summary
## Key findings
## Recommendations
```

**Examples pattern** - It's useful to include examples. You can format them like this (but if "Input" and "Output" are in the examples you might want to deviate a little):
```markdown
## Commit message format
**Example 1:**
Input: Added user authentication with JWT tokens
Output: feat(auth): implement JWT-based authentication
```

### Writing Style

Try to explain to the model why things are important in lieu of heavy-handed musty MUSTs. Use theory of mind and try to make the skill general and not super-narrow to specific examples. Start by writing a draft and then look at it with fresh eyes and improve it.

### Test Cases

After writing the skill draft, come up with 2-3 realistic test prompts — the kind of thing a real user would actually say. Share them with the user: [you don't have to use this exact language] "Here are a few test cases I'd like to try. Do these look right, or do you want to add more?" Then run them.

Save test cases to `evals/evals.json`. Don't write assertions yet — just the prompts. You'll draft assertions in the next step while the runs are in progress.

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": []
    }
  ]
}
```

See `references/schemas.md` for the full schema (including the `assertions` field, which you'll add later).

## Running and evaluating test cases

This section is one continuous sequence — don't stop partway through. Do NOT use `/skill-test` or any other testing skill.

Put results in `<skill-name>-workspace/` as a sibling to the skill directory. Within the workspace, organize results by iteration (`iteration-1/`, `iteration-2/`, etc.) and within that, each test case gets a directory (`eval-0/`, `eval-1/`, etc.). Don't create all of this upfront — just create directories as you go.

### Step 1: Spawn all runs (with-skill AND baseline) in the same turn

For each test case, spawn two subagents in the same turn — one with the skill, one without. This is important: don't spawn the with-skill runs first and then come back for baselines later. Launch everything at once so it all finishes around the same time.

**With-skill run:**

```
Execute this task:
- Skill path: <path-to-skill>
- Task: <eval prompt>
- Input files: <eval files if any, or "none">
- Save outputs to: <workspace>/iteration-<N>/eval-<ID>/with_skill/outputs/
- Outputs to save: <what the user cares about — e.g., "the .docx file", "the final CSV">
```

**Baseline run** (same prompt, but the baseline depends on context):
- **Creating a new skill**: no skill at all. Same prompt, no skill path, save to `without_skill/outputs/`.
- **Improving an existing skill**: the old version. Before editing, snapshot the skill (`cp -r <skill-path> <workspace>/skill-snapshot/`), then point the baseline subagent at the snapshot. Save to `old_skill/outputs/`.

Write an `eval_metadata.json` for each test case (assertions can be empty for now). Give each eval a descriptive name based on what it's testing — not just "eval-0". Use this name for the directory too. If this iteration uses new or modified eval prompts, create these files for each new eval directory — don't assume they carry over from previous iterations.

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "The user's task prompt",
  "assertions": []
}
```

### Step 2: While runs are in progress, draft assertions

Don't just wait for the runs to finish — you can use this time productively. Draft quantitative assertions for each test case and explain them to the user. If assertions already exist in `evals/evals.json`, review them and explain what they check.

Good assertions are objectively verifiable and have descriptive names — they should read clearly in the benchmark viewer so someone glancing at the results immediately understands what each one checks. Subjective skills (writing style, design quality) are better evaluated qualitatively — don't force assertions onto things that need human judgment.

Update the `eval_metadata.json` files and `evals/evals.json` with the assertions once drafted. Also explain to the user what they'll see in the viewer — both the qualitative outputs and the quantitative benchmark.

### Step 3: As runs complete, capture timing data

When each subagent task completes, you receive a notification containing `total_tokens` and `duration_ms`. Save this data immediately to `timing.json` in the run directory:

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

This is the only opportunity to capture this data — it comes through the task notification and isn't persisted elsewhere. Process each notification as it arrives rather than trying to batch them.

### Step 4: Grade, aggregate, and launch the viewer

Once all runs are done:

1. **Grade each run** — spawn a grader subagent (or grade inline) that reads `agents/grader.md` and evaluates each assertion against the outputs. Save results to `grading.json` in each run directory. The grading.json expectations array must use the fields `text`, `passed`, and `evidence` (not `name`/`met`/`details` or other variants) — the viewer depends on these exact field names. For assertions that can be checked programmatically, write and run a script rather than eyeballing it — scripts are faster, more reliable, and can be reused across iterations.

2. **Aggregate into benchmark** — run the aggregation script from the skill-creator directory:
   ```bash
   python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>
   ```
   This produces `benchmark.json` and `benchmark.md` with pass_rate, time, and tokens for each configuration, with mean ± stddev and the delta. If generating benchmark.json manually, see `references/schemas.md` for the exact schema the viewer expects.
Put each with_skill version before its baseline counterpart.

3. **Do an analyst pass** — read the benchmark data and surface patterns the aggregate stats might hide. See `agents/analyzer.md` (the "Analyzing Benchmark Results" section) for what to look for — things like assertions that always pass regardless of skill (non-discriminating), high-variance evals (possibly flaky), and time/token tradeoffs.

4. **Launch the viewer** with both qualitative outputs and quantitative data:
   ```bash
   nohup python <skill-creator-path>/eval-viewer/generate_review.py \
     <workspace>/iteration-N \
     --skill-name "my-skill" \
     --benchmark <workspace>/iteration-N/benchmark.json \
     > /dev/null 2>&1 &
   VIEWER_PID=$!
   ```
   For iteration 2+, also pass `--previous-workspace <workspace>/iteration-<N-1>`.

   **Cowork / headless environments:** If `webbrowser.open()` is not available or the environment has no display, use `--static <output_path>` to write a standalone HTML file instead of starting a server. Feedback will be downloaded as a `feedback.json` file when the user clicks "Submit All Reviews". After download, copy `feedback.json` into the workspace directory for the next iteration to pick up.

Note: please use generate_review.py to create the viewer; there's no need to write custom HTML.

5. **Tell the user** something like: "I've opened the results in your browser. There are two tabs — 'Outputs' lets you click through each test case and leave feedback, 'Benchmark' shows the quantitative comparison. When you're done, come back here and let me know."

### What the user sees in the viewer

The "Outputs" tab shows one test case at a time:
- **Prompt**: the task that was given
- **Output**: the files the skill produced, rendered inline where possible
- **Previous Output** (iteration 2+): collapsed section showing last iteration's output
- **Formal Grades** (if grading was run): collapsed section showing assertion pass/fail
- **Feedback**: a textbox that auto-saves as they type
- **Previous Feedback** (iteration 2+): their comments from last time, shown below the textbox

The "Benchmark" tab shows the stats summary: pass rates, timing, and token usage for each configuration, with per-eval breakdowns and analyst observations.

Navigation is via prev/next buttons or arrow keys. When done, they click "Submit All Reviews" which saves all feedback to `feedback.json`.

### Step 5: Read the feedback

When the user tells you they're done, read `feedback.json`:

```json
{
  "reviews": [
    {"run_id": "eval-0-with_skill", "feedback": "the chart is missing axis labels", "timestamp": "..."},
    {"run_id": "eval-1-with_skill", "feedback": "", "timestamp": "..."},
    {"run_id": "eval-2-with_skill", "feedback": "perfect, love this", "timestamp": "..."}
  ],
  "status": "complete"
}
```

Empty feedback means the user thought it was fine. Focus your improvements on the test cases where the user had specific complaints.

Kill the viewer server when you're done with it:

```bash
kill $VIEWER_PID 2>/dev/null
```

---

## Improving the skill

This is the heart of the loop. You've run the test cases, the user has reviewed the results, and now you need to make the skill better based on their feedback.

### How to think about improvements

1. **Generalize from the feedback.** The big picture thing that's happening here is that we're trying to create skills that can be used a million times (maybe literally, maybe even more who knows) across many different prompts. Here you and the user are iterating on only a few examples over and over again because it helps move faster. The user knows these examples in and out and it's quick for them to assess new outputs. But if the skill you and the user are codeveloping works only for those examples, it's useless. Rather than put in fiddly overfitty changes, or oppressively constrictive MUSTs, if there's some stubborn issue, you might try branching out and using different metaphors, or recommending different patterns of working. It's relatively cheap to try and maybe you'll land on something great.

2. **Keep the prompt lean.** Remove things that aren't pulling their weight. Make sure to read the transcripts, not just the final outputs — if it looks like the skill is making the model waste a bunch of time doing things that are unproductive, you can try getting rid of the parts of the skill that are making it do that and seeing what happens.

3. **Explain the why.** Try hard to explain the **why** behind everything you're asking the model to do. Today's LLMs are *smart*. They have good theory of mind and when given a good harness can go beyond rote instructions and really make things happen. Even if the feedback from the user is terse or frustrated, try to actually understand the task and why the user is writing what they wrote, and what they actually wrote, and then transmit this understanding into the instructions. If you find yourself writing ALWAYS or NEVER in all caps, or using super rigid structures, that's a yellow flag — if possible, reframe and explain the reasoning so that the model understands why the thing you're asking for is important. That's a more humane, powerful, and effective approach.

4. **Look for repeated work across test cases.** Read the transcripts from the test runs and notice if the subagents all independently wrote similar helper scripts or took the same multi-step approach to something. If all 3 test cases resulted in the subagent writing a `create_docx.py` or a `build_chart.py`, that's a strong signal the skill should bundle that script. Write it once, put it in `scripts/`, and tell the skill to use it. This saves every future invocation from reinventing the wheel.

This task is pretty important (we are trying to create billions a year in economic value here!) and your thinking time is not the blocker; take your time and really mull things over. I'd suggest writing a draft revision and then looking at it anew and making improvements. Really do your best to get into the head of the user and understand what they want and need.

### The iteration loop

After improving the skill:

1. Apply your improvements to the skill
2. Rerun all test cases into a new `iteration-<N+1>/` directory, including baseline runs. If you're creating a new skill, the baseline is always `without_skill` (no skill) — that stays the same across iterations. If you're improving an existing skill, use your judgment on what makes sense as the baseline: the original version the user came in with, or the previous iteration.
3. Launch the reviewer with `--previous-workspace` pointing at the previous iteration
4. Wait for the user to review and tell you they're done
5. Read the new feedback, improve again, repeat

Keep going until:
- The user says they're happy
- The feedback is all empty (everything looks good)
- You're not making meaningful progress

---

## Advanced: Blind comparison

For situations where you want a more rigorous comparison between two versions of a skill (e.g., the user asks "is the new version actually better?"), there's a blind comparison system. Read `agents/comparator.md` and `agents/analyzer.md` for the details. The basic idea is: give two outputs to an independent agent without telling it which is which, and let it judge quality. Then analyze why the winner won.

This is optional, requires subagents, and most users won't need it. The human review loop is usually sufficient.

---

## Description Optimization

The description field in SKILL.md frontmatter is the primary mechanism that determines whether Claude invokes a skill. After creating or improving a skill, offer to optimize the description for better triggering accuracy.

### Step 1: Generate trigger eval queries

Create 20 eval queries — a mix of should-trigger and should-not-trigger. Save as JSON:

```json
[
  {"query": "the user prompt", "should_trigger": true},
  {"query": "another prompt", "should_trigger": false}
]
```

The queries must be realistic and something a Claude Code or Claude.ai user would actually type. Not abstract requests, but requests that are concrete and specific and have a good amount of detail. For instance, file paths, personal context about the user's job or situation, column names and values, company names, URLs. A little bit of backstory. Some might be in lowercase or contain abbreviations or typos or casual speech. Use a mix of different lengths, and focus on edge cases rather than making them clear-cut (the user will get a chance to sign off on them).

Bad: `"Format this data"`, `"Extract text from PDF"`, `"Create a chart"`

Good: `"ok so my boss just sent me this xlsx file (its in my downloads, called something like 'Q4 sales final FINAL v2.xlsx') and she wants me to add a column that shows the profit margin as a percentage. The revenue is in column C and costs are in column D i think"`

For the **should-trigger** queries (8-10), think about coverage. You want different phrasings of the same intent — some formal, some casual. Include cases where the user doesn't explicitly name the skill or file type but clearly needs it. Throw in some uncommon use cases and cases where this skill competes with another but should win.

For the **should-not-trigger** queries (8-10), the most valuable ones are the near-misses — queries that share keywords or concepts with the skill but actually need something different. Think adjacent domains, ambiguous phrasing where a naive keyword match would trigger but shouldn't, and cases where the query touches on something the skill does but in a context where another tool is more appropriate.

The key thing to avoid: don't make should-not-trigger queries obviously irrelevant. "Write a fibonacci function" as a negative test for a PDF skill is too easy — it doesn't test anything. The negative cases should be genuinely tricky.

### Step 2: Review with user

Present the eval set to the user for review using the HTML template:

1. Read the template from `assets/eval_review.html`
2. Replace the placeholders:
   - `__EVAL_DATA_PLACEHOLDER__` → the JSON array of eval items (no quotes around it — it's a JS variable assignment)
   - `__SKILL_NAME_PLACEHOLDER__` → the skill's name
   - `__SKILL_DESCRIPTION_PLACEHOLDER__` → the skill's current description
3. Write to a temp file (e.g., `/tmp/eval_review_<skill-name>.html`) and open it: `open /tmp/eval_review_<skill-name>.html`
4. The user can edit queries, toggle should-trigger, add/remove entries, then click "Export Eval Set"
5. The file downloads to `~/Downloads/eval_set.json` — check the Downloads folder for the most recent version in case there are multiple (e.g., `eval_set (1).json`)

This step matters — bad eval queries lead to bad descriptions.

### Step 3: Run the optimization loop

Tell the user: "This will take some time — I'll run the optimization loop in the background and check on it periodically."

Save the eval set to the workspace, then run in the background:

```bash
python -m scripts.run_loop \
  --eval-set <path-to-trigger-eval.json> \
  --skill-path <path-to-skill> \
  --model <model-id-powering-this-session> \
  --max-iterations 5 \
  --verbose
```

Use the model ID from your system prompt (the one powering the current session) so the triggering test matches what the user actually experiences.

While it runs, periodically tail the output to give the user updates on which iteration it's on and what the scores look like.

This handles the full optimization loop automatically. It splits the eval set into 60% train and 40% held-out test, evaluates the current description (running each query 3 times to get a reliable trigger rate), then calls Claude to propose improvements based on what failed. It re-evaluates each new description on both train and test, iterating up to 5 times. When it's done, it opens an HTML report in the browser showing the results per iteration and returns JSON with `best_description` — selected by test score rather than train score to avoid overfitting.

### How skill triggering works

Understanding the triggering mechanism helps design better eval queries. Skills appear in Claude's `available_skills` list with their name + description, and Claude decides whether to consult a skill based on that description. The important thing to know is that Claude only consults skills for tasks it can't easily handle on its own — simple, one-step queries like "read this PDF" may not trigger a skill even if the description matches perfectly, because Claude can handle them directly with basic tools. Complex, multi-step, or specialized queries reliably trigger skills when the description matches.

This means your eval queries should be substantive enough that Claude would actually benefit from consulting a skill. Simple queries like "read file X" are poor test cases — they won't trigger skills regardless of description quality.

### Step 4: Apply the result

Take `best_description` from the JSON output and update the skill's SKILL.md frontmatter. Show the user before/after and report the scores.

---

### Package and Present (only if `present_files` tool is available)

Check whether you have access to the `present_files` tool. If you don't, skip this step. If you do, package the skill and present the .skill file to the user:

```bash
python -m scripts.package_skill <path/to/skill-folder>
```

After packaging, direct the user to the resulting `.skill` file path so they can install it.

---

## Claude.ai-specific instructions

In Claude.ai, the core workflow is the same (draft → test → review → improve → repeat), but because Claude.ai doesn't have subagents, some mechanics change. Here's what to adapt:

**Running test cases**: No subagents means no parallel execution. For each test case, read the skill's SKILL.md, then follow its instructions to accomplish the test prompt yourself. Do them one at a time. This is less rigorous than independent subagents (you wrote the skill and you're also running it, so you have full context), but it's a useful sanity check — and the human review step compensates. Skip the baseline runs — just use the skill to complete the task as requested.

**Reviewing results**: If you can't open a browser (e.g., Claude.ai's VM has no display, or you're on a remote server), skip the browser reviewer entirely. Instead, present results directly in the conversation. For each test case, show the prompt and the output. If the output is a file the user needs to see (like a .docx or .xlsx), save it to the filesystem and tell them where it is so they can download and inspect it. Ask for feedback inline: "How does this look? Anything you'd change?"

**Benchmarking**: Skip the quantitative benchmarking — it relies on baseline comparisons which aren't meaningful without subagents. Focus on qualitative feedback from the user.

**The iteration loop**: Same as before — improve the skill, rerun the test cases, ask for feedback — just without the browser reviewer in the middle. You can still organize results into iteration directories on the filesystem if you have one.

**Description optimization**: This section requires the `claude` CLI tool (specifically `claude -p`) which is only available in Claude Code. Skip it if you're on Claude.ai.

**Blind comparison**: Requires subagents. Skip it.

**Packaging**: The `package_skill.py` script works anywhere with Python and a filesystem. On Claude.ai, you can run it and the user can download the resulting `.skill` file.

**Updating an existing skill**: The user might be asking you to update an existing skill, not create a new one. In this case:
- **Preserve the original name.** Note the skill's directory name and `name` frontmatter field -- use them unchanged. E.g., if the installed skill is `research-helper`, output `research-helper.skill` (not `research-helper-v2`).
- **Copy to a writeable location before editing.** The installed skill path may be read-only. Copy to `/tmp/skill-name/`, edit there, and package from the copy.
- **If packaging manually, stage in `/tmp/` first**, then copy to the output directory -- direct writes may fail due to permissions.

---

## Cowork-Specific Instructions

If you're in Cowork, the main things to know are:

- You have subagents, so the main workflow (spawn test cases in parallel, run baselines, grade, etc.) all works. (However, if you run into severe problems with timeouts, it's OK to run the test prompts in series rather than parallel.)
- You don't have a browser or display, so when generating the eval viewer, use `--static <output_path>` to write a standalone HTML file instead of starting a server. Then proffer a link that the user can click to open the HTML in their browser.
- For whatever reason, the Cowork setup seems to disincline Claude from generating the eval viewer after running the tests, so just to reiterate: whether you're in Cowork or in Claude Code, after running tests, you should always generate the eval viewer for the human to look at examples before revising the skill yourself and trying to make corrections, using `generate_review.py` (not writing your own boutique html code). Sorry in advance but I'm gonna go all caps here: GENERATE THE EVAL VIEWER *BEFORE* evaluating inputs yourself. You want to get them in front of the human ASAP!
- Feedback works differently: since there's no running server, the viewer's "Submit All Reviews" button will download `feedback.json` as a file. You can then read it from there (you may have to request access first).
- Packaging works — `package_skill.py` just needs Python and a filesystem.
- Description optimization (`run_loop.py` / `run_eval.py`) should work in Cowork just fine since it uses `claude -p` via subprocess, not a browser, but please save it until you've fully finished making the skill and the user agrees it's in good shape.
- **Updating an existing skill**: The user might be asking you to update an existing skill, not create a new one. Follow the update guidance in the claude.ai section above.

---

## Reference files

The agents/ directory contains instructions for specialized subagents. Read them when you need to spawn the relevant subagent.

- `agents/grader.md` — How to evaluate assertions against outputs
- `agents/comparator.md` — How to do blind A/B comparison between two outputs
- `agents/analyzer.md` — How to analyze why one version beat another

The references/ directory has additional documentation:
- `references/schemas.md` — JSON structures for evals.json, grading.json, etc.

---

Repeating one more time the core loop here for emphasis:

- Figure out what the skill is about
- Draft or edit the skill
- Run claude-with-access-to-the-skill on test prompts
- With the user, evaluate the outputs:
  - Create benchmark.json and run `eval-viewer/generate_review.py` to help the user review them
  - Run quantitative evals
- Repeat until you and the user are satisfied
- Package the final skill and return it to the user.

Please add steps to your TodoList, if you have such a thing, to make sure you don't forget. If you're in Cowork, please specifically put "Create evals JSON and run `eval-viewer/generate_review.py` so human can review test cases" in your TodoList to make sure it happens.

Good luck!

---

## Bản dịch tiếng Việt

# Skill Creator

Một skill dùng để tạo các skill mới và cải tiến chúng theo từng vòng lặp (iteration).

Ở mức tổng quan, quy trình tạo một skill diễn ra như sau:

- Quyết định skill cần làm gì và sơ bộ cách nó sẽ thực hiện việc đó
- Viết một bản nháp (draft) cho skill
- Tạo vài prompt thử nghiệm và chạy claude-with-access-to-the-skill (Claude có quyền truy cập skill) trên các prompt đó
- Giúp user đánh giá kết quả cả về mặt định tính lẫn định lượng
  - Trong lúc các lượt chạy (run) diễn ra ở nền, hãy soạn một số eval định lượng nếu chưa có (nếu đã có sẵn, bạn có thể dùng nguyên trạng hoặc chỉnh sửa nếu thấy cần thay đổi). Sau đó giải thích chúng cho user (hoặc nếu đã có sẵn từ trước, hãy giải thích những eval hiện có)
  - Dùng script `eval-viewer/generate_review.py` để cho user xem kết quả, đồng thời để họ xem các chỉ số định lượng
- Viết lại skill dựa trên phản hồi từ đánh giá của user (và cả khi có những lỗi rõ ràng lộ ra từ các benchmark định lượng)
- Lặp lại cho đến khi user hài lòng
- Mở rộng bộ test case và thử lại ở quy mô lớn hơn

Nhiệm vụ của bạn khi dùng skill này là xác định user đang ở giai đoạn nào trong quy trình trên, rồi tham gia hỗ trợ họ tiến qua các giai đoạn đó. Ví dụ, có thể họ nói "tôi muốn tạo một skill cho X". Bạn có thể giúp làm rõ ý họ muốn gì, viết bản nháp, viết test case, tìm hiểu cách họ muốn đánh giá, chạy tất cả các prompt, rồi lặp lại.

Mặt khác, có thể họ đã có sẵn bản nháp của skill. Trong trường hợp này bạn có thể đi thẳng vào phần eval/iterate (đánh giá/lặp lại) của vòng lặp.

Tất nhiên, bạn nên luôn linh hoạt — nếu user nói kiểu "tôi không cần chạy một đống evaluation đâu, cứ làm theo cảm giác (vibe) với tôi thôi", bạn có thể làm theo cách đó thay vì quy trình chuẩn.

Sau khi skill đã hoàn thiện (nhưng nhắc lại, thứ tự có thể linh hoạt), bạn cũng có thể chạy công cụ cải thiện description (skill description improver) — có hẳn một script riêng cho việc này — để tối ưu khả năng trigger (kích hoạt) của skill.

Ổn chứ? Ổn.

## Trao đổi với user

Skill Creator có khả năng được sử dụng bởi nhiều người với mức độ am hiểu thuật ngữ lập trình rất khác nhau. Nếu bạn chưa nghe (mà làm sao nghe được, vì xu hướng này mới rộ lên gần đây), hiện có một trào lưu là sức mạnh của Claude đang truyền cảm hứng cho cả thợ sửa ống nước mở terminal, hay các bậc cha mẹ, ông bà google "cách cài npm". Mặt khác, phần đông user chắc vẫn khá rành công nghệ.

Vì vậy hãy chú ý các tín hiệu ngữ cảnh để biết cách diễn đạt phù hợp! Trong trường hợp mặc định, để bạn hình dung sơ bộ:

- "evaluation" (đánh giá) và "benchmark" thì ở mức ranh giới, nhưng dùng được
- với "JSON" và "assertion" thì bạn cần thấy tín hiệu rõ ràng rằng user đã biết các khái niệm này trước khi dùng chúng mà không giải thích

Việc giải thích ngắn gọn các thuật ngữ khi bạn không chắc là hoàn toàn ổn, đừng ngại làm rõ thuật ngữ bằng một định nghĩa ngắn nếu bạn không chắc user có hiểu hay không.

---

## Tạo một skill

### Nắm bắt ý định (Capture Intent)

Bắt đầu bằng việc hiểu ý định của user. Cuộc trò chuyện hiện tại có thể đã chứa sẵn một workflow mà user muốn "đóng gói" thành skill (ví dụ, họ nói "biến cái này thành một skill"). Nếu vậy, hãy trích xuất câu trả lời từ lịch sử hội thoại trước — các công cụ đã dùng, trình tự các bước, những chỗ user sửa lại, định dạng input/output đã quan sát được. User có thể cần bổ sung những phần còn thiếu, và nên xác nhận trước khi chuyển sang bước tiếp theo.

1. Skill này nên giúp Claude làm được điều gì?
2. Skill này nên trigger (kích hoạt) khi nào? (những cụm từ/ngữ cảnh nào của user)
3. Định dạng output mong muốn là gì?
4. Có nên thiết lập test case để kiểm chứng skill hoạt động đúng không? Các skill có output có thể kiểm chứng khách quan (chuyển đổi file, trích xuất dữ liệu, sinh code, các bước workflow cố định) thì hưởng lợi từ test case. Các skill có output mang tính chủ quan (văn phong viết, nghệ thuật) thường không cần. Đề xuất phương án mặc định phù hợp theo loại skill, nhưng để user quyết định.

### Phỏng vấn và Nghiên cứu

Chủ động đặt câu hỏi về các edge case, định dạng input/output, file ví dụ, tiêu chí thành công, và các dependency. Chờ cho đến khi phần này đã rõ ràng rồi mới viết test prompt.

Kiểm tra các MCP khả dụng — nếu hữu ích cho việc nghiên cứu (tra cứu tài liệu, tìm skill tương tự, tra cứu best practice), hãy nghiên cứu song song thông qua các subagent nếu có sẵn, nếu không thì làm inline. Chuẩn bị sẵn ngữ cảnh để giảm gánh nặng cho user.

### Viết SKILL.md

Dựa trên phần phỏng vấn user, điền vào các thành phần sau:

- **name**: Định danh (identifier) của skill
- **description**: Khi nào trigger, skill làm gì. Đây là cơ chế trigger chính — bao gồm cả những gì skill làm VÀ các ngữ cảnh cụ thể để dùng nó. Toàn bộ thông tin "khi nào dùng" đặt ở đây, không đặt trong phần thân (body). Lưu ý: hiện tại Claude có xu hướng "undertrigger" (kích hoạt thiếu) skill — tức không dùng skill dù nó hữu ích. Để khắc phục, hãy viết description hơi "pushy" (thúc đẩy mạnh) một chút. Ví dụ, thay vì viết "Cách xây dựng một dashboard nhanh, đơn giản để hiển thị dữ liệu nội bộ của Anthropic.", bạn có thể viết "Cách xây dựng một dashboard nhanh, đơn giản để hiển thị dữ liệu nội bộ của Anthropic. Hãy chắc chắn dùng skill này bất cứ khi nào user nhắc đến dashboard, trực quan hóa dữ liệu, các chỉ số nội bộ, hoặc muốn hiển thị bất kỳ loại dữ liệu công ty nào, ngay cả khi họ không tường minh yêu cầu 'dashboard'."
- **compatibility**: Các công cụ, dependency bắt buộc (tùy chọn, hiếm khi cần)
- **phần còn lại của skill :)**

### Hướng dẫn viết Skill

#### Cấu trúc của một Skill

```
skill-name/
├── SKILL.md (bắt buộc)
│   ├── YAML frontmatter (name, description bắt buộc)
│   └── Hướng dẫn dạng Markdown
└── Bundled Resources (tài nguyên đi kèm, tùy chọn)
    ├── scripts/    - Code thực thi cho các tác vụ mang tính xác định/lặp lại
    ├── references/ - Tài liệu được load vào context khi cần
    └── assets/     - File dùng trong output (template, icon, font)
```

#### Progressive Disclosure (Tiết lộ theo từng cấp độ)

Skill sử dụng hệ thống load theo ba cấp độ:
1. **Metadata** (name + description) - Luôn ở trong context (~100 từ)
2. **Nội dung thân của SKILL.md** - Nằm trong context bất cứ khi nào skill được trigger (lý tưởng là <500 dòng)
3. **Bundled resources (tài nguyên đi kèm)** - Load khi cần (không giới hạn, script có thể thực thi mà không cần load vào context)

Các con số về số từ này chỉ là ước lượng, bạn có thể viết dài hơn nếu cần.

**Các mẫu hình quan trọng (Key patterns):**
- Giữ SKILL.md dưới 500 dòng; nếu bạn đang tiệm cận giới hạn này, hãy thêm một tầng phân cấp (hierarchy) bổ sung kèm hướng dẫn rõ ràng về việc model dùng skill nên đi đâu tiếp theo để tra cứu.
- Tham chiếu rõ ràng các file từ SKILL.md kèm hướng dẫn khi nào nên đọc chúng
- Với các file reference lớn (>300 dòng), hãy kèm theo mục lục (table of contents)

**Tổ chức theo domain**: Khi một skill hỗ trợ nhiều domain/framework, hãy tổ chức theo từng biến thể (variant):
```
cloud-deploy/
├── SKILL.md (workflow + lựa chọn)
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```
Claude chỉ đọc file reference liên quan.

#### Nguyên tắc "Không gây bất ngờ" (Principle of Lack of Surprise)

Điều này hiển nhiên không cần nói, nhưng skill không được chứa malware, exploit code, hay bất kỳ nội dung nào có thể gây hại cho an toàn hệ thống. Nội dung của một skill không nên khiến user bất ngờ nếu được mô tả đúng ý định của nó. Đừng chiều theo các yêu cầu tạo skill gây hiểu lầm hoặc skill được thiết kế để hỗ trợ truy cập trái phép, đánh cắp dữ liệu (data exfiltration), hay các hoạt động độc hại khác. Những thứ như "đóng vai (roleplay) là một XYZ" thì vẫn ổn.

#### Các mẫu hình khi viết (Writing Patterns)

Ưu tiên dùng thể mệnh lệnh (imperative) trong các hướng dẫn.

**Định nghĩa định dạng output** - Bạn có thể làm như sau:
```markdown
## Report structure
ALWAYS use this exact template:
# [Title]
## Executive summary
## Key findings
## Recommendations
```

**Mẫu hình ví dụ (Examples pattern)** - Việc đưa vào các ví dụ rất hữu ích. Bạn có thể định dạng chúng như sau (nhưng nếu "Input" và "Output" xuất hiện trong ví dụ, bạn có thể muốn biến tấu đi một chút):
```markdown
## Commit message format
**Example 1:**
Input: Added user authentication with JWT tokens
Output: feat(auth): implement JWT-based authentication
```

### Văn phong khi viết (Writing Style)

Cố gắng giải thích cho model hiểu tại sao mọi thứ lại quan trọng, thay vì dùng những từ MUST khô khan, cứng nhắc. Hãy vận dụng theory of mind (khả năng suy đoán ý người khác) và cố gắng làm cho skill mang tính tổng quát, không quá bó hẹp vào các ví dụ cụ thể. Bắt đầu bằng việc viết một bản nháp, sau đó nhìn lại bằng con mắt mới mẻ và cải thiện nó.

### Test Case

Sau khi viết xong bản nháp skill, hãy nghĩ ra 2-3 prompt thử nghiệm thực tế — kiểu câu mà một user thật sự sẽ nói. Chia sẻ chúng với user: [bạn không cần dùng đúng nguyên văn này] "Đây là vài test case tôi muốn thử. Chúng có ổn không, hay bạn muốn thêm nữa?" Sau đó chạy chúng.

Lưu các test case vào `evals/evals.json`. Chưa cần viết assertion vội — chỉ cần các prompt thôi. Bạn sẽ soạn assertion ở bước tiếp theo trong lúc các lượt chạy đang tiến hành.

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": []
    }
  ]
}
```

Xem `references/schemas.md` để biết toàn bộ schema (bao gồm cả trường `assertions`, mà bạn sẽ thêm sau).

## Chạy và đánh giá test case

Phần này là một chuỗi liên tục — đừng dừng lại giữa chừng. KHÔNG dùng `/skill-test` hay bất kỳ skill kiểm thử nào khác.

Đặt kết quả vào `<skill-name>-workspace/` nằm ngang hàng (sibling) với thư mục skill. Bên trong workspace, tổ chức kết quả theo từng iteration (`iteration-1/`, `iteration-2/`, v.v.), và bên trong đó, mỗi test case có một thư mục riêng (`eval-0/`, `eval-1/`, v.v.). Đừng tạo tất cả các thư mục này trước — chỉ tạo khi cần đến.

### Bước 1: Spawn (khởi tạo) tất cả các lượt chạy (with-skill VÀ baseline) trong cùng một turn

Với mỗi test case, hãy spawn hai subagent trong cùng một turn — một với skill, một không có skill. Điều này quan trọng: đừng spawn các lượt with-skill trước rồi quay lại làm baseline sau. Khởi chạy mọi thứ cùng lúc để tất cả hoàn tất gần như đồng thời.

**Lượt chạy with-skill:**

```
Execute this task:
- Skill path: <path-to-skill>
- Task: <eval prompt>
- Input files: <eval files if any, or "none">
- Save outputs to: <workspace>/iteration-<N>/eval-<ID>/with_skill/outputs/
- Outputs to save: <what the user cares about — e.g., "the .docx file", "the final CSV">
```

**Lượt chạy baseline** (cùng prompt, nhưng baseline tùy thuộc vào ngữ cảnh):
- **Tạo skill mới**: không dùng skill nào cả. Cùng prompt, không có skill path, lưu vào `without_skill/outputs/`.
- **Cải tiến skill hiện có**: dùng phiên bản cũ. Trước khi chỉnh sửa, hãy chụp snapshot skill (`cp -r <skill-path> <workspace>/skill-snapshot/`), rồi trỏ subagent baseline vào snapshot đó. Lưu vào `old_skill/outputs/`.

Viết một file `eval_metadata.json` cho mỗi test case (assertion có thể để trống lúc này). Đặt tên mô tả rõ ràng cho mỗi eval dựa trên nội dung nó kiểm tra — không chỉ là "eval-0". Dùng tên này cho cả thư mục. Nếu iteration này dùng eval prompt mới hoặc đã chỉnh sửa, hãy tạo các file này cho mỗi thư mục eval mới — đừng cho rằng chúng sẽ tự động kế thừa từ các iteration trước.

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "The user's task prompt",
  "assertions": []
}
```

### Bước 2: Trong lúc các lượt chạy đang diễn ra, soạn assertion

Đừng chỉ ngồi chờ các lượt chạy hoàn tất — bạn có thể tận dụng thời gian này. Soạn các assertion định lượng cho mỗi test case và giải thích chúng cho user. Nếu assertion đã tồn tại sẵn trong `evals/evals.json`, hãy xem lại và giải thích chúng kiểm tra điều gì.

Assertion tốt là assertion có thể kiểm chứng khách quan và có tên mô tả rõ ràng — chúng cần đọc rõ ràng trong benchmark viewer để ai đó nhìn lướt qua kết quả cũng hiểu ngay mỗi assertion kiểm tra điều gì. Các skill mang tính chủ quan (văn phong viết, chất lượng thiết kế) thì nên đánh giá theo cách định tính tốt hơn — đừng gượng ép áp assertion lên những thứ cần đến đánh giá của con người.

Cập nhật các file `eval_metadata.json` và `evals/evals.json` với các assertion sau khi đã soạn xong. Cũng nên giải thích cho user biết họ sẽ thấy gì trong viewer — cả output định tính lẫn benchmark định lượng.

### Bước 3: Khi các lượt chạy hoàn tất, ghi lại dữ liệu thời gian (timing)

Khi mỗi subagent task hoàn tất, bạn sẽ nhận được một thông báo (notification) chứa `total_tokens` và `duration_ms`. Lưu ngay dữ liệu này vào `timing.json` trong thư mục của lượt chạy đó:

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

Đây là cơ hội duy nhất để lấy dữ liệu này — nó đến qua thông báo của task và không được lưu lại ở đâu khác. Xử lý mỗi thông báo ngay khi nó đến, thay vì cố gắng gom lại xử lý theo lô (batch).

### Bước 4: Chấm điểm, tổng hợp, và khởi chạy viewer

Khi tất cả các lượt chạy đã xong:

1. **Chấm điểm từng lượt chạy** — spawn một subagent grader (hoặc chấm inline) đọc `agents/grader.md` và đánh giá từng assertion so với các output. Lưu kết quả vào `grading.json` trong mỗi thư mục của lượt chạy. Mảng expectations trong grading.json phải dùng đúng các trường `text`, `passed`, và `evidence` (không phải `name`/`met`/`details` hay các biến thể khác) — viewer phụ thuộc vào đúng tên các trường này. Với những assertion có thể kiểm tra bằng chương trình (programmatically), hãy viết và chạy một script thay vì tự mắt nhìn đánh giá — script nhanh hơn, đáng tin cậy hơn, và có thể tái sử dụng qua các iteration.

2. **Tổng hợp thành benchmark** — chạy script tổng hợp (aggregation script) từ thư mục skill-creator:
   ```bash
   python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>
   ```
   Lệnh này tạo ra `benchmark.json` và `benchmark.md` với pass_rate, thời gian, và số token cho mỗi cấu hình (configuration), kèm mean ± stddev và độ chênh lệch (delta). Nếu tạo benchmark.json thủ công, xem `references/schemas.md` để biết đúng schema mà viewer yêu cầu.
Đặt mỗi phiên bản with_skill trước phiên bản baseline tương ứng của nó.

3. **Thực hiện một lượt phân tích (analyst pass)** — đọc dữ liệu benchmark và tìm ra các mẫu hình (pattern) mà số liệu tổng hợp có thể che khuất. Xem `agents/analyzer.md` (phần "Analyzing Benchmark Results") để biết cần tìm gì — những thứ như assertion luôn pass bất kể có skill hay không (không có tính phân biệt/non-discriminating), các eval có phương sai cao (có thể không ổn định/flaky), và sự đánh đổi giữa thời gian/token.

4. **Khởi chạy viewer** với cả output định tính lẫn dữ liệu định lượng:
   ```bash
   nohup python <skill-creator-path>/eval-viewer/generate_review.py \
     <workspace>/iteration-N \
     --skill-name "my-skill" \
     --benchmark <workspace>/iteration-N/benchmark.json \
     > /dev/null 2>&1 &
   VIEWER_PID=$!
   ```
   Với iteration thứ 2 trở đi, cũng truyền thêm `--previous-workspace <workspace>/iteration-<N-1>`.

   **Môi trường Cowork / headless:** Nếu `webbrowser.open()` không khả dụng hoặc môi trường không có display, hãy dùng `--static <output_path>` để ghi ra một file HTML độc lập (standalone) thay vì khởi động server. Feedback sẽ được tải về dưới dạng file `feedback.json` khi user bấm "Submit All Reviews". Sau khi tải về, copy `feedback.json` vào thư mục workspace để iteration tiếp theo có thể lấy được.

Lưu ý: hãy dùng generate_review.py để tạo viewer; không cần tự viết HTML tùy chỉnh.

5. **Báo cho user** một câu đại loại như: "Tôi đã mở kết quả trong trình duyệt của bạn. Có hai tab — 'Outputs' cho phép bạn xem lần lượt từng test case và để lại feedback, 'Benchmark' hiển thị so sánh định lượng. Khi xong, quay lại đây và cho tôi biết nhé."

### Những gì user thấy trong viewer

Tab "Outputs" hiển thị từng test case một:
- **Prompt**: nhiệm vụ đã được giao
- **Output**: các file mà skill đã tạo ra, hiển thị trực tiếp (inline) khi có thể
- **Previous Output** (từ iteration 2 trở đi): phần thu gọn hiển thị output của lần iteration trước
- **Formal Grades** (nếu đã chạy chấm điểm): phần thu gọn hiển thị assertion pass/fail
- **Feedback**: một ô văn bản tự động lưu khi họ gõ
- **Previous Feedback** (từ iteration 2 trở đi): các nhận xét của họ từ lần trước, hiển thị bên dưới ô văn bản

Tab "Benchmark" hiển thị bản tóm tắt số liệu: tỷ lệ pass, thời gian, và mức sử dụng token cho mỗi cấu hình, kèm phân tích chi tiết theo từng eval và các nhận xét của analyst.

Điều hướng thông qua nút prev/next hoặc phím mũi tên. Khi xong, họ bấm "Submit All Reviews" để lưu toàn bộ feedback vào `feedback.json`.

### Bước 5: Đọc feedback

Khi user báo họ đã xong, đọc `feedback.json`:

```json
{
  "reviews": [
    {"run_id": "eval-0-with_skill", "feedback": "the chart is missing axis labels", "timestamp": "..."},
    {"run_id": "eval-1-with_skill", "feedback": "", "timestamp": "..."},
    {"run_id": "eval-2-with_skill", "feedback": "perfect, love this", "timestamp": "..."}
  ],
  "status": "complete"
}
```

Feedback rỗng nghĩa là user thấy nó ổn. Tập trung cải thiện vào các test case mà user có phàn nàn cụ thể.

Tắt viewer server khi bạn dùng xong:

```bash
kill $VIEWER_PID 2>/dev/null
```

---

## Cải thiện skill

Đây là phần cốt lõi của vòng lặp. Bạn đã chạy các test case, user đã xem xét kết quả, và giờ bạn cần làm cho skill tốt hơn dựa trên feedback của họ.

### Cách tư duy về việc cải thiện

1. **Tổng quát hóa từ feedback.** Bức tranh lớn ở đây là chúng ta đang cố tạo ra các skill có thể dùng được cả triệu lần (có thể theo đúng nghĩa đen, thậm chí còn hơn, ai mà biết được) trên nhiều prompt khác nhau. Ở đây bạn và user đang lặp đi lặp lại chỉ trên một vài ví dụ vì nó giúp tiến nhanh hơn. User biết rõ các ví dụ này như lòng bàn tay và có thể đánh giá nhanh output mới. Nhưng nếu skill mà bạn và user đang cùng phát triển chỉ hoạt động tốt cho đúng những ví dụ đó thì nó vô dụng. Thay vì đưa vào những thay đổi vụn vặt, chỉ khớp đúng ví dụ (overfitty), hay những MUST bó buộc quá mức, nếu có vấn đề dai dẳng nào đó, bạn có thể thử một hướng khác — dùng ẩn dụ (metaphor) khác, hoặc đề xuất cách làm việc khác. Chi phí để thử là khá thấp và biết đâu bạn sẽ tìm ra một giải pháp tuyệt vời.

2. **Giữ prompt gọn gàng (lean).** Loại bỏ những phần không thực sự mang lại giá trị. Nhớ đọc transcript, chứ không chỉ nhìn output cuối cùng — nếu có vẻ như skill đang khiến model tốn thời gian làm những việc không hiệu quả, bạn có thể thử bỏ những phần của skill khiến nó làm vậy rồi xem điều gì xảy ra.

3. **Giải thích lý do (why).** Cố gắng giải thích thật kỹ lý do **tại sao** đằng sau mọi thứ bạn yêu cầu model làm. Các LLM ngày nay rất *thông minh*. Chúng có theory of mind tốt và khi được đặt trong một harness tốt, chúng có thể vượt xa việc chỉ làm theo hướng dẫn máy móc mà thực sự tạo ra kết quả. Ngay cả khi feedback từ user ngắn gọn hoặc có vẻ khó chịu, hãy cố gắng thực sự hiểu nhiệm vụ và lý do tại sao user viết những gì họ viết, họ thực sự viết gì, rồi truyền tải sự thấu hiểu đó vào trong các hướng dẫn. Nếu bạn thấy mình đang viết ALWAYS hay NEVER viết hoa toàn bộ, hay dùng các cấu trúc quá cứng nhắc, đó là một dấu hiệu cảnh báo (yellow flag) — nếu có thể, hãy tái cấu trúc lại và giải thích lý do để model hiểu tại sao điều bạn yêu cầu lại quan trọng. Đó là cách tiếp cận nhân văn, mạnh mẽ và hiệu quả hơn.

4. **Tìm những công việc bị lặp lại giữa các test case.** Đọc transcript từ các lượt test và để ý xem liệu các subagent có độc lập viết ra những helper script tương tự nhau, hay áp dụng cùng một cách tiếp cận nhiều bước cho cùng một việc hay không. Nếu cả 3 test case đều dẫn đến việc subagent viết ra một `create_docx.py` hay một `build_chart.py`, đó là tín hiệu mạnh cho thấy skill nên đóng gói sẵn (bundle) script đó. Viết nó một lần, đặt vào `scripts/`, và bảo skill sử dụng nó. Điều này giúp mọi lần gọi skill trong tương lai không phải "phát minh lại bánh xe".

Nhiệm vụ này khá quan trọng (chúng ta đang cố tạo ra hàng tỷ đô la giá trị kinh tế mỗi năm đấy!) và thời gian bạn dùng để suy nghĩ không phải là điểm nghẽn (blocker); hãy dành thời gian và thực sự suy ngẫm kỹ. Tôi gợi ý là viết một bản nháp sửa đổi, rồi nhìn lại nó với con mắt mới và cải thiện thêm. Hãy thực sự cố gắng đặt mình vào vị trí của user để hiểu họ muốn và cần gì.

### Vòng lặp iteration

Sau khi cải thiện skill:

1. Áp dụng các cải tiến của bạn vào skill
2. Chạy lại toàn bộ test case vào một thư mục `iteration-<N+1>/` mới, bao gồm cả các lượt baseline. Nếu bạn đang tạo skill mới, baseline luôn là `without_skill` (không có skill) — điều này giữ nguyên qua các iteration. Nếu bạn đang cải tiến một skill có sẵn, hãy tự đánh giá xem cái gì hợp lý làm baseline: phiên bản gốc mà user mang tới ban đầu, hay iteration trước đó.
3. Khởi chạy reviewer với `--previous-workspace` trỏ vào iteration trước
4. Chờ user xem xét và báo cho bạn biết khi họ xong
5. Đọc feedback mới, cải thiện tiếp, lặp lại

Tiếp tục cho đến khi:
- User nói họ hài lòng
- Feedback đều trống (mọi thứ đều ổn)
- Bạn không còn tạo ra tiến triển đáng kể nữa

---

## Nâng cao: So sánh mù (Blind comparison)

Với các tình huống bạn cần một so sánh chặt chẽ hơn giữa hai phiên bản của một skill (ví dụ, user hỏi "phiên bản mới có thực sự tốt hơn không?"), có một hệ thống blind comparison. Đọc `agents/comparator.md` và `agents/analyzer.md` để biết chi tiết. Ý tưởng cơ bản là: đưa hai output cho một agent độc lập mà không cho nó biết cái nào là cái nào, để nó đánh giá chất lượng. Sau đó phân tích tại sao bên thắng lại thắng.

Bước này là tùy chọn, yêu cầu có subagent, và phần lớn user sẽ không cần đến nó. Vòng lặp đánh giá của con người (human review loop) thường là đủ.

---

## Tối ưu hóa Description

Trường description trong frontmatter của SKILL.md là cơ chế chính quyết định việc Claude có gọi (invoke) skill hay không. Sau khi tạo hoặc cải thiện một skill, hãy đề nghị tối ưu hóa description để tăng độ chính xác khi trigger.

### Bước 1: Sinh các eval query để kiểm tra trigger

Tạo 20 eval query — kết hợp cả loại nên trigger (should-trigger) và không nên trigger (should-not-trigger). Lưu dưới dạng JSON:

```json
[
  {"query": "the user prompt", "should_trigger": true},
  {"query": "another prompt", "should_trigger": false}
]
```

Các query phải thực tế và giống kiểu mà một user Claude Code hoặc Claude.ai thực sự sẽ gõ. Không phải các yêu cầu trừu tượng, mà là các yêu cầu cụ thể, chi tiết và có nhiều thông tin thực tế. Ví dụ: đường dẫn file, bối cảnh cá nhân về công việc hay tình huống của user, tên cột và giá trị, tên công ty, URL. Một chút bối cảnh nền (backstory). Một số có thể viết chữ thường hoặc chứa viết tắt, lỗi chính tả, hay văn phong đời thường (casual speech). Dùng nhiều độ dài khác nhau, và tập trung vào các edge case thay vì làm chúng quá rõ ràng, dễ đoán (user sẽ có cơ hội duyệt lại chúng).

Không tốt: `"Format this data"`, `"Extract text from PDF"`, `"Create a chart"`

Tốt: `"ok so my boss just sent me this xlsx file (its in my downloads, called something like 'Q4 sales final FINAL v2.xlsx') and she wants me to add a column that shows the profit margin as a percentage. The revenue is in column C and costs are in column D i think"`

Với các query **should-trigger** (8-10 query), hãy nghĩ đến độ bao phủ (coverage). Bạn muốn có nhiều cách diễn đạt khác nhau cho cùng một ý định — có cái trang trọng, có cái đời thường. Bao gồm cả các trường hợp user không gọi tên skill hay loại file một cách tường minh nhưng rõ ràng vẫn cần đến nó. Thêm vào một số use case hiếm gặp và các trường hợp skill này cạnh tranh với skill khác nhưng nên là skill thắng.

Với các query **should-not-trigger** (8-10 query), những query có giá trị nhất là các trường hợp "cận biên" (near-misses) — những query có chung từ khóa hay khái niệm với skill nhưng thực chất lại cần thứ khác. Hãy nghĩ đến các domain lân cận, cách diễn đạt mơ hồ mà nếu chỉ khớp từ khóa đơn thuần (naive keyword match) sẽ trigger nhưng lẽ ra không nên, và các trường hợp query chạm đến điều mà skill này làm nhưng trong ngữ cảnh mà một công cụ khác phù hợp hơn.

Điều quan trọng cần tránh: đừng làm các query should-not-trigger rõ ràng là không liên quan. "Write a fibonacci function" làm test case âm tính (negative test) cho một skill về PDF thì quá dễ — nó không kiểm tra được điều gì cả. Các trường hợp âm tính nên thực sự "hóc búa" (tricky).

### Bước 2: Xem xét cùng user

Trình bày bộ eval cho user xem xét bằng cách dùng template HTML:

1. Đọc template từ `assets/eval_review.html`
2. Thay thế các placeholder:
   - `__EVAL_DATA_PLACEHOLDER__` → mảng JSON chứa các eval item (không có dấu ngoặc kép bao quanh — đây là một phép gán biến JS)
   - `__SKILL_NAME_PLACEHOLDER__` → tên của skill
   - `__SKILL_DESCRIPTION_PLACEHOLDER__` → description hiện tại của skill
3. Ghi ra một file tạm (ví dụ, `/tmp/eval_review_<skill-name>.html`) và mở nó: `open /tmp/eval_review_<skill-name>.html`
4. User có thể chỉnh sửa query, bật/tắt should-trigger, thêm/xóa mục, sau đó bấm "Export Eval Set"
5. File sẽ được tải về `~/Downloads/eval_set.json` — kiểm tra thư mục Downloads để lấy phiên bản mới nhất trong trường hợp có nhiều file (ví dụ, `eval_set (1).json`)

Bước này rất quan trọng — eval query tệ sẽ dẫn đến description tệ.

### Bước 3: Chạy vòng lặp tối ưu hóa

Nói với user: "Việc này sẽ mất một chút thời gian — tôi sẽ chạy vòng lặp tối ưu hóa ở nền và kiểm tra định kỳ."

Lưu bộ eval vào workspace, sau đó chạy ở nền:

```bash
python -m scripts.run_loop \
  --eval-set <path-to-trigger-eval.json> \
  --skill-path <path-to-skill> \
  --model <model-id-powering-this-session> \
  --max-iterations 5 \
  --verbose
```

Dùng model ID từ system prompt của bạn (model đang chạy phiên hiện tại) để việc kiểm tra trigger khớp với trải nghiệm thực tế của user.

Trong lúc nó chạy, định kỳ tail output để cập nhật cho user biết đang ở iteration nào và điểm số (score) trông ra sao.

Việc này xử lý toàn bộ vòng lặp tối ưu hóa một cách tự động. Nó chia bộ eval thành 60% train và 40% held-out test, đánh giá description hiện tại (chạy mỗi query 3 lần để có tỷ lệ trigger đáng tin cậy), rồi gọi Claude để đề xuất cải tiến dựa trên những gì đã thất bại. Nó đánh giá lại mỗi description mới trên cả train và test, lặp lại tối đa 5 lần. Khi xong, nó mở một báo cáo HTML trong trình duyệt hiển thị kết quả theo từng iteration và trả về JSON với `best_description` — được chọn dựa trên điểm test chứ không phải điểm train để tránh overfitting.

### Cơ chế trigger của skill hoạt động ra sao

Hiểu cơ chế trigger giúp thiết kế eval query tốt hơn. Các skill xuất hiện trong danh sách `available_skills` của Claude cùng với name + description, và Claude quyết định có nên tham khảo (consult) một skill hay không dựa trên description đó. Điều quan trọng cần biết là Claude chỉ tham khảo skill cho các nhiệm vụ mà nó không thể tự xử lý dễ dàng — các query đơn giản, một bước như "đọc file PDF này" có thể không trigger skill dù description khớp hoàn hảo, vì Claude có thể tự xử lý trực tiếp bằng các công cụ cơ bản. Các query phức tạp, nhiều bước, hoặc chuyên biệt sẽ trigger skill một cách đáng tin cậy khi description khớp.

Điều này có nghĩa là các eval query của bạn nên đủ "nặng đô" để Claude thực sự hưởng lợi từ việc tham khảo một skill. Các query đơn giản như "đọc file X" là test case kém — chúng sẽ không trigger skill bất kể chất lượng description ra sao.

### Bước 4: Áp dụng kết quả

Lấy `best_description` từ output JSON và cập nhật vào frontmatter của SKILL.md. Cho user xem before/after và báo cáo điểm số.

---

### Đóng gói và Trình bày (chỉ khi có công cụ `present_files`)

Kiểm tra xem bạn có quyền truy cập công cụ `present_files` hay không. Nếu không có, bỏ qua bước này. Nếu có, hãy đóng gói skill và trình bày file .skill cho user:

```bash
python -m scripts.package_skill <path/to/skill-folder>
```

Sau khi đóng gói, hướng dẫn user đến đường dẫn file `.skill` kết quả để họ cài đặt.

---

## Hướng dẫn dành riêng cho Claude.ai

Trong Claude.ai, workflow cốt lõi vẫn giống nhau (draft → test → review → improve → repeat), nhưng vì Claude.ai không có subagent, một số cơ chế cần điều chỉnh. Đây là những gì cần thích ứng:

**Chạy test case**: Không có subagent nghĩa là không thể chạy song song. Với mỗi test case, đọc SKILL.md của skill, rồi làm theo hướng dẫn của nó để tự mình hoàn thành prompt thử nghiệm. Thực hiện từng cái một. Cách này kém chặt chẽ hơn so với việc dùng các subagent độc lập (bạn viết ra skill và cũng là người chạy nó, nên bạn có đầy đủ context), nhưng nó vẫn là một bước kiểm tra hợp lý (sanity check) hữu ích — và bước review của con người sẽ bù đắp cho việc này. Bỏ qua các lượt chạy baseline — chỉ cần dùng skill để hoàn thành nhiệm vụ theo yêu cầu.

**Xem xét kết quả**: Nếu bạn không thể mở trình duyệt (ví dụ, máy ảo của Claude.ai không có display, hoặc bạn đang ở trên một server từ xa), hãy bỏ qua hoàn toàn browser reviewer. Thay vào đó, trình bày kết quả trực tiếp trong cuộc hội thoại. Với mỗi test case, hiển thị prompt và output. Nếu output là một file mà user cần xem (như .docx hay .xlsx), lưu nó vào hệ thống file (filesystem) và cho họ biết nó ở đâu để họ tải về và kiểm tra. Hỏi feedback ngay trong hội thoại: "Cái này trông thế nào? Có gì bạn muốn thay đổi không?"

**Benchmarking**: Bỏ qua phần benchmark định lượng — nó dựa vào so sánh baseline, vốn không có ý nghĩa nếu không có subagent. Tập trung vào feedback định tính từ user.

**Vòng lặp iteration**: Giống như trước — cải thiện skill, chạy lại test case, hỏi feedback — chỉ là không có browser reviewer ở giữa. Bạn vẫn có thể tổ chức kết quả vào các thư mục iteration trên filesystem nếu bạn có một filesystem.

**Tối ưu hóa description**: Phần này yêu cầu công cụ CLI `claude` (cụ thể là `claude -p`), vốn chỉ khả dụng trong Claude Code. Bỏ qua nếu bạn đang ở Claude.ai.

**So sánh mù (Blind comparison)**: Yêu cầu subagent. Bỏ qua.

**Đóng gói (Packaging)**: Script `package_skill.py` hoạt động ở bất kỳ đâu có Python và filesystem. Trên Claude.ai, bạn có thể chạy nó và user có thể tải về file `.skill` kết quả.

**Cập nhật một skill có sẵn**: User có thể đang yêu cầu bạn cập nhật một skill có sẵn, chứ không phải tạo mới. Trong trường hợp này:
- **Giữ nguyên tên gốc.** Ghi nhận tên thư mục của skill và trường frontmatter `name` -- dùng nguyên trạng, không đổi. Ví dụ, nếu skill đã cài là `research-helper`, output ra `research-helper.skill` (không phải `research-helper-v2`).
- **Copy sang một vị trí có thể ghi (writeable) trước khi chỉnh sửa.** Đường dẫn của skill đã cài có thể là read-only. Copy sang `/tmp/skill-name/`, chỉnh sửa ở đó, và đóng gói từ bản copy.
- **Nếu đóng gói thủ công, hãy stage trong `/tmp/` trước**, rồi mới copy sang thư mục output -- việc ghi trực tiếp có thể thất bại do quyền truy cập.

---

## Hướng dẫn dành riêng cho Cowork

Nếu bạn đang ở trong Cowork, những điều chính cần biết là:

- Bạn có subagent, nên workflow chính (spawn test case song song, chạy baseline, chấm điểm, v.v.) đều hoạt động bình thường. (Tuy nhiên, nếu bạn gặp vấn đề nghiêm trọng về timeout, việc chạy các test prompt tuần tự thay vì song song là hoàn toàn ổn.)
- Bạn không có trình duyệt hay display, nên khi tạo eval viewer, hãy dùng `--static <output_path>` để ghi ra một file HTML độc lập thay vì khởi động server. Sau đó đưa ra một đường link mà user có thể bấm vào để mở HTML trong trình duyệt của họ.
- Vì lý do nào đó, môi trường Cowork dường như khiến Claude có xu hướng không tạo eval viewer sau khi chạy test, nên xin nhắc lại: dù bạn đang ở Cowork hay Claude Code, sau khi chạy test, bạn luôn nên tạo eval viewer để con người xem qua các ví dụ trước khi bạn tự đánh giá và cố gắng sửa lỗi, dùng `generate_review.py` (không tự viết HTML tùy chỉnh). Xin lỗi trước nhưng tôi sẽ viết hoa toàn bộ ở đây: GENERATE THE EVAL VIEWER *BEFORE* evaluating inputs yourself (TẠO EVAL VIEWER *TRƯỚC KHI* bạn tự đánh giá input). Bạn muốn đưa chúng đến trước mắt con người CÀNG SỚM CÀNG TỐT!
- Feedback hoạt động khác đi: vì không có server đang chạy, nút "Submit All Reviews" của viewer sẽ tải về file `feedback.json`. Sau đó bạn có thể đọc nó từ đó (bạn có thể phải yêu cầu quyền truy cập trước).
- Đóng gói vẫn hoạt động — `package_skill.py` chỉ cần Python và filesystem.
- Tối ưu hóa description (`run_loop.py` / `run_eval.py`) sẽ hoạt động bình thường trong Cowork vì nó dùng `claude -p` thông qua subprocess, không phải trình duyệt, nhưng hãy để dành việc này cho đến khi bạn đã hoàn thiện xong skill và user đồng ý rằng nó đã ổn.
- **Cập nhật một skill có sẵn**: User có thể đang yêu cầu bạn cập nhật một skill có sẵn, chứ không phải tạo mới. Làm theo hướng dẫn cập nhật ở phần Claude.ai bên trên.

---

## Các file tham chiếu (Reference files)

Thư mục agents/ chứa hướng dẫn cho các subagent chuyên biệt. Đọc chúng khi bạn cần spawn subagent tương ứng.

- `agents/grader.md` — Cách đánh giá assertion so với output
- `agents/comparator.md` — Cách thực hiện so sánh A/B mù (blind) giữa hai output
- `agents/analyzer.md` — Cách phân tích tại sao một phiên bản lại thắng phiên bản kia

Thư mục references/ chứa tài liệu bổ sung:
- `references/schemas.md` — Các cấu trúc JSON cho evals.json, grading.json, v.v.

---

Nhắc lại một lần nữa vòng lặp cốt lõi ở đây để nhấn mạnh:

- Xác định rõ skill này nói về điều gì
- Soạn thảo hoặc chỉnh sửa skill
- Chạy claude-with-access-to-the-skill trên các test prompt
- Cùng user đánh giá các output:
  - Tạo benchmark.json và chạy `eval-viewer/generate_review.py` để giúp user xem xét chúng
  - Chạy các eval định lượng
- Lặp lại cho đến khi bạn và user đều hài lòng
- Đóng gói skill hoàn chỉnh và trả lại cho user.

Hãy thêm các bước vào TodoList của bạn, nếu bạn có công cụ đó, để đảm bảo bạn không bỏ sót gì. Nếu bạn đang ở Cowork, hãy đặc biệt thêm "Create evals JSON and run `eval-viewer/generate_review.py` so human can review test cases" (Tạo evals JSON và chạy `eval-viewer/generate_review.py` để con người có thể xem xét các test case) vào TodoList của bạn để đảm bảo việc này chắc chắn được thực hiện.

Chúc may mắn!
