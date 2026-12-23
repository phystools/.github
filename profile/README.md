<p align="center">
  <img src="https://phystools.github.io/assets/phystools_robot_avatar.png" alt="phystools Cute Pixel-Art Robot Logo" width="128" />
</p>

<h1 align="center">phystools</h1>

<p align="center">
  <strong>Hardware-Roofline GPU Rigid, Soft-Body, Cloth &amp; Render2Sim2Real Physics Simulators, Bare-Metal Pure-Compute GPU Kernels &amp; Zero-Copy Embodied-AI Toolchains</strong><br>
  <a href="https://phystools.github.io/"><strong>Master Site: phystools.github.io</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/phystools/Chrono"><strong>Chrono v4.2.3</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/phystools/ChronoEngine"><strong>ChronoEngine v0.1.3</strong></a> &nbsp;·&nbsp;
  <a href="https://phystools.github.io/Chrono/"><strong>Chrono Docs</strong></a> &nbsp;·&nbsp;
  <a href="https://phystools.github.io/Chrono/leaderboard/"><strong>GPU Leaderboard</strong></a>
</p>

---

### Projects

| Project | Highlights | Docs | License |
|---|---|---|---|
| **[Chrono](https://github.com/phystools/Chrono)** (`v4.2.3`) | Multi-vendor GPU rigid-body, **Lean-verified linear-scaling soft-body &amp; cloth ($O(V)$ spatial hash)**, and **fast-path PBR Render2Sim2Real** simulator (`CUDA sm_75..sm_120`, `ROCm`, `Apple Metal 3/4`, `256 MiB` iGPUs) · **113/113 kernels (`0B` spill, 100% explicit `GPU_LAUNCH_BOUNDS`)** · **213 Lean 4 proofs (`0 sorry`)** · **1-line conversion** from PhysX USD, Newton/Warp, MuJoCo-Warp, Brax, URDF &amp; SDF · Standalone GPU PPO/DDP + **Zero-Copy 6-Family Non-PPO Model Zoo &amp; `Qwen2.5-VL` Eval** | **[phystools.github.io/Chrono](https://phystools.github.io/Chrono/)** | `MITNC-1.0` |
| **[ChronoEngine](https://github.com/phystools/ChronoEngine)** (`v0.1.3`) | **Standalone bare-metal pure-compute GPU engine behind Chrono (zero physics bloat, zero graphics APIs):** **24/24 zero-spill** kernels (`23` single-pass &amp; linearized ML/AI ops incl. 8-row Wave32 norms/dwconv **`2.11–2.87×`**, `O(1)`/`O(log T)` multi-CTA `linear_scan` **`2.57×`**, `O(N+K)` GPU `radix_bucket` **`276.3×`** + `O(log N)` Blelloch scan, zero-BLAS `wave32_gemv`, up to **`13.82×` vs PyTorch** on Blackwell) · **`ChronoVM` v2** LDS-hoisted mega-kernel (**`1.61×` vs v1**) · **CUDA 12.9 `sm_75..sm_120` SASS/PTX probe + 5 zero-spill PTX 8.x emitters** · **Clean-room $O(N)$ PTX &rarr; RDNA2 Wave32 compiler** (2D/3D, loops, `-60%` VGPRs, lazy `lgkmcnt`, `sin/cos`, `dot2`) · **Lock-free pure-compute `cu*`/`cuda*`/`hip*`/`cuGraph*` drop-in shim** (`4.25 us/launch`, `cu_module_load_ptx`) + C++ ELF64 KFD loader | **[ChronoEngine README](https://github.com/phystools/ChronoEngine#readme)** | `MITNC-1.0` |

### Highlights
- **1-Click Google Colab Showcases (No Local GPU Required):** [Isaac Lab &amp; Blackwell Roofline Showcase](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_isaac_lab_benchmark_showcase.ipynb) · [ChronoEngine Bare-Metal ML, VM &amp; ISA Showcase](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_engine_baremetal_ml_showcase.ipynb) · [RL Locomotion Speedrun + MuJoCo 4.1 Video](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_v2_quickstart.ipynb) · [V4.1 Non-PPO Fast Training &amp; Render2Sim2Real](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_v4_non_ppo_fast_training.ipynb) · [V4.1 Soft Bodies, Cloth &amp; Photorealistic VLM Eval](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_v4_softbody_and_vlm_eval.ipynb)
- **Hardware-Roofline Rigid Physics:** **`46.48M` env-steps/s (`232.41M` substeps/s)** on `1× NVIDIA RTX PRO 6000 Blackwell` (`B=32,768`), **`14.29M` env-steps/s** on `1× NVIDIA L4`, and **`10.94M` E2E RL env-steps/s (`382×`, 100M steps in `9.1 s`)** on `4× H100` DDP — with `--light` vs. `--accurate` (`91–96%` speed retention), `-34.4%` humanoid physics VRAM via deferred `S.IA`/`S.acc`, L2 persistence, and `ChronoDR`.
- **Chrono V3/V4.2.3 Linear-Scaling Soft Bodies &amp; Cloth (Lean-Verified):** Matrix-free batched GPU Stable Neo-Hookean soft bodies (**`21.82M` tet-steps/s** on T4, **`0/8,640` residual inversions** across 64 rigid obstacles) + ISA-aerodynamic dihedral cloth (**`25.90M` tri-steps/s**) with **exact $O(V)$ 27-neighbor spatial-hash GPU self-collision** (`1.603 ms/step` at `64×64` `V=4,225` `B=4` — `2.56×` wall across `213.7×` quadratic pairs!), **exact $O(V)$ CPU clearance (`129.9×` faster, `0.0` err)**, **exact $O(M \cdot K)$ bitmask graph coloring (`3.64×`)**, and warp-reduced two-way rigid coupling (`0.0057 mm` GPU-vs-CPU parity).
- **Chrono V4 &amp; V4.1 Render2Sim2Real + Zero-Copy 6-Family Non-PPO Model Zoo:** CUDA/HIP-Graphed SMEM-cached Cook-Torrance GGX + ACES Filmic RGB-D raycasting hitting **`2,322,559 FPS` (`9.51 GPix/s`)** rigid &amp; **`1,350,315 FPS` (`5.53 GPix/s`, `3.58×` vs V4.0 A100)** `+512`-tri deformable mesh on RTX PRO 6000 Blackwell (`+22.0%` same-silicon A100 speedup) — paired with **6/6 CUDA-Graphed Non-PPO families** (`321.9×` RGB-D, `97.8×–152.8×` VLA, `88.5×–136.6×` ACT, `1.55M/s` 1-Step Consistency Flow, WorldModel+MPPI, FastTD3/SAC, Flash-SDPA Decision Transformer) and live **`Qwen/Qwen2.5-VL-7B-Instruct`** photorealistic Mitsuba 3 evaluation (`mIoU 0.8430`, `100%` materials, `87.5%` Physics QA, `2/2` closed-loop RGB-D success).
- **Standalone Bare-Metal Pure-Compute Core (`ChronoEngine v0.1.3` &amp; `Chrono v4.2.3`):** **`113/113`** (`Chrono`) &amp; **`24/24`** (`ChronoEngine`) zero-spill kernels across CUDA 12.9 (`sm_75..sm_120`), ROCm (`gfx1032..1103`), and Metal (`0 B` spills, `100%` explicit `GPU_LAUNCH_BOUNDS`), up to **`13.82×` vs PyTorch** on Blackwell, 8-row Wave32 `dwconv1d_ln` **`2.87×`** &amp; `residual_layernorm` **`2.11×`** (`211.9 GB/s`), `O(1)`/`O(log T)` multi-CTA `linear_scan` (**`2.57×`** at `T=65,536`), `O(N+K)` GPU `radix_bucket` (**`276.3×`** at `1M`), zero-BLAS `wave32_gemv` (`139.3 GB/s`), **`ChronoVM` v2** LDS-hoisted (**`1.61×` vs v1**), **CUDA 12.9 SASS/PTX probe + 5 zero-spill PTX 8.x emitters**, clean-room **$O(N)$ PTX &rarr; RDNA2 compiler** (2D/3D, loops, `-60%` VGPRs = `797.25 GFLOPS`), and lock-free **pure-compute `cu*`/`cuda*`/`cuGraph*` drop-in shim** (`4.25 us/launch`) + WDDM VRAM budget guardrails.

> All projects under `phystools` are open-sourced under the **MIT + NO CLAUDE License (`MITNC-1.0`)**.
