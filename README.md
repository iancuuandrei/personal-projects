<div align="center">

# Personal Projects & Research

**Navigation index of independent ML research, formal verification, systems engineering, and open-source work by [Andrei-Anton Iancu](https://github.com/iancuuandrei)**

[![GitHub Profile](https://img.shields.io/badge/GitHub-iancuuandrei-181717?logo=github&logoColor=white)](https://github.com/iancuuandrei)
[![Hackathons Hub](https://img.shields.io/badge/Hub-Hackathons%20%26%20Competitions-6B46C1)](https://github.com/iancuuandrei/hackathons)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Andrei%20Iancu-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/andrei-iancu-294297389/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?logo=gmail&logoColor=white)](mailto:andrei.iancu111@gmail.com)

<p>
  <a href="#machine-learning--world-models"><strong>ML &amp; World Models (5)</strong></a> &nbsp;&middot;&nbsp;
  <a href="#formal-verification--low-level-systems"><strong>Formal Verification &amp; Systems (2)</strong></a> &nbsp;&middot;&nbsp;
  <a href="#software-engineering--open-source"><strong>Engineering &amp; Open Source (3)</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/iancuuandrei/hackathons"><strong>Hackathons Hub &rarr;</strong></a>
</p>

</div>

---

## Machine Learning & World Models

| Project | Summary | Artifacts & Stack |
| :--- | :--- | :--- |
| [**`hill-or-jump`**](https://github.com/iancuuandrei/hill-or-jump) | Separating nonlocal barrier crossing from persistent landscape reshaping in learned-energy planning — `34` machine-checked Lean 4 theorems (`0 sorry`), CUDA-Graph `EqM+EMS` suite, C++20 verifier, `13` solver variants across `2,048` OOD scenes, and `8`-branch counterfactual cloning. | [**Paper (PDF)**](https://github.com/iancuuandrei/hill-or-jump/blob/main/paper/main.pdf) · `PyTorch` `CUDA` `C++20` `Lean 4` |
| [**`birkhoff-loop`**](https://github.com/iancuuandrei/birkhoff-loop) | Single-GPU looped-depth Transformer pretraining (`16` physical layers scaled to `32` logical visits across `4` residual streams) with an iso-FLOPs ablation suite testing exact Birkhoff–von Neumann hyper-connections, depth-attention residuals, and conditional $O(1)$ N-gram memory. | `PyTorch` `Triton` `C++20` |
| [**`fin-jepa`**](https://github.com/iancuuandrei/fin-jepa) | Theoretical and empirical investigation of representation collapse, path dependence, and regularization dynamics in probabilistic Joint-Embedding Predictive Architectures (JEPAs), evaluated across volatility-surface & order-book world models. | [**Paper (PDF)**](https://github.com/iancuuandrei/fin-jepa/blob/main/paper/main.pdf) · `PyTorch` `Triton` `C++20` |
| [**`sparse-fin-jepa`**](https://github.com/iancuuandrei/sparse-fin-jepa) | Research codebase for *"Do Sparse JEPAs Simplify Intraday Market Dynamics?"* — comparing dense vs. sparse rectified-Gaussian JEPAs with frozen linear probes, LightGBM baselines, and MPC/TCA replay. | `PyTorch` `LightGBM` |
| [**`e-audit`**](https://github.com/iancuuandrei/e-audit) | Server-native, zero-pixel counterfactual epistemic auditing framework for covert wallhack and side-channel detection via doubly normalized copula e-values. | `PyTorch` `C++20` |

---

## Formal Verification & Low-Level Systems

| Project | Summary | Artifacts & Stack |
| :--- | :--- | :--- |
| [**`pep-rk-order7-8`**](https://github.com/iancuuandrei/pep-rk-order7-8) | Explicit pseudo-energy-preserving Runge–Kutta methods of orders 7 and 8: free-tree theory, deformed $C(2)/D(1)$ collapse, `18` machine-checked Lean 4 Krawczyk existence certificates (`0 sorry`), and `BSeries.jl` verification. | [**Paper (PDF)**](https://github.com/iancuuandrei/pep-rk-order7-8/blob/main/paper/pep_order7_8.pdf) · `Lean 4` `Julia` `Rust` `C++20` |
| [**`zen5-verified-codecs`**](https://github.com/iancuuandrei/zen5-verified-codecs) | Three independent lossless compression formats formally proved lossless in Lean 4.37.1 (`0 sorry`, standard axioms only), paired with AMD Zen 5 `AVX-512` / `GFNI` / `VBMI2` C++20 implementations and ECDSA-signed referee benchmarks. | `Lean 4` `C++20` `AVX-512` |

---

## Software Engineering & Open Source

| Project | Summary | Artifacts & Stack |
| :--- | :--- | :--- |
| [**`Fabric`**](https://github.com/iancuuandrei/Fabric) | Repository-bound autonomous software engineering runtime for AI coding agents, orchestrating isolated git worktrees and code-knowledge-graph context. | `Go` `Rust` |
| [**`neo4j-contributions`**](https://github.com/iancuuandrei/neo4j-contributions) | Upstream-oriented Neo4j database engine contributions on PPBFS graph traversal, shortest-path specialization, and Cypher query optimization (`2` PRs merged in `2026.10`). | `Java` `Neo4j` `Cypher` |
| [**`InstaDiff`**](https://github.com/iancuuandrei/InstaDiff) | Local-only Tauri desktop application for importing, snapshotting, and diffing dated Instagram follower/following exports completely offline. | `TypeScript` `Tauri` `Rust` |

---

<div align="center">

Looking for competitions and hackathon builds? See [**`iancuuandrei/hackathons`**](https://github.com/iancuuandrei/hackathons).

</div>
