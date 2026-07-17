# Exact low-level covariance laws and a level-four rank theorem for the log-signature of a planar Brownian bridge

**Author:** Guangyu Wang · billgywang@gmail.com

This repository contains the paper, LaTeX source, and the reproduction code for the exact
low-level distributional structure of the **log-signature of a 2-dimensional Brownian
bridge** (a based loop).

---

## What the paper proves

Fixing the geometric (Stratonovich) rough-path lift and the Hall/Dynkin normalization,
we compute several exact laws, level by level, via a Fourier–Wick reduction of the bridge
Karhunen–Loève expansion to Euler/zeta sums.

| level | result | status |
|---|---|---|
| 2 | Lévy area `A`: sech² density, cumulants, **Var(A) = 1/12** | exact (classical base) |
| 3 | isotropic Lie 2-vector `V`: **Var(V₁) = Var(V₂) = 1/80**, Cov = 0 | **exact, main result** (the π⁴'s cancel → rational) |
| 4 | scalar ⊕ spin-2 doublet: **rank Cov(log L₄) = 3** | **exact rank theorem** |
| all | **E[log Lₙ] = 0** (time-reversal symmetry) | exact structural identity |

The **level-4 variance constants** λ_s ≈ 0.053, λ_d ≈ 0.020 (trace ≈ 0.093) are given
**only numerically**; their exact *period class* is left **open** (a formal
denominator-degree-8 lattice sum; possibly rational, possibly carrying ζ(3)ζ(5)-type
colored-MZV terms).

### A caught bug worth reading about

An earlier draft reported a nonzero scalar mean `E[log L₄] ≈ 5×10⁻³`. **This was a
discretization artifact**: a left-endpoint (Itô) grid cumsum has an `O(1/N_g)` bias. The
exact (grid-free) kernel gives `Σ_{a,c} J₄(a,a,c,c) = 0` identically, and time-reversal
proves `E[log Lₙ] = 0` exactly. The scripts `reversal_test2.py`, `mean_exact.py`,
`mc_check.py` document the diagnosis; `exact_kernel.py` is the fix. See the paper's
Proposition 5.1 and Appendix C.

---

## Repository layout

```
paper/   Paper2.pdf, Paper2.tex, Paper2_source.md (markdown master)
code/    exact computations, Wick machinery, verification (see below)
build/   mk2pdf.py — markdown→PDF preprocessor
```

## Key scripts

| script | purpose |
|---|---|
| `exact_paths.py` | **exact** piecewise-linear log-signatures (segment exp, BCH, all in ℚ); Hall coordinates of the three rank-witness loops (det = 5/288) |
| `exact_kernel.py` | **grid-free** ordered-cosine kernels J₂, J₄ (exact symbolic integrator); reproduces J₂ closed form and 1/80 |
| `crosscheck.py` | symbolic cross-checks of the 1/80 assembly (Hall det 5/288, UD block, ζ-value cancellations) |
| `trace_deg8.py` | deterministic degree-8 Wick machinery for Cov(log L₄) (`var_word`, `cov_word`, `mean`, `second`) |
| `trace_dense.py`, `trace_eigs.py` | dense-cutoff trace + eigenvalue extrapolation |
| `p2_numbers.py` | the λ_s(M), λ_d(M) cutoff table and the (now-corrected) mean check |
| `reversal_test2.py` | time-reversal identity `log L₄(reverse) = −log L₄` on exact PL loops → **E[log L₄] = 0** |
| `mean_exact.py` | Itô/grid vs exact-kernel diagnosis of the spurious mean (`Σ J₄(a,a,c,c)`) |
| `mc_check.py` | Monte-Carlo cross-check (shows the same grid bias) |
| `dbridge_level3.py` | level-3 Fourier–Wick reduction to Euler sums |
| `cf_density.py`, `cf_moments.py` | Lévy-area characteristic function / sech² density / cumulants |
| `bridge_sim.py`, `bm_vs_bridge.py` | bridge simulation; level-2 BM-vs-bridge comparison (1/4 vs 1/12) |
| `hall_ud.py`, `sig4.py`, `level4_rank.py`, `level4_trace.py` | Hall coordinates, level-4 signatures, rank / trace |

## Reproduce the headline numbers

```bash
pip install -r requirements.txt
cd code
python crosscheck.py        # symbolic: Var(V₁) = 1/80  (all π's cancel)
python exact_paths.py       # exact Hall coords; rank-witness determinant 5/288
python reversal_test2.py    # E[log Lₙ] = 0 (reversal identity, exact PL loops)
python mean_exact.py        # exact kernel: Σ J₄(a,a,c,c) = 0; grid bias = O(1/N_g)
python p2_numbers.py        # λ_s(M), λ_d(M) cutoff table (exact kernel)
```
> Scripts are meant to be run **from inside `code/`** (several load sibling scripts by
> relative path, e.g. `reversal_test2.py` uses `exact_paths.py` and `trace_deg8.py`).

Each numerical script reproduces `Var(V₁) = 1/80` at level 3 as a built-in self-check.

### Rebuild the PDF

```bash
python build/mk2pdf.py paper/Paper2_source.md \
    "Exact low-level covariance laws and a level-four rank theorem for the log-signature of a planar Brownian bridge" \
    paper/Paper2_pre.md
cd paper && pandoc Paper2_pre.md -o Paper2.pdf --pdf-engine=pdflatex
```
(requires `pandoc` and a TeX distribution with `lmodern`.)

## Object caveat

These are coordinate iterated integrals of one planar path — real-valued, scale-covariant
functionals. They are **not** the integer, scale-invariant Milnor invariants of a spatial
link; no such identification is made. (The companion paper on random Milnor invariants is a
separate repository.)

## License

MIT — see `LICENSE`.
