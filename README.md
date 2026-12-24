# sun-s-strict-partition-conjecture

Lean 4 (v4.37.1) project on Sun’s Strict Partition Conjecture: every positive integer is a sum of distinct strict partition numbers forming a divisibility antichain. Proof remains open.

> [!NOTE]
> **Verification Status: Partial Progress** — `3` declaration(s) verified by Lean `4.37.1`, `1` proof draft(s) included, and `9` open goal(s) documented below.

## Mathematical Goal

Sun’s Strict Partition Conjecture (proposed by Zhi-Wei Sun on April 14, 2023):
Every positive integer can be expressed as a sum of strict partition numbers such that no summand divides another.

- **Assumptions:** Domain: positive integers (n ∈ ℕ, n ≥ 1). Antichain divisibility condition: summands form a finite set of strict partition numbers in which no distinct element divides another (∀ a ≠ b in the sum, ¬(a ∣ b)).
- **Conventions:** Let q(n) denote the number of ways of writing n as a sum of distinct positive integers. (The sequence begins 1,1,2,2,3,4,5,6,8,10,12,15,18,22,27,32,…) (OEIS A000009).
- **Reference:** https://mathoverflow.net/questions/444761/a-representation-problem-involving-strict-partition-numbers · https://oeis.org/A000009 · https://lefttosolve.com/p/oeis-a000009
- **Toolchain:** Lean `4.37.1` · Exported `2026-12-24` via Proofdesk

## What Has Been Achieved

Partial Lean 4 (v4.37.1) formalization establishing 3 Lean-verified declarations and 1 included proof draft, with 9 remaining subgoals documented as open obligations.

### Lean-Verified Results
- **`divisibilityAntichain_of_subset`** (*Lemma*): Checked by Lean 4.
- **`divisibilityAntichain_insert`** (*Lemma*): Checked by Lean 4.
- **`coversBySubsetSums_insert`** (*Lemma*): Checked by Lean 4.

### Included Proof Drafts (Pending Clean Recheck)
- **`strictPartitionSeed_values`** (*case*): Proof term included; run `lake build` to verify.

### Remaining Open Goals
- **`strictPartitionSeed_antichain`** (*case*): Formal statement specified; proof still open.
- **`strictPartitionSeed_covers`** (*case*): Formal statement specified; proof still open.
- **`strictPartitionPrefix_verified`** (*case*): Formal statement specified; proof still open.
- **`strictPartitionPrefix_representation`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionExtension_preserves`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionExtensionChain`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionChain_invariants`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionTail_representation`** (*lemma*): Formal statement specified; proof still open.
- **`sunStrictPartitionConjecture`** (*target*): Formal statement specified; proof still open.

## Exported Declarations (`FormalProof/Proofs.lean`)

| Declaration | Kind | Status | Audited Axioms |
| --- | --- | --- | --- |
| `strictPartitionCount` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `DivisibilityAntichain` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `CoversBySubsetSums` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionSeed` | Definition | Verified | `Quot.sound`, `propext` |
| `IsStrictPartitionNumber` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `StrictPartitionExtension` | Definition | Verified | `Classical.choice`, `Quot.sound`, `propext` |
| `divisibilityAntichain_of_subset` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `divisibilityAntichain_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `coversBySubsetSums_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionSeed_values` | Case | Draft included | run `lake build` |

## Remaining Open Goals

### `strictPartitionSeed_antichain` (Case)
```lean
theorem strictPartitionSeed_antichain : DivisibilityAntichain strictPartitionSeed
```

### `strictPartitionSeed_covers` (Case)
```lean
theorem strictPartitionSeed_covers : CoversBySubsetSums strictPartitionSeed 52 168
```

### `strictPartitionPrefix_verified` (Case)
```lean
theorem strictPartitionPrefix_verified : ∀ n ∈ Finset.Icc (1 : ℕ) 51, ∃ t ∈ ((Finset.range 19).image strictPartitionCount).powerset, DivisibilityAntichain t ∧ t.sum id = n
```

### `strictPartitionPrefix_representation` (Lemma)
```lean
theorem strictPartitionPrefix_representation (n : ℕ) (hn : 1 ≤ n) (hsmall : n ≤ 51) : ∃ t : Finset ℕ, (∀ a ∈ t, IsStrictPartitionNumber a) ∧ DivisibilityAntichain t ∧ t.sum id = n
```

### `strictPartitionExtension_preserves` (Lemma)
```lean
theorem strictPartitionExtension_preserves {L U V : ℕ} {s t : Finset ℕ} (hext : StrictPartitionExtension L U V s t) (hvalues : ∀ a ∈ s, IsStrictPartitionNumber a) (hanti : DivisibilityAntichain s) (hcover : CoversBySubsetSums s L U) : (∀ a ∈ t, IsStrictPartitionNumber a) ∧ DivisibilityAntichain t ∧ CoversBySubsetSums t L V ∧ U + 1 ≤ V
```

### `strictPartitionExtensionChain` (Lemma)
```lean
theorem strictPartitionExtensionChain : ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = strictPartitionSeed ∧ upper 0 = 168 ∧ ∀ k : ℕ, StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))
```

### `strictPartitionChain_invariants` (Lemma)
```lean
theorem strictPartitionChain_invariants (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ) (hseed : sets 0 = strictPartitionSeed) (hupper : upper 0 = 168) (hstep : ∀ k : ℕ, StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))) (k : ℕ) : (∀ a ∈ sets k, IsStrictPartitionNumber a) ∧ DivisibilityAntichain (sets k) ∧ CoversBySubsetSums (sets k) 52 (upper k) ∧ 168 + k ≤ upper k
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
