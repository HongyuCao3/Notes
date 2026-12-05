# Matrix Analysis for Machine Learning — Index

> Notes for the matrix analysis lecture series (slides in Chinese, notes in English).
> Slides & course map: `E:\Matrix Analysis Learning`(课程地图与进度.md is the authoritative progress file).
> Organised by topic rather than by lecture: one note per concept, extended as the course goes.
> Sibling series: [Functional Analysis for Machine Learning](../Functional%20Analysis/Functional%20Analysis%20for%20Machine%20Learning.md) — norms, completeness, and (upcoming) Hilbert spaces are shared infrastructure; matrix norms (M10) will continue [Normed Spaces](../Functional%20Analysis/Normed%20Spaces.md) rather than restart it.

## Topic notes

- [Four Fundamental Subspaces and Rank](Four%20Fundamental%20Subspaces%20and%20Rank.md) — column/null/row/left-null spaces, rank–nullity, orthogonal complements, solvability of $Ax=b$, notation interfaces LA/stats/DL (M1)
- [Orthogonal Projection and Least Squares](Orthogonal%20Projection%20and%20Least%20Squares.md) — normal equations, projector $P$ and $I-P$, invertibility & PSD-ness of $A^{\mathsf T}A$, $P=QQ^{\mathsf T}$ and QR, rank-deficient case, regression interface (M2)

## Course map (~20 lectures)

| Stage | Lectures | Topics |
|---|---|---|
| 0 · Bridge | M1–M2 | four fundamental subspaces & rank; orthogonal projection & least squares |
| 1 · Spectral theory | M3–M7 | eigendecomposition, spectral theorem & Rayleigh quotient, Courant–Fischer, PSD matrices, matrix functions |
| 2 · SVD & norms | M8–M12 | SVD geometry, Eckart–Young low-rank approximation, matrix norms & duality, conditioning, pseudoinverse |
| 3 · Perturbation | M13–M16 | Weyl, Davis–Kahan, Wedin, Gershgorin & spectral radius |
| 4 · AI topics | M17+ | TBD: graph Laplacian & spectral clustering, LoRA/low-rank, matrix concentration, Perron–Frobenius |

## Progress

- M1 four fundamental subspaces & rank — slides done, notes done
- M2 orthogonal projection & least squares — slides done, notes done
- M3 eigendecomposition & diagonalisability — next

## Open threads

- Notation-collision remark (LA $Ax=b$ vs DL $y=Wx+b$) is recorded in the M1 note §7; consider a dedicated concept-clarification note if it grows.
- Stage-4 topic selection pending (candidates & recommended priority recorded in 课程地图与进度.md).
