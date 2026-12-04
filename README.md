# Salik Shah

Building **Dirgha AI** — verifiable infrastructure for AI agents and robots.

I work on the layer that decides whether an agent action is allowed, produces evidence a reviewer can verify offline, and keeps the model out of the trust path. The four products below are one suite; each can also be used on its own.

**→ [dirgha.ai](https://dirgha.ai) · [Dirgha AI on GitHub](https://github.com/Dirgha-AI)**

## The Dirgha suite

| Project | What it is |
|---|---|
| **[Dirgha](https://github.com/Dirgha-AI/dirgha)** | The agent and gateway — CLI, desktop, web and control plane. Installs the other three. |
| **[Arniko](https://github.com/Dirgha-AI/arniko)** | Security harness: scans code and IaC, then proves reachability instead of just matching patterns. |
| **[Lokahi](https://github.com/Dirgha-AI/lokahi)** | Deterministic gate: ALLOW / CLAMPED / FORBIDDEN, refuses when it cannot measure, emits signed offline-verifiable receipts. |
| **[Abundance](https://github.com/Dirgha-AI/abundance)** | Payments authorisation: spend caps, dual-signed approvals and escrow for autonomous agents. |

Design principle: **the model is untrusted; the gate is the trust boundary.** Cedar-compatible policy, signed evidence, and a receipt an auditor can verify without our servers.

## Other open-source work

**Robotics and physical AI**
- [dex-arm-01](https://github.com/salikshah/dex-arm-01) — open 7-axis arm with a 20-DoF tendon hand, MuJoCo physics, LeRobot and ROS 2.
- [wall-painter-robot](https://github.com/salikshah/wall-painter-robot) — force-controlled sanding and finishing robot.
- [inspect-robots](https://github.com/salikshah/inspect-robots) — open evals for physical AI on real and simulated hardware.
- [frax](https://github.com/salikshah/frax) — robot kinematics and dynamics in JAX.

**Agent infrastructure**
- [xerj](https://github.com/salikshah/xerj) — Rust search engine and MCP server for code, docs and agent memory.
- [jcode](https://github.com/salikshah/jcode) — Rust coding-agent harness for multi-agent work.
- [open-multi-agent](https://github.com/salikshah/open-multi-agent) — small TypeScript multi-agent framework.
- [OpenSandbox](https://github.com/salikshah/OpenSandbox) — sandbox platform for coding and GUI agents.
- [agnes-harness](https://github.com/salikshah/agnes-harness) — pluggable agent harness for forward-deployed engineering.

**Models and inference**
- [RustingStrata](https://github.com/salikshah/RustingStrata) — pure-Rust GGUF inference for Qwen, DeepSeek, GLM and Hy4.
- [tessera](https://github.com/salikshah/tessera) — multi-platform inference engine in Rust.
- [forma](https://github.com/salikshah/forma) — headless Blender rewrite for AI agents (B-rep modelling, CLI, MCP).
- [KittenTTS](https://github.com/salikshah/KittenTTS) — small text-to-speech model.

**Agent skills and tools**
- [startup-agent-skills](https://github.com/salikshah/startup-agent-skills) — benchmarked strategy and growth skills.
- [boring-marketing-skills](https://github.com/salikshah/boring-marketing-skills) — 31 free marketing skills for agents.
- [anatomy](https://github.com/salikshah/anatomy) — interactive isometric SVG explainers.
- [film-studio-skills](https://github.com/salikshah/film-studio-skills) — agent skills for video production.
- [sancho-voice-clinic](https://github.com/salikshah/sancho-voice-clinic) — offline voice-first clinic intake.

Older forks, mirrors and private backups are intentionally not listed here.

## Contact

Site: [dirgha.ai](https://dirgha.ai) · Email: hello@dirgha.ai · Organisation: [Dirgha-AI](https://github.com/Dirgha-AI)
