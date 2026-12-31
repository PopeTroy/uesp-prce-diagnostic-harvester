# uesp-prce-diagnostic-harvester

Hybrid neuro-symbolic diagnostic and control engine built on **UESP-PRCE** (Unified Enterprise Synthesis Protocol / Prophet Resonance Core Engine) with a **cephalopod-isomorphic** control topology:

- **Sandboxes:** 6 isolated diagnostic sandboxes (`sandbox_id` 0..5), each allocated a `1:6000` quantum clock cycle budget (`36,000` base cycles; optional `6,000` mantle overflow ceiling = `42,000`).
- **Control Stack:** Drift observers, MIMO decoupling matrices, heuristics arbitration, TTL failover, bounded DDPG policies (ONNX Runtime + CUDA/TensorRT), and C++ anti-windup PID controllers.
- **Symbolic Contracts:** UGPE and Law of Dimensional Overwrite expressed as bounded, auditable invariant terms in `schemas/equations.schema.json`.
