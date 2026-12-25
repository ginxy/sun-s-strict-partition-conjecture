# sun-s-strict-partition-conjecture

Lean 4 formalization of Sun’s Strict Partition Conjecture, with verified representations for 1–168 and a machine-checked extension framework. The general conjecture remains unproved.

> [!NOTE]
> **Verification Status: Partial Progress** — `22` declaration(s) verified by Lean `4.37.1`, and `5` open goal(s) documented below.

## Mathematical Goal

Sun’s Strict Partition Conjecture (proposed by Zhi-Wei Sun on April 14, 2023):
Every positive integer can be expressed as a sum of strict partition numbers such that no summand divides another.

- **Assumptions:** Domain: positive integers (n ∈ ℕ, n ≥ 1). Antichain divisibility condition: summands form a finite set of strict partition numbers in which no distinct element divides another (∀ a ≠ b in the sum, ¬(a ∣ b)).
- **Conventions:** Let q(n) denote the number of ways of writing n as a sum of distinct positive integers. (The sequence begins 1,1,2,2,3,4,5,6,8,10,12,15,18,22,27,32,…) (OEIS A000009).
- **Reference:** https://mathoverflow.net/questions/444761/a-representation-problem-involving-strict-partition-numbers · https://oeis.org/A000009 · https://lefttosolve.com/p/oeis-a000009
- **Toolchain:** Lean `4.37.1` · Exported `2026-12-25` via Proofdesk

## What Has Been Achieved

**Conjecture.** Zhi-Wei Sun’s Strict Partition Conjecture (April 14, 2023) asserts that every positive integer is a sum of distinct strict partition numbers (OEIS A000009), with no summand dividing another.

**Machine-checked in Lean 4 v4.37.1.** The prefix lemmas establish representations for 1–51. The strict partition counts at indices 10–18 form a verified divisibility antichain whose subset sums cover 52–168. Together, these results establish the conjecture through 168.

**Verified extension framework.** The lemmas establish antichain preservation under subsets and compatible insertions, interval expansion by subset sums, and certificate conditions for constructing finite extension chains. They also prove finite branching, chain extension and truncation, preservation of unbounded finite extendibility by some successor, and coverage growth along any infinite chain satisfying the hypotheses.

**Open goals.** It remains to establish arbitrarily long finite chains from the seed, formalize the passage to an infinite chain, construct the required infinite extension chain, prove the general representation theorem for all n ≥ 52, and complete the conjecture. No uncompiled proof drafts are included.

## Exported Declarations (`FormalProof/Proofs.lean`)

| Declaration | Kind | Status | Audited Axioms |
| --- | --- | --- | --- |
| `strictPartitionCount` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `DivisibilityAntichain` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `CoversBySubsetSums` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionSeed` | Definition | Verified | `Quot.sound`, `propext` |
| `IsStrictPartitionNumber` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `StrictPartitionExtension` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_certificate_erase` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_certificate_insert_budget` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `divisibilityAntichain_of_subset` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `divisibilityAntichain_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `coversBySubsetSums_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionSeed_values` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionSeed_antichain` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionSeed_covers` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionPrefix_verified` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionPrefix_representation` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_certificate_insert_valid` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_preserves` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_bound` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_of_admissible` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_append` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_chain_truncate` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_certificates_of_invariant` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_finite_successors` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_chain_of_certificate` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionChain_invariants` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_finite_of_large_certificate` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_unbounded_successor` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |

## Remaining Open Goals

### `strictPartitionExtension_finite_chains` (Lemma)
```lean
theorem strictPartitionExtension_finite_chains (n : ℕ) : ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = strictPartitionSeed ∧ upper 0 = 168 ∧ ∀ k : ℕ, k < n → StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))
```

### `strictPartitionExtension_infinite_of_finite` (Lemma)
```lean
theorem strictPartitionExtension_infinite_of_finite (s : Finset ℕ) (U : ℕ) (h : ∀ n : ℕ, ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = s ∧ upper 0 = U ∧ ∀ k : ℕ, k < n → StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))) : ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = s ∧ upper 0 = U ∧ ∀ k : ℕ, StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))
```

### `strictPartitionExtensionChain` (Lemma)
```lean
theorem strictPartitionExtensionChain : ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = strictPartitionSeed ∧ upper 0 = 168 ∧ ∀ k : ℕ, StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))
```

### `strictPartitionTail_representation` (Lemma)
```lean
theorem strictPartitionTail_representation (n : ℕ) (hn : 52 ≤ n) : ∃ t : Finset ℕ, (∀ a ∈ t, IsStrictPartitionNumber a) ∧ DivisibilityAntichain t ∧ t.sum id = n
```

### `sunStrictPartitionConjecture` (Target)
```lean
theorem sunStrictPartitionConjecture (n : ℕ) (hn : 1 ≤ n) : ∃ t : Finset ℕ, (∀ a ∈ t, IsStrictPartitionNumber a) ∧ DivisibilityAntichain t ∧ t.sum id = n
```

## Reproducing Verification Locally

Install [elan](https://github.com/leanprover/elan), clone this repository, and run:

```bash
lake exe cache get
lake build
```
