# Squeak contributor instructions

## Routing

| Task | Go To |
| --- | --- |
| Build, install and signing | [README.md](README.md) |
| Resume a program | [docs/programs/README.md](docs/programs/README.md) |
| App, battery monitoring and settings | `Sources/Squeak` |
| HID++ devices and diagnostics | `Sources/HIDPPKit`, `Sources/squeakprobe` |
| Repository checks | `.githooks/pre-commit`, `.github/workflows/agent-instructions.yml` |

The pre-commit hook and CI check the root instruction files and routing. The check requires Node.js 22 or newer.

## Code comments

Comments are rare. Comment only logic that departs from standard practice or rests on a niche
product, platform or API reason, and give that reason in one or two lines, with an upstream bug or
vendor link when one exists. A doc comment (XMLDoc, JSDoc, docstring) is one summary line, never a
paragraph, remarks or parameter blocks. No narration, section banners, Arrange, Act and Assert
markers, commented-out code, TODOs or history such as ticket numbers. Comments a tool reads, such as
version trailers, pragmas and generated markers, are exempt. A suppression carries its one-line
reason. A change brings comments on the lines it edits up to this bar or removes them, and leaves
the rest alone.

## Programs, docs and scratch

- Docs describe the system as it is today. Update them in the same commit as the behaviour they describe,
  with each reason or gotcha next to the behaviour it explains. Delete superseded text, git history is the
  archive. Never name a doc by date.
- Long-running program state lives in the owner's program store. Read it with gauge:program_get,
  using the old tracker basename as its id when resuming. Follow the program guide. Never commit
  program state under docs/programs/.
- Specs, plans, subagent ledgers and brainstorm output under `docs/superpowers/` and `.superpowers/` are
  local scratch. They are never committed, and no tracked file names a file inside them, whatever a skill
  says. `Scripts/check-scratch.sh` enforces this.
- A branch is not done until the docs describe its behaviour and every ruling, reason or gotcha from its
  plan that still applies is in a doc or in the program's decisions in force.
- A merge that reports a modify/delete conflict on a scratch file: copy the file aside, `git rm --cached`
  it, then put the copy back.

## Issues and discovered work

The backlog is GitHub Issues, never a checked-in file.

```bash
Scripts/ledger.sh search <term>   # prior art, open and closed
Scripts/ledger.sh status          # open count from the local mirror
gh issue create --label kind/backlog --label confidence/lead --title "..." --body "..."
```

- Search with `Scripts/ledger.sh search` before filing. It greps a local mirror of every issue, so it
  finds identifiers that GitHub's tokenized search misses. A closed hit usually means the item was
  already investigated, with the reason on record.
- Work you notice but do not do becomes an issue before you carry on. Do not widen the change in
  progress to absorb it.
- Use `kind/backlog`, or `kind/roadmap` for anything that needs a design spec. Every backlog item
  carries one `confidence/*` label: `verified` (checked against the code), `lead` (not yet checked) or
  `authored` (written deliberately with the context). No workflow enforces it, so apply it when
  filing. Priority is a `priority/*` label, `medium` by default.
- Close resolved work with `Closes #N` in the resolving commit. A declined item gets
  `confidence/refuted` and a written reason, then closes as not planned. Never delete an issue.
- `Scripts/sync-labels.sh` owns the label set. Edit it and re-run it instead of changing labels by
  hand.
