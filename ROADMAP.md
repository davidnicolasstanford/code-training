# Roadmap

The long-term plan for this program, and a record of progress. Any new chat with Claude should read this file first (`CLAUDE.md` says so).

**Current level: 1 (Foundations).** Assignments: [Level 1 milestone](https://github.com/davidnicolasstanford/code-training/milestone/1)

---

## How it works

- Every level teaches **a coding skill and a GitHub skill together**.
- Assignments are **GitHub Issues**, grouped into one **milestone** per level.
- For each assignment you create a branch, write the code, open a **pull request**, get a review from Claude, fix what's requested, and merge.
- Every PR is scored against [`docs/rubric.md`](docs/rubric.md).
- **Levels are locked.** The next level's assignments appear only after every assignment in the current level, including its **gate**, is merged and meets the rubric.
- Claude reviews and gives hints but **never writes your solutions.**
- **Everything is taught as you go.** Each assignment's **Learn first** section explains every new concept it needs, with examples on unrelated data, before asking you to use it.
- After each level, add an entry to `LOG.md`.

### Assignment types

| Type | What it is | Why |
|---|---|---|
| `build` | Write a program to a spec | The core skill |
| `review` | Claude opens a PR with working but flawed code; you review it on GitHub | Reading and judging code you didn't write |
| `measure` | Time competing solutions with `timeit` and explain the results | Making "efficient" measurable instead of a feeling |
| `reps` | Small problems done quickly and repeatedly | Fluency and speed |
| `rewrite` | Redo an earlier assignment from scratch, then compare with Git | Seeing your own progress |
| `gate` | The final assignment of a level | Showing the level has stuck |

Every `build` assignment starts with a **planning phase**: you write `PLAN.md`, we go back and forth on it in a draft PR until it's detailed enough to code from, then I break it into parts. See [`docs/planning.md`](docs/planning.md).

---

## Levels

Later levels are described only in outline. Their details are written when they unlock.

**SQL** runs alongside Levels 2–6, using SQLite (built into Python as `sqlite3`, so nothing to install). About 90% of it transfers directly to MySQL, PostgreSQL and others. Tables are created in `STRICT` mode so SQLite enforces types like those databases do.

**Internship interview prep:** every level from 2 on includes 4–6 short, **timed** SQL reps built on common interview patterns (top-N per group, second-highest value, `CASE WHEN`, self-joins, `NULL` behavior). The goal is to be ready for an internship SQL round by the end of Level 3. Optional extra practice: the easy and medium problems in LeetCode's "SQL 50."

### Level 0: Setup ✅
- **Coding:** none.
- **GitHub:** account, two-factor authentication, email privacy, Git/Python/VS Code/GitHub CLI installed, Git configured, repo created, first clone, commit and push.
- **Finish line:** review and merge Claude's setup PR (your first PR).

### Level 1: Foundations ⏳ *(current)*
- **Coding:** common small programs (text processing, file input, simple command-line tools), readable names, small functions, Python's standard library.
- **GitHub:** branches, PRs, responding to review, branch protection, `.gitignore`, writing your own README, Python virtual environments, draft PRs.

### Level 2: Structure
- **Coding:** splitting programs into functions and modules, a small multi-feature app that saves data to a file, refactoring.
- **GitHub:** writing your own issues, linking PRs to issues, an automatic code formatter and linter, cleaner commit history.
- **SQL:** basics as `reps` on a provided sample database (`SELECT`, `WHERE`, `ORDER BY`, `GROUP BY` with `HAVING`, `JOIN`, `CASE WHEN`, subqueries and `WITH`); a `rewrite` moving the Level 1 gradebook from CSV into SQLite.

### Level 3: Correctness and efficiency
- **Coding:** testing with `pytest`, edge cases, Big-O thinking, measuring performance, picking the right data structure.
- **GitHub:** GitHub Actions running tests on every PR, required status checks.
- **SQL:** using SQL from Python safely (parameterized queries, SQL injection), testing queries, and a `measure` assignment on indexes, `EXPLAIN QUERY PLAN`, and SQL aggregation vs. Python loops. Window function basics (`ROW_NUMBER`, `RANK`, `PARTITION BY`). **Ends with a timed SQL mock interview in chat.**

### Level 4: Real-world friction
- **Coding:** changing requirements on old code, working in code you wrote weeks ago, a `rewrite` of a Level 1 assignment.
- **GitHub:** merge conflicts (created on purpose), rebasing, reverting a bad change, finding the commit that introduced a bug, shared branches.
- **SQL:** changing a database's structure after data exists (migrations); a `review` of flawed SQL.

### Level 5: Project
- **Coding:** a multi-week project of your choice, designed and planned by you.
- **GitHub:** milestones, a project board, releases and tags, a README someone else can follow.
- **SQL:** the project will likely use a database, with the schema designed by you as part of the plan.

### Level 6: Other people's code (and a second language)
- **Coding:** reading and changing an unfamiliar codebase; porting an earlier project to a second language (likely JavaScript/TypeScript or Java/C).
- **GitHub:** forks, contributing upstream, possibly a small open-source contribution.
- **SQL (optional):** port a SQLite project to PostgreSQL, the most common database in new projects.

### Beyond: Portfolio
A portfolio-ready project built with everything above.

---

## Progress log

Claude updates this after each level and notable review.

| Date | Level | Event | Notes |
|---|---|---|---|
| 2026-12-09 | 0 | Repo created; first commit `Add LOG.md` pushed to `main` | Author and noreply email set correctly. Clear, imperative commit message. |
| 2026-12-09 | 0 | Reviewed and merged the setup PR (#1) | First code review: 3 specific, actionable inline comments, all addressed. One caught a real design gap (existing tools vs. writing it yourself). To build: always write a review summary. |
| 2026-12-09 | 0 | **Level 0 complete** | |
| 2026-12-09 | 1 | Level 1 unlocked: issues #2–#8 | Protect main and .gitignore, README, venv, reps, word frequency, gradebook, gate. |
| 2026-12-09 | 1 | Planning phase added; reps moved before the first build | Your idea: build assignments start with a detailed back-and-forth on a written plan, then get broken into parts. Reps now come first as a warm-up. |
| 2026-12-16 | 1 | SQL added to the roadmap for Levels 2–6 | At your request. SQLite in `STRICT` mode, woven into existing levels rather than a separate project. Level 1 unchanged. |
| 2026-12-16 | 1 | SQL internship interview prep added | Timed SQL reps every level from 2 on, window function basics and a mock interview in Level 3. |
| 2026-12-16 | 1 | Teach-first rule added | Your request: every assignment teaches the new concepts it needs before asking for them. Open Level 1 issues updated with Learn first sections. |
