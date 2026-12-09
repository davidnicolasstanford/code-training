# GitHub Basics

A reference for how Git and GitHub fit together, which tools to use, and how professional teams work. Come back to this whenever a term or step feels fuzzy.

---

## Git vs. GitHub

- **Git** is a program on your computer that records snapshots of your project over time. It works completely offline.
- **GitHub** is a website that hosts Git repositories and adds collaboration features on top: pull requests, code review, issues and automation.

One way to picture it: Git is the engine; GitHub is the shared garage where a team parks and inspects its work.

---

## Core concepts

| Term | What it is |
|---|---|
| **Repository (repo)** | A project folder plus its full history |
| **Commit** | A saved snapshot of changes, with a message explaining *why* |
| **Branch** | A separate line of work. `main` is the official version; new work happens on other branches. |
| **Clone** | Download a copy of a repo to your computer |
| **Push / Pull** | Send your commits up to GitHub / bring others' commits down to your computer |
| **Pull Request (PR)** | A request to merge your branch into `main`. This is where code review happens. |
| **Merge** | Combine one branch's changes into another |
| **Issue** | A tracked task, bug or idea |
| **Fork** | Your own copy of someone else's repo, used to contribute to projects you don't own |
| **Actions** | Automation that runs on GitHub, such as running your tests on every PR |

---

## The everyday flow

```
edit files → stage (git add) → commit (git commit) → push (git push) → open PR → review → merge
└──────────────── on your computer ─────────────────┘   └─────────────── on GitHub ──────────┘
```

**Staging** is the step that feels strange at first. It lets you choose exactly which changes go into a commit, so each commit stays focused on one thing.

---

## The four ways to use it

| Tool | What it's for | How common professionally |
|---|---|---|
| **Command line** (`git ...`) | Everything Git can do. Works the same everywhere. | Universal. Documentation and coworkers assume it. |
| **VS Code's built-in Git panel** | Seeing diffs, staging parts of files, quick commits | Very common, usually alongside the command line |
| **GitHub website** | PRs, reviews, issues, settings, browsing code | The collaboration side always happens here |
| **GitHub Desktop** | A beginner-friendly graphical app for local Git | Uncommon among professional developers. It hides concepts you need to understand. |

**In this program:**
- the **command line** for Git itself, so you understand what's actually happening;
- **VS Code** to view diffs;
- the **website** for PRs, reviews and issues.

We skip GitHub Desktop.

---

## Public vs. private repos

| | Public | Private |
|---|---|---|
| Who can see it | Anyone | Only you and people you invite |
| Portfolio value | Employers can see your progress and how you work | None until it's made public |
| Branch protection | Free | Needs a paid plan on a personal account |
| GitHub Actions minutes | Unlimited | 2,000 free per month |

- You can change visibility anytime: Settings → Danger Zone → Change visibility.
- **Making a repo public exposes its entire history**, including anything committed and later "deleted." Never commit passwords or API keys.
- **Don't put real class homework in a public repo.** Most universities treat posted solutions as an academic integrity issue.

---

## Professional standard practice ("GitHub Flow")

1. **Nobody commits directly to `main`.** It's protected.
2. **Every change gets its own branch** with a descriptive name, like `feature/word-counter` or `fix/empty-input-crash`.
3. **Commits are small and focused**, and messages explain *why*. "Handle empty file input" beats "fixed stuff."
4. **A PR explains what changed and why**, and links its issue. Writing `Closes #12` in the PR description closes issue 12 automatically when the PR merges.
5. **Automated tests run on every PR.** A failing check blocks the merge.
6. **At least one other person approves** before anything merges.
7. **After merging, the branch is deleted.**
8. **Work is tracked as issues or tickets.** Many companies use Jira instead of GitHub Issues, but the idea is the same.

You'll practice every one of these, introduced gradually across the levels.

---

## Clones and staying in sync

A clone is a complete, independent copy of a repo, history included. **Nothing syncs automatically.** Your clone remembers the GitHub copy under the name **`origin`**.

| Command | Direction | What it does |
|---|---|---|
| `git fetch` | GitHub → you | Downloads new commits. **Doesn't touch your files.** |
| `git pull` | GitHub → you | Fetch, then merge the changes into your current branch |
| `git push` | you → GitHub | Uploads your new commits on the current branch |

Your clone keeps two kinds of branches:
- **Local branches**, like `main`: the ones you work on.
- **Remote-tracking branches**, like `origin/main`: read-only bookmarks of what GitHub had *the last time you fetched*.

```
GitHub:           main ── A ── B ── C ── D        (someone pushed D)
Your clone:       origin/main ── A ── B ── C      (last fetch saw C)
                  main        ── A ── B ── C

after git fetch:  origin/main moves to D. Your files are unchanged.
after git pull:   your main also moves to D. Your files are updated.
```

After a pull, files are simply updated in place, with no highlighting. To see what changed, read the pull summary, run `git log`, or run `git diff ORIG_HEAD`. The colored bars in VS Code's margin show **your own uncommitted** changes only.

If both copies changed the same lines, Git can't combine them automatically, and you get a **merge conflict**. Git writes `<<<<<<<`, `=======` and `>>>>>>>` markers into the file for you to resolve by hand.

---

## Branches

- A branch is a **movable label pointing to a commit**, and it represents **a version of the whole project**, not a single file. Switching branches changes the files in your folder to match.
- Branches are **per change, not per person**: `feature/word-counter`, `fix/empty-file-crash`.
- **Create the branch first, then work.** It exists only on your computer until your first push creates it on GitHub.
- Commits on your own branch need **no review**. Review happens at the PR, before merging into `main`.
- **Unfinished work is fine on a branch.** Commit often, push to back it up, and open a **draft PR** for early feedback. Split big work into several small PRs.
- **Access is per repo, not per branch.** Anyone with write access can push to any unprotected branch. Others **fork** and open PRs from their fork.
- **Shared branches:** if a teammate pushed first, your push is rejected. **Pull, then push.** Never force-push a shared branch.
- Everyone, including senior engineers, goes through PR review. It's a process rule, not a judgment of skill.

**PR** stands for **pull request**: a request for the maintainers to *pull* your changes in. GitLab calls the same thing a "merge request."

---

## Staging and committing

```
git add <file>     → stage: choose which changes go in the next commit   (local)
git commit         → save a snapshot of the staged changes               (local)
git push           → upload your commits to GitHub                        (remote)
```

- Stage one file, several files, everything (`git add .`, which is handy but risky), or even parts of a file (`git add -p`, or select lines in VS Code's diff view).
- **Commits are local.** Until you push, they exist only on your computer. `git status` tells you when you're "ahead of origin."
- Run `git status` between every step.

---

## Commit messages

```
Add word counter for text files              ← subject: ~50 chars, imperative, no period

Counts words, lines and characters. Empty    ← body (optional): why, wrapped at ~72
files return zeros instead of raising,
since the assignment allows empty input.
```

- Test the subject with **"If applied, this commit will ___."**
- Be specific: `Fix crash when input file is empty`, not `fixed stuff`.
- Use a body when the *why* isn't obvious.
- In VS Code: run `git commit` with no `-m`, write the message above the `#` lines, **save, then close the tab**. An empty message cancels the commit.

---

## Reading a command synopsis

| Symbol | Meaning |
|---|---|
| plain text | Type exactly |
| `<placeholder>` | Replace with your value, with no brackets and no dashes |
| `[optional]` | Leave out unless needed |
| `a \| b` | Choose one |
| `{a \| b}` | Required: choose exactly one |
| `...` | Can repeat |
| `-x` / `--word` | Short / long option |
| `--[no-]thing` | `--thing` or `--no-thing` |

**Trick:** cross out everything in square brackets to find the minimum command (`git clone <repository>`). Then read only the options that look relevant. `git <command> -h` prints a short summary; `--help` opens the full page.

Paths with spaces need quotes: `"/c/Users/David Stanford/code"`. Better yet, use `~/code` and keep spaces out of names you create.
