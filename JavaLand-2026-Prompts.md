Below are **10 typical prompts** you can use in the workshop (copy/paste), plus a **practical way to evaluate local model performance** and optionally **benchmark against a cloud LLM** (same test set, same scoring).

---

## 10 prompts for your Standup Assistant

Each prompt assumes you provide a context block like:

* `COMMITS:` list (hash, msg, author, time)
* `ISSUES:` list (id, title, status, assignee, labels)
* `NOTES:` optional free text

### 1) Daily standup summary (strict structure)

**Prompt**

> You are a standup assistant for an agile team.
> Create a standup summary in **German** with exactly these sections in this order:
> `## Gestern`, `## Heute`, `## Blocker`, `## Risiken`, `## Nächste Schritte`, `## Rückfragen`
> Use bullet points only. Be concise.
>
> CONTEXT:
> COMMITS: …
> ISSUES: …
> NOTES: …

**What to evaluate**

* Structure compliance (all headings, order)
* Faithfulness to context (no invented tasks)

---

### 2) “What changed?” release-style changelog (24h)

**Prompt**

> From the context, generate a “24h changelog” for stakeholders (German).
> Output format:
>
> * `Added:` bullets
> * `Fixed:` bullets
> * `Changed:` bullets
> * `Known issues:` bullets
>   Only include items supported by commits/issues. If uncertain, put under “Known issues” with a question.

**Evaluate**

* Correct categorization, no hallucinations
* Clarity for non-devs

---

### 3) Next steps planner with owners

**Prompt**

> Propose next steps for the next workday.
> Output a numbered list of 5–8 steps. Each step must include an **owner** (use assignee if available, otherwise “TBD”).
> Tie each step to an issue id when possible.

**Evaluate**

* Actionability, mapping to issue IDs
* Owner assignment correctness

---

### 4) Blocker detection + clarifying questions

**Prompt**

> Identify blockers and unknowns.
> Output:
>
> 1. `Blocker:` list (each with evidence: reference commit hash or issue id)
> 2. `Clarifying questions:` list (max 5, most important first)

**Evaluate**

* Evidence linking (does it cite actual IDs?)
* Quality of questions (specific, decision-driving)

---

### 5) Risk & dependency analysis

**Prompt**

> Analyze risks and dependencies from the context.
> For each risk: include `Severity (Low/Med/High)` and a mitigation.
> Keep it under 120 words.

**Evaluate**

* Conciseness, relevance
* No invented dependencies

---

### 6) Scrum-master tone: timeboxed speaking notes

**Prompt**

> Create a standup script for the Scrum Master to read aloud (German).
> Must be **<= 45 seconds** when spoken (~100 words).
> Mention only top 3 items + 1 blocker + 1 next step.

**Evaluate**

* Length control, prioritization quality

---

### 7) Engineer-facing summary with code hints

**Prompt**

> Summarize the work in an engineer-friendly way.
> Include: affected modules/components (infer from commit messages), test suggestions, and PR review checklist (3 items).
> If modules cannot be inferred, say “unknown”.

**Evaluate**

* Avoids overconfident inference
* Usefulness of test suggestions

---

### 8) “Standup anti-pattern” coach

**Prompt**

> Based on the context, identify 3 potential standup anti-patterns (e.g., too many threads, missing acceptance criteria).
> Provide a short coaching tip for each.
> Do not shame; be constructive.

**Evaluate**

* Coaching quality, tone, groundedness

---

### 9) JSON output for automation (hard constraint)

**Prompt**

> Output **valid JSON only** (no markdown, no prose).
> Schema:
> `{ "yesterday": [string], "today": [string], "blockers": [string], "next_steps": [ { "step": string, "issue": string|null } ] }`
> Use only facts from context. If none, empty arrays.

**Evaluate**

* JSON validity (parseable)
* Hallucination rate drops?

---

### 10) Tool-calling style (for agent loop)

**Prompt**

> You can call tools. Decide what you need and request tool calls.
> Available tools:
>
> * `git.getRecentCommits(since)`
> * `issues.getOpenIssues(project)`
> * `notes.read()`
>
> Goal: produce standup summary with sections.
> First, list tool calls you want in JSON:
> `{ "tool_calls": [ { "tool": "...", "args": {...} } ] }`
> Then after tool results (you will receive them), write final summary.

**Evaluate**

* Correct tool selection, minimal calls
* Doesn’t ask for nonexistent tools

