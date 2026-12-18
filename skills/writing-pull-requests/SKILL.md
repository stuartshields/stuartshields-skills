---
name: writing-pull-requests
description: Use when writing or rewriting a pull request description, PR title, or MR description. Triggers on "write the PR", "PR description", "raise a PR", "open a PR", "describe this branch", "summarise this change for review", "what should the PR say", and on being asked to improve a thin or stale PR body. Also use when asked how to word a commit message for a branch that will become a PR.
hooks:
  PreToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: command
          command: "sh -c 'g=$HOME/.claude/skills/writing-pull-requests/scripts/prose-tells-guard.sh; [ -x \"$g\" ] && exec \"$g\"; exit 0'"
---

<!-- Last updated: 2026-12-18T12:39+10:00 -->

# Writing pull requests

Produces two things, in this order: a title, a body.

The reader is a reviewer who knows the codebase, has the Files tab open, and
reads several of these a day. They came for two things the diff cannot give
them: the intent, and the evidence it works. Everything else in the body delays
those.

The prose rules in `references/prose.md` apply to the title and the body. Read
the body against its word list before handing it over.

**Write in plain English, and keep it short.** Write it the way you would
explain the change to a colleague at their desk. Pick the everyday word over
the technical one, and the short sentence over the long one. Cut any sentence
that repeats a fact or adds none.

**Name code by what it does, never by its file.** Write "the retry check in the
webhook dispatcher", not `src/Queue/Dispatcher.php:88`. The Files tab already
lists every path. A path says where something is but not what it does, so the
reader still has to open the file to learn why it matters. This holds in every
section, including the title. Name a function or class only
where the reviewer needs that name to find the code.

## Output contract

**"Write the PR", "raise a PR" and "open a PR" all mean open it.** Check step 1's `PUSHABLE` verdict first. On `PUSHABLE: NO`, say why in one line and stop, because the missing remote or the failed auth is what the user fixes first. Otherwise run `gh pr create --title "<title>" --body-file <file>`, or `gh pr edit` where step 1 found a PR already open, and reply with the URL. Both take `--attach './shot.png#Alt text'` for each image the body references as `![alt](./shot.png)`: gh uploads it and rewrites the reference, resolving the path from the body file's directory.

**Ask before opening where the body needs a reason only the user can give.** That is a Why the diff, the commits and the conversation do not hold, or step 4's reason for shipping several concerns as one. Ask before running `gh pr create` or `gh pr edit`, and open it once they answer. A PR opened without the reason reaches reviewers with the gap already in it.

**Write a file instead of opening only when the user asks for the text alone.** "Don't open it", "just the text" and "write it as text" ask for that, and so does a question like "what should the PR say". Write to `/tmp/pr-<repo>-<branch>.md`, with any `/` in the branch name replaced by `-`. Outside the repo, the file cannot be committed, and the user reads it there before pasting it into GitHub. The first line is `Title: <title>`, then a blank line, then the body as raw CommonMark. Reply with the path, and run no `gh` command. On `PUSHABLE: NO`, add one line saying the branch cannot be pushed yet.

Opening a PR is not permission to commit or push. Where the working tree or local commits hold changes the remote lacks, ask before committing or pushing them: the body describes a diff the PR would not yet show.

**The title and body describe the code change and nothing else.** Leave out any line crediting an AI tool or assistant, including an attribution line or `Co-Authored-By` trailer the harness supplies, and anything about how the text was written. The same holds for a commit message.

**On a revision, show only the sections that changed.** Reprinting a body the reader has already been through in order to alter two lines buries the two lines. A behaviour a new commit adds gets its own entry, not a clause on the end of an existing one.

That limits the reply, not the review. Run step 5 over the whole title and body, not only the new commits: a gap an earlier revision left is still in front of the reviewer. A section that fails step 5 counts as changed.

- **Text only:** rewrite the file in full, because the user pastes the whole body. Reply with the path and the names of the sections that changed.
- **`gh pr edit`:** GitHub replaces the whole body, so start from the live one (`gh pr view --json body`). Rewrite only the sections the change touches or step 5 fails, and keep what a human wrote that the diff still supports. Pass the result with `--body-file`, and a new title with `--title` where the old one fails step 2 or step 4. Then reply with the URL and each changed section in its own fenced block.

**Write it once, in the shape below.** Gather the context and read the diff first, then write the title and the body in that order. Do not draft loosely and reshape it into the contract afterwards: a reshaped draft keeps the first draft's structure and quietly loses the parts the contract asks for.

## 1. Gather the context

```sh
scripts/pr-context.sh [base-branch]
```

One call returns:

- the push verdict
- the base branch, the diff stat and a size verdict
- the PR template and its required sections
- the repo's commit convention
- any issue reference, and existing PR state

It refuses rather than guessing when HEAD is the base branch itself.

Then read the diff. The script deliberately does not: a description written from a stat line describes the change you assumed.

```sh
git diff <base>...HEAD
```

Three dots compares against the merge base, which is what the PR will show. Two dots reports unrelated commits from the base as part of your change.

Where the diff is too large to read in full, say so in your reply, and read the files carrying logic rather than the generated or vendored ones.

`references/detection.md` has the individual commands, for when the script cannot run or its answer needs checking.

## 2. Title

Imperative, present tense, no trailing period. "Delete the FizzBuzz RPC and replace it with the new system", not "Deleting the FizzBuzz RPC and replacing it".

A template's own title rule outranks this section. Read the HTML comment at the top of the template file before writing a title. A required issue-key prefix, a banned word, or a length limit lives there. A deploy or release script may reject a title that breaks one.

Add a Conventional Commits prefix only where step 1 found the repo already uses one.

A title passes when a reader who knows the codebase but not this branch could
guess which files it touches. `references/anatomy.md` holds Google's rejected
examples, each true and none specific.

A commit message stays a label. A commit that grows into three paragraphs is a PR body in the wrong file.

## 3. Body

**Where the repo has a template, it is the body. Start there, not here.** Step 1 prints it under `=== TEMPLATE ===`.

Open the file and read it. The script prints its headings, and the headings are the least of it. The instruction for each section sits in an HTML comment beneath it, and that is where a team states what it wants and what will reject the PR.

Its sections replace the ones below, in its order, under its headings, including any rule it states about the title. Fill every one. Where a section does not apply, say why in one bullet rather than deleting the heading: a missing heading reads as an oversight, an answered one reads as a decision. One exception: a section only a human can supply, such as a recording on a device, a demo link, or a screenshot of something you cannot render. Leave the heading with nothing beneath it. Screenshots you can render are not that exception: capture them from the base branch and this one, at the same state and width, and attach them with `--attach`. Prose explaining why you attached no screenshot is addressed to the person who has to attach it, and it occupies the space the screenshot goes in.

The sections below are the fallback for a repo with no template. They are also the standard for what the content under a template's headings has to do, whatever those headings are called. Write bullets under a template's headings too.

**Every section is bullets, one fact per bullet, each a single sentence.** A bullet that needs a second sentence is carrying two facts: split it, or cut one. A change that spans several files is still one fact: give it one bullet, not one per file. A small change often needs one or two bullets per section. Each fact appears once, in the section where the reviewer needs it. The file list is on the Files tab, so it is not repeated.

With no template, the body is:

```markdown
Fixes #123

## What changed
- **Area:** what is different for the site's users or the code's callers.

## Why
- The problem this solves.

## How to verify
- `the command` → what it returned.

## After merging
- The step to run, and on which environment.
```

What changed and How to verify are always there. On a trivial change Why shrinks to one bullet but stays, because step 5 checks that every concern has a reason. After merging appears only when there is a step to run. `references/anatomy.md` carries the source quotes behind each section.

**Issue line.** The first line, above the headings, and only where there is an issue. A closing keyword only where merging finishes the issue. Otherwise reference it plainly (`Refs #123`), so merging does not close work still open.

**What changed.** What is different for the site's users or the code's callers, not a file listing. A reviewer has the file list on the Files tab and cannot get the intent anywhere else. Give each area a bold label when there are several.

**Why.** One bullet per concern, giving the problem it solves. Give the standing reason, not the route you took to it. The why is "post metadata belongs to the template that frames it". The chronology is "we narrowed the scope after the first pass", which is invisible in the diff and useless to a reviewer. Give any shortcoming a bullet of its own: it gets a faster review than leaving a reviewer to find the gap. Summarise what a linked document decided rather than linking it alone, because access restrictions and retention policies outlive the link.

Where a reason is in neither the diff, the commits nor the conversation, ask the user for it. Only the author knows a decision the code does not show, so do not invent one, and do not leave the concern without one.

**How to verify.** One bullet per check: the command, then what it returned. Add a bullet for what a reviewer should run. "Tests pass" is a claim; `47 passed, 0 failed` is evidence. A command listed without its output is a claim too.

Cover what What changed describes. Each behaviour there gets a check you ran, or a bullet naming it as unchecked. A claim scoped wider than what ran is false, however many results follow it: "each hook was tested" when one was not.

Each result sits beside the command that produced it. Where reproducing one needs setup a reviewer would rebuild by hand, commit the check with the change or give the full command.

Every piece of that evidence has to be reproducible from the branch. A gate failing on an untracked local file, or a figure from a script you did not commit, is not part of the change. A reviewer cannot run it, so it reads as noise and invites a question you then have to answer. Cite the result, or leave it out.

**Status is a checkbox, not a sentence.** Where the template carries a pre-review checklist, an unticked box already says the step is outstanding. Saying it again in prose ("steps 1 to 6 have not been run in a browser", "no screenshots attached") addresses the author rather than the reviewer. It is the first thing a reader skips. Leave the box unticked and write nothing. Only where there is no checklist does an untested area need a bullet of its own.

**After merging.** Only where something has to happen once the PR merges: a command or migration to run, a setting to change, a cache to clear. Name the environment in each bullet. A step left only in a commit message or the conversation is missed by whoever deploys it.

The body records the change, not the drafting. Drop what you tried first, how
many runs the tests took, what an earlier version of the branch did, and what a
rebase removed. None of it is in the diff, so none of it is reviewable.

Banned openers, in the title and the body: "This PR", "This change", "Small",
"Quick", "Just", "As discussed", "It is worth noting", and any apology for the
size. Start at the verb.

`references/examples.md` has a before and after at three sizes. Take the shape
and none of the figures.

## 4. Size check

Step 1's script prints the verdict against Google's thresholds: 100 lines is comfortable, 1000 is too large, and spread counts separately, so 200 lines across 50 files is also too large.

Two exceptions, both surfaced by the script: a whole-file deletion counts as roughly one line of review, and a trusted refactoring tool's output is verified rather than read.

Over the threshold with neither exception applying, state the line count and propose a split by concern. Do not compensate with a longer description.

Lines are not the only measure. Google defines a small change by focus, not by line count, and `references/anatomy.md` has the quote. List the independent concerns in the diff: changes that could merge or revert apart. More than one means proposing a split, whatever the line count. Where the user keeps them together, each concern gets its own bullet in What changed, its own reason and its own check, and the title names each.

The split proposal goes to the user in the reply, never into the body. The body describes the change as the user chose to ship it.

Where the user keeps an over-threshold or multi-concern change together, Why gets one bullet with their reason for shipping it as one. Ask them for it: like any decision the code does not show, only the author knows it.

## 5. Self-review before handing it over

1. **Does every claim in the body match the diff?** A described behaviour that is not in the change costs a reviewer the most time.
2. **Does every verification claim match a command you ran?** Read each "every", "each" and "all" in How to verify against the commands, and name what did not run.
3. **Does every concern have its own reason and its own check?** A reason you could not find is a question for the user, not a gap.
4. **Is there anything in the diff the body does not mention?** A stray debugging line, a version bump, a reformatted file.
5. **Where the PR was already open, is everything a human wrote and the diff
   still supports still there?** Say what you removed and why.
6. **Does any line name a file path?** Replace it with what the code does.
7. **Is every section bullets, each bullet one fact in one sentence?** Split
   or cut any that run longer.
8. **Could any bullet be shorter or go?** Read each one and cut what a
   reviewer would skip.

Report what you checked and what you found.
