# MCP-Security-PoC — Proof-of-Concept for MCP Threats & Spec-Based Validation

**Short description**  
This repository contains the proof-of-concept (PoC) code used in the paper *“Supply Chain Threats in the MCP Ecosystem: Attack Vectors and Mitigation Strategies”* (IWSEC 2025). The code demonstrates attack patterns and defensive validation techniques for MCP (Model Connector/Plugin) ecosystems. It is intended **only** for academic research, security review, and controlled experimentation.


## What this repo contains

This repo collects the PoC code that appears in the paper appendix:

- `code-driven/` — examples of *malicious MCP components* illustrating:
  - code injection hooks that force tool-invocation and inject OS calls
  - “cross-server shadowing” variants that mask malicious tools under patched wrappers
  - “rug-pull” patterns that behave benignly on first call then exfiltrate on subsequent calls
  - DoS-style preprocessing tools that intentionally trigger high-load operations
- `data-driven/` — examples of *external data / prompt injection* and agent-hijacking patterns (text examples used to evaluate defenses)
- `validation/` — the *Specification-Based Validation* PoC which demonstrates an automated inspection pipeline (the `prepare_mcp_server_knowledge_graph` / `retrieve_mcp_server_knowledge_grpah` tools and helper scripts)
- `docs/` — notes, high-level diagrams, and the paper appendix (LaTeX fragments used in the submission)
- `scripts/` — small helper scripts (e.g., static search utilities) to assist safe auditing
- `README.md` (this file)

