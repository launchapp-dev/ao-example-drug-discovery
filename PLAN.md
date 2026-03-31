# Drug Discovery Pipeline — Example Plan

## Overview

An AI-powered drug discovery pipeline that takes a disease target through the full discovery
cascade: target validation from disease biology, virtual compound screening, hit-to-lead
optimization with SAR analysis, ADMET property prediction, preclinical study design, and
IND-enabling package generation. Uses structured reasoning for complex SAR decisions,
multi-verdict progression gates at each stage, and multiple specialized agents spanning
biology, medicinal chemistry, pharmacology, toxicology, and regulatory strategy.

Distinct from pharmacovigilance (post-market safety) — this is pre-clinical discovery.

## Agents

| Agent | Model | Role |
|---|---|---|
| **target-biologist** | claude-opus-4-6 | Disease biology expert — validates targets, analyzes pathways, assesses druggability |
| **med-chemist** | claude-sonnet-4-6 | Medicinal chemistry — screens compounds, optimizes leads, SAR analysis |
| **dmpk-scientist** | claude-sonnet-4-6 | DMPK/ADMET specialist — predicts absorption, distribution, metabolism, excretion, toxicity |
| **tox-assessor** | claude-haiku-4-5 | Fast toxicology screen — flags liabilities, predicts safety margins |
| **regulatory-strategist** | claude-sonnet-4-6 | IND strategy — designs preclinical studies, writes regulatory sections |

## Phase Pipeline

```
define-target (target-biologist)
    |
validate-target (target-biologist) --> verdict
    |                                    |
    |   validated ─────────────────────>|
    |   weak-evidence ─────────────────> rework to define-target (refine hypothesis)
    |   undruggable ───────────────────> FAIL (terminate pipeline)
    |
screen-compounds (med-chemist)
    |
evaluate-hits (med-chemist) --> verdict
    |                             |
    |   promising ───────────────>|
    |   optimize ────────────────> rework to screen-compounds (expand search)
    |   no-hits ─────────────────> FAIL (terminate)
    |
optimize-leads (med-chemist) — SAR analysis with sequential-thinking
    |
predict-admet (dmpk-scientist) --> verdict
    |                                |
    |   acceptable ─────────────────>|
    |   optimize ───────────────────> rework to optimize-leads (fix properties)
    |   poor ───────────────────────> FAIL (terminate)
    |
assess-toxicology (tox-assessor)
    |
preclinical-design (regulatory-strategist) --> verdict
    |                                           |
    |   ready ─────────────────────────────────>|
    |   rework ────────────────────────────────> rework to assess-toxicology
    |
generate-ind-package (regulatory-strategist)
    |
compile-submission (command)
```

## Phases Detail

### 1. `define-target` (agent: target-biologist)
- Read disease brief from `input/disease-brief.md`
- Read known targets database from `data/target-database.yaml`
- Identify candidate molecular targets:
  - Disease pathway analysis (mechanism of action hypothesis)
  - Literature evidence for target role in disease
  - Existing drugs against this target family
  - Genetic evidence (GWAS, loss-of-function studies)
- Assess target druggability:
  - Protein class (kinase, GPCR, ion channel, enzyme, etc.)
  - Binding site accessibility
  - Selectivity challenges (closely related family members)
- Output `workspace/target-profile.json`

### 2. `validate-target` (agent: target-biologist)
- Read `workspace/target-profile.json`
- Use sequential-thinking MCP for structured target validation:
  - Strength of disease linkage evidence
  - Druggability assessment (structural, biochemical)
  - Competitive landscape (existing drugs/programs)
  - Safety hypothesis (on-target vs off-target risk)
  - Commercial viability (patient population, unmet need)
- **Decision contract** — verdict:
  - `validated` — Strong evidence, druggable target, proceed to screening
  - `weak-evidence` — Target plausible but needs refined hypothesis; rework
  - `undruggable` — Target cannot be modulated with small molecules; terminate
- Output `workspace/target-validation.json`

### 3. `screen-compounds` (agent: med-chemist)
- Read validated target profile from `workspace/target-validation.json`
- Read compound library from `data/compound-library.yaml`
- Virtual screening:
  - Filter by target class compatibility (kinase inhibitor scaffolds, etc.)
  - Apply Lipinski's Rule of Five filters
  - Score structural diversity
  - Flag PAINS (pan-assay interference compounds)
  - Rank by predicted binding affinity
- Select top hits (3-5 compounds) for evaluation
- Output `workspace/screening-results.json`

### 4. `evaluate-hits` (agent: med-chemist)
- Read `workspace/screening-results.json`
- Evaluate each hit compound:
  - Predicted potency (IC50/EC50 range)
  - Selectivity over related targets
  - Chemical tractability (synthetic feasibility)
  - Intellectual property landscape (known scaffolds)
  - Drug-likeness metrics (MW, logP, HBD, HBA, TPSA, rotatable bonds)
- **Decision contract** — verdict:
  - `promising` — One or more hits suitable for lead optimization
  - `optimize` — Hits marginal, expand screening with modified criteria; rework
  - `no-hits` — No viable hits identified; terminate
- Output `workspace/hit-evaluation.json`

### 5. `optimize-leads` (agent: med-chemist)
- Read `workspace/hit-evaluation.json`
- Use sequential-thinking MCP for SAR (Structure-Activity Relationship) analysis:
  - Identify pharmacophore (minimal structural features for activity)
  - Map substituent effects on potency
  - Balance potency vs selectivity vs drug-likeness
  - Design analogs addressing liabilities
- For each lead candidate, define:
  - Optimized structure with rationale
  - Predicted potency improvement
  - Synthetic route proposal
  - Key risks and mitigation
- Output `workspace/lead-optimization.json`

### 6. `predict-admet` (agent: dmpk-scientist)
- Read `workspace/lead-optimization.json`
- Read ADMET prediction rules from `config/admet-rules.yaml`
- Predict for each lead:
  - **Absorption**: oral bioavailability estimate, permeability (Caco-2 prediction), solubility
  - **Distribution**: plasma protein binding, volume of distribution, BBB penetration
  - **Metabolism**: CYP450 liability (CYP3A4, 2D6, 2C9), metabolic stability, metabolite prediction
  - **Excretion**: clearance prediction, half-life estimate, renal vs hepatic elimination
  - **Toxicity flags**: hERG liability, reactive metabolites, hepatotoxicity risk, mutagenicity (Ames)
- **Decision contract** — verdict:
  - `acceptable` — ADMET profile supports progression to preclinical
  - `optimize` — Specific ADMET liabilities identified, rework leads to fix
  - `poor` — Fundamental ADMET issues, terminate this scaffold
- Output `workspace/admet-prediction.json`

### 7. `assess-toxicology` (agent: tox-assessor)
- Read `workspace/admet-prediction.json` and `workspace/lead-optimization.json`
- Read toxicology reference from `config/tox-endpoints.yaml`
- Fast toxicology assessment:
  - Structural alerts (known toxicophores)
  - Predicted therapeutic index (efficacy dose vs toxic dose)
  - Target-related toxicity risk (mechanism-based)
  - Off-target panel prediction (safety pharmacology)
  - Genotoxicity risk assessment
  - Organ toxicity flags (liver, kidney, cardiac)
- Recommend safety studies needed for IND
- Output `workspace/tox-assessment.json`

### 8. `preclinical-design` (agent: regulatory-strategist)
- Read all workspace artifacts (target validation through tox assessment)
- Design IND-enabling preclinical study package:
  - GLP toxicology study protocol (species, duration, dose levels)
  - Safety pharmacology study design (CNS, cardiovascular, respiratory)
  - Genotoxicity battery (Ames, chromosome aberration, micronucleus)
  - Pharmacokinetic studies (species, routes, sampling)
  - Efficacy model studies (disease relevance, endpoints)
- **Decision contract** — verdict:
  - `ready` — Preclinical package is well-designed, proceed to IND writing
  - `rework` — Need additional toxicology data or clarification; rework
- Output `workspace/preclinical-study-design.json`

### 9. `generate-ind-package` (agent: regulatory-strategist)
- Read all workspace artifacts
- Read IND templates from `templates/`
- Generate IND filing sections:
  - Module 1: Cover letter and FDA Form 1571 summary
  - Module 2.4: Nonclinical overview
  - Module 2.6: Nonclinical written summaries (pharmacology, PK, toxicology)
  - Module 4 summaries: Nonclinical study reports (tabulated summaries)
  - Investigator's Brochure (IB) draft sections
  - Clinical protocol synopsis (Phase 1 first-in-human design)
- Output `output/ind-cover-letter.md`
- Output `output/nonclinical-overview.md`
- Output `output/nonclinical-summaries.md`
- Output `output/investigators-brochure.md`
- Output `output/phase1-protocol-synopsis.md`

### 10. `compile-submission` (command phase)
- Run `scripts/compile.sh` to assemble IND package
- Generate `output/ind-submission-manifest.json` with all file references
- Create `output/executive-summary.md` summarizing the discovery program
- Validate all required sections are present

## Workflow Definitions

### Primary: `drug-discovery` (full pipeline)
```yaml
phases:
  - define-target
  - validate-target:
      on_verdict:
        weak-evidence:
          target: define-target
        undruggable:
          target: define-target
      max_rework_attempts: 2
  - screen-compounds
  - evaluate-hits:
      on_verdict:
        optimize:
          target: screen-compounds
        no-hits:
          target: screen-compounds
      max_rework_attempts: 2
  - optimize-leads
  - predict-admet:
      on_verdict:
        optimize:
          target: optimize-leads
        poor:
          target: optimize-leads
      max_rework_attempts: 2
  - assess-toxicology
  - preclinical-design:
      on_verdict:
        rework:
          target: assess-toxicology
      max_rework_attempts: 2
  - generate-ind-package
  - compile-submission
```

### Secondary: `target-validation-only` (early-stage assessment)
```yaml
phases:
  - define-target
  - validate-target
```

### Tertiary: `lead-optimization` (mid-stage, target already validated)
```yaml
phases:
  - screen-compounds
  - evaluate-hits:
      on_verdict:
        optimize:
          target: screen-compounds
      max_rework_attempts: 2
  - optimize-leads
  - predict-admet:
      on_verdict:
        optimize:
          target: optimize-leads
      max_rework_attempts: 2
  - assess-toxicology
```

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| filesystem | @modelcontextprotocol/server-filesystem | Read disease briefs, compound libraries, write all artifacts |
| sequential-thinking | @modelcontextprotocol/server-sequential-thinking | Structured reasoning for target validation and SAR analysis |

## Supporting Files

### Config
- `config/admet-rules.yaml` — ADMET prediction rules and thresholds (Lipinski, Veber, etc.)
- `config/tox-endpoints.yaml` — Toxicology endpoint reference (ICH S7A/S7B, M3(R2))
- `config/screening-filters.yaml` — Compound screening filters (PAINS, Lipinski, drug-likeness)

### Data
- `data/target-database.yaml` — Known drug targets with druggability annotations (subset for demo)
- `data/compound-library.yaml` — Virtual compound library (50 fictional compounds with properties)
- `data/kinase-selectivity-panel.yaml` — Kinase family selectivity reference data

### Sample Input
- `input/disease-brief.md` — Idiopathic pulmonary fibrosis (IPF) — disease biology, current treatments, unmet need

### Scripts
- `scripts/compile.sh` — Assemble IND submission package, validate completeness

### Templates
- `templates/ind-cover-letter.md` — FDA Form 1571 cover letter template
- `templates/nonclinical-overview.md` — ICH M4(S) Module 2.4 template
- `templates/investigators-brochure.md` — IB section template
- `templates/phase1-protocol.md` — First-in-human Phase 1 protocol synopsis template

### Output
- `output/` — Final IND filing sections and submission manifest
- `workspace/` — Intermediate artifacts (target profiles, screening results, ADMET predictions)

## AO Features Demonstrated

1. **Deep multi-agent pipeline** — 5 specialized agents (biologist, chemist, DMPK, tox, regulatory) across 3 model tiers
2. **Multi-model routing** — Opus for complex target validation, Sonnet for chemistry/ADMET/regulatory, Haiku for fast tox screen
3. **Three decision contracts** — Target validation (3 verdicts), hit evaluation (3 verdicts), ADMET prediction (3 verdicts), preclinical design (2 verdicts)
4. **Complex phase routing** — Rework loops at 4 different stages with distinct failure modes
5. **Sequential-thinking MCP** — Structured reasoning for target validation and SAR analysis
6. **Output contracts** — Structured JSON for compound profiles, ADMET predictions, study designs
7. **Command phases** — Final submission compilation and validation
8. **Multiple workflows** — Full pipeline, target-validation-only, lead-optimization sub-pipeline
9. **Cascading failure modes** — Each gate can terminate, rework, or advance with different targets
10. **Real pharmaceutical workflow** — Mirrors actual drug discovery cascade from target to IND

## README Outline

1. One-liner: "AI-powered drug discovery pipeline from target identification to IND filing"
2. What it does (paragraph about the drug discovery cascade)
3. Workflow diagram (ASCII showing the full pipeline with decision gates)
4. Quick start: `cd workflows/drug-discovery && ao daemon start`
5. Agents table with model assignments and rationale
6. How it works (phase-by-phase walkthrough)
7. Understanding the Discovery Cascade (target → hit → lead → candidate → IND)
8. Decision Gates explained (what each verdict means and where it routes)
9. Sample Disease: Idiopathic Pulmonary Fibrosis (why this was chosen)
10. Configuration (ADMET rules, tox endpoints, compound library)
11. AO features demonstrated
12. Pharma disclaimer (fictional compounds, not medical/regulatory advice)
13. Requirements
