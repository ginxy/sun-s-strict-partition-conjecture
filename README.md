# sun-s-strict-partition-conjecture

Lean 4 + Mathlib formalization [Partial (177 verified, 8 open)]: Sun's Strict Partition Conjecture (Zhi-Wei Sun, 2023)

> [!NOTE]
> **Verification Status: Partial Progress** — `177` declaration(s) verified by Lean `4.37.1`, and `8` open goal(s) documented below.

## Mathematical Goal

Sun’s Strict Partition Conjecture (proposed by Zhi-Wei Sun on April 14, 2023):
Every positive integer can be expressed as a sum of strict partition numbers such that no summand divides another.

- **Assumptions:** Domain: positive integers (n ∈ ℕ, n ≥ 1). Antichain divisibility condition: summands form a finite set of strict partition numbers in which no distinct element divides another (∀ a ≠ b in the sum, ¬(a ∣ b)).
- **Conventions:** Let q(n) denote the number of partitions of n into distinct positive integers, with q(0) = 1. The sequence begins 1, 1, 2, 2, 3, 4, 5, 6, 8, 10, 12, 15, 18, 22, 27, 32, … (OEIS A000009). In Lean, strictPartitionCount n counts subsets of {1, …, n} whose sum is n. IsStrictPartitionNumber a means ∃ k : ℕ, strictPartitionCount k = a. DivisibilityAntichain s means that no distinct elements a, b ∈ s satisfy a ∣ b. CoversBySubsetSums s L U means that every integer in the inclusive interval [L,U] is the sum of a subset of s. A dyadic block [M,2M) includes M and excludes 2M.
- **Reference:** https://mathoverflow.net/questions/444761/a-representation-problem-involving-strict-partition-numbers · https://oeis.org/A000009 · https://lefttosolve.com/p/oeis-a000009
- **Toolchain:** Lean `4.37.1` · Exported `2026-12-29` via Proofdesk

## What Has Been Achieved

### Key Machine-Verified Mathematical Milestones
- **Unconditional finite coverage:** Proved Sun's Strict Partition Conjecture for all integers `1 ≤ n ≤ 18,151` (`strictPartition_representation_1_to_18151`), and constructed a verified 32-step antichain extension chain covering up to `2,041,739` (`strictPartitionExtension_chain_32`, `strictPartitionExtension_minimal_mass_below_2041688`).
- **Parity-separated even pool & antichain exchange:** Verified a 20-element even strict-partition antichain covering all `15,950` consecutive even integers in `[38, 31936]` (`strictEvenPool_certificate`), odd-translate/pair/pentagonal representations, and general antichain exchange insertion (`strictPartition_antichain_exchange_insert`, `subsetSum_witness_exchange`).
- **Modular & parity characterizations:** Proved Euler's pentagonal parity characterization `¬(2 ∣ q(n)) ↔ n ∈ Set.range pentagonal` (`strictPartitionCount_odd_iff_pentagonal`), scale-169 invariance mod 4 `q(169n + 7) % 4 = q(n) % 4` (`strictPartitionCount_mod_four_scale169`), and unboundedness of strict partition numbers in both `1 (mod 4)` and `2 (mod 4)` (`strictPartitionCount_one_mod_four_unbounded`, `strictPartitionCount_two_mod_four_unbounded`).
- **Quantitative growth, divisor-window charging & arbitrarily large antichains:** Proved `q(n + 1) ≤ 2 * q(n)` (`strictPartitionCount_succ_le_two_mul`), the sharp elementary bound `q(n + 1) / q(n) ≤ 1 + O(1/√n)` (`strictPartitionCount_successive_growth`, `strictPartitionCount_ratio_bound`, `strictPartitionCount_narrow_window`), window divisor charging (`strictPartitionCount_window_charge`, `strictPartition_minimal_window_supply`), contiguous window antichains (`strictPartitionCount_window_antichain`), and the existence of arbitrarily large strict-partition divisibility antichains (`strictPartitionCount_arbitrarily_large_antichains`).
- **Single-bottleneck reduction:** Reduced the full conjecture (`sunStrictPartitionConjecture`) through verified conditional bridges (`aux_uncovered_canonical_half_escape_of_sparse_jump` → `aux_uncovered_budget_of_canonical_half_escape` → `strictPartitionExtension_minimal_mass_of_uncovered_budget` → `strictPartitionExtension_finite_of_minimal_mass` → `strictPartitionExtension_infinite_of_finite`) to one focused open lemma: `strictPartition_minimal_sparse_jump`.

Partial Lean 4 (v4.37.1) formalization establishing 177 Lean-verified declarations, with 8 remaining subgoals documented as open obligations.

### Lean-Verified Results
- **`strictPartitionExtension_certificate_erase`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_certificate_insert_budget`** (*Lemma*): Checked by Lean 4.
- **`dyadic_pair_budget`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_survivor_of_count`** (*Lemma*): Checked by Lean 4.
- **`half_budget_reverse_dvd_iff_zero`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_large_divisor_cases`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_mass_fresh`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_minimal_compat`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExpansion`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionFoldProduct`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_digit_add`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_digit_shift`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_row_stable`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_row_mono`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_pair_mass`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_interval_card`** (*Lemma*): Checked by Lean 4.
- **`aux_budget_prefix_lower`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_large_divisor_tail_bound`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_dyadic_slab`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_incidence_charge`** (*Lemma*): Checked by Lean 4.
- **`aux_odd_partition_block_weight`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_euler_product_trunc`** (*Lemma*): Checked by Lean 4.
- **`aux_anisotropic_mod13`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_theta_inv_mod4`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_pentagonal_sq_iff`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_mod4_symmetric_sum`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_mod4_linear_prod`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_boundary_recover`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_boundary_lower`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_support_card_bound`** (*Lemma*): Checked by Lean 4.
- **`stride6_quadratic_growth`** (*Lemma*): Checked by Lean 4.
- **`strict_quadratic_scale13_iff`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_budget_insert_any`** (*Lemma*): Checked by Lean 4.
- **`strictEvenBase_run`** (*Lemma*): Checked by Lean 4.
- **`strictEvenRun_grow`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_seed_exchanges`** (*Lemma*): Checked by Lean 4.
- **`subsetSum_witness_exchange`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_even_seed_run`** (*Lemma*): Checked by Lean 4.
- **`divisibilityAntichain_of_subset`** (*Lemma*): Checked by Lean 4.
- **`divisibilityAntichain_insert`** (*Lemma*): Checked by Lean 4.
- **`coversBySubsetSums_insert`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionSeed_values`** (*Special case*): Checked by Lean 4.
- **`strictPartitionSeed_antichain`** (*Special case*): Checked by Lean 4.
- **`strictPartitionSeed_covers`** (*Special case*): Checked by Lean 4.
- **`strictPartitionPrefix_verified`** (*Special case*): Checked by Lean 4.
- **`dyadic_divisibility_antichain`** (*Lemma*): Checked by Lean 4.
- **`half_budget_strict_bounds`** (*Lemma*): Checked by Lean 4.
- **`half_budget_union_zero_iff`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_half_budget_insert`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_poly_decode`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_monotone`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_mono`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionDigit`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_linear_lower`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_digit_decode`** (*Lemma*): Checked by Lean 4.
- **`aux_budget_interval_upper`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_closure_prefix`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_closure_mem`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_large_part_lower`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionSeed_odd_avoidance`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionSeed_avoid_of_odd`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_succ_le_two_mul`** (*Lemma*): Checked by Lean 4.
- **`odd_triadic_divisibilityAntichain`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_form_scale13_iff`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_pentagonal_injective`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_mod4_nilpotent_prod`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_boundary_mark_injective`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_boundary_card`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_boundary_lower_mark`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_boundary_size`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_mass_growth`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_antichain_insert_iff`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_8808_anchor_compatible`** (*Lemma*): Checked by Lean 4.
- **`aux_antichain_double_digit`** (*Lemma*): Checked by Lean 4.
- **`aux_seed_double_compat`** (*Lemma*): Checked by Lean 4.
- **`strictEvenPool_certificate`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_even_odd_insert`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionPrefix_representation`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_certificate_insert_valid`** (*Lemma*): Checked by Lean 4.
- **`half_budget_reverse_avoidance_iff`** (*Lemma*): Checked by Lean 4.
- **`half_budget_positive_and_larger`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_mod_decode`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_list_digits`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_minimal_prefix`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_diag_eq_count`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_index_minimal_iff`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_minimal_eligible_divisor`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_digit_bounds_of_prefix_pairs`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_failure_saturates`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_budget_half_bound`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_canonical_half_escape_of_two_stage_growth`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionSeed_avoid_of_coprime_six`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_half_interval`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_pentagonal_scale169_iff`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_mod4_trunc_dvd`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_boundary_incidence`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_boundary_difference`** (*Lemma*): Checked by Lean 4.
- **`aux_seed_double_interval`** (*Lemma*): Checked by Lean 4.
- **`strictEvenPool_odd_translate`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_antichain_exchange_insert`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_even_antichain_odd_insert`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_preserves`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_bound`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_of_admissible`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_append`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_chain_truncate`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_certificates_of_invariant`** (*Lemma*): Checked by Lean 4.
- **`half_budget_pair_compat_iff`** (*Lemma*): Checked by Lean 4.
- **`half_budget_reverse_of_union_nonzero`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_minimal_anchor`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_mass_at_jump`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_prefix_pairs_of_minimal_value_pairs`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_half_prefix_exact`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_half_prefix_list`** (*Lemma*): Checked by Lean 4.
- **`strictEvenPool_isStrictPartitionNumber`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_powerSeries_coeff`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_canonical_half_escape_below_45129`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_pentagonal_coeff_scale169`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_bootstrap_prefix`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_minimal_list_100`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_boundary_weight`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_strict_step`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_fresh_minimal_of_uncovered`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_finite_successors`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_chain_of_certificate`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_filtered_survivor`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_minimal_mass_of_digit_bounds`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_minimal_mass_below_anchor`** (*Lemma*): Checked by Lean 4.
- **`strictEvenPool_odd_antichain_representation`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_odd_iff_pentagonal`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_mod4_coeff_trunc`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_pentagonal_shift_scale169`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_fixed_lower_2041688`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_minimal_anchor_32`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_successive_growth`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_budget_of_canonical_half_escape`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_minimal_mass_of_uncovered_budget`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionChain_invariants`** (*Lemma*): Checked by Lean 4.
- **`strictEvenPool_odd_representation`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_8808_interval_representation`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_finite_of_large_certificate`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_filtered_insert`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_finite_of_minimal_mass`** (*Lemma*): Checked by Lean 4.
- **`strictEvenPool_odd_pair_representation`** (*Lemma*): Checked by Lean 4.
- **`strictEvenPool_pentagonal_representation`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_mod4_pentagonal_sum`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_minimal_mass_below_2041688`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_chain_32`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_failed_jump_exact`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_ratio_bound`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_unbounded_successor`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_representation_1_to_18151`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_finite_of_filtered_count`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_finite_eleven`** (*Lemma*): Checked by Lean 4.
- **`strictPartition_mod4_scale169`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_canonical_half_escape_of_sparse_jump`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_window_bound`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_infinite_of_finite`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_interval_mass`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_mod_four_scale169`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_narrow_window`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_first_failure_interval`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_two_mod_four_unbounded`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_common_divisor_window`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_minimal_mass_of_no_obstruction`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionCount_window_charge`** (*Lemma*): Checked by Lean 4.
- **`aux_uncovered_least_divisor_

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
| `strictPartitionExtension_mass_fresh` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_minimal_compat` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExpansion` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionFoldProduct` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_digit_add` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_digit_shift` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_row_stable` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_row_mono` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_pair_mass` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_interval_card` | Lemma | Verified by Lean ✓ | none |
| `aux_budget_prefix_lower` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_large_divisor_tail_bound` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_dyadic_slab` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_incidence_charge` | Lemma | Verified by Lean ✓ | none |
| `aux_odd_partition_block_weight` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_euler_product_trunc` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_anisotropic_mod13` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_theta_inv_mod4` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_pentagonal_sq_iff` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_mod4_symmetric_sum` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_mod4_linear_prod` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_boundary_recover` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_boundary_lower` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_support_card_bound` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `stride6_quadratic_growth` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strict_quadratic_scale13_iff` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_budget_insert_any` | Lemma | Verified by Lean ✓ | none |
| `strictEvenBase_run` | Lemma | Verified by Lean ✓ | none |
| `strictEvenRun_grow` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_seed_exchanges` | Lemma | Verified by Lean ✓ | `Quot.sound`, `propext` |
| `subsetSum_witness_exchange` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_even_seed_run` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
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
| `strictPartitionCount_monotone` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_mono` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionDigit` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_linear_lower` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_digit_decode` | Lemma | Verified by Lean ✓ | none |
| `aux_budget_interval_upper` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_closure_prefix` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_closure_mem` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_large_part_lower` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionSeed_odd_avoidance` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionSeed_avoid_of_odd` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_succ_le_two_mul` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `odd_triadic_divisibilityAntichain` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_form_scale13_iff` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_pentagonal_injective` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_mod4_nilpotent_prod` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_boundary_mark_injective` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_boundary_card` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_boundary_lower_mark` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_boundary_size` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_mass_growth` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_antichain_insert_iff` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_8808_anchor_compatible` | Lemma | Verified by Lean ✓ | none |
| `aux_antichain_double_digit` | Lemma | Verified by Lean ✓ | none |
| `aux_seed_double_compat` | Lemma | Verified by Lean ✓ | none |
| `strictEvenPool_certificate` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_even_odd_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionPrefix_representation` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_certificate_insert_valid` | Lemma | Verified by Lean ✓ | none |
| `half_budget_reverse_avoidance_iff` | Lemma | Verified by Lean ✓ | none |
| `half_budget_positive_and_larger` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_mod_decode` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_list_digits` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_minimal_prefix` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_diag_eq_count` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_index_minimal_iff` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_minimal_eligible_divisor` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_digit_bounds_of_prefix_pairs` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_failure_saturates` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_budget_half_bound` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_canonical_half_escape_of_two_stage_growth` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionSeed_avoid_of_coprime_six` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_half_interval` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_pentagonal_scale169_iff` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_mod4_trunc_dvd` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_boundary_incidence` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_boundary_difference` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_seed_double_interval` | Lemma | Verified by Lean ✓ | none |
| `strictEvenPool_odd_translate` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_antichain_exchange_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_even_antichain_odd_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_preserves` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_bound` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_of_admissible` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_append` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_chain_truncate` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_certificates_of_invariant` | Lemma | Verified by Lean ✓ | none |
| `half_budget_pair_compat_iff` | Lemma | Verified by Lean ✓ | none |
| `half_budget_reverse_of_union_nonzero` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_minimal_anchor` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_mass_at_jump` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_prefix_pairs_of_minimal_value_pairs` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_half_prefix_exact` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_half_prefix_list` | Lemma | Verified by Lean ✓ | none |
| `strictEvenPool_isStrictPartitionNumber` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_powerSeries_coeff` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_uncovered_canonical_half_escape_below_45129` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_pentagonal_coeff_scale169` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_uncovered_bootstrap_prefix` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_minimal_list_100` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_boundary_weight` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_strict_step` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_fresh_minimal_of_uncovered` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_finite_successors` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_chain_of_certificate` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_filtered_survivor` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_minimal_mass_of_digit_bounds` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_minimal_mass_below_anchor` | Lemma | Verified by Lean ✓ | none |
| `strictEvenPool_odd_antichain_representation` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_odd_iff_pentagonal` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_mod4_coeff_trunc` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_pentagonal_shift_scale169` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_uncovered_fixed_lower_2041688` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_minimal_anchor_32` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_successive_growth` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_uncovered_budget_of_canonical_half_escape` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_minimal_mass_of_uncovered_budget` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionChain_invariants` | Lemma | Verified by Lean ✓ | none |
| `strictEvenPool_odd_representation` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_8808_interval_representation` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_finite_of_large_certificate` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_filtered_insert` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_finite_of_minimal_mass` | Lemma | Verified by Lean ✓ | none |
| `strictEvenPool_odd_pair_representation` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictEvenPool_pentagonal_representation` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_mod4_pentagonal_sum` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_minimal_mass_below_2041688` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_chain_32` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_uncovered_failed_jump_exact` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_ratio_bound` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_unbounded_successor` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_representation_1_to_18151` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_finite_of_filtered_count` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_finite_eleven` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_mod4_scale169` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_uncovered_canonical_half_escape_of_sparse_jump` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_window_bound` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_infinite_of_finite` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionExtension_interval_mass` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_mod_four_scale169` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_narrow_window` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_first_failure_interval` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_two_mod_four_unbounded` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_common_divisor_window` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_minimal_mass_of_no_obstruction` | Lemma | Verified by Lean ✓ | none |
| `strictPartitionCount_window_charge` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_uncovered_least_divisor_capture` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_minimal_window_supply` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_uncovered_canonical_half_escape_of_separated_packing` | Lemma | Verified by Lean ✓ | none |
| `aux_uncovered_canonical_half_escape_of_dyadic_incidence` | Lemma | Verified by Lean ✓ | none |
| `strictPartition_minimal_sparse_jump_aux_hmono` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_odd_unbounded` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_window_nondivisibility` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_one_mod_four_unbounded` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartition_even_insert_odd` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_window_antichain` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionCount_arbitrarily_large_antichains` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |

## Remaining Open Goals

### `strictPartition_minimal_sparse_jump` (Lemma)
```lean
theorem strictPartition_minimal_sparse_jump (n : ℕ) (hn : 1020844 < strictPartitionCount n) : let T := (List.range (n + 1)).map strictPartitionCount; let M := (T.filter (fun a => decide (46 < a) && decide (∀ s ∈ strictPartitionSeed, ¬ s ∣ a) && T.all (fun d => decide (46 < d → d ∣ a → d = a)))).toFinset; (∀ a ∈ M, 2 * a < strictPartitionCount (n + 1)) → strictPartitionCount n ≤ 117 + M.sum id → strictPartitionCount (n + 1) ≤ 117 + M.sum id
```

### `aux_uncovered_canonical_half_escape` (Lemma)
```lean
theorem aux_uncovered_canonical_half_escape (B N : ℕ) (L : List ℕ) (C : Finset ℕ) (hB : 9329 ≤ B) (hN : N = 2 * B + 3) (hL : L = (List.range (N + 1)).map strictPartitionCount) (hC : C = ((L.filter (fun a => decide (46 < a) && decide (∀ s ∈ strictPartitionSeed, ¬ s ∣ a) && L.all (fun d => decide (46 < d → d ∣ a → d = a)))).toFinset.filter (fun x => 2 * x ≤ B))) (hfixed : B = 117 + C.sum id) (hbudget : ∀ x ∈ C, x ≤ 117 + (C.filter (fun y => y < x)).sum id) : ∃ x ∈ L, B < 2 * x ∧ x ≤ B ∧ (∀ s ∈ strictPartitionSeed, ¬ s ∣ x) ∧ (∀ a ∈ C, ¬ a ∣ x)
```

### `strictPartitionExtension_uncovered_budget` (Lemma)
```lean
theorem strictPartitionExtension_uncovered_budget (A : Finset ℕ) (hlarge : 9329 ≤ 117 + A.sum id) (hmin : ∀ x ∈ A, 46 < x ∧ IsStrictPartitionNumber x ∧ (∀ s ∈ strictPartitionSeed, ¬ s ∣ x) ∧ (∀ d : ℕ, 46 < d → IsStrictPartitionNumber d → d ∣ x → d = x)) (hbudget : ∀ x ∈ A, x ≤ 117 + (A.filter (fun y => y < x)).sum id) : ∃ k : ℕ, 46 < strictPartitionCount k ∧ strictPartitionCount k ≤ 117 + A.sum id ∧ (∀ s ∈ strictPartitionSeed, ¬ s ∣ strictPartitionCount k) ∧ (∀ a ∈ A, ¬ a ∣ strictPartitionCount k)
```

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
