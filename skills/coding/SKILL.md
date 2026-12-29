---
name: coding
description: A code style for evidence-based writing, refactoring, simplifying or reviewing code in any repo. Simple means low complexity AND easy to read, not fewer lines. Use whenever asked to simplify, clean up, refactor, review or re-review a pull request, "make it KISS", "make it readable", "reduce comments", or when writing new code. Overrides any "shortest diff wins" or line-count-minimizing style.
---

# Coding

Goal: code that solves a real problem and is simple. Simple means less complex, readable
by a human, modular and easy to extend. A new teammate can read it top to bottom without
comments, and it does no more than it needs to. Leave no AI slop: filler comments,
needless wrappers, speculative options or code nobody asked for.

## Work from evidence

Reading the code gives you a guess, not proof.

- Before changing code, see the real behaviour: reproduce the bug, run the code, or check
  logs, data and test output. Confirm the problem is real and where it happens.
- After the change, run it again and show that the behaviour is what you intended.
- If you can't get evidence, say what is assumed and not verified.

## Simple is not short

- Never compress code to save lines. Dense one-liners, nested interpolation, and
  several steps squeezed into one string are *more* complex, even when shorter.
- Judge a change by "how fast can someone follow this?", not by its diff size.
- If a shorter version is harder to read, keep the longer one.

## Lower the complexity, not just the line count

- Prefer the approach with fewer special cases. Example: one
  `find build -type f ! -path build/.keep -delete` beats
  `find build -type f | grep -vxF build/.keep | xargs rm` because it needs no
  `|| true` for grep's exit code and no newline handling.
- Flat beats nested: a list of steps run in order (joined with `&&`, or plain
  sequential code) instead of nested `if`s and parentheses.
- One step per line when building a sequence (shell commands, pipelines, configs).
- Drop workarounds for platforms or versions that are no longer supported (ask which
  are supported if unsure), along with the comments that explained them.
- Delete thin wrappers that only rename another method; call the real one.

## Self-explanatory code first, comments second

- Name intermediate values so the code reads as a sentence:
  `cart_still_empty`, `delete_expired`, `inside_upload_dir && normalized`.
- Method names say what happens (`ensure_inside_upload_dir!`), so callers need no comment.
- Comment only what the code cannot say: *why* a step exists, or a non-obvious
  constraint. One or two lines, plain words, at the method.
- If something stays complex after simplifying, add a short comment instead of
  leaving it opaque.
- No tool or process markers in code (e.g. `TODO(agent)`), no comments
  that retell review history, no comments that restate the code.
- No ticket numbers (`ABC-1234`) in code or test comments: the commit and PR link the
  ticket, and numbers in comments drift.
- Class/module doc comments go directly above the class/module line (Ruby convention).

## Modular and extendable, without speculation

- Each method does one thing; bigger behavior is built by composing named pieces.
- Public only what callers outside the class use; everything else private.
- No abstractions, options or config for needs that don't exist yet.

## When refactoring existing code

- Keep tested behavior unless the change is deliberate, and say when it is.
- Prove equivalence: run old and new side by side on the same inputs (test cases plus
  edge cases) and compare output. For generated shell, run it in a real container
  for the target OS versions.
- Update tests that match exact strings, and check the new expected strings against
  the real generated output.

## Static analysis

- Before calling work done, run the linter, type checker and static analyser the repo
  already uses on the files you changed, and fix what your change introduced.
- Don't add new tools; that is the repo owner's call.

## Review checklist

1. Could this be done with fewer moving parts or special cases?
2. Can I follow it top to bottom without jumping around or decoding a dense line?
3. Does every name say what the value or method is?
4. Is each comment explaining a *why* that the code can't? If not, delete or rename instead.
5. Is anything public that doesn't need to be?
6. Is there a workaround for something no longer supported?
7. Did behavior change? If yes, is it intended and covered by a test?

## Example

Hard to follow, needs comments to explain:

```ruby
send_list = "sort -u subscribers.txt > mailing_list.txt && " \
            "(cmp -s mailing_list.txt last_sent.txt || (scp mailing_list.txt #{server}: && cp mailing_list.txt last_sent.txt))"
# Wrapped so `|| true` only covers the sending, not the commands before it in the && chain.
"((cd #{dir} && if [ -s subscribers.txt ]; then #{send_list}; fi) || true)"
```

Reads as a list of steps that stops at the first false check:

```ruby
has_subscribers = "[ -s subscribers.txt ]"

steps = [
  "cd #{dir}",
  has_subscribers,
  "sort -u subscribers.txt > mailing_list.txt",
  "! cmp -s mailing_list.txt last_sent.txt",
  "scp mailing_list.txt #{server}:",
  "cp mailing_list.txt last_sent.txt"
]
"((#{steps.join(' && ')}) || true)"
```
