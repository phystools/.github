<p align="center">
  <img src="https://phystools.github.io/assets/phystools_robot_avatar.png" alt="phystools Cute Pixel-Art Robot Logo" width="128" />
</p>

<h1 align="center">phystools</h1>

<p align="center">
  <strong>Hardware-Roofline GPU Rigid, Soft-Body &amp; Cloth Physics Simulators, Multi-Sim Converters &amp; Robotics/AI Training Tools</strong><br>
  <a href="https://phystools.github.io/"><strong>Master Site: phystools.github.io</strong></a> &nbsp;·&nbsp;
  <a href="https://phystools.github.io/Chrono/"><strong>Chrono Docs</strong></a> &nbsp;·&nbsp;
  <a href="https://phystools.github.io/Chrono/guides/v3-soft-body-and-cloth/"><strong>V3 Soft Bodies &amp; Cloth</strong></a> &nbsp;·&nbsp;
  <a href="https://phystools.github.io/Chrono/leaderboard/"><strong>GPU Leaderboard</strong></a>
</p>

---

### Projects

| Project | Highlights | Docs | License |
|---|---|---|---|
| **[Chrono](https://github.com/phystools/Chrono)** (`v2.1 / v3.0-alpha`) | Multi-vendor GPU rigid-body, **Lean-verified soft-body &amp; cloth** physics (`CUDA sm_75..sm_120`, `ROCm`, `Apple Metal 3/4`, `256 MiB` iGPUs) · **82/82 kernels (`0B` spill)** · **189 Lean 4 proofs (`0 sorry`)** · **1-line conversion** from PhysX USD, Newton/Warp, MuJoCo-Warp, Brax, URDF &amp; SDF · Standalone GPU PPO/DDP | **[phystools.github.io/Chrono](https://phystools.github.io/Chrono/)** | `MITNC-1.0` |

### Highlights
- **Hardware-Roofline Rigid Physics:** **`46.48M` env-steps/s (`232.41M` substeps/s)** on `1× NVIDIA RTX PRO 6000 Blackwell` (`B=32,768`), **`14.29M` env-steps/s** on `1× NVIDIA L4`, and **`10.94M` E2E RL env-steps/s (`382×`, 100M steps in `9.1 s`)** on `4× H100` DDP — with `--light` vs. `--accurate` (`91–96%` speed retention) & GPU-native `ChronoDR`.
- **Chrono V3 Soft Bodies &amp; Cloth (Lean-Verified):** Matrix-free batched GPU Stable Neo-Hookean XPBD soft bodies (**`21.82M` tet-steps/s** on T4, **`0/8,640` residual inversions** across 64 rigid obstacles via interleaved XPBD contact) + ISA-aerodynamic dihedral cloth (**`25.90M` tri-steps/s**, 1-ring self-collision) + exact two-way rigid coupling (`0.0057 mm` GPU-vs-CPU parity).
- **1-Line Multi-Simulator Conversion (`chrono-convert` &amp; `convert_from`):** Zero-dependency importers for **NVIDIA PhysX / Isaac Sim / Isaac Lab USD** (rigid + `PhysxDeformableBodyAPI`), **Newton / NVIDIA Warp** (rigid + tetrahedral soft bodies), **MuJoCo-Warp / MJX**, **Brax**, **URDF**, **SDF**, and **MuJoCo MJCF**.
- **V4+ Roadmap — Render2Sim2Real &amp; Beyond-PPO Compatibility:** Expanding from standalone PPO to **Render2Sim2Real** batched GPU rendering and model-agnostic training/evaluation pipelines for **VLAs (Vision-Language-Action models)**, **VLMs**, **Diffusion / Flow-Matching Policies**, **Off-Policy RL (SAC/TD3/Dreamer)**, and **World Models**.

> All projects under `phystools` are open-sourced under the **MIT + NO CLAUDE License (`MITNC-1.0`)**.
