# sun-s-strict-partition-conjecture

Lean 4 (v4.37.1) exploration of Sun’s Strict Partition Conjecture, with uncompiled proof drafts for finite cases and an antichain extension strategy. No declarations verified yet.

> [!NOTE]
> **Verification Status: Partial Progress** — `0` declaration(s) verified by Lean `4.37.1`, `71` proof draft(s) included, and `5` open goal(s) documented below.

## Mathematical Goal

Sun’s Strict Partition Conjecture (proposed by Zhi-Wei Sun on April 14, 2023):
Every positive integer can be expressed as a sum of strict partition numbers such that no summand divides another.

- **Assumptions:** Domain: positive integers (n ∈ ℕ, n ≥ 1). Antichain divisibility condition: summands form a finite set of strict partition numbers in which no distinct element divides another (∀ a ≠ b in the sum, ¬(a ∣ b)).
- **Conventions:** Let q(n) denote the number of partitions of n into distinct positive integers, with q(0) = 1. The sequence begins 1, 1, 2, 2, 3, 4, 5, 6, 8, 10, 12, 15, 18, 22, 27, 32, … (OEIS A000009). In Lean, strictPartitionCount n counts subsets of {1, …, n} whose sum is n. IsStrictPartitionNumber a means ∃ k : ℕ, strictPartitionCount k = a. DivisibilityAntichain s means that no distinct elements a, b ∈ s satisfy a ∣ b. CoversBySubsetSums s L U means that every integer in the inclusive interval [L,U] is the sum of a subset of s. A dyadic block [M,2M) includes M and excludes 2M.
- **Reference:** https://mathoverflow.net/questions/444761/a-representation-problem-involving-strict-partition-numbers · https://oeis.org/A000009 · https://lefttosolve.com/p/oeis-a000009
- **Toolchain:** Lean `4.37.1` · Exported `2026-12-27` via Proofdesk

## What Has Been Achieved

Sun’s Strict Partition Conjecture asserts that every positive integer is a sum of distinct strict partition numbers (OEIS A000009), with no summand dividing another.

**Verification status:** No declarations have been machine-checked by Lean. All included proof drafts remain uncompiled, including those addressing finite cases.

**Draft development:** The drafts address representations for 1–51, a divisibility antichain whose subset sums cover 52–168, and extension chains of up to 11 steps. Supporting drafts develop generating-function identities, partition-count bounds, divisibility criteria, and conditional reductions from arbitrarily long finite chains to an infinite chain.

**Open goals:** Establish the required lower bound on the sum of eligible divisibility-minimal strict partition numbers for every threshold B ≥ 9329, construct arbitrarily long finite extension chains and an infinite chain, derive representations for all n ≥ 52, and complete the conjecture. The entire development still requires Lean verification.

## Exported Declarations (`FormalProof/Proofs.lean`)

| Declaration | Kind | Status | Audited Axioms |
| --- | --- | --- | --- |
| `strictPartitionCount` | Definition | Verified | — |
| `DivisibilityAntichain` | Definition | Verified | — |
| `CoversBySubsetSums` | Definition | Verified | — |
| `strictPartitionSeed` | Definition | Verified | — |
| `IsStrictPartitionNumber` | Definition | Verified | — |
| `StrictPartitionExtension` | Definition | Verified | — |
| `strictPartitionExtension_certificate_erase` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_certificate_insert_budget` | Lemma | Draft included | run `lake build` |
| `dyadic_pair_budget` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_survivor_of_count` | Lemma | Draft included | run `lake build` |
| `half_budget_reverse_dvd_iff_zero` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_large_divisor_cases` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_mass_fresh` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_minimal_compat` | Lemma | Draft included | run `lake build` |
| `strictPartitionExpansion` | Lemma | Draft included | run `lake build` |
| `strictPartitionFoldProduct` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_digit_add` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_digit_shift` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_row_stable` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_row_mono` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_pair_mass` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_interval_card` | Lemma | Draft included | run `lake build` |
| `divisibilityAntichain_of_subset` | Lemma | Draft included | run `lake build` |
| `divisibilityAntichain_insert` | Lemma | Draft included | run `lake build` |
| `coversBySubsetSums_insert` | Lemma | Draft included | run `lake build` |
| `strictPartitionSeed_values` | Case | Draft included | run `lake build` |
| `strictPartitionSeed_antichain` | Case | Draft included | run `lake build` |
| `strictPartitionSeed_covers` | Case | Draft included | run `lake build` |
| `strictPartitionPrefix_verified` | Case | Draft included | run `lake build` |
| `dyadic_divisibility_antichain` | Lemma | Draft included | run `lake build` |
| `half_budget_strict_bounds` | Lemma | Draft included | run `lake build` |
| `half_budget_union_zero_iff` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_half_budget_insert` | Lemma | Draft included | run `lake build` |
| `strictPartitionCount_poly_decode` | Lemma | Draft included | run `lake build` |
| `strictPartitionCount_monotone` | Lemma | Draft included | run `lake build` |
| `strictPartitionCount_mono` | Lemma | Draft included | run `lake build` |
| `strictPartitionDigit` | Lemma | Draft included | run `lake build` |
| `strictPartitionCount_linear_lower` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_digit_decode` | Lemma | Draft included | run `lake build` |
| `strictPartitionPrefix_representation` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_certificate_insert_valid` | Lemma | Draft included | run `lake build` |
| `half_budget_reverse_avoidance_iff` | Lemma | Draft included | run `lake build` |
| `half_budget_positive_and_larger` | Lemma | Draft included | run `lake build` |
| `strictPartitionCount_mod_decode` | Lemma | Draft included | run `lake build` |
| `strictPartitionCount_list_digits` | Lemma | Draft included | run `lake build` |
| `strictPartitionCount_minimal_prefix` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_diag_eq_count` | Lemma | Draft included | run `lake build` |
| `strictPartitionCount_index_minimal_iff` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_minimal_eligible_divisor` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_digit_bounds_of_prefix_pairs` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_preserves` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_bound` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_of_admissible` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_append` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_chain_truncate` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_certificates_of_invariant` | Lemma | Draft included | run `lake build` |
| `half_budget_pair_compat_iff` | Lemma | Draft included | run `lake build` |
| `half_budget_reverse_of_union_nonzero` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_minimal_anchor` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_mass_at_jump` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_prefix_pairs_of_minimal_value_pairs` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_finite_successors` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_chain_of_certificate` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_filtered_survivor` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_minimal_mass_of_digit_bounds` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_minimal_mass_below_anchor` | Lemma | Draft included | run `lake build` |
| `strictPartitionChain_invariants` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_finite_of_large_certificate` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_filtered_insert` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_finite_of_minimal_mass` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_unbounded_successor` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_finite_of_filtered_count` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_finite_eleven` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_infinite_of_finite` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_interval_mass` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_first_failure_interval` | Lemma | Draft included | run `lake build` |
| `strictPartitionExtension_minimal_mass_of_no_obstruction` | Lemma | Draft included | run `lake build` |

## Remaining Open Goals

### `strictPartitionExtension_minimal_mass` (Lemma)
```lean
theorem strictPartitionExtension_minimal_mass (B : ℕ) (hB : 9329 ≤ B) : ∃ C : Finset ℕ, B < 117 + C.sum id ∧ ∀ x ∈ C, x ≤ B ∧ 46 < x ∧ IsStrictPartitionNumber x ∧ (∀ s ∈ strictPartitionSeed, ¬ s ∣ x) ∧ (∀ d : ℕ, 46 < d → IsStrictPartitionNumber d → d ∣ x → d = x)
```

### `strictPartitionExtension_finite_chains` (Lemma)
```lean
theorem strictPartitionExtension_finite_chains (n : ℕ) : ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = strictPartitionSeed ∧ upper 0 = 168 ∧ ∀ k : ℕ, k < n → StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))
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
