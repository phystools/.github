<p align="center">
  <img src="https://phystools.github.io/assets/phystools_robot_avatar.png" alt="phystools Cute Pixel-Art Robot Logo" width="128" />
</p>

<h1 align="center">phystools</h1>

<p align="center">
  <strong>Hardware-Roofline GPU Rigid, Soft-Body, Cloth &amp; Render2Sim2Real Physics Simulators, Bare-Metal Pure-Compute GPU Kernels &amp; Zero-Copy Embodied-AI Toolchains</strong><br>
  <a href="https://phystools.github.io/"><strong>Master Site: phystools.github.io</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/phystools/Chrono"><strong>Chrono v4.2.2</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/phystools/ChronoEngine"><strong>ChronoEngine v0.1.2</strong></a> &nbsp;·&nbsp;
  <a href="https://phystools.github.io/Chrono/"><strong>Chrono Docs</strong></a> &nbsp;·&nbsp;
  <a href="https://phystools.github.io/Chrono/leaderboard/"><strong>GPU Leaderboard</strong></a>
</p>

---

### Projects

| Project | Highlights | Docs | License |
|---|---|---|---|
| **[Chrono](https://github.com/phystools/Chrono)** (`v4.2.2`) | Multi-vendor GPU rigid-body, **Lean-verified linear-scaling soft-body &amp; cloth ($O(V)$ spatial hash)**, and **fast-path PBR Render2Sim2Real** simulator (`CUDA sm_75..sm_120`, `ROCm`, `Apple Metal 3/4`, `256 MiB` iGPUs) · **106/106 kernels (`0B` spill, 100% explicit `GPU_LAUNCH_BOUNDS`)** · **213 Lean 4 proofs (`0 sorry`)** · **1-line conversion** from PhysX USD, Newton/Warp, MuJoCo-Warp, Brax, URDF &amp; SDF · Standalone GPU PPO/DDP + **Zero-Copy 6-Family Non-PPO Model Zoo &amp; `Qwen2.5-VL` Eval** | **[phystools.github.io/Chrono](https://phystools.github.io/Chrono/)** | `MITNC-1.0` |
| **[ChronoEngine](https://github.com/phystools/ChronoEngine)** (`v0.1.2`) | **Standalone bare-metal pure-compute GPU engine behind Chrono (zero physics bloat, zero graphics APIs):** **17/17 zero-spill** kernels (`16` single-pass ML/AI kernels incl. true Gauss-Seidel cross-block HCD, fused `unpack_bitplane_fwht64_bf16` **`2.13×`**, exact $O(T)$ `linear_scan` fwd+bwd at **`113.5 GB/s`**, up to **`13.82×` vs PyTorch** on Blackwell) · **`ChronoVM`** persistent bytecode mega-kernel (`1.88×` wall / `2.16×` GPU) · **`Chrono-ASM`** 6-kernel pure-Python RDNA2 binary encoder + **clean-room $O(N)$ NVIDIA PTX 7/8 &rarr; RDNA2 Wave32 compiler** (LDS, `shfl`, RNE `bf16`/`f16`, contended CAS atomics — zero `nvcc`/`llvm`) · **Pure-compute `cu*`/`cuda*`/`hip*`/`cuGraph*` drop-in shim** (`135 KB` `.so` / `281 KB` `.dll`, `1.63×` graphs, `cu_module_load_ptx`) + zero-dep C++ ELF64 `.hsaco` KFD loader | **[ChronoEngine README](https://github.com/phystools/ChronoEngine#readme)** | `MITNC-1.0` |

### Highlights
- **1-Click Google Colab Demos (No Local GPU Required):** [RL Locomotion Speedrun + MuJoCo 4.1 Video](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_v2_quickstart.ipynb) · [V4.1 Non-PPO Fast Training &amp; Render2Sim2Real](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_v4_non_ppo_fast_training.ipynb) · [V4.1 Soft Bodies, Cloth &amp; Photorealistic VLM Eval](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_v4_softbody_and_vlm_eval.ipynb)
- **Hardware-Roofline Rigid Physics:** **`46.48M` env-steps/s (`232.41M` substeps/s)** on `1× NVIDIA RTX PRO 6000 Blackwell` (`B=32,768`), **`14.29M` env-steps/s** on `1× NVIDIA L4`, and **`10.94M` E2E RL env-steps/s (`382×`, 100M steps in `9.1 s`)** on `4× H100` DDP — with `--light` vs. `--accurate` (`91–96%` speed retention), `-34.4%` humanoid physics VRAM via deferred `S.IA`/`S.acc`, L2 persistence, and `ChronoDR`.
- **Chrono V3/V4.2.2 Linear-Scaling Soft Bodies &amp; Cloth (Lean-Verified):** Matrix-free batched GPU Stable Neo-Hookean soft bodies (**`21.82M` tet-steps/s** on T4, **`0/8,640` residual inversions** across 64 rigid obstacles) + ISA-aerodynamic dihedral cloth (**`25.90M` tri-steps/s**) with **exact $O(V)$ 27-neighbor spatial-hash GPU self-collision** (`1.603 ms/step` at `64×64` `V=4,225` `B=4` — `2.56×` wall across `213.7×` quadratic pairs!), **exact $O(V)$ CPU clearance (`129.9×` faster, `0.0` err)**, **exact $O(M \cdot K)$ bitmask graph coloring (`3.64×`)**, and warp-reduced two-way rigid coupling (`0.0057 mm` GPU-vs-CPU parity).
- **Chrono V4 &amp; V4.1 Render2Sim2Real + Zero-Copy 6-Family Non-PPO Model Zoo:** CUDA/HIP-Graphed SMEM-cached Cook-Torrance GGX + ACES Filmic RGB-D raycasting hitting **`2,322,559 FPS` (`9.51 GPix/s`)** rigid &amp; **`1,350,315 FPS` (`5.53 GPix/s`, `3.58×` vs V4.0 A100)** `+512`-tri deformable mesh on RTX PRO 6000 Blackwell (`+22.0%` same-silicon A100 speedup) — paired with **6/6 CUDA-Graphed Non-PPO families** (`321.9×` RGB-D, `97.8×–152.8×` VLA, `88.5×–136.6×` ACT, `1.55M/s` 1-Step Consistency Flow, WorldModel+MPPI, FastTD3/SAC, Flash-SDPA Decision Transformer) and live **`Qwen/Qwen2.5-VL-7B-Instruct`** photorealistic Mitsuba 3 evaluation (`mIoU 0.8430`, `100%` materials, `87.5%` Physics QA, `2/2` closed-loop RGB-D success).
- **Standalone Bare-Metal Pure-Compute Core (`ChronoEngine v0.1.2` &amp; `Chrono v4.2.2`):** **`106/106`** (`Chrono`) &amp; **`17/17`** (`ChronoEngine`) zero-spill kernels across CUDA/ROCm/Metal (`0 B` spills, `100%` explicit `GPU_LAUNCH_BOUNDS`), up to **`13.82×` vs PyTorch** on Blackwell (`sm_120`), fused `unpack_bitplane_fwht64_bf16` (**`2.13×`**, `0` bit diffs), true Gauss-Seidel HCD (`0.3095 ms`, `bit_diff = 0`), aligned $O(T)$ `linear_scan` fwd+bwd (**`112.7–113.5 GB/s`**), **`ChronoVM`** (**`1.88×` wall / `2.16×` GPU**), zero-compiler **clean-room $O(N)$ PTX &rarr; RDNA2 binary compiler** (LDS, `shfl`, RNE `bf16`/`f16`, contended CAS atomics LIVE on AMD), and **pure-compute `cu*`/`cuda*`/`cuGraph*` drop-in shim** (`1.63×` graphs, zero graphics APIs) + C++ ELF64 KFD loader + 2-stage WDDM poll &amp; bidirectional DirectML/ROCm guardrails.

> All projects under `phystools` are open-sourced under the **MIT + NO CLAUDE License (`MITNC-1.0`)**.
