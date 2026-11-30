# frame architecture

For whoever changes a skill of this plugin. No skill loads this file.

## Layers

| Layer    | Skills                           | Deals with                                                                                                        |
| -------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Thinking | `grill`, `to-spec`, `to-tickets` | The need and how to slice it. Publishes with the tool at hand.                                                    |
| Building | `implement`                      | Code and git: tickets in, verified branch out. Pushes nothing, writes to no tracker.                              |
| Tooling  | `ship` (GitHub)                  | Issues, trusted authors, sub-issues, statuses, comments, pull request, CI, resume, run report, telemetry markers. |
| Tooling  | `to-mason` (mason on GitHub)     | Labels and release to mason, under [its contract](feature-planning/contracts/mason.md).                           |

`explore` stands apart from these layers.

## Rules

1. **Dependencies go one way.** A tooling skill follows the files of the thinking and
   building skills, never the reverse. Those do not name `ship`:
   [CONVENTIONS.md](feature-planning/CONVENTIONS.md) says when its command comes.
2. **A tool is the business of the tooling layer.** Thinking and building skills hold no
   `gh` command (`scripts/check.mjs` fails otherwise). They state the intent: "create each as
   a child of the feature", "reference the ticket".
3. **Building announces, tooling records.** `implement` states its events (ticket started,
   ticket merged, criterion verified, ticket blocked); the skill that runs it turns them into
   updates.
4. **Trust is stated in the neutral layer, defined in the tooling one.** Only the project's
   own people specify; the tooling skill says how its system identifies them.
5. **Another tracker or code host gets its own tooling skill** above the same skills. There
   is no adapter layer.
6. **Text loaded during a run is paid at every request.** Move a rule rather than copy it,
   and add a file or a level of reference only when it removes more than it costs.
