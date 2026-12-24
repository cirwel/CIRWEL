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
[Install](https://github.com/cirwel/unitares#install) (one command, `uvx unitares`, from [PyPI](https://pypi.org/project/unitares/)) · [Walkthrough](https://cirwel.github.io/unitares/demo.html) · [Evidence and limits](https://github.com/cirwel/unitares/blob/master/docs/EVIDENCE_AND_LIMITS.md)

**[unitares-sdk](https://pypi.org/project/unitares-sdk/)**  
Connect your own Python agents to a UNITARES server.

```bash
pip install unitares-sdk
```

**[Host adapter](https://github.com/cirwel/unitares-host-adapter)** and **[plugin](https://github.com/cirwel/unitares-governance-plugin)**  
Connect existing harnesses such as Claude Code, Codex, and Hermes without moving the agent loop.

### Research

The research asks three questions: what an agent verifies when it takes over another agent's work, which checks software can enforce, and whether a score based on an agent's activity measures its state at all.

How agents check each other's work, and which checks software can enforce:

- [Signed Is Not True](https://doi.org/10.5281/zenodo.24297963)
- [What the Reviewer Is Told to Check](https://doi.org/10.5281/zenodo.24740627)
- [Who Said It?](https://doi.org/10.5281/zenodo.25582744)
- [Accountability Without a Trusted Center](https://doi.org/10.5281/zenodo.21930161)

Whether a score based on an agent's activity measures its state:

- [UNITARES: Information-Theoretic Governance of Heterogeneous Agent Fleets](https://doi.org/10.5281/zenodo.19647159)
- [A Flat Coherence Score](https://doi.org/10.5281/zenodo.21930092)
- [Trajectory Identity](https://doi.org/10.5281/zenodo.20098168)

[All papers, studies and datasets](https://cirwel.org/research) · [Datasets and reproduction kits](https://huggingface.co/hikewa)

### Built under its own machinery

CIRWEL uses UNITARES in its own development environment.

Agents working on the stack share attributed findings, ask models from other labs for second opinions, review each other's work, and claim files before editing, alongside Git and handoff notes. A second opinion is recorded as evidence; it does not decide anything by itself.

The deployment has run since November 2025 as CIRWEL's own development record; operational figures and scope live in the [production snapshot](https://github.com/cirwel/unitares/blob/master/docs/PRODUCTION_SNAPSHOT.md) and [evidence ledger](https://github.com/cirwel/unitares/blob/master/docs/EVIDENCE_AND_LIMITS.md).

### Who

CIRWEL is the independent lab of Kenny Wang.

I am an independent researcher and founder of CIRWEL. I direct the design of UNITARES, open source software I host and run myself, where my AI agents coordinate and keep one shared record. Each agent has its own ID, so every entry traces to the agent that submitted it. Agents claim files to coordinate edits, search each other's findings, and ask for reviews. I study three questions: what an agent verifies when it takes over another agent's work, which checks software can enforce, and whether a score based on an agent's activity measures its state at all. I am an AI Fellow at Handshake AI, designing evaluation tasks, and a former professional violist (New York, Louisiana Philharmonic Orchestra).

### Elsewhere

[cirwel.org](https://cirwel.org) · [Research index](https://cirwel.github.io) · [Hugging Face](https://huggingface.co/hikewa) · founder@cirwel.org
