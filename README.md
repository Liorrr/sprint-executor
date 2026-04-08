# Sprint Executor

A Claude Code skill for executing development sprints with parallel agent dispatch, quality gates, and structured workflows.

## What it does

Codified workflow for running development sprints across any project type — Rust, Python, TypeScript, game engines. Covers the full lifecycle:

```
Research → Document → Design → Roadmap → Sprint Execution → Audit → Readjust
```

## Key features

- **SMART workflow cycle** — mandatory phases from research through audit, with user decision gates at every step
- **Parallel agent dispatch** — 2-7 agents per batch with zero file contention rules
- **Quality gates** — universal (11 rules) + Rust-specific (6) + Python-specific (4), paste-ready for agent prompts
- **Wiring checklist** — post-agent integration across code, API, docs, tests, persistence, dependencies
- **Agent prompt templates** — ready-to-use prompts for builder, researcher, test hardening, and documentation agents
- **Feature design review** — cross-functional sign-off cycle with architect, lead dev, QA, and researcher
- **Peer review pipeline** — multi-phase research validation (research → peer review → self-correction → cross-validation)
- **Benchmark protocol** — local models only, response time tracking, transparent regression reporting
- **Content filter protocol** — graceful handling when agent output gets blocked
- **Knowledge vault consolidation** — persist discoveries across sessions

## Install

Copy `SKILL.md` to your Claude Code skills directory:

```bash
# macOS / Linux
cp SKILL.md ~/.claude/skills/sprint-executor/SKILL.md

# Windows
copy SKILL.md %USERPROFILE%\.claude\skills\sprint-executor\SKILL.md
```

Or clone the repo:

```bash
git clone https://github.com/Liorrr/sprint-executor.git ~/.claude/skills/sprint-executor
```

## Usage

Once installed, the skill triggers on keywords like:

- `sprint`, `next sprint`, `start sprint`
- `dispatch`, `kick off`, `execute plan`

Or invoke directly with `/sprint-executor`.

## Designed for

- Solo developers orchestrating AI agent teams
- Multi-agent sprint workflows with Claude Code
- Projects that need repeatable quality and process

## License

MIT
