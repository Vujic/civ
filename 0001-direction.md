# 0001 · Founding choices

**Status — Agreed direction**

Build an original game from first principles. Reuse libraries and assets selectively. Learning Rust and game development is part of the goal, alongside performance and the freedom to change fundamental rules.

- Start on Windows x86, provisionally interpreted as x86-64. Plan for native Windows ARM64. Other operating systems are optional.
- Render a 3D hex world. Start with simple geometry and allow model replacement. Defer music and sound. Track provenance and redistribution terms for imported and generated assets.
- Enforce one unit per hex. Make positioning matter. Avoid support pieces whose only purpose is to follow another unit around.
- Let players compare development strategies. Each new system should justify the recurring actions it demands.
- Design for AI-assisted development, content creation, opponents and testing. Decide how each works through experiments.
- Build for personal play and friends. Public release, licensing and multiplayer remain open.

## Consequences

We own the simulation, tooling and performance work. We can build a specialized engine if it helps. The renderer, engine framework, data layout and concurrency model remain undecided. Revisit dependencies if they obstruct native builds, profiling or low-latency play.
