# frame

```
/plugin install frame --marketplace tilap/pinkpuma-tilap
```

Take one feature from its options to a pull request: settle the decisions, then publish the
tickets and build them. Install it in the project where the feature is built. It is
compatible with Claude Code and Cursor.

## From a ticket to a pull request

1. Type `/frame:grill` and answer until the need is settled.
2. Put its final record in a GitHub issue.
3. Open a new session: the interview left in the context is read again at every request of
   the run.
4. Type `/frame:ship <issue url>`.
5. Review and merge the pull request.

`ship` checks the access, the repository and the issue, drafts the tickets, has a fresh
agent review the plan, publishes them as sub-issues, builds them by following `implement`,
and opens one pull request. It cuts a need into several tickets only for results delivered
separately, a shared structure or a part too big for one run: a single ticket is built with
no sub-issue and no plan review. An issue that has sub-issues, or already is a ticket with
checkable acceptance criteria, is built as it is. It asks no confirmation. It stops on a
decision the issue does not hold or on a blocker, with the question as a comment on the
issue; type the same command again once answered. It needs `gh` authenticated with the
`project` scope and write access to the repository, and refuses a project built by mason. A
permission mode that lets commands run without asking keeps the run unattended.

## Skills

| Skill                                    | Use when                                      |
| ---------------------------------------- | --------------------------------------------- |
| [explore](skills/explore/SKILL.md)       | The user invokes `/frame:explore`             |
| [grill](skills/grill/SKILL.md)           | The user invokes `/frame:grill`               |
| [ship](skills/ship/SKILL.md)             | The user invokes `/frame:ship <issue>`        |
| [implement](skills/implement/SKILL.md)   | The user invokes `/frame:implement <tickets>` |
| [to-spec](skills/to-spec/SKILL.md)       | The user invokes `/frame:to-spec`             |
| [to-tickets](skills/to-tickets/SKILL.md) | The user invokes `/frame:to-tickets`          |
| [to-mason](skills/to-mason/SKILL.md)     | The user invokes `/frame:to-mason`            |

| Command                  | Use when                                                                                              |
| ------------------------ | ----------------------------------------------------------------------------------------------------- |
| [plan](commands/plan.md) | The user types `/frame:plan <idea>`: grill, to-spec, to-tickets, then to-mason if the project uses it |

`explore` reads the repo, labels current choices as choices, and proposes at least one
option that leaves a prior choice. It does not edit files. It does not run on its own.
It is not part of `/frame:plan`.

`grill`, `to-spec` and `to-tickets` turn an idea into a feature spec and self-contained
tickets, one confirmed step at a time, and know nothing of any development system.
`to-mason` then applies mason's labels, adds the feature-test Ticket and releases the work.
`/frame:plan` chains them. Every skill here runs only when typed.

`implement` builds tickets from any source into a verified feature branch, one commit per
ticket; it pushes nothing and updates no tracker. With several tickets it delegates the code
to sub-agents, reviews each diff and runs the ticket's tests before merging it. It chooses
neither the model nor the effort of a sub-agent. The whole suite runs before the first
ticket, to know what already fails, and again at the end, then a fresh agent reviews the
assembled feature, the defects of its code included. Each review, of the plan or of the
feature, is one full pass and at most one on the corrections, and only a defect that would
make the build wrong blocks. Tests that call a model run once, after the last correction, on
the session's model, with one more run of the failed cases. It never weakens or skips a test
to get it to pass. Its worktrees outlast the session. Run again, it resumes the earlier
work.

On GitHub, `ship` adds what surrounds the build. It assigns the issues, pushes the feature
branch after each ticket, keeps one comment saying where to resume, ticks the verified
acceptance criteria, moves the project status when there is one, comments otherwise only for
its plan, its review sheet, a blocker or a deviation, and stops after two CI fixes that
leave a check red. It treats as specification only what owners, members and collaborators of
the repository wrote.

While it runs, `ship` writes telemetry markers, short `[telemetry …]` lines: one in its
replies when a step starts and when the run ends, and one at the top of each brief and
follow-up sent to a sub-agent. A telemetry service can read them to measure the run.

Each run of `ship` ends with one report comment on the issue: time and tokens by step and by
agent, then the notable difficulties, in the fixed format of
[METRICS.md](feature-planning/METRICS.md). Token counts come from
[scripts/tokens.py](scripts/tokens.py), a quick solution that reads Claude Code's local session
journals (needs `python3`); elsewhere, or if it fails, they are `n/a`. Only the counts are posted.

Shared rules, review gates and tracker contracts are in
[feature-planning/](feature-planning/): [CONVENTIONS.md](feature-planning/CONVENTIONS.md),
[REVIEW.md](feature-planning/REVIEW.md), [contracts/](feature-planning/contracts/). How the
skills are layered, and what a change must respect, is in
[ARCHITECTURE.md](ARCHITECTURE.md).
