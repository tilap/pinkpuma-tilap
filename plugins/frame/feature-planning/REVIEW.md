# Review gates

Three checkpoints between an idea and merged code. Each is a **checklist written for a
reviewer, not for a specific one**: a person or an agent runs the same list unchanged. So
every item is a yes/no question, names the **evidence** that answers it, and says what a
"no" triggers. Nothing here asks the reviewer to "use
judgement" without saying on what.

The plugin runs gate A (it plans) and, for mason, the release check. `implement` has gate C
run by a fresh agent on the finished feature branch, and reviews each ticket against its
criteria. With mason, gates B and C are carried out downstream, on the pull requests the
system opens; the plugin prepares their inputs so the reviewer has everything at hand:
criteria that can fail in the tickets, and a review sheet on the feature.

| Gate           | When                                                | Reviewer sees                                           | Run by                                                    |
| -------------- | --------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------- |
| **A. Plan**    | Before the tickets are released                     | Spec, tickets as published, review sheet                | the person, with `to-tickets`; a fresh agent, with `ship` |
| **B. Ticket**  | Each ticket's pull request, into the feature branch | The ticket body, the diff, the check results            | downstream                                                |
| **C. Feature** | The finished feature, before it merges              | The feature body, the review sheet, the cumulative diff | downstream, or `implement`                                |

## How to report

Whoever runs a gate answers **every item** with `pass`, `fail` or `n/a`, and for each
`fail` or `n/a` one line of evidence. A single `fail` blocks the gate, except in an agent
review (below). Do not summarise ("looks fine"): the point of the list is that nothing is
skipped. A reviewer that is an agent returns the same table.

## Agent reviews

When `ship` or `implement` has an agent run gate A or gate C:

- A `fail` is **blocking** when it is a ticket contrary to the need or a part of the need no
  ticket carries, a test no correct code can pass, a command that cannot run, or wrong
  behaviour. Any other `fail` is a **remark**: the reviewer marks it so, and it is reported
  and left unfixed.
- A gate gets one full review. When that finds blocking fails, fix them and have a new
  reviewer check those corrections and what they changed, nothing else.
- A blocking fail left after this second review is fixed without another one, covered by a
  test when it is code, and stated in the run's result and its pull request. Stop only when
  the fix needs a person's decision.
- What an item asks as *Evidence* is written for a `fail` or an `n/a`, not for a `pass`.

## Gate A — Plan (before release)

Run after the tickets are published and before any ready label is added.

1. **Every rule is covered.** Each business rule `R*` of the spec appears in at least one
   ticket's "Done when". *Evidence*: the review sheet's matrix has no empty rule row.
   *On fail*: add the missing outcome to a ticket, or ask `grill` whether the rule is out.
2. **Every scenario is covered.** Same, for each acceptance scenario `S*`.
3. **No orphan criterion.** Each "Done when" line traces to a rule, a scenario, a
   documentation update, or the project's own checks. *On fail*: the ticket invents
   scope — remove the line or send the user back to `grill`.
4. **Every documentation update lands once.** Each `DU*` is in exactly one ticket, in full.
5. **Cold read.** Reading only the body of ticket N, can you say what to change, how to
   know it is done and what not to touch? *Evidence*: the three answers, written down.
   *On fail*: rewrite the body.
6. **Every criterion can fail.** For each outcome, the check that would show it false is
   named (a case of the ticket's Tests section, a command, an observable state), and it would
   fail on the starting commit.
7. **Green alone.** No ticket needs a later one to compile or pass its checks.
8. **Order is enforced by blocks.** Every required order is a *blocked by* edge, not a
   priority; no cycle.
9. **Cross-cutting concerns decided.** For each of: data migration, security and
   permissions, performance or limits, dependency changes, backward compatibility, and each
   cross-cutting standard the spec names (accessibility, design…) — either a ticket carries
   an outcome for it, or the spec says it is not concerned and why.
10. **No decision hidden in a ticket.** Nothing in a ticket body answers a question the
    spec lists as open.
11. **Tickets are readable.** Each ticket has a title and a body, is a child of the feature
    where the tracker has such links, and its blockers are set. *Evidence*: the checks table
    of `to-tickets` Step 6.
12. **Tests are specified first.** Each ticket has a Tests section — cases in Given / When /
    Then covering its rules and scenarios, the interface under test named, the test file and
    framework given — or an explicit `Tests: none` with its reason and the existing check
    that guards it. *Evidence*: per ticket, the cases or the reason. *On fail*: write the
    cases, or state why there are none; a ticket cannot go out without one or the other.
13. **Every numeric Then is produced by its own Given.** For each case whose Then holds a
    number (a page size, a cap, a count after a filter), the Given seeds the data that
    yields that number, past the bound when there is one, and no case relies on two sets of
    data. *Evidence*: per case, the arithmetic from Given to Then in one line. *On fail*:
    rewrite the Given or split the case; a Then the tests agent must complete by guessing
    is how it writes a test no implementation can pass.

14. **Shared state is sequenced.** Any two tickets that change the same shared artifact
    (schema and migrations, lockfile, generated file, configuration) are chained by *blocked
    by*. *Evidence*: the pairs, and the edge that orders each. *On fail*: add the edge.
15. **Shared rules are set once and consistent.** For each rule several tickets rely on (the
    identity or key of a record, a naming rule, an interface), the first ticket that creates
    it states it exactly, and no later ticket's case contradicts it. *Evidence*: per rule, the
    ticket that sets it and the later cases checked against it. *On fail*: correct the first
    ticket, or add the missing ticket, before release.
16. **Prerequisites exist.** Every package, file, record or decision a ticket names exists on
    the branch work starts from, or is created by a ticket it is blocked by. *Evidence*: per
    name, where it is (branch, or ticket number). *On fail*: merge the prerequisite first.

## Release check — mason (run by `to-mason`)

Run after gate A, before any ready label is added.

1. **Feature-test check is present or waived.** On a project that uses the feature-test
   check, the feature has a feature-test Ticket, blocked by every other ticket, whose body
   holds the spec's acceptance scenarios verbatim with their ids (the ones the spec leaves
   out are named with their reason), or an explicit opt-out decided with the user.
   *Evidence*: the scenarios in the spec side by side with the feature-test Ticket body, or
   the recorded skip. *On fail*: add the ticket or get the opt-out decision; `n/a` only when
   the project does not use the check.
2. **The feature-test Ticket carries no documentation update.** Its agent may write only
   tests and the manifest, so a `DU*` there could never be satisfied. *Evidence*: the
   feature-test Ticket body has no Documentation update section. *On fail*: remove it; the
   scenarios are documented by the tests themselves. `n/a` when there is no feature-test
   Ticket.
3. **Mason contract.** The contract's checklist passes (labels, priorities, sub-issues,
   blockers). *Evidence*: the table of `to-mason` Step 2.
4. **The base branch is ready.** Everything the tickets rely on is merged on the branch the
   feature will be cut from, and nothing is merged on it after the feature opens that the
   feature must see (the feature branch is cut once). *Evidence*: the branch, and the
   prerequisites of gate A item 16 found on it. *On fail*: merge first, then release.
5. **The system's settings fit the plan.** The project's mason configuration (parallelism,
   install step, test command) matches what the plan assumes: ticket parallelism is 1 unless
   tickets never touch the same shared files; dependencies are installed before the checks
   run. *Evidence*: the settings read from `mason.config.yaml`. *On fail*: tell the user, who
   decides.

## Gate B — Ticket (each pull request)

1. **Every "Done when" box is met.** Each line is matched to the diff or a test that
   proves it. *Evidence*: line → test or file. *On fail*: send back with the unmet line.
2. **Each outcome has a test that would fail without the change.** A test that passes on
   the starting commit proves nothing. *Evidence*: the test, and why it fails before. The
   tests implement the cases of the ticket's Tests section; a test changed to pass is a
   `fail`.
3. **Tests sit at the agreed seams** and check behaviour, not implementation details.
4. **Nothing in "Out of scope" was touched**, and the diff holds no change the ticket
   does not call for. *On fail*: ask to split the extra change out.
5. **The documentation update is written** as drafted, when the ticket carries one.
6. **The project's own checks pass** — and were not weakened (no skipped test, loosened
   assertion, or removed check to get green).
7. **Cross-cutting items in the ticket are done** (migration reversible, permission
   enforced, limit applied, dependency justified), when it lists any.
8. **No guess was made.** Where the ticket was unclear or contradicted the code, the work
   stopped and said so instead of picking an interpretation. A silent choice is a `fail`.

## Gate C — Feature (final pull request)

1. **Traceability.** Every row of the review sheet's matrix points at a merged ticket and a
   test that now exists in the cumulative diff. A rule or scenario with no test is a `fail`.
2. **Scenarios hold together.** Each acceptance scenario `S*`, played end to end at its
   seam on the feature branch, gives the expected result — not only inside its own
   ticket. *Evidence*: the command or test run and its output.
3. **Tickets that did not land are accounted for.** A feature can land without some of its
   tickets: list which are missing and which rule or scenario each leaves uncovered.
4. **No scope creep** across the whole diff against the spec's Out of scope.
5. **Documentation updates** are all written, and the index or entry each names exists.
6. **Cross-feature regression.** The project's full check suite passes on the feature
   branch, not only the per-ticket runs.
7. **The feature body still describes what was built.** If the work diverged, say where.
8. **The code holds no defect.** Reading the cumulative diff, and running what looks
   doubtful, no behaviour it adds or changes is wrong. *Evidence*: per defect, the input,
   the result and the expected one. *On fail*: fix it, with a test.
