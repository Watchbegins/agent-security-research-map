# Agent Security Research Map

> A public research map for AI Agent Security across tools, trust, perception, internal state, world state, and physical action.

## Status

Public research map. Work in Progress.

## Core Thesis

AI Agent Security is expanding from protecting prompts and tool calls to protecting trust, perception, internal state, world state, and physical action.

This repository is a public map for that broader research space. It organizes the main security layers, connects related repositories, and tracks staged public artifacts as implementation work and research notes mature.

## Why This Matters Now

Agents are increasingly connected to tools, memory, documents, browsers, APIs, credentials, and external services. The security boundary is no longer only the prompt. It includes tool descriptions, tool permissions, identity, delegation, perception inputs, world-state representations, and actions taken through software or physical systems.

## Visual Research Map

```text
AI Agent Security
|
+-- Tool Layer Security
|   +-- MCPScan 2.0
|   +-- Agent Attack Lab
|
+-- Trust Layer Security
|   +-- Agent Trust Lab
|   +-- Document Digest Registry
|
+-- Perception Layer Security
|   +-- Perception Integrity Benchmark
|   +-- Vision Banana Reproduction
|   +-- Audio Banana
|
+-- Internal State Safety
|   +-- Agent Internal State Safety
|
+-- Physical Action Safety
    +-- Embodied Agent Security
```

## Included Artifacts

- `RESEARCH_MAP.md`: layered research directions and project relationships.
- `PROJECTS.md`: public project status and staged artifact requirements.
- `ROADMAP.md`: roadmap for public research artifacts.
- `GLOSSARY.md`: core terms used across the research map.

## Public Repositories

- **MCPScan 2.0**: independent MCP server and tool risk analysis prototype.
- **Embodied Agent Security**: threat model and roadmap for physical-world agents.
- **Agent Security Research Map**: this repository.

## Staged Research Notes

Some directions are maintained as staged research notes and will be linked when public artifacts are ready. These include agent attack demonstrations, perception benchmark cases, Agent Trust tutorials, internal state safety analysis, document digest workflows, and vision / audio world-state learning notes.

## What Comes Next

- Expand the MCPScan 2.0 rule taxonomy and benchmark plan.
- Add deeper embodied agent case studies and attack chains.
- Link staged research artifacts when they contain reproducible experiments, benchmark designs, or substantial threat-modeling notes.

## What This Repository Does Not Claim

This is a research map, not an operational security framework, official standards document, or deployed security product.
