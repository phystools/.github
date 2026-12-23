<p align="center">
  <img src="https://phystools.github.io/assets/phystools_robot_avatar.png" alt="phystools Cute Pixel-Art Robot Logo" width="128" />
</p>

<h1 align="center">phystools</h1>

<p align="center">
  <strong>Hardware-Roofline GPU Rigid, Soft-Body, Cloth &amp; Render2Sim2Real Physics Simulators, Multi-Sim Converters &amp; Zero-Copy Embodied-AI Toolchains</strong><br>
  <a href="https://phystools.github.io/"><strong>Master Site: phystools.github.io</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/phystools/Chrono"><strong>Chrono v4.2</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/phystools/ChronoEngine"><strong>ChronoEngine v0.1</strong></a> &nbsp;·&nbsp;
  <a href="https://phystools.github.io/Chrono/"><strong>Chrono Docs</strong></a> &nbsp;·&nbsp;
  <a href="https://phystools.github.io/Chrono/leaderboard/"><strong>GPU Leaderboard</strong></a>
</p>

---

### Projects

| Project | Highlights | Docs | License |
|---|---|---|---|
| **[Chrono](https://github.com/phystools/Chrono)** (`v4.2.0`) | Multi-vendor GPU rigid-body, **Lean-verified soft-body &amp; cloth**, and **fast-path PBR Render2Sim2Real** simulator (`CUDA sm_75..sm_120`, `ROCm`, `Apple Metal 3/4`, `256 MiB` iGPUs) · **100/100 kernels (`0B` spill)** · **213 Lean 4 proofs (`0 sorry`)** · **1-line conversion** from PhysX USD, Newton/Warp, MuJoCo-Warp, Brax, URDF &amp; SDF · Standalone GPU PPO/DDP + **Zero-Copy 6-Family Non-PPO Model Zoo &amp; `Qwen2.5-VL` Eval** | **[phystools.github.io/Chrono](https://phystools.github.io/Chrono/)** | `MITNC-1.0` |
| **[ChronoEngine](https://github.com/phystools/ChronoEngine)** (`v0.1.0`) | **Standalone bare-metal GPU compute engine behind Chrono (zero physics bloat):** **13/13 zero-spill** single-pass ML/AI kernels (`ChronoMLOps`), **`ChronoVM`** single-launch persistent bytecode mega-kernel (`1.40×` on 8-op chains, `46` VGPR / `96 B` LDS), **`Chrono-ASM`** pure-Python zero-compiler RDNA2 binary `.hsaco` encoder (`0.0` bit-exact) + 8-arch AMDGPU ASM + direct NVIDIA PTX 8.x emitter, **`256.5 KB`** drop-in CUDA/HIP shim, live **Vulkan 1.4** compute queues, Linux `/dev/kfd` AQL &amp; `/dev/nvidia*` QMD headers, `ChronoHybridAutogradBridge` &amp; `DualGpuPipeline` | **[ChronoEngine README](https://github.com/phystools/ChronoEngine#readme)** | `MITNC-1.0` |

### Highlights
- **1-Click Google Colab Demos (No Local GPU Required):** [RL Locomotion Speedrun + MuJoCo 4.1 Video](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_v2_quickstart.ipynb) · [V4.1 Non-PPO Fast Training &amp; Render2Sim2Real](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_v4_non_ppo_fast_training.ipynb) · [V4.1 Soft Bodies, Cloth &amp; Photorealistic VLM Eval](https://colab.research.google.com/github/phystools/Chrono/blob/main/examples/chrono_v4_softbody_and_vlm_eval.ipynb)
- **Hardware-Roofline Rigid Physics:** **`46.48M` env-steps/s (`232.41M` substeps/s)** on `1× NVIDIA RTX PRO 6000 Blackwell` (`B=32,768`), **`14.29M` env-steps/s** on `1× NVIDIA L4`, and **`10.94M` E2E RL env-steps/s (`382×`, 100M steps in `9.1 s`)** on `4× H100` DDP — with `--light` vs. `--accurate` (`91–96%` speed retention), `-34.4%` humanoid physics VRAM via deferred `S.IA`/`S.acc`, L2 persistence, and `ChronoDR`.
- **Chrono V3/V4.1 Soft Bodies &amp; Cloth (Lean-Verified):** Matrix-free batched GPU Stable Neo-Hookean XPBD soft bodies (**`21.82M` tet-steps/s** on T4, **`0/8,640` residual inversions** across 64 rigid obstacles) + ISA-aerodynamic dihedral cloth (**`25.90M` tri-steps/s**, 1-ring self-collision) + warp-reduced exact two-way rigid coupling (`0.0057 mm` GPU-vs-CPU parity).
- **Chrono V4 &amp; V4.1 Render2Sim2Real + Zero-Copy 6-Family Non-PPO Model Zoo:** CUDA/HIP-Graphed SMEM-cached Cook-Torrance GGX + ACES Filmic RGB-D raycasting hitting **`2,322,559 FPS` (`9.51 GPix/s`)** rigid &amp; **`1,350,315 FPS` (`5.53 GPix/s`, `3.58×` vs V4.0 A100)** `+512`-tri deformable mesh on RTX PRO 6000 Blackwell (`+22.0%` same-silicon A100 speedup) — paired with **6/6 CUDA-Graphed Non-PPO families** (`321.9×` RGB-D, `97.8×–152.8×` VLA, `88.5×–136.6×` ACT, `1.55M/s` 1-Step Consistency Flow, WorldModel+MPPI, FastTD3/SAC, Flash-SDPA Decision Transformer) and live **`Qwen/Qwen2.5-VL-7B-Instruct`** photorealistic Mitsuba 3 evaluation (`mIoU 0.8430`, `100%` materials, `87.5%` Physics QA, `2/2` closed-loop RGB-D success).
- **Standalone Bare-Metal GPU Compute (`ChronoEngine v0.1.0` &amp; `Chrono v4.2.0`):** **`100/100`** (`Chrono`) &amp; **`13/13`** (`ChronoEngine`) zero-spill kernels across CUDA/ROCm/Metal, single-launch persistent **`ChronoVM`** (`1.40×` GPU speedup on 8 chained ops), zero-compiler pure-Python **RDNA2 binary `.hsaco` encoder** (`0.0` bit-exact live on RX 6800S) + 8-arch AMDGPU ASM (`0 B` spill) + direct PTX 8.x (`sm_75..sm_120`), **`256.5 KB`** drop-in CUDA/HIP shim executing CUDA Driver API live on AMD RX 6800S, live **Vulkan 1.4.315** compute queues (`0.0` err on dGPU &amp; iGPU), and `CHRONO_FAST_FP64` + WDDM `250 ms` non-stall sync guardrails.

> All projects under `phystools` are open-sourced under the **MIT + NO CLAUDE License (`MITNC-1.0`)**.
