# Prior-art correction for PR #105 (`monotone-threshold2-exact`)

## What this note corrects

Accepted contribution PR #105 (`research/submissions/monotone-threshold2-exact.json`, theorem `HanselTh2.result`) proves in Lean, on pr-101's De Morgan formula model, that the minimum leaf size of a monotone formula for `Th_2^n` is

    g(n) = n(⌊log₂ n⌋ + 2) − 2^(⌊log₂ n⌋ + 1)

for every `n`. The record's novelty field says that "in the sources I checked I did not find this closed form for non-powers of two". That statement is inaccurate: the same number was already known, and the exact formula-size value follows from known results. This note records the prior art. It does not change the formal proof, the artifact or the record.

## The known result

Write `n = 2^p + R` with `p = ⌊log₂ n⌋` and `0 ≤ R < 2^p`. Then

    g(n) = n(p + 2) − 2^(p+1) = np + 2(n − 2^p) = np + 2R.

- **Bollobás and Scott (2007)** determined the minimum weight `h(n, 2)` of a biclique cover (separating system) of `K_n`: `h(n, 2) = np + 2R`. This is exactly `g(n)`. Reference: B. Bollobás and A. Scott, *Separating systems and oriented graphs of diameter two*, J. Combin. Theory Ser. B 97 (2007) 193–203, https://doi.org/10.1016/j.jctb.2006.04.007.
- **Churchill and Nagle** extended this to the exact value `h(n, k)` for covers of `k`-sets: G. Churchill, *On Extending Hansel's Theorem to Hypergraphs*, PhD dissertation, University of South Florida (2017), https://digitalcommons.usf.edu/etd/7008; published as G. Churchill and B. Nagle, *Bipartite Hansel results for hypergraphs*, European J. Combin. 89 (2020) 103136, https://doi.org/10.1016/j.ejc.2020.103136. Their paper also restates the Bollobás–Scott formula as Theorem 1.2.

## How the exact formula-size value follows

PR #105's representation lemma (`HanselTh2.rep`) turns any monotone formula that rejects every unit vector and accepts every weight-two vector into a disjoint biclique cover of `K_n` whose weight is at most the formula's leaf size. So the monotone formula size of `Th_2^n` is at least `h(n, 2)`, which is `np + 2R` by Bollobás–Scott. The balanced construction `T(l) = T(l₁) ∨ T(l₂) ∨ (OR l₁ ∧ OR l₂)` achieves `g(n) = np + 2R` leaves. Hence the exact value `L₊(Th_2^n) = np + 2R` follows from the classical Krichevskii/Hansel reduction to biclique covers together with Bollobás–Scott.

PR #105's own lower bound (Kraft-form Hansel lemma plus the discrete tangent `2^(−k) ≥ 2^(−t−1)(t + 2 − k)`) is an independent, kernel-checked proof of the same inequality. What is new in PR #105 is the formalization on pr-101's model and the monotone KW corollary, not the closed form itself.

## Status

- The formal statement and proof of `HanselTh2.result` are unchanged and remain correct.
- The novelty sentence in PR #105's record should be read with this note: the exact value for all `n` is due, via biclique covers, to Bollobás–Scott (2007).
