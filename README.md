# sun-s-strict-partition-conjecture

Lean 4 (v4.37.1) project on Sun’s Strict Partition Conjecture: every positive integer is a sum of distinct strict partition numbers forming a divisibility antichain. Proof remains open.

> [!NOTE]
> **Verification Status: Partial Progress** — `12` declaration(s) verified by Lean `4.37.1`, `1` proof draft(s) included, and `9` open goal(s) documented below.

## Mathematical Goal

Sun’s Strict Partition Conjecture (proposed by Zhi-Wei Sun on April 14, 2023):
Every positive integer can be expressed as a sum of strict partition numbers such that no summand divides another.

- **Assumptions:** Domain: positive integers (n ∈ ℕ, n ≥ 1). Antichain divisibility condition: summands form a finite set of strict partition numbers in which no distinct element divides another (∀ a ≠ b in the sum, ¬(a ∣ b)).
- **Conventions:** Let q(n) denote the number of ways of writing n as a sum of distinct positive integers. (The sequence begins 1,1,2,2,3,4,5,6,8,10,12,15,18,22,27,32,…) (OEIS A000009).
- **Reference:** https://mathoverflow.net/questions/444761/a-representation-problem-involving-strict-partition-numbers · https://oeis.org/A000009 · https://lefttosolve.com/p/oeis-a000009
- **Toolchain:** Lean `4.37.1` · Exported `2026-12-24` via Proofdesk

## What Has Been Achieved

Partial Lean 4 (v4.37.1) formalization establishing 12 Lean-verified declarations and 1 included proof draft, with 9 remaining subgoals documented as open obligations.

### Lean-Verified Results
- **`strictPartitionExtension_certificate_erase`** (*Lemma*): Checked by Lean 4.
- **`divisibilityAntichain_of_subset`** (*Lemma*): Checked by Lean 4.
- **`divisibilityAntichain_insert`** (*Lemma*): Checked by Lean 4.
- **`coversBySubsetSums_insert`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionSeed_values`** (*Special case*): Checked by Lean 4.
- **`strictPartitionSeed_antichain`** (*Special case*): Checked by Lean 4.
- **`strictPartitionSeed_covers`** (*Special case*): Checked by Lean 4.
- **`strictPartitionPrefix_verified`** (*Special case*): Checked by Lean 4.
- **`strictPartitionPrefix_representation`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_preserves`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_bound`** (*Lemma*): Checked by Lean 4.
- **`strictPartitionExtension_of_admissible`** (*Lemma*): Checked by Lean 4.

### Included Proof Drafts (Pending Clean Recheck)
- **`strictPartitionExtension_append`** (*lemma*): Proof term included; run `lake build` to verify.

### Remaining Open Goals
- **`strictPartitionExtension_finite_successors`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionExtension_chain_of_certificate`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionChain_invariants`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionExtension_finite_chains`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionExtension_unbounded_successor`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionExtension_infinite_of_finite`** (*lemma*): Formal statement specified; proof still open.
- **`strictPartitionExtensionChain`** (*lemma*): Formal statement specified; proof still open.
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
| `strictPartitionExtension_certificate_erase` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `divisibilityAntichain_of_subset` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `divisibilityAntichain_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `coversBySubsetSums_insert` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionSeed_values` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionSeed_antichain` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionSeed_covers` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionPrefix_verified` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionPrefix_representation` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_preserves` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_bound` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_of_admissible` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `strictPartitionExtension_append` | Lemma | Draft included | run `lake build` |

## Remaining Open Goals

### `strictPartitionExtension_finite_successors` (Lemma)
```lean
theorem strictPartitionExtension_finite_successors (L U : ℕ) (s : Finset ℕ) : Set.Finite {p : Finset ℕ × ℕ | StrictPartitionExtension L U p.2 s p.1}
```

### `strictPartitionExtension_chain_of_certificate` (Lemma)
```lean
theorem strictPartitionExtension_chain_of_certificate (A : Finset ℕ) (hpos : ∀ x ∈ A, 0 < x) (hval : ∀ x ∈ A, IsStrictPartitionNumber x) (hdis : Disjoint A strictPartitionSeed) (hanti : DivisibilityAntichain (strictPartitionSeed ∪ A)) (hbudget : ∀ x ∈ A, x ≤ 117 + (A.filter (fun y => y < x)).sum id) : ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = strictPartitionSeed ∧ upper 0 = 168 ∧ sets A.card = strictPartitionSeed ∪ A ∧ upper A.card = 168 + A.sum id ∧ ∀ k : ℕ, k < A.card → StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))
```

### `strictPartitionChain_invariants` (Lemma)
```lean
theorem strictPartitionChain_invariants (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ) (hseed : sets 0 = strictPartitionSeed) (hupper : upper 0 = 168) (hstep : ∀ k : ℕ, StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))) (k : ℕ) : (∀ a ∈ sets k, IsStrictPartitionNumber a) ∧ DivisibilityAntichain (sets k) ∧ CoversBySubsetSums (sets k) 52 (upper k) ∧ 168 + k ≤ upper k
```

### `strictPartitionExtension_finite_chains` (Lemma)
```lean
theorem strictPartitionExtension_finite_chains (n : ℕ) : ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = strictPartitionSeed ∧ upper 0 = 168 ∧ ∀ k : ℕ, k < n → StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))
```

### `strictPartitionExtension_unbounded_successor` (Lemma)
```lean
theorem strictPartitionExtension_unbounded_successor (s : Finset ℕ) (U : ℕ) (h : ∀ n : ℕ, ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = s ∧ upper 0 = U ∧ ∀ k : ℕ, k < n → StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))) : ∃ (t : Finset ℕ) (V : ℕ), StrictPartitionExtension 52 U V s t ∧ ∀ n : ℕ, ∃ (sets : ℕ → Finset ℕ) (upper : ℕ → ℕ), sets 0 = t ∧ upper 0 = V ∧ ∀ k : ℕ, k < n → StrictPartitionExtension 52 (upper k) (upper (k + 1)) (sets k) (sets (k + 1))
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
