# 6-DoF Orbital Docking 🛰️

![PPO + SCoCaT docking with a tumbling target, next to a glide-slope tracker and LQR](results/media/docking_scocat_tumbling.gif)

![PPO + SCoCaT docking with a still target](results/media/docking_scocat.gif)

A chaser spacecraft has to dock with a target in a 400 km orbit, controlling both **where it is** (3 thrust axes) and **which way it faces** (3 reaction-wheel axes), while the target may be **tumbling**. The physics runs in MuJoCo with orbital (Clohessy-Wiltshire) forces added, and reinforcement learning (PPO, and PPO with two constrained-RL methods, CaT and SCoCaT) is compared with classical controllers on the same 100 starts, then stress-tested with faults the controllers were never told about.

This is the 6-DoF follow-up to [Orbital-Docking-RL](https://github.com/Ashwin9084/Orbital-Docking-RL), which solved the 3-DoF version (position only) and showed why the approach rules need constrained RL.

In the GIFs, the translucent ghost is the docked pose, the red ring and probe are the two docking ports, and the bar under each panel shows the distance between the ports, the closing speed and the attitude error.

## Results

![Docking success, approach-rule violations and fuel, all training seeds](results/evaluation.png)

Final policies without exploration noise, on 100 starts none of them trained on. Learned methods: mean ± spread over 3 training seeds (dots in the chart are single seeds). Each method uses the settings that work best for it (see [Methods](#methods)).

**Still target** (held fixed in the orbiting frame, like a station):

| Controller | Docked | Faster than the glide slope (steps) | Outside the 30° approach cone (steps) | Fuel (Δv) | Time |
|---|---|---|---|---|---|
| Glide-slope tracker + PD (obeys the rules by design) | 100 % | 5 % | 0 % | 22 cm/s | 21.7 min |
| LQR (balanced) + PD | 100 % | 58 % | 3 % | 30 cm/s | 9.9 min |
| PPO (1 seed) | 100 % | 98 % | 1 % | 59 cm/s | 2.0 min |
| PPO + CaT | 89 ± 6 % | 48 ± 5 % | 15 ± 4 % | 24 cm/s | 10.0 min |
| **PPO + SCoCaT** | **98 ± 2 %** | **33 ± 3 %** | **1.5 ± 1 %** | **13 cm/s** | 20.6 min |

**Tumbling target** (random orientation, spinning freely at up to 0.005 rad/s about a random axis):

| Controller | Docked | Faster than the glide slope (steps) | Outside the cone (steps) | Fuel (Δv) | Time |
|---|---|---|---|---|---|
| Glide-slope tracker + PD | 100 % | 4 % | 0 % | 26 cm/s | 22.4 min |
| LQR (balanced) + PD | 100 % | 57 % | 7 % | 33 cm/s | 10.4 min |
| PPO + CaT | 90 ± 2 % | 50 ± 4 % | 13 ± 2 % | 27 cm/s | 9.9 min |
| PPO + SCoCaT, all 3 seeds | 66 ± 57 % | 56 ± 38 % | 5 ± 4 % | 33 cm/s | 9.3 min |
| PPO + SCoCaT, the 2 seeds that learned | **98.5 %** | **34 %** | 7 % | 34 cm/s | 10.8 min |

One of the three SCoCaT seeds on the tumbling target never learned (0 % docked: it never got past the easiest curriculum stage and flies out of bounds); the other two docked 98 % and 99 %.

### Best seed of each learned method

![Best training seed of each learned method](results/evaluation_best_seed.png)

The best seed is chosen by one fixed rule: most docked, then fewest glide-slope breaks. These are the policies in the GIFs ([results/best_seed_table.csv](results/best_seed_table.csv)).

| Best seed | Docked | Faster than the glide slope | Outside the cone | Fuel |
|---|---|---|---|---|
| PPO + SCoCaT, still target (seed 2) | 100 % | 30 % | 0.8 % | 14 cm/s |
| PPO + CaT, still target (seed 1) | 95 % | 44 % | 12 % | 25 cm/s |
| PPO + SCoCaT, tumbling target (seed 1) | 99 % | 30 % | 7 % | 32 cm/s |
| PPO + CaT, tumbling target (seed 1) | 92 % | 49 % | 15 % | 28 cm/s |

### What the results show

- **PPO alone docks every time and ignores the approach rules**: it rushes in (2 minutes instead of about 20), breaks the glide slope on 98 % of steps and uses the most fuel, like the 3-DoF agents did.
- **Constrained RL makes it follow the rules much more closely.** Both CaT and SCoCaT slow down to about 10 to 20 minutes and halve the glide-slope breaks, without any rule term in the reward.
- **SCoCaT beats CaT here**, on every still-target seed: it docks more often (its worst seed, 96 %, beats CaT's best, 95 %), breaks the glide slope a third less, almost never leaves the cone and, on the still target, uses less fuel than any classical controller. This is the opposite of the 3-DoF result, where SCoCaT made PPO rush; see [the details](docs/details.md#why-scocat-helps-here-and-did-not-in-3-dof) for a likely reason.
- **But SCoCaT was less reliable to train on the tumbling target**: one seed in three never learned, while all three CaT seeds did.
- **No learned policy is as compliant as the rule-following tracker** (4 to 5 % of steps over the glide slope). Constrained RL reduces rule-breaking a lot but does not remove it.
- **The learned policies' crashes are near misses at the port**: every crash arrives more than 10 cm to the side of the port centre, and most also faster than 2 cm/s. None is a wrong attitude (only 3 of 69 are off by more than 5°).

### How training goes

![Docking success and glide-slope violations during training](results/learning_curves.png)

Both methods first learn to dock (reaching the real task through the curriculum), then slowly learn to slow down. For almost every seed, the glide-slope breaks keep falling until the end of training at 6 million steps. At 3 million steps, where the first runs were stopped, most seeds were still over the glide slope on most steps, which made CaT look as if it did not work.

## Stress test

![Stress test: docking success per scenario and controller](results/stress.png)

Every controller still believes the nominal model; only the world (or what it senses) changes. 10 starts per scenario, every trained seed that learned ([results/stress_table.csv](results/stress_table.csv), how each episode ended: [results/stress_outcomes.csv](results/stress_outcomes.csv)).

- **Actuator and mass-property faults barely matter to anyone**: thrust 10 % too strong or 20 % too weak, thrust misaligned by 5°, thrusters failing on 10 % of steps, reaction wheels 20 % weaker, 20 % more inertia, a centre of mass 2 cm off, a target spinning 1.5 times faster than in training. Every controller docks as often as without the fault; CaT's misses are the same starts it misses with no fault at all (all but one, for the faster spin).
- **Noisy navigation hurts the learned policies, not the classical ones** (5 cm, 2 mm/s, 1° and 0.002 rad/s noise on every step): the LQR and the tracker still dock every time, the learned policies 47 to 80 %. This is the reverse of the 3-DoF result, where the constrained MPC failed under noise and PPO did not: here the classical controllers have no hard constraints that noise can make infeasible.
- **Camera-grade pose errors break everyone**: errors the size of a published monocular pose network (SPNv2 on the SPEED+ real-image test sets: about 3 to 4 % of the range in position and 6.5° or 11° in attitude), fed in raw at every step, without a navigation filter. Every controller ends out of bounds or crashes: a mean attitude error of 6.5° alone is larger than the 5° docking tolerance. Docking from a camera needs a filter between the pose network and the controller.
- **Starting further away (30 to 45 m, trained on 10 to 30 m)**: everyone still docks on the tumbling target; on the still target SCoCaT times out on about half the starts, because its slow, rule-following approach does not fit in the 33-minute episode from that far.
- **Starting outside the approach cone shows where everything stops working.** For these starts the target's body counts as an obstacle (touching it anywhere but the port is a crash), and the cone and glide-slope rules only apply in front of the port, within 10 m, as in real operations.
  - 45 to 60° off the axis (trained within 30°): the classical controllers still dock (they simply steer onto the axis: the tracker always, LQR 80 % on the tumbling target). SCoCaT docks 73 % on the still target and never on the tumbling one; CaT never.
  - Beside the target (85 to 95°), at most 1 start in 10 docks for any controller, and **behind it (170 to 180°) nobody docks.** LQR flies straight into the target's body, the tracker hits it from the side or runs out of time behind it, and the learned policies mostly fly away (plain PPO and one CaT seed run out of time instead).
  - Docking from behind needs a fly-around: going around the target, outside a keep-out zone, to the approach axis. None of these controllers was designed or trained for it.

## Caveats

- **3 training seeds per learned method**, as each run takes about 3 hours on one CPU core. Plain PPO is a single seed, still target only, with its own settings (see [Methods](#methods)); as it ignores the rules anyway, it is shown as the unconstrained reference.
- **One target geometry and one chaser.** Contact is modelled as crossing the plane of the port face (checked with the lateral offset, speeds, attitude and spin at that moment), not with MuJoCo contact dynamics.
- **The camera-grade noise is independent from step to step.** Real pose errors are correlated over time, and a real system would filter them.
- **Time is not like for like**: the tracker and SCoCaT take about 20 minutes because the glide slope allows nothing faster; PPO's 2 minutes come from ignoring it.

More on how the environment, the rules and the training were designed, and what went wrong on the way: **[docs/details.md](docs/details.md)**.

## The problem

```mermaid
flowchart LR
    A[Chaser: 100 kg, 1 x 0.8 x 0.8 m box<br/>thrust 1 N per axis<br/>wheels 0.1 N m per axis] -->|10 to 30 m, within 30 deg of the port axis| B[Target: 1000 kg, 2 m cube<br/>still, or tumbling up to 0.005 rad/s]
    B --> C{Ports meet}
    C -->|within 10 cm, under 2 cm/s,<br/>within 5 deg, spin under 0.01 rad/s| D[Docked +20]
    C -->|anything else| E[Crash -10]
```

- **Physics** ([src/rl_docking/mj_docking.py](src/rl_docking/mj_docking.py)): MuJoCo simulates both rigid bodies in the local orbital frame (LVLH, 400 km orbit). The orbital forces (Clohessy-Wiltshire: gravity gradient and Coriolis) and the torque that comes from the frame itself rotating are added at every integrator stage. Tests check it against the exact CW solution (under 1e-6 m after 600 s) and against the rigid-body attitude equations, including a freely tumbling target.
- **Actions**: 6 numbers in [-1, 1]: thrust along the chaser's three body axes and torque about them. One step is 1 s; an episode lasts at most 2000 s (33 minutes).
- **Observation** (17 numbers, 20 for a tumbling target), all in the frame of the target's port: the port-to-port position and velocity, the unit direction and the log of the distance, the attitude error as a quaternion with w ≥ 0 (the representation that learned best in the [3-DoF repo's pointing study](https://github.com/Ashwin9084/Orbital-Docking-RL#towards-6-dof-turning-to-face-a-tumbling-target)), the relative spin, and for a tumbling target its spin rate.
- **Reward**: progress towards the port (+10 per 30 m), progress in attitude (+10 per π rad), a small cost per unit of thrust and torque, +20 for docking, −10 for a crash, −50 for flying more than 60 m away. There is **no term for the approach rules** in the reward.
- **Approach rules** (as in 3-DoF, along the port's axis): stay within a 30° cone around the axis (never less than 10 cm sideways), and stay under a glide slope: speed ≤ 0.5 cm/s + 0.002/s × distance along the axis. They are logged at every step and enforced only through CaT.

## Methods

| Method | Settings ([configs/](configs)) |
|---|---|
| PPO | PPO from scratch + curriculum, γ 0.995, λ 0.95, thrust/torque cost 0.01, 3M steps |
| PPO + CaT | + constraints as terminations (p_max 0.5, against 80 % of the limits), γ 0.9995, λ 0.995, costs 0.002, 6M steps |
| PPO + SCoCaT | PPO + CaT + a separate success critic |
| LQR + PD | LQR on the CW equations (Bryson: 10 m, 0.1 m/s, 0.01 m/s²) aimed 5 cm inside the port face; PD on the attitude error |
| Glide-slope tracker + PD | fly at 80 % of the glide-slope speed along the port axis and pull onto the axis; the same PD |

- **Curriculum** (reverse curriculum, as in 3-DoF): training starts 1 to 3 m from the port with a lenient dock (30 cm, 5 cm/s, 15°) and moves out and tightens by one step whenever half of the last 30 episodes docked, and back down if success collapses. Without it, nothing docked in 2M steps: plain PPO hovered near the port and PPO + CaT rammed it.
- **CaT** (constraints as terminations): breaking a rule ends the episode with a probability δ that grows with the size of the violation, up to 0.5, so a violation costs part of everything still to come. It enters PPO only through the advantage estimate (a soft termination); the reward has no rule terms. Its strength ramps up with the curriculum.
- **SCoCaT**: a second critic learns "will this episode dock?" from the same data, without CaT's terminations; its advantage is added to the reward advantage (both normalised), so the pull towards docking survives where the rules bite.
- **The classical controllers read the same observation as the agents**, so sensor noise in the stress test hits everyone equally.

## Code layout

```
src/rl_docking/
  mj_docking.py           MuJoCo physics in the orbital frame (CW forces, rotating-frame torque, ports)
  docking6_env.py         the 6-DoF docking environment (Docking6DoF-v0)
  docking6_curriculum.py  the training curriculum (Docking6DoFCurriculum-v0)
  docking6_baseline.py    LQR + PD and the glide-slope tracker + PD
  algos/ppo.py            PPO from scratch, with CaT and the SCoCaT success critic
  attitude.py, cw_dynamics.py, controllers.py, pointing_baseline.py   quaternions, CW model, LQR, attitude PD
  docking_env.py, curriculum.py, pointing_env.py                      the 3-DoF and pointing environments it grew from
configs/                  ppo.yaml, ppo_cat.yaml, ppo_scocat.yaml
scripts/
  evaluate.py             100 starts per controller -> results/evaluation[_tumble]_*.csv
  stress_test.py          perturbed worlds -> results/stress*.csv
  figures.py              tables and charts
  animate.py              MuJoCo-rendered GIFs
results/runs/             the 13 trained agents (weights, config, training log)
tests/                    physics, environment and PPO tests
```

## Run it

```bash
uv sync
uv run python -m pytest -q tests                                   # 94 tests

# train (about 3 hours each on one CPU core); tumbling target: see the comments in the configs
uv run python -m rl_docking.train --config configs/ppo_scocat.yaml --seed 0 --cpu
# (writes runs/<env>_ppo_<tag>_sd<seed>_<time>/; copy it to results/runs/<method>[_tumble]_sd<seed>/ to evaluate it)

# evaluate the shipped agents and the classical controllers, stress-test, make the charts
uv run python scripts/evaluate.py && uv run python scripts/evaluate.py --tumble
uv run python scripts/stress_test.py && uv run python scripts/stress_test.py --tumble
uv run python scripts/figures.py
uv run python scripts/animate.py --tumble --run results/runs/ppo_scocat_tumble_sd1
```

## References

- E. Todorov, T. Erez, Y. Tassa, *MuJoCo: A physics engine for model-based control*, IROS 2012.
- W. H. Clohessy, R. S. Wiltshire, *Terminal guidance system for satellite rendezvous*, Journal of the Aerospace Sciences, 1960.
- J. Schulman et al., *Proximal Policy Optimization Algorithms*, 2017. [arXiv:1707.06347](https://arxiv.org/abs/1707.06347)
- E. Chane-Sane et al., *CaT: Constraints as Terminations for Legged Locomotion*, 2024. [arXiv:2403.18765](https://arxiv.org/abs/2403.18765)
- SCoCaT: success-conditioned constraints as terminations for spacecraft docking (paper under review). Code: [snt-spacer/scocat-cstr-RL-docking](https://github.com/snt-spacer/scocat-cstr-RL-docking)
- C. Florensa et al., *Reverse Curriculum Generation for Reinforcement Learning*, CoRL 2017. [arXiv:1707.05300](https://arxiv.org/abs/1707.05300)
- T. H. Park, S. D'Amico, *Robust multi-task learning and online refinement for spacecraft pose estimation across domain gap* (SPNv2), Advances in Space Research, 2023. Errors used in the stress test: [tpark94/spnv2](https://github.com/tpark94/spnv2)
