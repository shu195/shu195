<div align="center">

# Shubham Barmase
### Independent Researcher &middot; Tensor Architectures &middot; Hypercomplex Deep Learning &middot; Computational Number Theory

[![arXiv Profile](https://img.shields.io/badge/arXiv-barmase__s__1-b31b1b.svg?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/a/barmase_s_1.html)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--3806--0932-A6CE39.svg?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-3806-0932)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-spacetime9-FFD21E.svg?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/spacetime9)
[![Zenodo](https://img.shields.io/badge/Zenodo-DOIs-024DAD.svg?style=for-the-badge&logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.24424501)
[![X / Twitter](https://img.shields.io/badge/X-@ShubhamBarmase2-000000.svg?style=for-the-badge&logo=x&logoColor=white)](https://x.com/ShubhamBarmase2)

<p align="center">
  <i>Building tensor-factorized neural architectures, $O(1)$-inference fast-weight associative memories, and formally certified Dual-LP lower bounds in computational number theory.</i>
</p>

</div>

---

## Featured Machine Learning Research (`cs.LG`)

### 1. [Quaternion-Tucker ZigZag Networks: Halving Transformer Backbone Parameters and Enabling Exact 2D Zero-Loss Continual Scaling](https://arxiv.org/abs/2611.33983)
[![arXiv](https://img.shields.io/badge/arXiv-2611.33983-b31b1b.svg)](https://arxiv.org/abs/2611.33983)
[![Code](https://img.shields.io/badge/GitHub-QuatTucker--ZigZagGPT-181717.svg?logo=github)](https://github.com/shu195/QuatTucker-ZigZagGPT)
[![Weights](https://img.shields.io/badge/Weights-110M%20%2F%206B%20tok-FFD21E.svg)](https://huggingface.co/spacetime9/QuatTucker-ZigZagGPT-20-110M)

- Formulates the $L$-layer Transformer FFN stack as a unified **3D Tensor Cuboid** combining **4D Quaternion Hamilton GEMMs** ($4\times$ FFN compression), **$64 \times 64$ Block-Diagonal Tucker SwiGLU Cores**, **Braided ZigZag Diamond Routing** ($L_0 \to L_2 \to L_1 \to L_3$), and **Exact 2D Zero-Loss Continual Scaling** (`max_diff = 0.000000`).
- **GPT-2 Scale Lineage (`6.00B` tokens, NVIDIA A100):** Scaled one live checkpoint across width (`6144 -> 8192`) and two bit-exact depth expansions (`L = 12 -> 16 -> 20`, `70.9M` backbone) to **`3.3582` FineWeb-Edu loss (`28.74` PPL)** — within `0.41` PPL of OpenAI `gpt2`.
- **Full-Split Zero-Shot (`16,955` questions):** Achieves **`44.75%`** average accuracy across `ARC-Easy`, `HellaSwag`, `WinoGrande`, and `BoolQ`, matching published **`GPT-3 Small` (`125M`, `300B` tokens)** at **`50x` fewer tokens** and a **`16.6%` smaller backbone**.

### 2. Stiefel-Projected 4D Tucker Fast-Weight Memory: Zero-SVD Cubic-Kernel Linear Attention, Exact Subspace Unlearning, and $O(1)$ Multi-Hop Retrieval
[![arXiv](https://img.shields.io/badge/arXiv%20cs.LG-Submitted-orange.svg)](https://arxiv.org/list/cs.LG/recent)

- Elevates linear-attention states from 2D matrices to asymmetric **4th-order Stiefel-projected Tucker cores** ($64 \times 10 \times 10 \times 10 = 250\text{ KiB}$) with **zero SVD truncation** and exact parallel-to-recurrent equivalence (`max_diff = 2.29e-6`).
- **Correlated Recall ($D=256$):** Achieves **`98.6%` Recall@1** at $N=1{,}024$ correlated needles ($4\times$ past $D$) where 2D DeltaNet collapses to **`0.0%`**.
- **Real Text & LM Benchmarks:** **`99.8%`** vs `94.8%` on `1,000` real `BGE-Small` Wikipedia edges ($2.3\times$ smaller VRAM); **`82.6%`** Both-Gold@2 on 12k-edge `HotpotQA` (`0.10s` write, vs `29.6%` RAG); **`111.78` PPL** (`2.88M` bb) on `TinyStories` vs `116.76` (`3.16M`) for 2D Linear Attention; **`100.00%`** on over-saturated MQAR; and bit-exact (`||Mk|| = 0.0000`) 1-step orthogonal subspace unlearning.

---

## Computational Number Theory (Dual-LP Certified Lower Bounds)

| Conjecture | New Certified Lower Bound | Method & Repository |
| :--- | :--- | :--- |
| **Giuga's Primality Conjecture** | **$k \ge 8{,}138$ prime factors, $n > 10^{40,730}$** (`40,731+` digits — doubling the 2013 record) | Dual-LP relaxation bypassing $O(2^m)$ small-prime branching |
| **Lehmer's Totient Problem ($M \ge 3$)** | **$\omega(n) \ge 85{,}167$ prime factors, `509,337` digits** | Dual-LP Certified Bounds &middot; [`shu195/lehmer-dual-lp-bound`](https://github.com/shu195/lehmer-dual-lp-bound) |

---

## Open-Weight Models (`huggingface.co/spacetime9`)

| Model | Layers / Backbone | Tokens | Key Metric | Link |
| :--- | :--- |---:| :--- | :--- |
| **`QuatTucker-ZigZagGPT-20-110M`** | `L=20`, `70.9M` bb | `6.00B` | `28.74` PPL &middot; `44.75%` full-split (matches `GPT-3 Small`) | [HuggingFace](https://huggingface.co/spacetime9/QuatTucker-ZigZagGPT-20-110M) |
| **`QuatTucker-ZigZagGPT-16-95M`** (+Chat) | `L=16`, `56.7M` bb | `2.55B` | `31.97` PPL &middot; `SmolTalk` 100k SFT | [HuggingFace](https://huggingface.co/spacetime9/QuatTucker-ZigZagGPT-16-95M) |
| **`QuatTucker-ZigZagGPT-12-78M`** (+Chat) | `L=12`, `39.0M` bb | `1.05B` | Beat `StandardGPT-12` (`85M` bb) 5/5 checkpoints | [HuggingFace](https://huggingface.co/spacetime9/QuatTucker-ZigZagGPT-12-78M) |

---

## Earlier Preprints (CERN Zenodo)

| Preprint | Core Contribution | DOI |
| :--- | :--- | :--- |
| **Variational Parameter Dynamics & CFL Depth Catastrophe** | Hamiltonian stationary action + Lorentz velocity clamping (`1.67e-20` convergence) &middot; [Repo](https://github.com/shu195/euler-lagrange-neural-optimizer) | [`10.5281/zenodo.24011081`](https://doi.org/10.5281/zenodo.24011081) |
| **Deterministic 4D Spacetime Geodesic Planning** | Chinese Remainder Theorem on $\mathbb{R}^3 \times \mathbb{T}^m$ (`5.32 KB`, `4.16x` faster than Space-Time A*) | [`10.5281/zenodo.23423238`](https://doi.org/10.5281/zenodo.23423238) |
| **Hypercomplex Neuron (H-Neuron) Spatial Planning** | Zero-backprop $\mathrm{SO}(3)$ quaternion geodesics (`53.14 KB`, `0.00%` forgetting) | [`10.5281/zenodo.23032915`](https://doi.org/10.5281/zenodo.23032915) |

---

## Contact

- **Email:** `barmase32@gmail.com`
- **arXiv Author Profile:** [`arxiv.org/a/barmase_s_1.html`](https://arxiv.org/a/barmase_s_1.html)
- **ORCID:** [`0009-0006-3806-0932`](https://orcid.org/0009-0006-3806-0932)
- **HuggingFace:** [`spacetime9`](https://huggingface.co/spacetime9)
- **X / Twitter:** [`@ShubhamBarmase2`](https://x.com/ShubhamBarmase2)
