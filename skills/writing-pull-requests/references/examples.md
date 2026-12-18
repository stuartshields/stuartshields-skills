<!-- Last updated: 2026-12-18T10:46+10:00 -->

# Worked examples

Three constructed descriptions, at three sizes, each paired with the weak version it replaces.

## Read these for shape, never for content

**Every repository, file path, line number, test count, timing, issue number and event count below is invented.** None of it was observed. These show where each section of a description sits and what a filled-in bullet reads like.

Take the structure. Take none of the figures.

A figure that cannot be traced to a command you ran or a file you read does not go in. `SKILL.md` step 5 checks every claim in the body against the diff, and a number imported from this file is what that check is looking for.

## Small: a one-file fix

**Before**

```markdown
Fix bug
```

Google names this one: "'Fix bug' is an inadequate CL description. What bug? What did you do to fix it?" It is true and it is useless.

**After**

Title: `Trim excerpts on word boundaries before applying the length cap`

```markdown
Fixes #1841

## What changed
- Excerpts are trimmed to whole words before the length cap, so archive listings keep each excerpt's last word.

## Why
- The length cap cut the string mid-word, and the word trim then dropped the fragment.

## How to verify
- `composer test -- --filter ExcerptTest` → 12 passed, 0 failed.
- `/blog/` checked by hand → all 10 excerpts end on a full word.
- For the reviewer: try a post whose excerpt is a single long word, which the tests do not cover.
```

The invented parts are the test counts, the excerpt count and the issue number. The shape around them is the point. One file changed, so there is no Start at bullet: the Files tab already routes the reviewer.

The title goes in GitHub's title field. In a text-only file, it takes its own `Title:` line.

## Medium: a feature with a trade-off

**Before**

```markdown
Add retries to webhooks. Should stop us losing events during deploys.
```

It says what without saying how, and "should stop" is a hope with no check behind it.

**After**

Title: `Retry failed webhook deliveries with exponential backoff`

```markdown
Refs #1877

## What changed
- **Start at** the retry decision in the dispatcher.
- **Retries:** 5xx responses and connection timeouts retry after 2s, 8s, then 32s.
- **Dead letters:** an event that fails all three retries moves to the dead-letter table.
- **Skip** the test snapshots, which are regenerated.

## Why
- Any non-2xx was terminal, so events sent while an endpoint returned 503 during a deploy were discarded.
- 4xx responses are not retried, because a 422 will not become valid on a retry.
- Shortcoming: a Redis restart mid-backoff loses pending retries, because retry state lives in Redis.
- Making retry state durable needs a schema change, tracked in #1902.

## How to verify
- `composer test -- --group queue` → 38 passed, 0 failed.
- `wp queue:dispatch --dry-run` against a staging endpoint returning 503 → retries at 2s, 8s and 32s, then a dead-letter row.
- Not checked: retries after a connection timeout.
- For the reviewer: point a webhook at an endpoint that never answers, and expect three retries then a dead-letter row.
```

The shortcoming bullet is the one most descriptions omit. Google asks for it plainly: "If there are any shortcomings to the approach, they should be mentioned." Stating one gets a faster review than leaving a reviewer to find it.

Note `Refs #1877`, not `Fixes #1877`. In this invented scenario the issue covers durable retry state too, so merging would not finish it.

## Large: over the size threshold

**Before**

```markdown
Big refactor, sorry this one's a monster. Moving code from A to B mostly.
Should be fine, tests pass.
```

Three faults. "Moving code from A to B." is on Google's list of similarly bad descriptions. The apology is atmosphere that costs the reader a line and tells them nothing. "Tests pass" is a claim with no output.

**After**

Title: `Split Order into OrderTotals, OrderTaxes, OrderShipping and OrderPersistence`

```markdown
## What changed
- **Start at** OrderTotals, the only class whose logic changed.
- **OrderTotals:** computes totals from the line items passed in, rather than loading them from the database.
- **Moved unchanged:** the methods of OrderTaxes, OrderShipping and OrderPersistence.
- **New:** an interface for each class, so checkout tests can use in-memory doubles.
- **Skip** the unit tests for the new interfaces.

## Why
- Totals and saving sat in one class, so every checkout test needed a seeded database.
- Ships as one PR because all four classes are built by the Order constructor, so a partial split leaves checkout broken between merges.
- Shortcoming: OrderTaxes still reads the global tax config instead of taking it as a constructor argument.
- Passing the config in touches the admin screens, so it waits for its own PR.

## How to verify
- `composer test` → 412 passed, 0 failed, the same 412 as on the base.
- `composer test -- --group checkout` → 41s, down from 4m 06s.
- `git diff -M --stat` → the three moved classes show as renames.
- For the reviewer: save an order in the admin, since the tests now reach saving only through a double.
```

The 1,000-line figure is Google's and real. Every other number here is invented, and they are internally consistent only because a worked example that contradicts itself teaches the wrong lesson.

The body carries no size warning. At 1,840 lines across 34 files the change is over Google's 1,000-line limit, so the reply to the user states the count and proposes four PRs, one per class. In this invented scenario the user keeps it as one and gives the reason, which goes under Why. That is step 4 of the skill: the split proposal goes to the user, and the body describes the change as the user chose to ship it.

The Start at and Skip bullets do the routing. A 34-file diff where 30 files are verbatim moves is reviewable once someone knows which four are not.

## The shapes to reuse

This table is the part to carry into real work. Nothing above it is.

| Line | Purpose |
|---|---|
| Imperative title | What a reader sees in the merge log |
| Issue line | Closes the issue only where merging finishes it |
| `## What changed`, one bullet per area | The intent the diff cannot show |
| `**Start at**` / `**Skip**` bullets | The routing that saves the most time |
| `## Why`, one bullet per concern | The problem the change solves |
| `Shortcoming:` bullet | What a reviewer would otherwise have to find |
| `## How to verify`, `command → result` | Evidence, not a claim |
| `Not checked:` bullet | A behaviour no check covered |
| `For the reviewer:` bullet | A check worth running that you did not |
| Split proposal, in the reply | Where the diff is over threshold |
| Why bullet for shipping as one | Where the user keeps it together anyway |

## Sources

Quotes verified against the live page on 2026-08-30.

- [Google, Writing good CL descriptions](https://google.github.io/eng-practices/review/developer/cl-descriptions.html)
- [Google, Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html), for the 1,000-line figure
