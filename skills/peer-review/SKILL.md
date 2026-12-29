---
name: peer-review
description: >-
  A way of reviewing a pull request in any repository. Use for every PR review request,
  whatever the wording or repo, such as a PR link or number, "review this PR",
  "look at #123", "re-review", "check this teammate's PR", "is this ready to merge",
  stacked PRs, or a branch to review before a PR exists. Covers what to read, the angles
  to check, how to write findings, and how to post inline comments once asked.
---

# Peer review

Goal: tell the user whether the PR solves a real problem the right way, then hand them
review comments they can vet and post under their own name.

The commands below use `git` and the GitHub CLI `gh`; on another host, use its equivalent
(for example `glab` for GitLab merge requests).

## 1. Load the style rules

- Load the `coding` skill first if it is installed, and keep its review checklist open for
  step 5. If it is not installed, use this checklist. Simple means low complexity and easy
  to read, not fewer lines.
  1. Could this be done with fewer moving parts or special cases?
  2. Can I follow it top to bottom without jumping around or decoding a dense line?
  3. Does every name say what the value or method is?
  4. Is each comment explaining a *why* that the code can't? If not, delete or rename instead.
  5. Is anything public that doesn't need to be?
  6. Is there a workaround for something no longer supported?
  7. Did behavior change? If yes, is it intended and covered by a test?
- Everything written uses plain product terms first, then code detail, and no em or en
  dashes (use a colon, comma, parentheses or a new sentence).

## 2. Read the PR and its history

- `gh pr view N --json title,body,author,state,baseRefName,headRefName,headRefOid,files,commits,reviews,comments,statusCheckRollup`.
- Read the existing reviews and bot comments, and the linked ticket (including any "open
  before merge" list on it). Don't repeat what is already resolved; do check whether open
  items are still open at the PR head.
- **Stacked PRs:** check the state and base of each PR in the stack. Review only this
  PR's own commits. Run `git fetch origin <base>` first and diff against
  `origin/<base>...pr-N`: a stale local base pulls unrelated commits into the diff.
- **Merged PRs:** if `state` is `MERGED`, say so in the verdict and frame every comment
  as a follow-up for a next PR, not something needed before merge.
- Fetch the head locally (`git fetch origin pull/N/head:pr-N`) and read files at the
  head with `git show pr-N:path`, so line numbers match what the host shows.

## 3. Understand the problem before the code

- Read the repo's agent instruction files (such as AGENTS.md or CLAUDE.md) for flows,
  workers and invariants.
- State the problem in plain product terms, as numbered steps. Then ask: does it need
  solving, and is there a simpler way with what already exists (an existing endpoint,
  job or helper)? Say why the PR's way wins or doesn't.
- Find the real caller: the client repo, script or runbook that will use the change,
  and how it calls it (timeouts, retries, how it builds the request).
- Use any context the user points to (another session, a document, a ticket).
- **Incident fixes: check the incident before judging the PR.** When the PR fixes a
  ticket, use production data (error tracker, database state timeline, logs) to find where
  the failure actually was, then judge whether the PR fixes that point. A verdict built
  only on the ticket's description is a guess.

## 4. Trace beyond the diff

- Follow where the new data or behaviour goes: the workers, scheduled jobs and readers that
  consume it, and the paths it now skips or changes.
- When the PR adds a fallback or recovery path, trace the main path it backs up from
  writer to reader, and find which step failed. The fallback only makes sense once you
  know that.
- Check production config that changes the behaviour (deploy config, env flags,
  include/exclude patterns, thresholds). Defaults in code are not what prod runs.
- Grep for an existing helper that already does what new code does (the same API call,
  query or formula). Reuse beats a near copy.
- Look for existing bugs on or next to the changed lines that the PR makes easier to
  hit. Report those as "existing, made worse".
- Before claiming something is unused or could be private, check the stacked PRs too.
- When the PR adds a keyword or argument with a default, grep every existing caller and
  check whether leaving it out silently does the wrong thing. Prefer a required argument.

## 5. Review every angle

Go through each one, and only report the ones with a real finding:

- **Problem and approach:** does it make sense, is it the smallest complete fix.
- **Client and API contract:** request/response shape, duplicated fields, status codes,
  idempotency and whether retries are safe, how errors come back, whether the client
  can actually produce what the server expects.
- **User-visible latency / load time:** does it make the product faster or slower, and
  when (lead time, regions, cold paths).
- **Cost and safety:** what can a caller create, how much, for how long, and what
  cleans it up. Look for things that are never swept or capped.
- **Concurrency and limits:** deadlines on external calls (under the caller's timeout),
  database connections per request vs the pool, background tasks keeping trace context.
- **Observability:** are failure paths logged or traced, can someone tell afterwards
  what happened and who caused it. For a fallback or retry path: can we tell when it
  fires? Each time it fires, something else failed, so it should be logged.
- **Complexity:** the style checklist from step 1 (moving parts, top-to-bottom reading,
  names, comments that say why, needless exports, reuse). Also flag one question (for
  example "is this account on a trial?") answered in different ways within the PR.
- **Comments:** list every comment the diff adds or edits, tests included, and label
  each: *why* (keep), *restates the code or a helper's doc* (delete), *ticket number or
  change history* (delete), *explains a clever line* (rewrite the code instead). Report
  them grouped in one finding, not one finding per comment.
- **Language and framework idioms:** read the file's neighbours and the repo's lint
  config (`.rubocop.yml`, eslint, golangci, ruff) and flag code that doesn't fit them.
  Python/pytest examples: `getattr` for a two-way choice, a dict-or-`{}` return checked
  for truthiness as a boolean, keyword defaults on private one-caller functions, test
  cases generated in loops, mocking a call only to abort the flow.
- **Static analysis:** check the PR's CI results first. Run the repo's own linter, type
  checker or analyser yourself only for what CI doesn't cover, and report only problems
  the PR introduces. Lint configs and plugins can be code, so on an untrusted PR rely on
  CI instead of running them on your machine.
- **Tests:** tests that recompute the implementation (pass even when wrong), missing
  route or end-to-end checks for the main risk, tests left in the wrong package.
- **Deploy:** permissions, migration order, env vars the repo can't show.

Verify each finding against the code at the PR head before keeping it. A wrong
comment goes out under the user's name and costs a public correction, so for every
finding, and always before calling one blocking:

1. **Read what the code you rely on really does.** Open each helper the finding
   depends on and confirm what it returns; don't infer it from the name or the call
   site. (An `ignore_duplicate(err) is not None` check can read as "only duplicates
   return here" when the helper returns `None` for a duplicate and the error otherwise.)
2. **Check the code path is still live.** Before a finding depends on a branch, confirm
   it still runs in production and isn't deprecated (ask the user if the code can't tell
   you). A branch for a switched-off export format can seem to justify a validation that
   nothing needs any more.
3. **Check whether it is a documented decision.** Grep the repo's agent instruction
   files, `docs/adr/` and glossary for the behaviour. Something that looks like a
   leak or a missing exit may be deliberate (e.g. keeping a half-finished upload so the
   user doesn't have to send it again). If the docs and the PR disagree, ask which is
   intended.
4. **Name the concrete impact.** Say what the user or the system actually suffers,
   and whether it predates the PR.

Mark severity honestly: **blocking**, **non-blocking**, **nit**, **existing, made
worse**. Blocking means real harm this PR adds on a path that actually happens.
Pre-existing issues, harm that needs two rare events at once, and log or audit noise
are not blocking.

## 6. Write the review for the user (don't post)

1. **Verdict first**: worth doing or not, and what must change before merge.
2. **What it solves**: numbered steps in product terms, then what the fix covers.
3. **Does it make sense**: alternatives and design consequences.
4. **Angles**: short notes, only those with findings.
5. **Line comments**, GitHub style: `path:line`, severity, the comment, and a
   ```` ```suggestion ```` block when the replacement is exact (a fenced block in the
   repo's language, such as ```` ```go ````, for bigger rewrites).
6. **Not checked**: tests not run, permissions not verified, PRs not read. Before
   listing an item, check it if the available tools (error tracker, SQL or BI tool, log
   search, other repos) can settle it in a few calls. List only what truly needs access,
   time or a person.

Tone: the comments go out under the user's name. Write to the author as a colleague: lead
with a question or observation, give the reason, then the suggested change. Credit what is
good. No bare verdicts.

## 7. Post only when the user says so

Never post, approve or request changes on your own. When they say "post the inline
comments":

- Post **one review with event `COMMENT`** (never APPROVE or REQUEST_CHANGES unless they ask).
- Build the payload with a script, not inline shell quoting:

```python
import json
B = "```"
comments = [
    dict(path="dir/file.go", line=154, body="..."),
    dict(path="dir/file.go", start_line=154, line=156, body=f"...\n\n{B}suggestion\n...\n{B}"),
]
for c in comments:
    c["side"] = "RIGHT"
    if "start_line" in c:
        c["start_side"] = "RIGHT"
payload = dict(commit_id=HEAD_SHA, event="COMMENT", body=SUMMARY, comments=comments)
text = json.dumps(payload, ensure_ascii=False)
assert "\u2014" not in text and "\u2013" not in text  # no em or en dashes
open(OUT, "w", encoding="utf-8").write(text)
```

  Then: `gh api -X POST repos/OWNER/REPO/pulls/N/reviews --input OUT`.
- `commit_id` is the PR's `headRefOid`. Use lines on the RIGHT side at that head.
- A line outside the diff can't hold a comment: anchor it to the nearest changed line
  and name the real `path:line` in the text.
- An empty suggestion block deletes the line(s).
- The review body: thanks, a numbered list of what's needed before merge, deploy notes.
- **Verify** after posting:
  `gh api "repos/OWNER/REPO/pulls/N/comments?per_page=100" -q '.[] | select(.pull_request_review_id==ID) | "\(.path):\(.line) start=\(.start_line)"'`.
  The review's own comments endpoint shows `line: null`; that is normal.
- Follow-up rounds (for example a `coding` style pass) go in a separate COMMENT review
  with a one-line body saying they are not blocking.
