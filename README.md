# claude-skills

A small pack of [Claude Code](https://claude.com/claude-code) skills. Each skill is a single
`SKILL.md` (plus optional `references/`) that Claude loads on demand.

## Skills

| Skill | What it does |
|-------|--------------|
| **make-pr** | Authors (or rewrites) a PR description with an **evidence-backed Confidence Score (1–5)**, a two-tier "Important Files Changed" table, and a conditional sequence/flow diagram. Runs the repo's real test/build/lint gates and cites the results — the score is *computed, never asserted*. |
| **pr-loop** | Iteratively drives a PR to a self-assessed **5/5**: score → auto-fix the binding axis → commit/push → re-score, until 5/5, a plateau, a needs-human judgment call, or a max-iteration cap. A self-assessed cousin of [greploop](https://github.com/greptileai/skills); reuses `make-pr`'s rubric. |
| **grill-me** | Interviews you relentlessly about a plan or design, one question at a time, walking each branch of the decision tree until you reach shared understanding. |

`make-pr` and `pr-loop` are a pair — `pr-loop` scores with `make-pr`'s rubric
([`make-pr/references/rubric.md`](make-pr/references/rubric.md)), so install both.

## The confidence rubric (make-pr / pr-loop)

The score is deliberately hard to game, because it is self-assessed:

- **Executed, not asserted.** Objective gates (tests, build, typecheck, lint) are *run* and their
  real output cited. An unrun gate never counts as a pass.
- **Gated + weakest-link.** A red correctness gate caps the score at 2; a red hygiene gate caps at
  3. Above the gates, five judgment axes — Tests adequacy · Correctness · Safety/blast-radius ·
  Scope discipline · PR hygiene — combine by *minimum*, so one weak axis caps the whole PR.
- **Confesses the binding axis.** Every score names the lowest axis, why it is not higher, and
  what would raise it.

Full rubric: [`make-pr/references/rubric.md`](make-pr/references/rubric.md).

## Install

Clone, then symlink the skills you want into `~/.claude/skills/`:

```bash
git clone https://github.com/<you>/claude-skills.git
cd claude-skills
for s in make-pr pr-loop grill-me; do
  ln -sfn "$PWD/$s" "$HOME/.claude/skills/$s"
done
```

Start a new Claude Code session and the skills are available in every project — invoke one by name
(e.g. *"use make-pr to open a PR"*) or let Claude trigger it from the description.

## License

[MIT](LICENSE).
