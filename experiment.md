# First playable experiment · The river crossing

**Status — Proposed**

A settlement has enough production for either irrigation or a second combat unit. A rival approaches a narrow crossing. Can better positioning buy enough time for the investment to pay off?

1. Generate a small seeded hex valley with two settlements, a river and a ford. Render it in 3D with simple meshes, camera controls and hex selection.
2. Implement movement, blocking, combat, food, growth and production. Preview a multi-turn route and interrupt it when a newly visible threat changes the plan.
3. Branch at the production choice. Play both branches for 20 turns against the same scripted opponent. Compare population, cumulative production, losses and control of the ford. Show when the outcomes first diverge.
4. Change the terrain or arrival time. If one opening wins under every condition, investigate why.

## Evidence to collect

| Question | Measurement |
| --- | --- |
| Is it responsive? | Median and p95 input-to-visible-feedback latency and frame time during camera movement |
| Is waiting rare? | Median and p95 end-turn-to-control time, split into opponent planning, rules and presentation |
| Is it efficient? | Headless turns per second and peak memory on the valley and a separate crowded late-game fixture |
| Is it tedious? | Mandatory prompts and repeated orders per turn, with a short note on which decisions felt consequential |
| Is it reproducible? | Compare canonical state after every turn across repeated runs and both clients |

Record hardware, build profile, revision, map dimensions, unit counts, seed and sample count. Report cold starts separately. Set performance budgets once the reference machine and workloads are defined.
