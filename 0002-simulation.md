# 0002 · A replayable simulation shared by people and agents

**Status — Proposed**

We want to branch a game at a decision, compare strategies, reproduce bugs and run many games without a GPU. Putting game rules in frame updates would tie every experiment to a running client.

## Proposal

A Rust library owns world state. A 3D client and a command-line runner submit typed commands through the same validator. Agents receive observations limited to what their side can see. The simulation returns events with reasons for changes. The client can skip animations without changing results.

Record a versioned start state, rules version, seed and ordered commands. Save checkpoints for branching. Define stable tie-breaking, explicit random streams and canonical state comparisons. Keep frame time, pointer width and unordered iteration out of outcomes. Test replay parity on x64 and native ARM64 before claiming it.

## AI use

- Start with a simple scripted opponent as a reproducible baseline. Compare new planners on paired starts with swapped sides and fixed work budgets.
- Let a model propose commands through the same interface. Log accepted commands for replay without another model call. Keep network inference off the turn's critical path.
- Give coding agents a minimal failing replay and a command to verify the fix. Use generated scenarios to probe invariants such as occupancy and conservation of resources.
- Check imported art for scale, orientation and triangle budgets. Keep an asset manifest so a model can be replaced without changing game rules.

## Cost and alternative

A shared core requires explicit state boundaries and replay versioning. A single engine scene would get the first interactive demo running sooner. Start with a single-threaded reference implementation and one replay fixture. Measure before adding parallel scheduling, incremental caches or a general-purpose engine.
