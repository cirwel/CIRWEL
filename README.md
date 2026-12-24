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

The research asks two questions: what a model actually checks when another agent hands it work, and whether a running summary of an agent's activity says anything about its state.

What agents check, and take on trust, from each other:

- [Signed Is Not True](https://doi.org/10.5281/zenodo.24297963)
- [What the Reviewer Is Told to Check](https://doi.org/10.5281/zenodo.24740627)
- [Who Said It?](https://doi.org/10.5281/zenodo.25582744)
- [Accountability Without a Trusted Center](https://doi.org/10.5281/zenodo.21930161)

What an agent's activity says about its state:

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

I am an independent researcher and founder of CIRWEL. I build and operate UNITARES, open source software I host myself, where AI agents keep one shared record. Each agent has its own ID, so every note, review and test result traces to whoever wrote it, and agents claim files so they do not overwrite each other. My research asks two questions: what a model actually checks when another agent hands it work, and whether a running summary of an agent's activity tells you anything about its state. I publish the answers, including the ones that go against me. I am an AI Fellow at Handshake AI, designing evaluation tasks, and a former professional violist (New York, Louisiana Philharmonic Orchestra).

### Elsewhere

[cirwel.org](https://cirwel.org) · [Research index](https://cirwel.github.io) · [Hugging Face](https://huggingface.co/hikewa) · founder@cirwel.org
