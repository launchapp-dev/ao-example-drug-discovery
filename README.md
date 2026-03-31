# Drug Discovery Pipeline

End-to-end drug discovery automation — from disease target identification through IND (Investigational New Drug) filing package generation. The pipeline mirrors the real pharmaceutical R&D cascade with decision gates at each stage.

## Workflow Diagram

```
[define-target]              Identify disease mechanism and select molecular target
       │
       ▼
[validate-target] ◄──────── Evaluate druggability, genetic evidence, competitive landscape
       │  weak-evidence/undruggable → back to define-target
       ▼
[screen-compounds]           Virtual compound library screening
       │
       ▼
[evaluate-hits] ◄────────── Assess hits for drug-likeness, selectivity, novelty
       │  optimize/no-hits → back to screen-compounds
       ▼
[optimize-leads]             SAR-driven lead optimization
       │
       ▼
[predict-admet] ◄────────── ADMET property prediction and risk flagging
       │  optimize/poor → back to optimize-leads
       ▼
[assess-toxicology]          Structural alerts, safety pharmacology, genotoxicity screening
       │
       ▼
[preclinical-design] ◄───── IND-enabling study design (GLP tox, PK/TK, safety pharm)
       │  rework → back to assess-toxicology
       ▼
[generate-ind-package]       Write IND sections per FDA CTD format
       │
       ▼
[compile-submission]         Package all outputs into filing-ready deliverable
```

## Quick Start

```bash
cd workflows/drug-discovery

# Edit the disease brief before starting
vim input/disease-brief.md

# Run the full pipeline
ao workflow run drug-discovery

# Or run just target validation
ao workflow run target-validation-only

# Or run lead optimization (mid-stage)
ao workflow run lead-optimization

# Or generate IND package only (late-stage)
ao workflow run ind-package-only
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **target-biologist** | claude-opus-4-6 | Disease biology expert — target identification and validation |
| **med-chemist** | claude-sonnet-4-6 | Medicinal chemist — compound screening, SAR analysis, lead optimization |
| **dmpk-scientist** | claude-sonnet-4-6 | ADMET specialist — pharmacokinetic and safety property prediction |
| **tox-assessor** | claude-haiku-4-5 | Toxicology screener — structural alerts, safety pharmacology |
| **regulatory-strategist** | claude-sonnet-4-6 | IND regulatory expert — preclinical study design, FDA filing |

## Workflows

| ID | Description |
|---|---|
| `drug-discovery` | Full cascade: target → IND filing |
| `target-validation-only` | Early-stage feasibility check |
| `lead-optimization` | Mid-stage: screening → toxicology |
| `ind-package-only` | Late-stage: IND document generation |

## AO Features Demonstrated

- Multi-agent pipeline with 5 specialized agents across 3 model tiers
- Complex decision routing with rework loops at every major gate
- Domain-specific decision contracts (druggability, ADMET, toxicology)
- Structured output contracts (compound profiles, study protocols, IND sections)
- Multiple workflow variants for different pipeline entry points
- Sequential-thinking MCP for complex SAR and druggability reasoning

## Sample Data

The included sample targets the NASH/MAFLD therapeutic area. Edit `input/disease-brief.md` and `data/target-database.yaml` to run against your own disease target.
