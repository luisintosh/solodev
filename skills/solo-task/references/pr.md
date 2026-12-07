# PR and finish

**Draft PR (step 7).** A draft pull or merge request against the `- base` branch. The spec stays outside the repo, so
the body carries what a reviewer, human or agent, needs from it, and nothing the diff, the ticket or the QA comment
already holds. Use these sections in this order and drop an empty one, except `## Follow-ups`:

```markdown
Closes #2510. Lets staff record payments that don't match a customer yet.

## What changed

- Payments can be saved without a customer; the database rule now allows it.
- The payments list gets an "Unidentified" filter.

<details>
<summary>Scenarios: 2 (1 tested, 1 QA)</summary>

| id  | Then                               | proof                          |
| --- | ---------------------------------- | ------------------------------ |
| @S1 | the payment saves with no customer | test/payments/unlinked.test.ts |
| @S2 | the filter shows only unidentified | QA                             |

</details>

## Where to look

- `db/migrations/0042_payment_customer_nullable.sql`: changes a constraint on a live table
- `src/payments/list.ts:filterUnidentified`: new query path

## Not in this PR

- Refunds on this screen

## Follow-ups

Filled at finish.

---

Spec approved 2026-10-14 · [agreed decisions](https://github.com/acme/app/issues/2510#issuecomment-1)
```

- First line: the forge's or tracker's closing reference for a ticket run (`Closes #<n>`, `Closes PROJ-12`), then what
  the feature does in one sentence.
- What changed: two to four bullets on behavior and why, never a file-by-file restatement of the diff.
- Scenarios: keep the blank lines around the table so it renders.
- Where to look: one to three `file:symbol` entry points, each with what makes it risky.
- Not in this PR: the spec's out-of-scope items, so nobody flags them as missing.
- Footer: the approval date from `progress.md`, and a link to the gate's ticket comment: the URL logged in
  `progress.md`, else the ticket comment whose first line starts with `👨‍💻📝`. No comment → the date alone.
- Leave out prose paragraphs, command output, your reasoning, dropped findings and emojis.

**Finish (step 9).**

1. Read the plan's `### Setup` and the `## Configuration` section of each README the diff touched. Anything beyond
   `None.` goes under `## Setup required`, placed just before `## Follow-ups`, naming where it came from. Nothing → no
   section.
2. **Follow-ups.** The candidates: each `deferred` row with no `- ticket` line in `progress.md`, each open `Pre-existing:` or `Tech debt:` minor, and each
   `waived` QA scenario. Show them on one follow-up card, per item what's left, why it isn't done here, and a proposed
   call: **fix now** when a reviewer of this PR would ask for it before merging, **ticket** for work worth doing later,
   **drop** for what isn't. Under each ticket, its draft: a title and a body someone can pick up with only the ticket
   (what's wrong, where as `file:symbol`, why it matters, a suggested fix, this PR's link), with no finding or scenario
   id, since its readers never saw `review.md`. The card ends on the replies it takes: `go` takes it as shown, or the
   user edits calls or drafts. Nothing is filed before that reply. No candidates → no card. A waived scenario takes
   ticket or drop only, and its verdict stays `waived`.
3. Act on the reply, then write each row's status into `review.md`:
   - **fix now**: the rows go back to `open` for one more fix round and its re-review, as solo-review's swarm.md says,
     even with the budget spent; what's still open after it comes back to this card.
   - **ticket**: file each draft as the card showed it, with the tracker on the `- tools:` line, under the epic when the
     run's ticket belongs to one; the row becomes `deferred`, and you log `- ticket <url> · <id>`. No tracker → the
     draft stays on the finish card, ready to paste, and you log `- ticket unfiled · <id>`.
   - **drop**: the row becomes `dropped`, and it goes in no ticket or PR line.
4. Replace `Filled at finish.` under `## Follow-ups` with one plain line per ticket: what's left and its link, or its
   title when it couldn't be filed. Write `None.` when there are none. This is where the merger sees what's left. Link
   the QA comment from the `QA` rows of the scenarios table. Replace sections in place when editing the body; never
   add a second one. Then run `solodev check <slug> --for done` and mark the PR ready for review.
5. The finish card: the walkthrough ([walkthrough.md](walkthrough.md)) first, saved in `progress.md`. Below it the PR
   link, the QA comment link if any, scenarios passing, review rounds and attempts used, the setup lines, and the
   tickets filed, with links, plus any draft left to paste.
6. Handoff, for a ticket that belongs to a roadmap epic: take the first feature in the epic's list that is still open
   and isn't this one. If the tickets it's blocked by are all closed, say it's ready; otherwise say this PR has to merge
   first. Print the line to run next: `/solo-task <ticket>`.
