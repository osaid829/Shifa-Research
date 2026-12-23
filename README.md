# Project Shifa

Project Shifa explores persistent, context-aware personal AI on a native desktop. Its research vision is a system that remembers the provenance of information, maintains continuity across restarts, and revises conclusions when evidence changes.

## Architecture

```text
Native SwiftUI / AppKit interface
            |
     Local interaction
            |
  Deterministic coordinator
     |       |        |
  Memory  Self-model  Provider adapters
     |       |        |
  Governed SQLite     Optional inference
            |
   Evidence and receipts
```

The coordinator governs identity, evidence and permissions. Models can propose interpretations. External operations require governed grants and verified receipts. The R1 design describes a single decision path and bounded development from evidence.

## Development highlights

- Native interface and local speech and snapshot-vision integrations.
- SQLite and FTS5 memory with source-linked retrieval, correction and recovery.
- Isolated native recovery accepted for two cold restarts and a bounded lesson comparison.
- Deterministic ALIVE evidence selection and ranking qualified on synthetic fixtures.
- R1-C1 design ratified by the Owner on December 20, 2026. Ratification does not authorize migration, training or release. Q1 remains HOLD.

## Explore

- [Capabilities and limitations](docs/capabilities.md)
- [Implementation roadmap](docs/roadmap.md)
- [Cognitive recovery evidence](docs/cognitive-recovery.md)
- [Attribution register](docs/attribution.md)

Project Shifa remains a research prototype. Candidate results and proposed capabilities have separate qualification gates.
