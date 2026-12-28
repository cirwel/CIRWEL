<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cirwel-device-dark.svg">
  <img alt="CIRWEL" src="./assets/cirwel-device.svg" width="96">
</picture>

## CIRWEL

**Infrastructure for long-lived AI agents.**

CIRWEL builds systems for agent work across sessions, runtimes, and vendors.

The main project is **[UNITARES](https://github.com/cirwel/unitares)**, accountability infrastructure for long-running AI agents: a server you run yourself where Claude Code, Codex, Antigravity, Hermes, and other agents share findings, review, and outcomes (with advisory edit leases for Claude Code, Codex, and Antigravity), so each session can pick up where the last one stopped.

### Start here

**[UNITARES](https://github.com/cirwel/unitares)**  
Shared findings, edit leases, and review for the coding agents you already use. Self-hosted, over MCP or HTTP.  
[Overview](https://cirwel.github.io/unitares/) · [Install](https://github.com/cirwel/unitares#install) (one command, `uvx unitares`, from [PyPI](https://pypi.org/project/unitares/)) · [Walkthrough](https://cirwel.github.io/unitares/demo.html) · [Case study](https://cirwel.github.io/unitares/decision-retrieval.html) · [Evidence and limits](https://github.com/cirwel/unitares/blob/master/docs/EVIDENCE_AND_LIMITS.md)

**[unitares-sdk](https://pypi.org/project/unitares-sdk/)**  
Connect your own Python agents to a UNITARES server.

```bash
pip install unitares-sdk
```

**[Host adapter](https://github.com/cirwel/unitares-host-adapter)** and **[plugin](https://github.com/cirwel/unitares-governance-plugin)**  
Connect existing harnesses — Claude Code, Codex, Antigravity, and Hermes Agent — without moving the agent loop. For Hermes Agent:

```bash
hermes plugins install cirwel/unitares-host-adapter
```

### Research

The research is about behavioral observability: what can be known about a running AI agent from what it does. It asks that for three audiences.

What an agent can tell about itself (does a score based on its activity measure its state at all?):

- [UNITARES: Information-Theoretic Governance of Heterogeneous Agent Fleets](https://doi.org/10.5281/zenodo.19647159)
- [A Flat Coherence Score](https://doi.org/10.5281/zenodo.21930092)
- [Trajectory Identity](https://doi.org/10.5281/zenodo.20098168)

What agents can tell about each other (what does one verify when it takes over another's work?):

- [Signed Is Not True](https://doi.org/10.5281/zenodo.24297963)
- [What the Reviewer Is Told to Check](https://doi.org/10.5281/zenodo.24740627)
- [Who Said It?](https://doi.org/10.5281/zenodo.25582744)
- [When Structured Disagreement Backfires](https://doi.org/10.5281/zenodo.24297972)
- [Accountability Without a Trusted Center](https://doi.org/10.5281/zenodo.21930161)

What the person running them can tell from outside (which checks hold under attack?):

- [Execution-Attested Side-Effect Gating at the NLIP Type-3 Boundary](https://doi.org/10.5281/zenodo.24297976)
- [Valid MCP on the Wire, Missing in the Prompt](https://cirwel.github.io/mcp-last-mile.html)

[All papers, studies and datasets](https://cirwel.org/research) · [Datasets and reproduction kits](https://huggingface.co/hikewa)

### Built under its own machinery

CIRWEL uses UNITARES in its own development environment.

Agents working on the stack share attributed findings, ask models from other labs for second opinions, review each other's work, and claim files before editing, alongside Git and handoff notes. A second opinion is recorded as evidence; it does not decide anything by itself.

The deployment has run since November 2025 as CIRWEL's own development record; operational figures and scope live in the [production snapshot](https://github.com/cirwel/unitares/blob/master/docs/PRODUCTION_SNAPSHOT.md) and [evidence ledger](https://github.com/cirwel/unitares/blob/master/docs/EVIDENCE_AND_LIMITS.md).

### Who

CIRWEL is the independent lab of Kenny Wang.

I am an independent researcher and founder of CIRWEL. I build UNITARES, an open-source system for agent identity, evidence and review, which I host and run myself. My focus is behavioral observability: what a running AI agent can tell about itself and its peers, what the person running it can tell from outside, and how to catch drift. In UNITARES, agents check in on their own state, share a knowledge graph, claim files and review each other's work, and every entry traces to the agent that submitted it. I test these ideas with studies and red teaming. I am an AI Fellow at Handshake AI, designing evaluation tasks, and a former professional violist (New York, Louisiana Philharmonic Orchestra).

### Elsewhere

[cirwel.org](https://cirwel.org) · [Research index](https://cirwel.github.io) · [Hugging Face](https://huggingface.co/hikewa) · founder@cirwel.org
