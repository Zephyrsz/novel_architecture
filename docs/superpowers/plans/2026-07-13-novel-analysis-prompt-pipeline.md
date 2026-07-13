# Novel Analysis Prompt Pipeline Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a complete modular prompt library that converts one TXT/Markdown novel into traceable chapter, entity, storyline, volume, whole-book, and transferable-pattern JSON artifacts.

**Architecture:** Seven single-purpose prompts communicate through seven JSON Schema Draft 2020-12 artifacts. Shared protocols define local-file and pasted-text inputs, evidence semantics, confidence thresholds, batching, merge behavior, and resume rules. Only the first two stages read source prose; every later stage consumes prior JSON artifacts.

**Tech Stack:** Markdown prompt templates, JSON Schema Draft 2020-12, Python 3, `jsonschema` 4.25, Git.

---

### Task 1: Common Protocols

**Files:**
- Create: `protocols/input-modes.md`
- Create: `protocols/evidence-confidence.md`
- Create: `protocols/batching-resume.md`

- [ ] **Step 1: Define both input envelopes**

Document `local_file` and `pasted_batch` request objects with required `source`, `scope`, `artifact_paths` or `prior_artifacts`, and explicitly explain every `{{UPPER_SNAKE_CASE}}` prompt placeholder.

- [ ] **Step 2: Define evidence and claim rules**

Specify stable source IDs, line/paragraph references, the `fact | inference | transferable_pattern` distinction, confidence bands, and the rule that unsupported claims go to `uncertainties`.

- [ ] **Step 3: Define batching and merge rules**

Specify batch IDs, recommended chapter counts, context-budget limits, append-only processed IDs, deterministic ID preservation, `segment | merge | final` modes, and truncated-output recovery.

- [ ] **Step 4: Check protocol consistency**

Run:

```bash
rg -n 'local_file|pasted_batch|source_refs|resume_state|processed_ids' protocols
```

Expected: every concept is defined in one authoritative protocol and referenced consistently by the other files.

- [ ] **Step 5: Commit protocols**

```bash
git add protocols
git commit -m "docs: define novel analysis protocols"
```

### Task 2: Chapter-Level Schemas

**Files:**
- Create: `schemas/chapter-catalog.schema.json`
- Create: `schemas/chapter-facts.schema.json`

- [ ] **Step 1: Create the catalog schema**

Define the common envelope and `data.chapters`, `data.volumes`, `data.anomalies`, and `data.recommended_batches`. Require stable chapter IDs, ordinal numbers, title, source range, word count, volume reference, and parse status.

- [ ] **Step 2: Create the chapter facts schema**

Define per-chapter summaries, objective plot beats, inferred CBN/CPNs/CEN, primary and secondary chapter functions, events, state deltas, entity mentions, scenes, hooks, promises, Strand classification, evidence records, and uncertainties.

- [ ] **Step 3: Validate schema syntax and metaschemas**

Run:

```bash
python -c "import json,jsonschema,pathlib; [jsonschema.Draft202012Validator.check_schema(json.loads(p.read_text())) for p in pathlib.Path('schemas').glob('*.schema.json')]; print('schemas-ok')"
```

Expected: `schemas-ok`.

- [ ] **Step 4: Commit chapter schemas**

```bash
git add schemas/chapter-catalog.schema.json schemas/chapter-facts.schema.json
git commit -m "feat: add chapter analysis schemas"
```

### Task 3: Aggregation Schemas

**Files:**
- Create: `schemas/entity-catalog.schema.json`
- Create: `schemas/storylines.schema.json`
- Create: `schemas/volume-architecture.schema.json`
- Create: `schemas/novel-architecture.schema.json`
- Create: `schemas/transferable-patterns.schema.json`

- [ ] **Step 1: Define entity normalization output**

Require canonical entities, aliases, mention mappings, relationships, state timelines, merge candidates, and unresolved mentions. Preserve original names while using stable entity IDs as cross-artifact keys.

- [ ] **Step 2: Define storyline aggregation output**

Require segment/merge mode, typed storylines, ordered beat references, lifecycle transitions, cross-line interactions, boundary candidates, orphan beats, coverage, and overlap.

- [ ] **Step 3: Define volume and whole-book outputs**

Require faithful or inferred volume boundaries, conflict and beat chains, chapter-function sequences, Strand distribution, promise/payoff maps, character arcs, world systems, pacing model, strengths, risks, facts, inferences, and uncertainties.

- [ ] **Step 4: Define transferable-pattern output**

Require sanitized patterns with category, condition framework, mechanism, emotional effect, applicability, failure modes, transformation steps, variables that must change, source references, and contamination checks.

- [ ] **Step 5: Validate all schemas**

Run the Draft 2020-12 validation command from Task 2.

Expected: `schemas-ok` for all seven schema files.

- [ ] **Step 6: Commit aggregation schemas**

```bash
git add schemas
git commit -m "feat: add novel aggregation schemas"
```

### Task 4: Source-Reading Prompts

**Files:**
- Create: `prompts/01-chapter-parser.md`
- Create: `prompts/02-chapter-fact-extractor.md`

- [ ] **Step 1: Write the chapter parser prompt**

Include role, supported inputs, ordered procedure, chapter-boundary patterns, stable ID rules, anomaly handling, batch recommendations, strict JSON output contract, and explicit prohibition on plot analysis.

- [ ] **Step 2: Write the fact extractor prompt**

Include evidence-first reading, objective beat rules, 100-300 Chinese-character summary target, inferred CBN/CPNs/CEN labeling, chapter-function taxonomy, event/state/entity extraction, Quest/Fire/Constellation classification, hook and promise lifecycles, uncertainty handling, and strict schema output.

- [ ] **Step 3: Verify prompt contracts**

Run:

```bash
rg -L '只输出.*JSON|严格 JSON' prompts/01-chapter-parser.md prompts/02-chapter-fact-extractor.md
```

Expected: no file paths printed.

- [ ] **Step 4: Commit source prompts**

```bash
git add prompts/01-chapter-parser.md prompts/02-chapter-fact-extractor.md
git commit -m "feat: add source analysis prompts"
```

### Task 5: JSON-Only Aggregation Prompts

**Files:**
- Create: `prompts/03-entity-normalizer.md`
- Create: `prompts/04-storyline-aggregator.md`
- Create: `prompts/05-volume-architecture.md`
- Create: `prompts/06-novel-architecture.md`
- Create: `prompts/07-transferable-patterns.md`

- [ ] **Step 1: Write entity normalization prompt**

Include deterministic matching, alias evidence, same-name separation, low-confidence merge candidates, incremental/final modes, and no source-prose access.

- [ ] **Step 2: Write storyline aggregation prompt**

Include segment/merge modes, storyline taxonomy, lifecycle states, coverage and overlap calculations, orphan fallback, structural boundary evidence, and no raw-prose access.

- [ ] **Step 3: Write volume prompt**

Include faithful vs inferred boundaries, goal/conflict/escalation/reversal/climax chain, chapter function sequence, Strand distribution, cool-point loops, promise/payoff tracking, and evidence-backed inference.

- [ ] **Step 4: Write whole-book prompt**

Include reader promise, one-line story, macro phases, character arcs, antagonist mirrors, world and power systems, pacing, information density, payoff closure, strengths, risks, and explicit fact/inference separation.

- [ ] **Step 5: Write transferable-pattern prompt**

Include proprietary-name removal, condition-framework abstraction, applicability and failure modes, transformation requirements, contamination scan, quote-length limit, and refusal to imitate unique authorial voice.

- [ ] **Step 6: Verify later-stage source boundary**

Run:

```bash
rg -n '读取原始小说|读取原文|source_file' prompts/0[3-7]-*.md
```

Expected: matches appear only in explicit prohibitions.

- [ ] **Step 7: Commit aggregation prompts**

```bash
git add prompts
git commit -m "feat: add aggregation prompt templates"
```

### Task 6: Example and User Guide

**Files:**
- Create: `examples/minimal-pipeline-example.md`
- Create: `README.md`

- [ ] **Step 1: Write a three-chapter fictional example**

Show compact request and response fragments for stages 01-07. Use the same IDs across every artifact, demonstrate local-file and pasted-batch requests, and show how inferred boundaries and transferable patterns remain traceable without retaining proprietary names.

- [ ] **Step 2: Write the README**

Explain the non-master-prompt architecture, full and shortest execution paths, per-stage frequency, a 300-chapter example, directory responsibilities, local/chat usage, artifact naming, validation, recovery, and copyright-safe abstraction boundary.

- [ ] **Step 3: Validate example artifacts**

Extract each complete JSON block whose opening fence is `json schema=<filename>` and validate it against the named schema:

```bash
python - <<'PY'
import json
import re
from pathlib import Path
from jsonschema import Draft202012Validator

text = Path("examples/minimal-pipeline-example.md").read_text(encoding="utf-8")
blocks = re.findall(r"```json schema=([^\s]+)\n(.*?)\n```", text, re.S)
assert len(blocks) == 7, f"expected 7 schema examples, found {len(blocks)}"
for schema_name, raw in blocks:
    schema = json.loads((Path("schemas") / schema_name).read_text(encoding="utf-8"))
    instance = json.loads(raw)
    Draft202012Validator(schema).validate(instance)
print("7 examples valid")
PY
```

Expected: `7 examples valid`.

- [ ] **Step 4: Run repository-wide checks**

```bash
python -c "import json,jsonschema,pathlib; files=list(pathlib.Path('schemas').glob('*.schema.json')); [jsonschema.Draft202012Validator.check_schema(json.loads(p.read_text())) for p in files]; print(f'{len(files)} schemas valid')"
rg -n 'TO[D]O|TB[D]|待[定补]' README.md prompts protocols schemas examples
git diff --check
```

Expected: `7 schemas valid`; placeholder scan prints nothing; `git diff --check` prints nothing.

- [ ] **Step 5: Commit documentation and example**

```bash
git add README.md examples
git commit -m "docs: add prompt pipeline usage guide"
```

### Task 7: Final Verification

**Files:**
- Verify all requested files.

- [ ] **Step 1: Verify requested file inventory**

Run:

```bash
find README.md prompts schemas protocols examples -type f | sort
```

Expected: one README, seven prompts, seven schemas, three protocols, and one example.

- [ ] **Step 2: Verify schema references and stage boundaries**

Confirm every prompt names exactly one output schema and declares its allowed input artifacts. Confirm prompts 03-07 state that raw novel prose is forbidden.

- [ ] **Step 3: Verify clean worktree**

Run:

```bash
git status --short
```

Expected: empty output after commits.
