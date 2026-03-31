# Drug Discovery Pipeline — Agent Context

## What This Repo Is

An automated drug discovery pipeline built on AO. Five specialized agents collaborate to take a disease target from identification through IND filing, with decision gates at every major transition.

## Data Layout

```
input/disease-brief.md       — Starting disease description (user edits this)
data/target-database.yaml    — Known target annotations and druggability data
data/compound-library/       — Virtual compound libraries for screening
config/admet-rules.yaml      — ADMET property thresholds
config/tox-endpoints.yaml    — Toxicology endpoint thresholds
output/                      — Final IND package and deliverables
```

## Decision Gates

Each gate uses a decision contract that controls pipeline routing:

- **validate-target**: advance / weak-evidence / undruggable
- **evaluate-hits**: advance / optimize / no-hits
- **predict-admet**: advance / optimize / poor
- **preclinical-design**: advance / rework

## Models in Use

- **claude-opus-4-6** — target-biologist (most consequential early decision)
- **claude-sonnet-4-6** — med-chemist, dmpk-scientist, regulatory-strategist
- **claude-haiku-4-5** — tox-assessor (fast throughput screening)

## Rules for Agents

1. Read config files (admet-rules.yaml, tox-endpoints.yaml) before making assessments
2. Write outputs to correct paths — downstream agents depend on them
3. Use sequential-thinking MCP for multi-factor reasoning (SAR, druggability)
4. Be conservative: false-positive advancement wastes years of effort
5. Cite evidence quality explicitly — distinguish established from hypothetical
