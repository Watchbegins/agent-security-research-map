# Research Map

## Core Narrative

AI Agent Security is expanding through several layers:

```text
Prompt / Context Safety
-> Tool and MCP Security
-> Agent Trust Infrastructure
-> Perception Integrity
-> Internal State Safety
-> Embodied / Physical-World Agent Security
```

## 1. MCP Tool Security

MCP tools give agents access to external systems. Security analysis should examine tool descriptions, tool schemas, permissions, file access, network access, shell execution, tool outputs, and multi-step invocation chains.

Main public project:

- MCPScan 2.0

## 2. Agent Attack and Defense

Agent attacks often happen as chains: prompt injection, tool hijacking, memory poisoning, context injection, goal hijacking, and unsafe delegation.

Staged private project:

- Agent Attack Lab

## 3. Agent Trust Infrastructure

Agent systems need identity, delegation, authorization, revocation, audit receipts, and verifiable intent. This connects to ASL, DID, VC, Intent Digest, Authorization Digest, and related standards work.

Staged private project:

- Agent Trust Lab

## 4. Document Digest to Intent Digest

Document digest workflows show how integrity can be verified without exposing full content. The same design pattern can help explain Intent Digest and Authorization Digest for agents.

Staged private project:

- Document Digest Registry

## 5. Embodied Agent Security

Embodied agents connect perception, world state, planning, tool invocation, and physical action. A failure in any layer can become a physical-world safety risk.

Main public project:

- Embodied Agent Security

## 6. Perception Integrity

Agents need to verify not only what they intend to do, but also what they see, hear, and believe about the world.

Staged private project:

- Perception Integrity Benchmark

## 7. Internal State Safety

Long-horizon and embodied agents may need safety controls around internal state drift, risk-region detection, action gating, and emergency stop mechanisms.

Staged private project:

- Agent Internal State Safety

## 8. Vision World-State Learning

Generative vision models may learn structure about depth, segmentation, object state, and scene layout. This creates opportunities and risks for embodied agents.

Staged private project:

- Vision Banana Reproduction

## 9. Audio World-State Learning

Audio can provide safety-critical clues about events outside the visual field, such as impacts, material changes, breaking objects, and distance cues.

Staged private project:

- Audio Banana

