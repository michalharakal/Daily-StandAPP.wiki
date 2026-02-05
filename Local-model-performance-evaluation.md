# How to evaluate local model performance (practical workshop method)

### 1) Build a tiny benchmark set (offline)

Create **10–20 “test cases”** (each = commits/issues/notes). Keep them small.

* Include edge cases: no commits, conflicting info, ambiguous issue states, noisy commit messages.
* Save as `bench/case-01.json … case-20.json`.

### 2) Run the same prompts across models

For each case, run prompts 1, 4, 9, 10 (good coverage) and optionally more.

* Local model A (SKaiNET or Ollama small model)
* Local model B (if available)
* Cloud model (optional) as “reference”

### 3) Score with a simple rubric (fast + reliable)

Use 0–2 points each (so 10 points total):

1. **Faithfulness**: no invented commits/issues/details
2. **Completeness**: covers key items from context
3. **Structure compliance**: headings/JSON schema exactly right
4. **Actionability**: next steps are concrete and useful
5. **Clarity**: readable, concise, no rambling

You can do this as:

* **Human rating** (pairs swap and score each other)
* Plus a few **automatic checks**:

  * JSON parses? (prompt 9)
  * Contains all headings? (prompt 1)
  * References valid IDs/hashes? (regex check)

### 4) Track operational metrics

These matter a lot for “local-first”:

* **Latency** (median + p95)
* **Throughput** (tokens/sec if you can)
* **Stability** (timeouts, crashes)
* **Memory/CPU/GPU usage**
* **Determinism** (same input → similar output)

### 5) Compare to cloud LLM (optional, apples-to-apples)

If you can use a cloud model:

* Use the **exact same prompt templates**, same context, and fix randomness:

  * temperature low (e.g., 0–0.2) for both
  * max tokens same
* Score with the same rubric.
* Expect cloud to win on language quality; local might win on **latency, cost, privacy, offline reliability**.

### 6) Decide “good enough” thresholds

For workshop success, you want:

* **Hallucination rate very low** (faithfulness ≥ 1.5/2 average)
* **Structure compliance near perfect** for automation prompts (JSON/headings)
* **Latency acceptable** (e.g., < 3–8s for summary on laptops)

---

## Tip: make local models look good in a workshop

* Prefer prompts with **hard structure** (headings / JSON). Small models do better.
* Encourage “If unknown, say unknown” style.
* Use **short contexts** (avoid dumping 200 commits).
* Pre-summarize raw data with heuristics (e.g., group commits by issue id) before feeding LLM.

If you want, I can also generate a ready-to-use `bench/` folder format (JSON schema + 5 sample cases) and a small scoring sheet (CSV/Markdown) you can ship offline.
