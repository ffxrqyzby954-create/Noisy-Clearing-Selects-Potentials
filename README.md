# Noisy Clearing Selects Potentials

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 22, 2026

[Read the paper](Noisy_Clearing_Selects_Potentials.pdf) · [LaTeX source](Noisy_Clearing_Selects_Potentials.tex)

Bankruptcy losses can leave a financial network with several clearing vectors. This paper studies which one is selected when banks revise payment quotes locally and occasionally make mistakes.

## Results

- On weighted-reciprocal liability networks, the noisy-clearing chain has an exact Gibbs stationary law.
- The zero-noise limit selects maximizers of an explicit potential. A single minimum cut computes the selected clearing states.
- The selected state can be complete default even when the greatest clearing vector has full payment.
- A cycle condition characterizes exactly when the Gibbs representation exists.
- For directed networks, a resistance-tree formula gives the small-noise selection rule.
- A linear program with minimum-cut separation computes the least intervention that makes a target clearing state selected.

## Scope

The result addresses [D19 in the earlier MathFinLib survey](https://github.com/formal-applied-math/mathfinlib/blob/main/docs/open-problems.md) in the all-or-nothing, zero-recovery endpoint of clearing with bankruptcy costs. It does not claim a universal selection for partial recovery, fire sales, or cross-holdings.

## Build

Run `latexmk -pdf Noisy_Clearing_Selects_Potentials.tex` with a standard LaTeX distribution. The bibliography is embedded.

