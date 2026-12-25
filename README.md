# sun-s-strict-partition-conjecture

Lean 4 (v4.37.1) project on Sun’s Strict Partition Conjecture: every positive integer is a sum of distinct strict partition numbers forming a divisibility antichain. Proof remains open.

> [!NOTE]
> **Verification Status: Partial Progress** — `36` declaration(s) verified by Lean `4.37.1`, and `5` open goal(s) documented below.

## Mathematical Goal

Sun’s Strict Partition Conjecture (proposed by Zhi-Wei Sun on April 14, 2023):
Every positive integer can be expressed as a sum of strict partition numbers such that no summand divides another.

- **Assumptions:** Domain: positive integers (n ∈ ℕ, n ≥ 1). Antichain divisibility condition: summands form a finite set of strict partition numbers in which no distinct element divides another (∀ a ≠ b in the sum, ¬(a ∣ b)).
- **Conventions:** Let q(n) denote the number of partitions of n into distinct positive integers, with q(0) = 1. The sequence begins 1, 1, 2, 2, 3, 4, 5, 6, 8, 10, 12, 15, 18, 22, 27, 32, … (OEIS A000009). In Lean, strictPartitionCount n counts subsets of {1, …, n} whose sum is n. IsStrictPartitionNumber a means ∃ k : ℕ, strictPartitionCount k = a. DivisibilityAntichain s means that no distinct elements a, b ∈ s satisfy a ∣ b. CoversBySubsetSums s L U means that every integer in the inclusive interval [L,U] is the sum of a subset of s. A dyadic block [M,2M) includes M and excludes 2M.
- **Reference:** https://mathoverflow.net/questions/444761/a-representation-problem-involving-strict-partition-numbers · https://oeis.org/A000009 · https://lefttosolve.com/p/oeis-a000009
- **Toolchain:** Lean `4.37.1` · Exported `2026-12-25` via Proofdesk

## What Has Been Achieved

Partial Lean 4 (v4.37.1) formalization establishing 36 Lean-verified declarations, with 5 remaining subgoals documented as open obligations.

### Lean-Verified Results
- **`strictPartitionExtension_certificate_erase`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_certificate_insert_budget`** (*Lemma*): Checked by Lean 4.
- **`dyadic_pair_budget`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_survivor_of_count`** (*Lemma*): Checked by Lean 4.
- **`half_budget_reverse_dvd_iff_zero`** (*Lemma*): Checked by Lean 4.
- **`divisibilityAntichain_of_subset`** (*Lemma*): Checked by Lean 4.
- **`divisibilityAntichain_insert`** (*Lemma*): Checked by Lean 4.
- **`coversBySubsetSums_insert`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionSeed_values`** (*Special case*): Checked by Lean 4.
- **`strictPartitionSeed_antichain`** (*Special case*): Checked by Lean 4.
- **`strictPartitionSeed_covers`** (*Special case*): Checked by Lean 4.
- **`strictPartitionPrefix_verified`** (*Special case*): Checked by Lean 4.
- **`dyadic_divisibility_antichain`** (*Lemma*): Checked by Lean 4.
- **`half_budget_strict_bounds`** (*Lemma*): Checked by Lean 4.
- **`half_budget_zero_counterexample`** (*Lemma*): Checked by Lean 4.
- **`half_budget_union_zero_iff`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_half_budget_insert`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionPrefix_representation`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_certificate_insert_valid`** (*Lemma*): Checked by Lean 4.
- **`half_budget_reverse_avoidance_iff`** (*Lemma*): Checked by Lean 4.
- **`half_budget_positive_and_larger`** (*Lemma*): Checked by Lean 4.
- **`half_budget_zero_obstruction`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_preserves`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_bound`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_of_admissible`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_append`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_chain_truncate`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_certificates_of_invariant`** (*Lemma*): Checked by Lean 4.
- **`half_budget_pair_compat_iff`** (*Lemma*): Checked by Lean 4.
- **`half_budget_reverse_of_union_nonzero`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_finite_successors`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_chain_of_certificate`** (*Lemma*): Checked by Lean 4.
- **`half_budget_zero_pair_incompatible`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionChain_invariants`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_finite_of_large_certificate`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_unbounded_successor`** (*Lemma*): Checked by Lean 4.

### Remaining Open Goals
- **`strictPartitionExtension_finite_chains`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionExtension_infinite_of_finite`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionExtensionChain`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionTail_representation`** (*lemma*): Formal statement specified; proof still open.
- **`sunStrictPartitionConjecture`** (*target*): Formal statement specified; proof still open.

## Exported Declarations (`FormalProof/Proofs.lean`)

| Declaration | Kind | Status | Audited Axioms |
| --- | --- | --- | --- |
| `strictPartitionCount` | Definition | Verified | — |
| `DivisibilityAntichain` | Definition | Verified | — |
| `CoversBySubsetSums` | Definition | Verified | — |
| `strictPartitionSeed` | Definition | Verified | — |
| `IsStrictPartitionNumber` | Definition | Verified | — |
| `StrictPartitionExtension` | Definition | Verified | — |
| `strictPartitionExtension_certificate_erase` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_certificate_insert_budget` | Lemma | Verified by Lean ✓ | none |
| `dyadic_pair_budget` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_survivor_of_count` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `half_budget_reverse_dvd_iff_zero` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `divisibilityAntichain_of_subset` | Lemma | Verified by Lean ✓ | none |
| `divisibilityAntichain_insert` | Lemma | Verified by Lean ✓ | none |
| `coversBySubsetSums_insert` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionSeed_values` | Case | Verified by Lean ✓ | none |
| `strictPartitionSeed_antichain` | Case | Verified by Lean ✓ | none |
| `strictPartitionSeed_covers` | Case | Verified by Lean ✓ | none |
| `strictPartitionPrefix_verified` | Case | Verified by Lean ✓ | none |
| `dyadic_divisibility_antichain` | Lemma | Verified by Lean ✓ | none |
| `half_budget_strict_bounds` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `half_budget_zero_counterexample` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `half_budget_union_zero_iff` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_half_budget_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionPrefix_representation` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_certificate_insert_valid` | Lemma | Verified by Lean ✓ | none |
| `half_budget_reverse_avoidance_iff` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `half_budget_positive_and_larger` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `half_budget_zero_obstruction` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_preserves` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_bound` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_of_admissible` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_append` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_chain_truncate` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_certificates_of_invariant` | Lemma | Verified by Lean ✓ | none |
| `half_budget_pair_compat_iff` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `half_budget_reverse_of_union_nonzero` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_finite_successors` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_chain_of_certificate` | Lemma | Verified by Lean ✓ | none |
| `half_budget_zero_pair_incompatible` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionChain_invariants` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_finite_of_large_certificate` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_unbounded_successor` | Lemma | Verified by Lean ✓ | none |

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
