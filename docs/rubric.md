# Review Rubric

Every PR is scored on five categories. The goal over time is to check your own code against this list **before** opening the PR.

Each category is scored as one of:

- 🔴 **Needs work**: must be fixed before merging.
- 🟡 **Meets the bar**: good for your current level. Comments are suggestions.
- 🟢 **Strong**: above your current level.

Expectations grow with each level. Something that's 🟡 in Level 1 might be 🔴 in Level 3.

---

## 1. Correctness
*Does it do what the issue asked, every time?*

- Meets every requirement in the issue.
- Handles the edge cases: empty input, one item, huge input, bad input.
- Doesn't crash on reasonable input; fails with a clear message on bad input.

## 2. Readability
*Could someone else understand it quickly, or you, in three months?*

- Names say what things are: `word_counts`, not `d` or `temp2`.
- Functions are short and each does one job.
- No dead code, leftover debugging `print`s or commented-out blocks.
- Comments explain *why*, not *what*. The code itself should show the what.
- Follows Python style (PEP 8): `snake_case` names, consistent spacing.

## 3. Efficiency
*Does it avoid wasted work?*

- Uses the right data structure, for example a `set` or `dict` for lookups instead of searching a list.
- Uses the standard library where it already solves the problem (`collections`, `itertools`, `pathlib`, etc.), **when the issue's Allowed tools section permits it**. Some assignments ask you to write the logic yourself on purpose.
- Doesn't repeat the same work in a loop.
- You can state roughly how it scales as the input grows (introduced properly in Level 3).

## 4. Tests
*How do we know it works?*

- **Levels 1–2:** you describe in the PR how you checked it: the inputs you tried and the outputs you got.
- **Level 3 onward:** automated tests with `pytest`, covering normal and edge cases, passing in CI.

## 5. Git hygiene
*Is the history and PR easy to follow?*

- Branch named for the work: `feature/...`, `fix/...`, `docs/...`.
- Commits are focused, with imperative, specific messages.
- No stray files committed (`__pycache__`, virtual environments, editor settings).
- PR description says what changed, how you tested it, and links the issue (`Closes #N`).

---

## Merging

A PR is ready to merge when **no category is 🔴** and every requested change has been addressed or discussed. Disagreeing with a review comment is allowed: reply with your reasoning. That's a real professional skill.
