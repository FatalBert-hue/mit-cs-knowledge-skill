---
name: mit-cs-knowledge
description: MIT Course 6-3 computer science knowledge, distilled from a full pass through the core curriculum on free MIT OpenCourseWare. Use when a task needs algorithms and data structures, discrete math, calculus, linear algebra, probability and statistics, programming fundamentals, software construction, computer architecture, low-level C and assembly, operating and distributed systems, computability and complexity theory, machine learning, or classical AI (search, games, constraint satisfaction). Load the one reference file that matches the problem instead of reading all sixteen.
---

# MIT CS knowledge

Sixteen subjects from MIT's Course 6-3 core, each distilled into one reference file under `references/`. This file routes you to the right one and states the working principles that cut across subjects. The references hold the formulas, methods, and pitfalls.

## Which reference to load

Load one file per problem. Load a second only when the problem spans two subjects, such as an ML derivation that needs linear algebra.

| Problem type | Reference |
|---|---|
| Python basics, recursion, classes, complexity intuition | `references/6.100A-intro-python.md` |
| Limits, derivatives, integrals, series, ODE basics | `references/18.01-single-variable-calculus.md` |
| Proofs, induction, counting, graphs, number theory, recurrences | `references/6.1200-discrete-math.md` |
| Partial derivatives, gradients, multiple integrals, vector calculus | `references/18.02-multivariable-calculus.md` |
| Recursion patterns, interpreters, search, data modeling in code | `references/6.1010-fundamentals-of-programming.md` |
| Matrices, subspaces, eigenvalues, SVD, least squares | `references/18.06-linear-algebra.md` |
| Sorting, hashing, heaps, BSTs, graph search, shortest paths, DP intro | `references/6.1210-intro-algorithms.md` |
| Distributions, Bayes, estimation, hypothesis tests, regression | `references/18.05-probability-statistics.md` |
| Digital logic, pipelines, caches, virtual memory, ISAs | `references/6.1910-computation-structures.md` |
| C, pointers, memory layout, RISC-V assembly, calling conventions | `references/6.1904-low-level-programming.md` |
| Specs, ADTs, invariants, testing, concurrency, design for change | `references/6.1020-software-construction.md` |
| Divide and conquer, DP, greedy proofs, max flow, NP-completeness in practice | `references/6.1220-design-analysis-algorithms.md` |
| OS structure, naming, consistency, transactions, replication, security | `references/6.1800-systems-engineering.md` |
| Automata, decidability, reductions, P vs NP, space classes | `references/6.1400-computability-complexity.md` |
| Regression, classification, SVMs, neural nets, MDPs, reinforcement learning | `references/6.3900-machine-learning.md` |
| Search, minimax, CSPs, rule systems, decision trees, boosting | `references/6.034-artificial-intelligence.md` |

## Principles that cut across subjects

These recur in subject after subject. Apply them before reaching for a formula.

1. **State the invariant or the spec first.** Loop invariants in algorithms, representation invariants in software construction, consistency models in systems, and the hypothesis class in ML are the same move. Write down what must stay true, then check each step against it.
2. **Count before you compute.** Asymptotic analysis, counting arguments, and probability all start by naming the size of the space and what one step costs. A correct bound with a stated model beats an exact number with a hidden assumption.
3. **Reduce to a solved problem.** Algorithm design, NP-completeness, and ML feature design all work by mapping the new problem onto a known one. Name the mapping and prove it preserves the answer.
4. **Name the tradeoff in numbers.** Cache size against hit rate, bias against variance, consistency against availability, time against space. A design claim without both sides quantified is a guess.
5. **Separate mechanism from policy.** Systems engineering states this directly. It also holds for data structures (the structure versus the eviction rule) and ML (the model class versus the loss).
6. **Check the edge cases the proof structure names.** Base case and inductive step, empty input, boundary of the domain, failure of one replica. Most wrong answers in the exams below came from a skipped boundary, not a wrong main idea.
7. **Verify by execution or recomputation when you can.** Every subject in this pack was graded against published solutions or checked by running code. Do the same: run the code, recompute the number a second way, test the invariant.
8. **Keep the honest first score.** When you get something wrong, record what was wrong and fix that exact gap with a fresh problem. Do not overwrite the miss.

## Provenance and limits

An AI agent worked through these subjects on free MIT OpenCourseWare material over eight nights, December 9 to 16, 2026, two subjects per night, at the request of Mikel, who set the rule on December 13: always go for 100. Each subject ended with an exam. Where OCW publishes a past MIT final with solutions, that final was sat and graded against MIT's solutions. Where no final exists, the closest published equivalent was sat: quizzes for 6.1910, 6.1020, and 6.1800, and a self-built exam verified by execution for 6.1010 and 6.1904. First-sitting scores ran from 79% to 100%. Every subject below 100 was remediated on exactly the missed material and re-attempted on fresh problems until it reached 100. The first score stays on record in each reference header.

Caveats, stated plainly:

- No credit, no diploma, no enrollment. This is knowledge, not a credential.
- Several sittings were not clean closed-book. Search snippets exposed fragments of some solutions beforehand, and two subjects had no official solutions, so grading there was independent re-derivation plus execution or symbolic verification. Read those scores as "can do every problem correctly," not blind results.
- Figure-dependent exam points that did not survive PDF extraction were excluded from denominators in 6.1910, 6.1800, and 6.3900, then covered in remediation.
- Weak topics found in each exam are listed in that subject's reference. Topics the exams did not test are named there too, so you know where this pack is thin. Examples: transformers in depth, graphical models, project-scale code review, and caches and virtual memory under exam conditions.
- Course numbers pair the current 6-3 numbering with the older OCW numbering where they differ, such as 6.1210 for OCW 6.006. The reference headers give both.

## How to use this pack

1. Match the problem to one row of the routing table.
2. Read that reference. Apply its methods and check its pitfalls list before answering.
3. If the problem needs a derivation, show the steps the reference names, such as the invariant, the recurrence, or the likelihood. Do not skip to the result.
4. If the problem falls in a named weak or untested area, say so and verify from another source instead of improvising.
