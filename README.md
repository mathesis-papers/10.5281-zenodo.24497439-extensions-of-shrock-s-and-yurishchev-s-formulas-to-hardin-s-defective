# Extensions of Shrock's and Yurishchev's formulas to Hardin's defective-colouring recurrences

**Authors:** Haobo Ma, Wenlin Zhang

Extending Shrock's open-ladder formula (2000, equations (5.1)-(5.6)) and Yurishchev's double-chain block (2001, equation (9)), an exact defect-counting transfer proves R. H. Hardin's empirical recurrence in OEIS A229634, Formula, revision 9 (27 April 2021; first posted 27 September 2013), for every n >= 21. Its order eighteen and its starting index are sharp. The same construction proves every displayed row and column recurrence of the companion table A229637, with minimal eventual orders and sharp starting indices. A general defect-budget argument explains the cubed denominators. The two-column formulas of Colin Barker and the three- and four-column generating functions of R. J. Mathar and Barker follow as well.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24497440](https://doi.org/10.5281/zenodo.24497440)
- Concept DOI: [https://doi.org/10.5281/zenodo.24497439](https://doi.org/10.5281/zenodo.24497439)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [hardin229634-defective-colourings](https://mathesis-omega-research.apps.chrono-ai.fun/papers/hardin229634-defective-colourings?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Extensions of Shrock's and Yurishchev's formulas to Hardin's defective-colouring recurrences. Mathesis, version 2. https://doi.org/10.5281/zenodo.24497440

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9849c0d81bfe0a953a10ad37400f5b1b61f028b5/D5/S3/StatisticalMechanics/Potts/CrossedStripDefectsWide/HardinA229634Strip.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9849c0d81bfe0a953a10ad37400f5b1b61f028b5/D5/S3/StatisticalMechanics/Potts/CrossedStripDefectsWide/HardinA229634Strip.lean) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9849c0d81bfe0a953a10ad37400f5b1b61f028b5/D5/S3/StatisticalMechanics/Potts/CrossedStripDefectsWide/HardinA229634Strip.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9849c0d81bfe0a953a10ad37400f5b1b61f028b5/D5/S3/StatisticalMechanics/Potts/CrossedStripDefectsWide/HardinA229634Strip.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9849c0d81bfe0a953a10ad37400f5b1b61f028b5/D5/S3/StatisticalMechanics/Potts/CrossedStripDefectsWide/HardinA229634Strip.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9849c0d81bfe0a953a10ad37400f5b1b61f028b5/D5/S3/StatisticalMechanics/Potts/CrossedStripDefectsWide/HardinA229634Strip.lean) | No public receipt |
| Corollary (s7) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9849c0d81bfe0a953a10ad37400f5b1b61f028b5/D5/S3/StatisticalMechanics/Potts/CrossedStripDefectsWide/HardinA229634Strip.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
