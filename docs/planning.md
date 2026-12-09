# Planning Phase

Every `build` assignment starts with a plan, and **no code is written until the plan is approved.** The plan is worked out through a back-and-forth review, the same way you'd review code, until it's detailed enough that writing the code is mostly translation.

Why: most slow coding is really *designing while typing*. Separating "decide what to build" from "build it" makes both faster, and makes the code cleaner.

---

## The process

1. **Branch.** Create the assignment's branch from an up-to-date `main`.
2. **Write `PLAN.md`** in the assignment's folder (for example, `level-1/word_frequency/PLAN.md`), using the template below.
3. **Commit, push and open a draft PR** with `Closes #N` in the description.
4. **I review the plan** with inline comments: questions, gaps, edge cases you missed, decisions to reconsider. I won't write the plan for you; the decisions are yours.
5. **You revise** with new commits and reply to each comment. **Expect several rounds.** That's the point, not a sign you're doing it wrong.
6. **Repeat until the plan passes the "ready to code" test** (below). I'll then comment **"Plan approved,"** followed by a **breakdown into parts** based on your plan. Each part is a small piece that works on its own.
7. **Code it part by part.** Each part gets at least one commit and works before you move on. Check off the parts in my comment as you go.
8. **If you need to change the plan while coding** (it happens), update `PLAN.md` in the same PR and say so in a comment.
9. **Mark the PR "Ready for review"** when all parts are done. The plan stays in the repo as documentation.

---

## The "ready to code" test

> Could you write every function in this plan **without having to make any new decisions?**

If writing a function would make you stop and think "wait, what should happen when...?", that question belongs in the plan.

---

## Plan template

Copy this into `PLAN.md` and fill in every section.

```markdown
# Plan: <assignment name>

## 1. The problem in my own words
What the program does, in 2–4 sentences, as if explaining it to a classmate.

## 2. Inputs and outputs
- Inputs: what comes in, from where, in what format.
- Outputs: what goes out, where, in what format.
- At least one complete worked example: this exact input → this exact output.

## 3. Decisions and edge cases
A list. For each one: the situation → what my program does → why.
(Empty input, bad input, ties, unusual characters, huge input, ...)

## 4. Data
What data structures hold what, at each stage, with a small example of their contents.
For example: `counts`: dict, word → number of times seen, like {"the": 3, "cat": 1}.

## 5. Functions
For each function:
- Name and parameters
- What it returns (or that it only prints)
- Its one job, in one sentence
- Which other functions it calls

## 6. Flow
The order things happen in, from start to finish, as numbered steps.
Pseudocode is fine for tricky parts. Not real Python.

## 7. How I'll test it
The inputs I'll try (normal, edge and error cases) and the output I expect for each.
```

---

## What I check for in a plan

- Every requirement in the issue is covered somewhere.
- Every edge case in the issue, and the ones it doesn't mention, has a decision.
- Each function has one job, and its name says what that job is.
- Data structures fit how they'll be used (for example, a dict for lookups).
- The flow uses every function, and every function appears in the flow.
- The test cases would actually catch mistakes.
