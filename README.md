# sun-s-strict-partition-conjecture

Lean 4 (v4.37.1) project on Sun’s Strict Partition Conjecture: every positive integer is a sum of distinct strict partition numbers forming a divisibility antichain. Proof remains open.

> [!NOTE]
> **Verification Status: Partial Progress** — `0` declaration(s) verified by Lean `4.37.1`.

## Mathematical Goal

Sun’s Strict Partition Conjecture (proposed by Zhi-Wei Sun on April 14, 2023):
Every positive integer can be expressed as a sum of strict partition numbers such that no summand divides another.

- **Assumptions:** Domain: positive integers (n ∈ ℕ, n ≥ 1). Antichain divisibility condition: summands form a finite set of strict partition numbers in which no distinct element divides another (∀ a ≠ b in the sum, ¬(a ∣ b)).
- **Conventions:** Let q(n) denote the number of ways of writing n as a sum of distinct positive integers. (The sequence begins 1,1,2,2,3,4,5,6,8,10,12,15,18,22,27,32,…) (OEIS A000009).
- **Reference:** https://mathoverflow.net/questions/444761/a-representation-problem-involving-strict-partition-numbers · https://oeis.org/A000009 · https://lefttosolve.com/p/oeis-a000009
- **Toolchain:** Lean `4.37.1` · Exported `2026-12-24` via Proofdesk

## What Has Been Achieved

**Conjecture.** Proposed by Zhi-Wei Sun on April 14, 2023, the conjecture asserts that every positive integer can be expressed as a sum of a finite set of strict partition numbers ([OEIS A000009](https://oeis.org/A000009)), with no distinct summand dividing another.

**Machine-checked results.** No declarations, intermediate lemmas, or special cases have been verified by Lean 4 (v4.37.1).

**Proof drafts and remaining work.** No uncompiled proof drafts or separately listed open subgoals are included. The full conjecture remains unproved in this development.
## Reproducing Verification Locally

Install [elan](https://github.com/leanprover/elan), clone this repository, and run:

```bash
lake build
```
