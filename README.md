# sun-s-strict-partition-conjecture

Lean 4 (v4.37.1) partial formalization of Sun’s Strict Partition Conjecture, with verified finite cases, divisibility antichains, and conditional reductions to extension chains. The full conjecture remains open.

> [!NOTE]
> **Verification Status: Partial Progress** — `50` declaration(s) verified by Lean `4.37.1`, and `5` open goal(s) documented below.

## Mathematical Goal

Sun’s Strict Partition Conjecture (proposed by Zhi-Wei Sun on April 14, 2023):
Every positive integer can be expressed as a sum of strict partition numbers such that no summand divides another.

- **Assumptions:** Domain: positive integers (n ∈ ℕ, n ≥ 1). Antichain divisibility condition: summands form a finite set of strict partition numbers in which no distinct element divides another (∀ a ≠ b in the sum, ¬(a ∣ b)).
- **Conventions:** Let q(n) denote the number of partitions of n into distinct positive integers, with q(0) = 1. The sequence begins 1, 1, 2, 2, 3, 4, 5, 6, 8, 10, 12, 15, 18, 22, 27, 32, … (OEIS A000009). In Lean, strictPartitionCount n counts subsets of {1, …, n} whose sum is n. IsStrictPartitionNumber a means ∃ k : ℕ, strictPartitionCount k = a. DivisibilityAntichain s means that no distinct elements a, b ∈ s satisfy a ∣ b. CoversBySubsetSums s L U means that every integer in the inclusive interval [L,U] is the sum of a subset of s. A dyadic block [M,2M) includes M and excludes 2M.
- **Reference:** https://mathoverflow.net/questions/444761/a-representation-problem-involving-strict-partition-numbers · https://oeis.org/A000009 · https://lefttosolve.com/p/oeis-a000009
- **Toolchain:** Lean `4.37.1` · Exported `2026-12-26` via Proofdesk

## What Has Been Achieved

**Conjecture.** Every positive integer is a sum of distinct strict partition numbers (OEIS A000009) such that no summand divides another.

**Machine-checked in Lean.** Verified generating-product identities, digit extraction formulas, and monotonicity of strict partition counts. Proved representations for every integer from 1 to 51 and established that the strict partition counts at indices 10–18 form a divisibility antichain whose subset sums cover 52–168.

**Verified extension machinery.** Proved that admissible insertions preserve the antichain and extend interval coverage. Established an 11-element extension certificate, finite chains of up to 11 steps, conditional constructions using counting and sum bounds, and the implication from arbitrarily long finite chains to an infinite chain.

**Open goals.** The required uniform sum bound for divisibility-minimal candidates remains unproved, as do arbitrarily long finite chains, an infinite extension chain from the seed, the general representation theorem for all n ≥ 52, and the full conjecture. No uncompiled proof drafts are included.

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
| `strictPartitionExtension_survivor_of_count` | Lemma | Verified by Lean ✓ | none |
| `half_budget_reverse_dvd_iff_zero` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_large_divisor_cases` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_mass_fresh` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_minimal_compat` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExpansion` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionFoldProduct` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `divisibilityAntichain_of_subset` | Lemma | Verified by Lean ✓ | none |
| `divisibilityAntichain_insert` | Lemma | Verified by Lean ✓ | none |
| `coversBySubsetSums_insert` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionSeed_values` | Case | Verified by Lean ✓ | none |
| `strictPartitionSeed_antichain` | Case | Verified by Lean ✓ | none |
| `strictPartitionSeed_covers` | Case | Verified by Lean ✓ | none |
| `strictPartitionPrefix_verified` | Case | Verified by Lean ✓ | none |
| `dyadic_divisibility_antichain` | Lemma | Verified by Lean ✓ | none |
| `half_budget_strict_bounds` | Lemma | Verified by Lean ✓ | none |
| `half_budget_union_zero_iff` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_half_budget_insert` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_poly_decode` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_monotone` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_mono` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionDigit` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionPrefix_representation` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_certificate_insert_valid` | Lemma | Verified by Lean ✓ | none |
| `half_budget_reverse_avoidance_iff` | Lemma | Verified by Lean ✓ | none |
| `half_budget_positive_and_larger` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_mod_decode` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_preserves` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_bound` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_of_admissible` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_append` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_chain_truncate` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_certificates_of_invariant` | Lemma | Verified by Lean ✓ | none |
| `half_budget_pair_compat_iff` | Lemma | Verified by Lean ✓ | none |
| `half_budget_reverse_of_union_nonzero` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_minimal_anchor` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_finite_successors` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_chain_of_certificate` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_filtered_survivor` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionChain_invariants` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_finite_of_large_certificate` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_filtered_insert` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_finite_of_minimal_mass` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_unbounded_successor` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_finite_of_filtered_count` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_finite_eleven` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_infinite_of_finite` | Lemma | Verified by Lean ✓ | none |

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
