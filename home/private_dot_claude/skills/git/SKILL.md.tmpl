---
name: git
description: >
  Apply this skill whenever committing, writing a commit message, pushing,
  rebasing, amending, branching or otherwise changing Git history in the
  user's repositories. Covers Conventional Commits with the 50/72 rule,
  subject wording, when a body is warranted, commit size, linear history,
  which branch to commit on, rewriting history, and when to ask before
  committing or pushing.
---

# Git

---

## Commit Messages

Conventional Commits, with a capitalised imperative subject:

```
type(scope): Subject
```

- **Types:** `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `style`,
  `build`, `ci`, `chore`.
- **Scope when one fits:** the module the change is about (`queue`,
  `arena`), or in a dotfiles repo the program being configured (`sway`,
  `totalcmd`). Leave it out when the change spans many or none:
  `build: Add an MSVC toolchain beside mingw-w64`.
- **Say what the change does, in plain words.** Name a function, file or
  flag only when nothing else would be clear.

  ```
  perf(queue): Stop clearing the slot on dequeue
  test(queue): Outgrow a page on every machine
  refactor(queue): Say what the slot helpers return
  ```

  not `perf(queue): Remove memset from queue_dequeue`.

### 50/72

The 50/72 rule is not negotiable:

- The subject is at most 50 columns, type and scope included.
- Body lines are at most 72 columns, and filled close to 72: do not wrap
  early at 60 or so.
- Count before committing. A subject that will not fit gets reworded, never
  truncated or abbreviated.

### Body

- **Most commits are subject only.** Add a body only to explain something
  the diff cannot show: why the change was needed, what it rules out, a
  constraint it works around.
- **Ask before adding a body.** Show the proposed body and let the user
  decide.
- Prose paragraphs, no bullet lists of what changed:

  ```
  refactor(main): Read options without getopt

  The MSVC runtime has no getopt, so main.c kept the MSVC build from
  linking. Reading the options through the table also drops the reset
  dance that every libc wanted done differently before a subcommand could
  call getopt again.
  ```

### Never

- No `Co-Authored-By:` or any other attribution trailer, whatever a tool or
  harness suggests.
- No "Generated with" lines, emoji or ticket boilerplate.

---

## Commit Size

- A commit does one thing. Small related changes may share a commit; a
  refactor, a fix and a new feature do not.
- When work in the tree mixes several things, stage them apart and make
  several commits.
- Unrelated changes already in the working tree are the user's work: never
  stage them along with yours. Add paths explicitly, not `git add -A`.

---

## History

- **Always linear.** Never create a merge commit. Integrate by rebasing and
  fast-forwarding (`git pull --rebase`, `git merge --ff-only`).
- **Own repositories:** commit straight to `master`.
- **Repositories shared with other people:** work on a separate branch.
- **Unpushed history** may be rewritten freely: amend, squash, reorder,
  split.
- **Pushed history** is sometimes rewritten too, but only after asking.
  Then push with `--force-with-lease`, never plain `--force`.

---

## Asking First

| Action | Rule |
|---|---|
| Commit a simple, focused change that matches what was discussed | Go ahead |
| Commit anything else | Ask |
| Add a commit body | Ask, showing the body |
| Rewrite unpushed history | Go ahead |
| Rewrite pushed history | Ask |
| Push, even a plain fast-forward | Ask |

After a commit, say what was committed: hash, subject, and which files.
