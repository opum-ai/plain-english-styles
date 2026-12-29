# Opum Tasks and Opum Context

The skill files the question in Opum Tasks and, when the decision is
architecturally significant, records it as an ADR in Opum Context.

```mermaid
sequenceDiagram
    participant S as Session
    participant Q as Opum Tasks
    participant O as Operator
    participant L as Opum Context
    S->>Q: search: already decided?
    Q-->>S: no
    S->>Q: question ask (or decision, proposed)
    S->>S: keep working
    O->>Q: answer A, B or C text
    Q-->>S: answered
    S->>Q: record verbatim (decision only)
    S->>L: ADR, when significant
```

## Which command: the project's folder decides

Look at the project's folders before the first command, once for the tracker and
once for the docs.

| Project folder | Commands |
|---|---|
| `.opum/tasks/`, `.opum/context/` | `opum-tasks`, `opum-context` |
| both a 1.0 folder and its old one | The 1.0 folder wins: `opum-tasks`, `opum-context`. They read but **write nothing** until the old folder is renamed or removed. Ask the question in your message, say it is not filed, and leave the folder to the user |
| only `.quest/`, `.lore/` (the layout before 1.0) | `quest`, `lore` (the same tools' old names) if installed. Otherwise `opum-tasks`, `opum-context` **for reading only** (search and query): 1.0 refuses to write there. Ask the question in your message, say it is not filed, and name `opum-tasks migrate` or `opum-context migrate` |
| neither | Ask the question in your message and say the project has no tracker, so it is not recorded. `opum-tasks init` starts one (`opum-context init` starts a docs bundle) |

If `quest question ask` or another write is refused (exit 6, naming `migrate`), the
1.0 commands are installed under the old name. The question is **not filed**: show
it to the person in your message, and leave migrating to them.

If the command the row calls for is not installed, say which one, and that
`opum add tasks` or `opum add context` installs it. Still ask the question.

The commands below are written as `opum-tasks` and `opum-context`; run whichever
the table chose. The flags are the same.

## Before asking

- `opum-tasks search "<topic>" --all --json` and `opum-context query "<topic>"`.
  If a decision or ADR already answers the question, cite it and act; do not ask.
  This is the styles' "never ask for a decision you can make yourself", extended
  to a decision someone already made.
- Name the records the question rests on, by id, in the question's context.

## Filing the question

Detect the question record **by presence, never by version**:
`opum-tasks help question` exits 0.

- **When it exists:**
  `opum-tasks question ask --title … --context … --option "A=<label>:<description>" --option "B=<label>:<description>" --recommend A`.
  The `context` holds the trade-offs and the diagram's Mermaid source, so it
  renders wherever the record is shown as Markdown. C is **not** an `--option`;
  it is the `--text` route that `opum-tasks question answer` already has.
- **Until then:** `opum-tasks decision create "<question>" --status proposed`.
  The context holds the options, the recommendation, the trade-offs and the
  diagram. The skill does not wait on it: a non-urgent question is filed and work
  goes on.

Every write carries `--actor … --actor-kind delegated-agent --accountable-human …`.

## Recording the answer

- Record the operator's words **verbatim**: A, B, or the C text.
- With the question record, an agent asks and reads questions (`question ask`,
  `question list`, `question view`); answering one
  (`opum-tasks question answer <id>`) is for a person, and an agent never runs it
  with `--actor-kind human`.
- When the person answers in the chat, give them the exact command to run
  themselves, with the id and their words filled in:
  `opum-tasks question answer <id> --choice <A|B> --actor <their id> --actor-kind human`,
  or `--text "<their words>"` in place of `--choice` for their own answer (`quest`
  in a project from before 1.0).
- Until there is a question record, edit the decision to `accepted` and write
  the outcome as "A" or "B" with the
  verbatim text, or the C text verbatim.
- A task blocked on the question names it, or links the decision id.

## When the answer is architecturally significant

Write an ADR: `opum-context new adr "<decision>"`, or `--out` where the
repository's ADRs are unnumbered. Use the MADR sections:

- context and problem;
- considered options, A and B, with C as the operator's own text when chosen;
- the decision outcome ("Chosen option: A, because …");
- the consequences.

The diagram goes in the ADR as Mermaid, where GitHub renders it. The ADR names
the decision id, and the decision names the ADR back. `opum-context check`
exiting 0 is done.
