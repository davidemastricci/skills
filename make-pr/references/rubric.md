# Confidence Score Rubric (1–5)

Single source of truth for the PR confidence score. `make-pr` **computes** it; `pr-loop`
**optimizes toward** it. Both skills must use this file — do not duplicate or fork the rubric.

## Principles (grounded in rubric-based LLM-evaluation research)

- **Rubric, not vibes.** Score named axes against explicit level definitions, not a gut number.
- **Executed, not asserted.** Objective gates must be *run* and their real output cited. A gate
  you did not run is **not** a pass — say "not executed", never imply green.
- **Weakest-link.** A PR is only as mergeable as its biggest unaddressed weakness; one bad axis
  caps the whole score. No hiding a 2 behind four 5s.
- **Confess the binding axis.** Always name the lowest axis, *why* it is not higher, and *what*
  would raise it. The number alone is useless; the confession is what makes it actionable.

## Stage 1 — Objective gates (run them, cite real results)

Detect and execute whatever the repo actually has. If a tool is not configured, mark it
**N/A — skipped** (never a failure — missing tooling is not a defect in this PR).

| Gate | Typical commands | If it fails |
|------|------------------|-------------|
| **Tests green** | `pytest`, `vitest run`, `jest`, `go test ./...`, `cargo test` | hard cap **2** |
| **Build succeeds** | `tsc -b`, `vite build`, `cargo build`, `go build`, `make` | hard cap **2** |
| **Typecheck clean** | `tsc --noEmit`, `mypy`, `pyright` | hard cap **2** |
| **Lint clean** | `eslint`, `ruff`, `golangci-lint`, `clippy` | cap **3** |
| **Diff ⊆ stated scope** | every changed file is accounted for in the Summary; no stray edits | cap **3** |

- Any **correctness gate** (tests / build / typecheck) red → score **cannot exceed 2**.
- Any **hygiene gate** (lint / scope) red → score **cannot exceed 3**.
- Several red → take the **lowest** cap.

## Stage 2 — Judgment axes (only if every gate passes)

Score each axis 3–5; the **overall score = the minimum across them** (weakest-link).

| Axis | 5 | 4 | 3 |
|------|---|---|---|
| **Tests adequacy** *(context-aware)* | logic that warrants tests is covered with meaningful cases | a non-critical case is missing | a behaviour-critical path is untested |
| **Correctness** | does exactly what the Summary claims; edge cases handled | a minor edge case unhandled but non-blocking | a plausible input/path looks mishandled |
| **Safety / blast-radius** | isolated, reversible, no shared write-path or risky migration | small, contained risk | a real, non-trivial risk a reviewer would flag |
| **Scope discipline** | diff matches the Summary exactly | one tiny incidental change | noticeable unrelated changes mixed in |
| **PR hygiene** | commits clean & conventional; docs/decision-records updated where the repo expects it | a minor doc gap | a convention the repo cares about is violated |

**Context-aware tests** — only logic that *warrants* tests counts. If the repo says "test the core,
not throwaway prototype UI", untested prototype UI must **not** lower the score; untested core
logic must. Read the repo's testing philosophy (often in `CLAUDE.md`/`AGENTS.md`) before scoring.

## The score line (always emit, verbatim shape)

```
Confidence Score: X/5
<verdict — one or two sentences: is it safe to merge, and the headline reason>
Binding axis: <lowest axis> — <why it is not higher>. To raise it: <concrete next action>.
```

At **5/5** the binding line becomes:
`No axis below 5 — nothing requires special attention before merge.`

## Worked mappings

| Situation | Score | Binding axis |
|-----------|-------|--------------|
| Test suite red | **2/5** | Tests gate (red) |
| Gates green, but a behaviour-critical path untested | **3/5** | Tests adequacy |
| Gates green, solid, one minor doc gap | **4/5** | PR hygiene |
| Gates green, unrelated changes mixed in | **3/5** | Scope discipline (hygiene-gate cap) |
| Gates green, every axis clean | **5/5** | none |
