# Details: how the 6-DoF docking task was built, and what went wrong on the way

Back to the [README](../README.md).

## The physics: MuJoCo in a rotating orbital frame

MuJoCo simulates rigid bodies in an inertial world. The local orbital frame (LVLH: x radial, y along the orbit, z normal), in which docking is naturally described, is not inertial: it rotates once per orbit (n = 0.00113 rad/s at 400 km). Two things are added on top of MuJoCo:

- **Clohessy-Wiltshire forces** on the chaser: a = [3n²x + 2n·vy, −2n·vx, −n²z] (gravity gradient and Coriolis), so the chaser drifts exactly as the linearised orbital equations say.
- **A rotating-frame torque** on both bodies, so their attitude, expressed relative to LVLH, still follows the inertial (Euler) equations: a body that is still in inertial space appears to turn at −n in LVLH (39° over a 10-minute approach), and a tumbling target keeps its angular momentum.

Both are applied through MuJoCo's passive-force callback, so they are evaluated **at every stage of the RK4 integrator** rather than held constant over a step; the free drift then matches the exact CW solution to under 1e-6 m after 600 s. The callback is global in MuJoCo, so it is installed only while this simulation steps (it also fires while a model compiles).

The target sits at the origin on a ball joint (it can turn but not move); the chaser has a free joint. Ports: the chaser's is on its +x face, the target's on its −y face. The goal pose is the target's port frame turned so that the two port axes face each other.

Tests ([tests/test_mj_docking.py](../tests/test_mj_docking.py)) check free drift against the exact CW solution, thrust against the discretised CW model, a still body turning at −n, a tumbling target against the attitude propagator, conservation of angular momentum, and that the ports line up in the docked pose.

## The environment

- **Everything the policy sees is in the target port's frame** ("as seen by the target"), including the relative velocity, which subtracts the target's own rotation. For a tumbling target, being "at rest relative to the port" means flying sideways with it: at 30 m from a port turning at 0.005 rad/s that is 15 cm/s, and the centripetal acceleration (ω²r = 0.00075 m/s²) stays well inside the thrust (0.01 m/s²).
- **Attitude as a quaternion with w ≥ 0.** q and −q are the same orientation; the 3-DoF repo's pointing study showed that a policy given raw quaternions often fails to learn, while the canonical form (w ≥ 0) learned on every seed.
- **Contact is the crossing of the port face's plane** between two steps (goal-frame x goes from negative to non-negative). At that moment it is a dock only if all four limits hold (sideways offset, closing speed, attitude, spin); anything else is a crash. Checking the crossing rather than a sphere means a fast chaser cannot jump through the face between steps.
- **Starts**: 10 to 30 m in front of the port, within 30° of its axis, with the chaser turned up to 30° away from the docked attitude, at rest relative to the target. Real final approaches start on the approach axis; anything further out (beside or behind the target) is a different phase (a fly-around), tested only in the stress test.
- **For the stress test only** (off by default): the target's body is an obstacle (touching it anywhere but the port is a crash), the port face is finite, and the cone and glide-slope rules only apply in front of the port and within 10 m. A test caught an early bug here: hitting the body from behind passed through the docking check and counted as a dock.

## Training: what it took to get PPO to dock

| Change | What happened |
|---|---|
| PPO, no curriculum, 2M steps | 0 % docked: plain PPO hovers near the port; with CaT it rams the port |
| + curriculum (start 1 to 3 m, lenient dock, move out with success) | plain PPO docks 100 % in about 2 minutes, but breaks the glide slope on 98 % of steps |
| + CaT at full strength from the start | flies out of bounds: the rules are impossible to meet before docking is learned |
| + CaT that ramps in with the curriculum | 90 to 100 % docked, still over the glide slope on more than 90 % of steps |
| discount 0.995 → 0.9995 (see below) | stuck: crashes on purpose (training return −9.4) |
| + thrust and torque costs 0.01 → 0.002 | docks again; CaT now slows it down, slowly |
| 3M → 6M steps | the glide-slope breaks keep falling until the end |
| + a success critic (SCoCaT) | docks more often and follows the rules better (README) |

### Every per-step quantity depends on the step length

The 3-DoF environment used 10 s steps; this one uses 1 s (attitude control needs it). Copying the 3-DoF discount (γ = 0.995) silently shrank the planning horizon from about 2000 s (1/(1−γ) = 200 steps of 10 s) to 200 s, much shorter than a 20-minute, rule-following approach. The time-scaled values are γ = 0.995^(1/10) ≈ 0.9995 and λ = 0.995.

With the longer horizon, the per-step thrust and torque costs added up over a slow approach to more than a crash costs (−10), so the agent learned to crash on purpose. Lowering them to 0.002 per step fixed it.

Not everything rescales the same way. CaT's termination probability is also "per step", but rescaling it the same way (p_max 0.5 → 1 − 0.5^(1/10) ≈ 0.067) made it worse than 0.5 at the same number of steps: the agent docked in about 7 minutes and was over the glide slope on 99 % of steps. p_max 0.5 stayed.

### Why the agents rush, and why it takes so long to stop

Following the glide slope from 30 m takes about 21 minutes (the limit grows from 0.5 cm/s at the port by 0.2 cm/s per metre). With γ = 0.9995 per second, the +20 for docking is worth 20 × 0.9995^1280 ≈ 10 after a rule-following approach, but about 19 after a 2-minute rush. CaT only charges for the steps actually spent breaking a rule, and a rush has few steps. So rushing is a good deal for the agent unless CaT bites hard, and because the curriculum lets it learn to rush on the easy stages first, unlearning it is slow: the runs were still improving at 6 million steps.

### Why SCoCaT helps here and did not in 3-DoF

In 3-DoF, SCoCaT made PPO rush harder (5.5 times the glide-slope limit): its success critic learns γ^(steps to dock), so its advantage pays for docking sooner, and plain CaT already docked every time, so there was nothing for it to fix. Here two things differ, and which one matters most is not settled by these runs:

- **CaT costs success here**: PPO + CaT docks 89 to 90 %, crashing at the port, which is exactly the situation the success critic is designed for (keeping a pull towards docking where the rules bite). With SCoCaT the same setting docks 98 to 99 %.
- **The discount over an approach is different** (1 s steps with γ = 0.9995 instead of 10 s steps with γ = 0.995), which changes how strongly the success critic favours docking sooner.

On the tumbling target, one SCoCaT seed in three never got past the easiest curriculum stage; with 3 seeds it is not clear whether this is bad luck or a real cost of the extra critic.

## The classical controllers

- **LQR + PD**: the 3-DoF LQR on the CW equations (1 s steps), with the goal-frame state rotated into LVLH and the command rotated into the chaser's body frame; attitude by a PD on the canonical attitude error. Aimed exactly at the port face, a regulator creeps up and stops on it without ever making contact, so it aims 5 cm inside the face (a real dock also needs a small closing speed to engage the latches). Three tunings were tried: aggressive (crashes, too fast), fuel saver (too slow: mostly times out on the still target, and crashes, times out or drifts away on the tumbling one) and balanced (docks every time); the balanced one is shown.
- **Glide-slope tracker + PD**: a speed command at 80 % of the glide-slope limit along the port axis, with a pull onto the axis, followed by a P-controller on velocity. It obeys the rules by design and is the reference for compliance.
- **Both read the policy's observation**, not the simulator's true state. The first version of the stress test let them read the true state, which would have made sensor noise hit only the learned policies.
- **The attitude PD's gains** (kd·dt / I must stay under 2 for a discrete PD to be stable) are the ones validated in the pointing study.

## The stress test

- **Actuator faults** are applied inside the simulator, under the controllers' feet: thrust scaled, rotated by 5°, or dropped on 10 % of steps; wheel torque scaled; a 2 cm centre-of-mass offset (thrust also creates a torque).
- **Inertia**: changing a body's inertia in a compiled MuJoCo model has no effect until `mj_setConst` recomputes the cached constants (MuJoCo precomputes the mass matrix of simple bodies). The first stress run silently had no inertia change at all; the giveaway was a result identical to the nominal one to the last digit.
- **Noise** is added to the observation: either fixed (5 cm, 2 mm/s, 1°, 0.002 rad/s per axis, as in 3-DoF) or camera-grade, sized from the published SPNv2 errors on SPEED+'s real-image test sets (lightbox: 6.5° and a pose score of 0.142; sunlamp: 11.1° and 0.230). The pose score is the attitude error in radians plus the position error divided by the range, so the position error is about 2.9 % (lightbox) and 3.7 % (sunlamp) of the range. Velocity and spin get 2 mm/s and 0.002 rad/s, as a filter would provide. The noise is independent at every step, with no filter: the result says how much a filter is needed, not how a full camera-based system would perform.

## What did not make it into the results

- **SAC** (which needed demonstrations from a classical controller to work in 3-DoF) was not run in 6-DoF.
- **Learning to dock from behind the target** needs a fly-around phase: a keep-out zone around the target, rules that switch on only near the approach axis (both are already in the environment, off by default), a reward that does not pull straight through the target, and a curriculum on the start angle.
