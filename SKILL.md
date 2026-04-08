---
name: sprint-executor
description: 'Generalized development workflow for any project. Full lifecycle: research -> document -> design -> roadmap -> sprint execution -> audit -> readjust. Parallel agent dispatch, quality gates, wiring checklists, benchmark gates. Triggers: sprint, next sprint, start sprint, go, dispatch, kick off, execute plan.'
---

# Sprint Executor — Generalized Development Workflow

Codified workflow for executing development sprints across any project type (Rust, Python, TypeScript, game engines). Covers the full lifecycle from research through implementation to audit.

## When to Use

- Starting a new development sprint
- Following the research -> design -> build workflow
- Dispatching parallel agents for feature implementation
- Need the quality gate checklist
- Need the agent prompt template
- Need the wiring/integration checklist
- Post-sprint audit and readjustment

---

## The SMART Workflow Cycle (MANDATORY)

Every significant feature follows this cycle. Never skip a phase.

```
Research -> Document -> Design -> Document -> Roadmap (Epics) -> Document
    -> Sprint Execution -> Audit Armies + Research -> Readjustments/Fixes
    -> Vault Consolidation -> Repeat
```

### Phase 0: Research (Scaled)

**Before dispatching, use `AskUserQuestion` to present a research scale selection:**

Assess the feature complexity and use the interactive CLI selection tool:

```
AskUserQuestion({
  questions: [{
    question: "What research scale for [feature]? I recommend [LEVEL] because [reason]",
    header: "Research",
    multiSelect: false,
    options: [
      { label: "None", description: "Trivially scoped, no open questions" },
      { label: "Minimal", description: "1-2 researchers on specific questions" },
      { label: "Standard (Recommended)", description: "2-3 researchers, feasibility + alternatives" },
      { label: "Deep", description: "4-6 researchers, multi-domain investigation" }
    ]
  }]
})
```

The recommended option should be listed first with "(Recommended)" in the label.
**Wait for user selection before dispatching.** Never over-research simple features
or under-research complex ones.

Note: `AskUserQuestion` supports up to 4 questions at once, multiSelect for
checkboxes, and preview panes for code/mockup comparisons. Use it for ALL
user decision points in the workflow — never fall back to markdown checkboxes.

Rules for all research levels:
- Researchers use `model: "sonnet"` (they don't write code)
- Each writes findings to a named file in the docs directory
- **Researchers NEVER write production code** — research only
- Research docs include citations, rejected alternatives, and key numbers

### Phase 1: Design + User Design Input

**Step A: Initial design draft**
- Dispatch coding-architect (Opus) to write ADR based on research findings
- ADR includes numbered decisions (D1-DN) with code sketches

**Step B: User Design Input (MANDATORY)**

After the initial design draft, actively engage the user for design input. Present a structured design review:

Use `AskUserQuestion` with up to 4 questions combining single-select and multi-select:

```
AskUserQuestion({
  questions: [
    {
      question: "The architect proposed [N] decisions. Any you want to discuss or change?",
      header: "Decisions",
      multiSelect: true,
      options: [
        { label: "D3: Flat prefixes", description: "topic:, domain:, entity: — simple, no hierarchy" },
        { label: "D6: OR semantics", description: "Union of label + LSH candidates, not intersection" },
        { label: "D9: RwLock first", description: "Start simple, migrate to ArcSwap at scale" },
        { label: "All look good", description: "No changes needed, proceed to review" }
      ]
    },
    {
      question: "Design enhancements — any of these worth exploring?",
      header: "Enhancements",
      multiSelect: true,
      options: [
        { label: "Enhancement A", description: "[scenario] — could improve [aspect]" },
        { label: "Enhancement B", description: "In [competitor], they do [X]" },
        { label: "Edge case", description: "What happens when [scenario]?" },
        { label: "None needed", description: "Design is complete as-is" }
      ]
    }
  ]
})
```

After the user responds, if they selected specific decisions or enhancements,
engage in deeper discussion on those topics.

**The goal is to spark the user's domain knowledge.** The user often has insights
that no agent can produce (e.g., "history class implies learning" — an implicit
inference insight that fundamentally improved the design). Probe for examples,
edge cases, and real-world usage patterns.

**Step C: Technical review**
- Dispatch kernel-engineer/lead-dev (Opus) to review for implementation feasibility
- Iterate until APPROVED or APPROVED WITH AMENDMENTS

**Step D: Opus final review (MANDATORY for public-facing or architectural docs)**
- Dispatch Opus reviewer to verify completeness, accuracy, and no private info leaks
- This catches cross-file inconsistencies that individual writers miss
- Verdict: APPROVED or NEEDS REVISION with specific issues

### Phase 2: Roadmap
- Dispatch product-manager to break design into sprint-sized epics
- Each sprint has SMART acceptance criteria (Specific, Measurable, Achievable, Relevant, Time-bound)
- Include file targets, test counts, and risk notes per sprint

### Phase 3: Sprint Execution (see detailed recipe below)

### MANDATORY Step Enforcement (HARDENED RULE)

**NEVER skip a MANDATORY step silently.** If the orchestrator believes a MANDATORY
step should be skipped, it MUST:

1. Present intent and reasoning via `AskUserQuestion`:
   ```
   AskUserQuestion({
     questions: [{
       question: "I'm considering skipping [STEP] because [REASON]. Proceed?",
       header: "Skip step?",
       multiSelect: false,
       options: [
         { label: "Run the step", description: "Execute as designed (Recommended)" },
         { label: "Skip with reason", description: "Agree to skip — [REASON] is valid" },
         { label: "Run modified", description: "Run a lighter version of this step" }
       ]
     }]
   })
   ```
2. **Wait for user selection.** Never assume the answer.
3. If the user selects "Run the step" — execute it fully, no shortcuts.

**MANDATORY steps that must NEVER be silently skipped:**
- **Phase 0**: Research scale selection (even if "None" is the right answer — ask)
- **Phase 1, Step B**: User design input (for new subsystems/engines)
- **Phase 1, Step D**: Opus final review (for public-facing or architectural docs)
- **Sprint Step 2**: Research scale check

**Why this rule exists:** In past sprints, Phase 1 Steps B and D were skipped silently.
The Opus review had previously found 9 real documentation errors in another sprint.
Skipping it meant shipping unverified docs. The user's domain knowledge (Step B)
has historically produced insights no agent can generate.

### Agent Queue Management

**Max 7 agents per dispatch batch.** If a sprint requires more:

1. Dispatch the first 7 (prioritize: researchers first, then feature code, then tests)
2. Wait for completions
3. Dispatch remaining agents as a second wave
4. The orchestrator tracks which agents are in-flight vs queued

This prevents context overload and ensures each agent gets proper attention
during wiring.

### Phase 4: Audit
- Dispatch 3-6 specialist reviewers after each build phase
- QA, security, architecture, performance — all in parallel
- Each writes findings to a standardized audit report
- Consolidate into action items

### Phase 5: Readjust
- Apply audit findings
- Update backlog and roadmap
- Begin next cycle

---

## Sprint Execution Recipe

### Step 1: Read the Plan

1. Read the epic breakdown / plan file for current sprint scope
2. Read target source files to understand existing patterns
3. Identify file contention zones — no two agents write to the same file

### Step 2: Research Scale Check

Present the research scale menu (see Phase 0 above). For sprint-level research
(not epic-level), the typical range is NONE to STANDARD:

- **NONE** for pure types/refactor sprints (e.g., "add a field with serde(default)")
- **MINIMAL** for sprints with 1-2 open questions (e.g., "does this crate version work?")
- **STANDARD** for sprints introducing new patterns or dependencies

Wait for user selection. If NONE, skip directly to Step 3.

### Step 3: Dispatch Build Agents (Parallel)

Dispatch 2-6 agents per sprint with **zero file contention**:

| Track | Agent Type | Writes To | Write |
|-------|-----------|-----------|-------|
| Feature A | Builder (code + tests) | Own new files only | YES |
| Feature B | Builder (code + tests) | Own new files only | YES |
| Test hardening | Test agent (append-only) | Existing test files from older sprints | YES |
| Docs | Documentation agent | Doc files only | YES |
| Research | Researcher (read-only) | Research output only | YES |

**Rules**:
- Every agent gets the Quality Gate Block. The orchestrator handles ALL shared file wiring AFTER agents complete.
- Grant all agents write permission from the start.
- When 2+ agents must interoperate (e.g., server + tests), include a **named function map** in both prompts listing exact function names, signatures, and return types.
- Agents may have Bash access denied — the orchestrator must be prepared to apply changes from agent output manually.

### Step 4: Verify + Wire + Execute (Orchestrator)

After all agents complete, the orchestrator:

1. Wires new code into shared files (exports, configs, indexes)
2. **Runs compilation checks** (`cargo check`, `cargo clippy`, `ruff check`)
3. **Runs full test suite** — orchestrator is the test/benchmark EXECUTOR
4. **Runs benchmarks** if performance-critical sprint
   - Benchmarks use local models only (e.g., Ollama), never paid APIs
   - Every benchmark must include response time (ms) in results
   - After every benchmark run, update public docs with the results
   - Report regressions transparently — never hide failures
5. Generates commit message

**Execution responsibility split:**
- **Agents** = code creators (write production code + test code + benchmark code)
- **Orchestrator** = executor (runs tests, runs benchmarks, runs quality gates)
- Agents should NEVER be expected to run Bash commands — they may be blocked
- The orchestrator has Bash access and is the sole executor of all commands

### Step 5: Content Filter Protocol

When a subagent returns a content filter error (`Output blocked by content filtering policy`):

1. **FREEZE the process immediately** — do not attempt workarounds
2. **Notify the user** with the exact error and which deliverable was blocked
3. **Explain what was being generated** (e.g., "CODE_OF_CONDUCT.md — Contributor Covenant text about harassment/discrimination triggers the content filter")
4. **Present options using `AskUserQuestion`:**
   ```
   AskUserQuestion({
     questions: [{
       question: "Content filter blocked [deliverable]. How to proceed?",
       header: "Blocked",
       multiSelect: false,
       options: [
         { label: "Skip", description: "Drop this deliverable entirely" },
         { label: "Manual", description: "You will write it yourself" },
         { label: "Retry", description: "Retry with different phrasing (describe what to change)" }
       ]
     }]
   })
   ```
5. **NEVER attempt to write the blocked content as the orchestrator.** The rule is: if a subagent can't produce it, the orchestrator doesn't try to produce it either. The user decides.

### Step 6: Commit Message

Generate with the project's established format. Never auto-commit and never auto-push — provide the message for the user to commit and push manually.

### Step 7: Knowledge Vault Consolidation (if vault configured)

If the project has a knowledge vault (Obsidian Vault, echo memory, or similar):

1. **Consolidate sprint discoveries** — anything surprising, non-obvious, or decision-worthy goes to the vault
2. **What to save:**
   - Key architectural decisions made during the sprint
   - Research findings that inform future work
   - Competitor insights discovered by researchers
   - Workflow improvements or lessons learned
   - New ideas that came up during implementation
3. **Where to save:**
   - Obsidian Vault: project-specific folder (human-browsable knowledge base)
   - Echo Memory: MCP store tool for AI-recallable context (if configured)
   - Claude Code memory: `~/.claude/projects/.../memory/` for session-persistent context
4. **When to skip:** If the sprint was routine (no new discoveries, just execution)
5. **Format:** Brief notes, not full reports — the code and docs ARE the detailed record

This step ensures important context survives across sessions and is discoverable by both humans and AI agents.

---

## Quality Gate Block (paste into EVERY agent prompt)

Adapt these gates to your project's stack:

### Universal Gates (all projects)

```
## MANDATORY QUALITY GATES

1. **Naming conventions**: Follow project's established naming patterns.
   Check existing code for the convention before writing new code.

2. **Security**:
   - NEVER use shell=True in subprocess
   - NEVER inject user data without escaping/sanitization
   - NEVER use eval(), exec(), or string-interpolated queries
   - HTTP-calling code MUST have error handling

3. **Imports/Dependencies**:
   - Optional deps use try/except with clear install message
   - No new hard dependencies without approval
   - License is a HARD gate: only Apache 2.0 / MIT / BSD. Drop anything restrictive.

4. **Tests**:
   - Test happy path + failure path + at least 1 edge case
   - Mock ALL external dependencies (HTTP, databases, file I/O)
   - Use fixed random seeds for determinism
   - NEVER use time.sleep() in tests

5. **Company/internal names**: ZERO references to internal company names,
   personal paths, or private systems in any file.

6. **Do NOT modify shared files**: The orchestrator handles wiring.
   Only create your own new files.

7. **Config safety**: NEVER overwrite config files (JSON, TOML, YAML).
   Read existing content, merge changes, write back.

8. **No tracked build artifacts**: Add `__pycache__/`, `*.pyc`, `*.onnx`,
   `target/`, `dist/`, `build/` to `.gitignore`. Never commit generated files.

9. **No hardcoded paths**: Use relative paths, `__file__`-based resolution,
   or environment variables. Never commit absolute developer paths.

10. **Feature flags for rollout**: New optional functionality behind config
    toggles or feature flags for safe, incremental rollout.

11. **Design for implicit meaning**: Requirements and labels may carry implied
    meaning beyond their literal text. Account for inference, not just explicit data.
```

### Rust-Specific Gates

```
12. **Clippy**: `cargo clippy` must be clean (zero warnings)
13. **Formatting**: `cargo fmt` before committing
14. **Edition**: Match workspace edition (check Cargo.toml)
15. **serde(default)**: All new fields on existing structs use #[serde(default)]
    for backward compatibility
16. **Feature flag propagation**: Root Cargo.toml must forward features to
    test crates — cfg(feature) checks the package, not the dependency
17. **unsafe**: Never use unsafe without explicit justification and review
```

### Python-Specific Gates

```
12. **Lint**: ruff check passes with zero errors
13. **Line length**: Max 100 chars (or project standard)
14. **Type hints**: All public functions have type annotations
15. **Docstrings**: All public functions have docstring with Args/Returns
```

---

## Wiring Checklist (Orchestrator runs AFTER agents complete)

Adapt to your project. The principle: every new feature must be connected to ALL systems.

### A. Code Wiring (feature is importable/accessible)
- [ ] New module exported from parent (Rust: mod + pub use; Python: __init__.py + __all__)
- [ ] Lint/fmt passes on modified shared files
- [ ] Verify import works: compile check (Rust) or import test (Python)

### B. API Surface (feature is discoverable)
- [ ] If new CLI command: update CLI help/docs
- [ ] If new HTTP endpoint: update API docs with request/response schemas
- [ ] If new MCP tool: update tool list in handler
- [ ] If new config option: update config docs + FileConfig merge path

### C. Documentation (feature is documented)
- [ ] New doc page exists for the feature
- [ ] Doc index/nav updated to include new page
- [ ] Existing related docs updated with cross-references
- [ ] README updated if user-facing change
- [ ] Always read source code before writing docs — never write from memory
- [ ] After any constant/dimension change, grep for old values across all files

### D. Tests (feature is verified)
- [ ] Unit tests for new code
- [ ] Integration test if feature crosses module boundaries
- [ ] Benchmark test if performance-critical
- [ ] Full test suite passes with zero regressions

### E. Persistence/Migration (data is safe)
- [ ] New fields use serde(default) for backward compat
- [ ] Save/load roundtrip test passes
- [ ] Migration path documented if breaking change

### F. Dependencies (supply chain is clean)
- [ ] New deps have compatible licenses
- [ ] No version conflicts with existing deps
- [ ] Optional deps behind feature flags where appropriate

### G. Tracking (sprint is recorded)
- [ ] CHANGELOG entry for new features
- [ ] Backlog updated (done items marked, counts updated)
- [ ] Test count updated in project metrics

### H. Cross-Reference Verification
- [ ] Build docs — zero warnings about missing pages/links
- [ ] All new features importable/accessible from public API
- [ ] No orphaned files (created but not wired)

---

## Agent Prompt Templates

### Builder Agent

```
You are implementing [FEATURE] for [PROJECT]. Write production code + tests.

## MANDATORY QUALITY GATES
[paste quality gate block]

## Task
Create [file paths for new code]

## Read first
Read [existing file in same module] for code style and patterns.

## What to implement
[specific functions/structs/methods with signatures and behavior]

## Tests
Create [test file path] with N+ tests covering happy path, failure, edge cases.

IMPORTANT: Do NOT modify shared files. Only create your own files.
```

### Researcher Agent

```
You are a researcher for [PROJECT]. Your job is RESEARCH ONLY — do NOT write code.

## Research Questions (answer ALL with evidence)
1. [specific question]
2. [specific question]
...

## Sources to check
- Web search for [specific topics]
- Read [specific source files] for current implementation context
- Check [specific crates/packages] for compatibility

## Output
Write findings to [docs path]. Include:
- Summary table
- Each question answered with links/evidence
- Recommendations section
- Risk register
```

### Test Hardening Agent

```
You are a TEST HARDENING agent. Add parametrized and edge-case tests to existing modules.

## Quality Gates
- Fixed random seeds. No time.sleep(). Follow project line length.
- ZERO company names. APPEND ONLY — do NOT delete existing tests.

## Target modules
1. [file path] — add N tests: [specific test ideas]
2. [file path] — add N tests: [specific test ideas]

Total target: N+ new tests across M files.
IMPORTANT: APPEND only. Verify each file compiles/passes after changes.
```

### Documentation Agent

```
You are writing public documentation for [PROJECT].

## Task
Write [file path] covering:
1. [section]
2. [section]
...

## Sources
Read these files for accurate details:
- [source file paths]

## Rules
- Be technically precise — developers will verify against source
- No internal references (sprint numbers, private paths, internal systems)
- No emojis
- Include code examples that actually work
```

---

## Feature Design Review Cycle

Use for complex features that need cross-functional sign-off.

### When to Use
- New subsystem (not just a function — a new ENGINE)
- Features affecting multiple modules
- Competitive differentiator features (high risk of over/under-engineering)

### Reviewers (dispatch in parallel)
| Role | Model | Focus |
|------|-------|-------|
| Architect | Opus | Structure, patterns, extensibility |
| Lead Developer | Opus | Implementation feasibility, edge cases |
| QA Engineer | Sonnet | Test coverage, acceptance criteria |
| Researcher | Sonnet | Competitive landscape, best practices |

### Cycle Process
1. Save design as draft in plan/ADR file
2. Dispatch all reviewers in parallel — each writes APPROVE or CHANGES_REQUESTED
3. If ANY reviewer requests changes: update draft, re-dispatch
4. If ALL APPROVE: proceed to implementation

---

## Peer Review Pipeline (for complex research/audit tasks)

When dispatching 2+ research agents on related topics:

```
Phase 1: RESEARCH — Dispatch independent parallel agents (A + B)
Phase 2: PEER REVIEW — A reviews B's output, B reviews A's (parallel)
Phase 3: SELF-CORRECTION — Each incorporates valid corrections (parallel)
Phase 4: CROSS-VALIDATION — Validator synthesizes all outputs
Phase 5: EXECUTION — Final agent applies validated findings
```

---

## Sprint Metrics Template

```
### Sprint {ID} Summary

| Item | Status |
|------|--------|
| {feature_1} | DONE |
| {feature_2} | DONE |
| Tests: N new (TOTAL total) | DONE |
| Lint/Clippy: 0 errors | DONE |
| Docs: updated | DONE |
| Full suite: N passed | DONE |
```

---

## Autoresearch Integration (for tuning sprints)

For sprints focused on performance tuning, use the `autoresearch` skill:

1. Define measurable metric (e.g., P50 latency, recall %, throughput)
2. Define the command that produces the metric
3. Define scope (which files can be modified)
4. Let autoresearch iterate: modify -> measure -> keep/discard
5. Review final changes before committing

Best for: LSH parameter tuning, threshold calibration, embedding model comparison.

---

## Skill Relationships

| Skill | When to use alongside |
|-------|----------------------|
| `autoresearch` | Tuning sprints with measurable metrics |
| `prompt-improver` | Before dispatching complex agent prompts |
| `code-review` | Post-sprint code review |
| `rust-testing` / `pytest` | Test hardening sprints |
| `cargo-fuzz` | Property-based testing for data structure invariants |
