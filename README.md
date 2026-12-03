# Complete Resolution of Makar-Limanov Problem 14 on Tensor Factorizations of Free Associative Algebras (`ARXM-30075`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

This repository resolves **Problem 14** (posed by Leonid Makar-Limanov) in *Open problems of the conference Automorphisms of Affine Spaces* ([arXiv:0909.1462v1](https://arxiv.org/abs/0909.1462v1), Radboud University Nijmegen, 2009):

> *Let $A, B$ be rings. Suppose that $A \otimes B = F_n$, a free associative algebra of rank $n$. Does it imply that $A, B$ are both free associative algebras too?*

We resolve the problem completely across all three standard algebraic settings, formalized in pure Lean 4 (`v4.36.0`) core and verified in pure Python:

---

## Summary of Main Results

| Setting | Verdict | Resolution & Key Witnesses |
|---|---|---|
| **Unital $k$-algebras** ($k$ any field, any $n \ge 0$, $\otimes = \otimes_k$, $F_n = k\langle x_0,\dots,x_{n-1}\rangle$) | **AFFIRMATIVE** (Theorem 1, `makar_limanov_field_algebras`) | Either $A \cong F_0 = k$ and $B \cong F_n$, or $B \cong F_0 = k$ and $A \cong F_n$. Proved elementarily in arbitrary characteristic using universal retractions, degree-2 commutator dependence, and minimal-order ideal cancellation. |
| **Unital $\mathbb{Z}$-algebras** ($F_n = \mathbb{Z}\langle x_0,\dots,x_{n-1}\rangle$, $\otimes = \otimes_{\mathbb{Z}}$) | **AFFIRMATIVE** (Theorem 2) | Splitting the augmentation $\mathbb{Z}\langle X\rangle \to \mathbb{Z}$ makes $A, B$ torsion-free, and base change $\otimes_{\mathbb{Z}} \mathbb{Q}$ reduces to Theorem 1 over $k = \mathbb{Q}$ ($A \cong \mathbb{Z}, B \cong F_n$ or vice versa). |
| **General unital rings** ($\otimes = \otimes_{\mathbb{Z}}$, $F_n = k\langle x_0,\dots,x_{n-1}\rangle$ over a field $k$) | **NEGATIVE** in every char. and rank $n \ge 0$ (Theorem 3) | **Char $p > 0$:** $(\mathbb{Z}/p^2\mathbb{Z}) \otimes_{\mathbb{Z}} \mathbb{F}_p\langle X\rangle \cong \mathbb{F}_p\langle X\rangle$ (`makar_limanov_char_p_counterexample`), while $p \bmod p^2$ is nonzero nilpotent (`zmod4_not_iso_freeAlg`). **Char $0$:** $\mathbb{Z}_{(2)} \otimes_{\mathbb{Z}} \mathbb{Z}[1/2]\langle X\rangle \cong \mathbb{Q}\langle X\rangle$ (`two_adic_factorization`), while $2 \notin \mathbb{Z}_{(2)}^\times$ and $3 \notin \mathbb{Z}[1/2]^\times$ (`zloc2_not_field`, `zinv2_not_field`). |

---

## Elementary Proof Architecture for Theorem 1

Unlike arguments relying on Bergman's Centralizer Theorem ($n \ge 2$) or Gelfand–Kirillov/Krull dimension ($n = 1$), the proof in [`AffineAutomorphisms.lean`](AffineAutomorphisms.lean) handles all ranks $n \ge 0$ and all characteristics uniformly with zero external imports:

1. **Universal retractions & injectivity:** Pulling back the standard augmentation $\varepsilon : F_n \to k$ through $\phi : A \otimes_k B \xrightarrow{\sim} F_n$ yields $\varepsilon_A : A \to k$ and $\varepsilon_B : B \to k$. By the universal property of $A \otimes_k B$, $(\mathrm{id}_A, b \mapsto \varepsilon_B(b)\cdot 1_A)$ defines an augmentation-compatible retraction $\Psi_A : A \otimes_k B \to A$ (and symmetrically $\Psi_B$), forcing $\iota_A$ and $\iota_B$ to be injective.
2. **Degree-2 commutator dichotomy:** Either $\phi(\iota_A(\ker \varepsilon_A))$ has zero degree-1 coefficients in all generators $x_0, \dots, x_{n-1}$, or some $u \in \ker \varepsilon_A$ has nonzero coefficient $c_0 = \tilde{u}_{[i_0]} \neq 0$. In the latter case, equating degree-2 word coefficients $[i_0, j]$ in $\tilde{u}\tilde{v} = \tilde{v}\tilde{u}$ shows the linear part of every $\tilde{v} = \phi(\iota_B(v))$ ($v \in \ker \varepsilon_B$) is a scalar multiple of $\tilde{u}$'s linear part, so subtracting $c\cdot\iota_A(u)$ eliminates degree-1 terms before projecting by $\Psi_B \circ \phi^{-1}$. In both cases, every element $f$ with $f_{[]} = 0$ and $f_{[i]} = 0$ writes as $\sum_{i=0}^{n-1} x_i g_i$ (`aug_deg_ge_two_factor`), forcing $\mathfrak{m} = \mathfrak{m}^2$ for either $\mathfrak{m} = \ker \varepsilon_A$ or $\mathfrak{m} = \ker \varepsilon_B$.
3. **Minimal-order cancellation (`aug_ideal_idempotent_eq_zero`):** Because $F_n$ has a well-ordered word length and every splitting of a minimal-length nonzero word $w$ of length $d \ge 1$ puts length $< d$ on one factor, $\mathfrak{m} = \mathfrak{m}^2$ forces $\mathfrak{m} = \{0\}$, hence $A \cong F_0$ and $B \cong F_n$ (or vice versa).

---

## Repository Contents

* [AffineAutomorphisms.lean](AffineAutomorphisms.lean) — Pure Lean 4 (`v4.36.0`) core formalization (1,858 lines, 127 top-level declarations, zero external imports, standard axioms `[propext, Classical.choice, Quot.sound]` only).
* [verify_all.py](verify_all.py) — Independent pure-stdlib Python exact verifier testing noncommutative multiplication, commutator dependence, idempotent augmentation cancellation, $(\mathbb{Z}/p^2\mathbb{Z}) \otimes_{\mathbb{Z}} \mathbb{F}_p\langle X\rangle$, and 2-adic factorization $\mathbb{Z}_{(2)} \cdot \mathbb{Z}[1/2] = \mathbb{Q}$ (exit code `0`).
* [paper/free_algebra_tensor.tex](paper/free_algebra_tensor.tex) — Standalone LaTeX manuscript with full proofs across all three settings and 2009–2026 literature survey.
* `lean-toolchain`, `CITATION.cff`, `.zenodo.json`, `LICENSE` — Reproducibility and archival metadata.

## Reproducibility

```bash
lean AffineAutomorphisms.lean
python verify_all.py
```
