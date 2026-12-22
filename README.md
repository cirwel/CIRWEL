<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cirwel-device-dark.svg">
  <img alt="CIRWEL" src="./assets/cirwel-device.svg" width="96">
</picture>

## CIRWEL

**Infrastructure for long-lived AI agents.**

CIRWEL builds systems for agent work across sessions, runtimes, and vendors.

The main project is **[UNITARES](https://github.com/cirwel/unitares)**, accountability infrastructure for long-running AI agents: a server you run yourself where Claude Code, Codex, and other agents share findings, edit leases, review, and outcomes, so each session can pick up where the last one stopped.

### Start here

**[UNITARES](https://github.com/cirwel/unitares)**  
Shared findings, edit leases, and review for the coding agents you already use. Self-hosted, over MCP or HTTP.  
[Install](https://github.com/cirwel/unitares#install) (one command, `uvx unitares`, from [PyPI](https://pypi.org/project/unitares/); or Docker, or Homebrew on Apple Silicon Macs) · [Walkthrough](https://cirwel.github.io/unitares/demo.html) · [Evidence and limits](https://github.com/cirwel/unitares/blob/master/docs/EVIDENCE_AND_LIMITS.md)

**[unitares-sdk](https://pypi.org/project/unitares-sdk/)**  
Connect your own Python agents to a UNITARES server.

```bash
pip install unitares-sdk
```

**[Host adapter](https://github.com/cirwel/unitares-host-adapter)** and **[plugin](https://github.com/cirwel/unitares-governance-plugin)**  
Connect existing harnesses such as Claude Code, Codex, and Hermes without moving the agent loop.

### Research

CIRWEL studies longitudinal runtime state estimation, behavioral trajectory identity, and verifiable attestation across agent fleets:

- [UNITARES: Information-Theoretic Governance of Heterogeneous Agent Fleets](https://doi.org/10.5281/zenodo.19647159)
- [Trajectory Identity](https://doi.org/10.5281/zenodo.20098168)
- [A Flat Coherence Score](https://doi.org/10.5281/zenodo.21930092)
- [Accountability Without a Trusted Center](https://doi.org/10.5281/zenodo.21930161)
- [Datasets and reproduction kits](https://huggingface.co/hikewa)

### Built under its own machinery

CIRWEL uses UNITARES in its own development environment.

Agents working on the stack share attributed findings, ask models from other labs for second opinions, review each other's work, and claim files before editing, alongside Git and handoff notes. A second opinion is recorded as evidence; it does not decide anything by itself.

The deployment has run since November 2025 as CIRWEL's own development record; operational figures and scope live in the [production snapshot](https://github.com/cirwel/unitares/blob/master/docs/PRODUCTION_SNAPSHOT.md) and [evidence ledger](https://github.com/cirwel/unitares/blob/master/docs/EVIDENCE_AND_LIMITS.md).

### Elsewhere

[cirwel.org](https://cirwel.org) · [Research index](https://cirwel.github.io) · [Hugging Face](https://huggingface.co/hikewa) · founder@cirwel.org
