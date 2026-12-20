# Hi, I'm anuidy

CS student focusing on **Agentic RL training infrastructure** (post-training loss/reward correctness, rollout stability) and **Agent execution control & evaluation**, with a research background in **Multimodal Representation & Retrieval**.

**Core Stack**: Python, PyTorch, Node.js / JavaScript, C++

---

## Open-Source Contributions

| Repository | Issue / PR | Scope | Status |
|---|---|---|---|
| [THUDM/slime](https://github.com/THUDM/slime) | [#2564](https://github.com/THUDM/slime/issues/2564) | Fix per-sample loss divisor accounting when `remove_sample` filters samples during rollout/training | Issue Claimed / Fix Ready |

---

## Featured Project

### [agent-loopguard](https://github.com/anuidy/agent-loopguard)
Tool-semantic loop control plugin and evaluation harness for DeepSeek Harness (derived from `@goodandready/dsh-agent-loop-guard@0.2.24`).
- Fixed native `tools/result(exec, result)` two-argument event integration and call reservation lifecycle boundaries (`callId` correlation, uncommitted refund, cross-epoch rollback safety, session disposal isolation).
- Implemented three opt-in tool-semantic mechanisms: shell action-identity normalization (`bash`/`pwsh`), foreground shell / `unittest` evidence denoising, and a dedicated per-turn wait budget ledger (`job_output`).
- Packaged as an installable headless DSH plugin bundle with 45 offline regression tests (38 Node.js + 7 Python), 33 controlled component/ablation traces, and bounded headless smoke verification.

---

## Research Interests & Contact

- **Agentic RL**: Post-training loss/reward formulation, rollout efficiency, and distributed RL training systems
- **Agent Systems**: Tool-runtime guardrails, execution-loop control, and reproducible trajectory evaluation
- **Multimodal Representation & Retrieval**

GitHub: [@anuidy](https://github.com/anuidy)
