# gener8v RFP Response Toolkit

A structured pipeline for producing grounded, validated, and empathetic RFP responses from client-provided collateral. Six skills that take raw collateral through analysis, requirement mapping, section drafting, tone review, compliance validation, and final assembly. Each designed for LLM-driven execution via Claude Code.

## The Pipeline

```
Client Collateral (RFP, PRD, org docs, case studies, prior proposals)
        │
        ▼
[collateral-analyzer]   → brief.md, gap-report.md
        │
        ▼
[requirements-mapper]   → coverage-matrix.md
        │
        ▼
[section-drafter]       → sections/[section-name].md
        │
        ▼
[empathy-reviewer]      → sections/[section-name]-reviewed.md, review-notes.md
        │
        ▼
[compliance-validator]  → compliance-report.md
        │
        ▼
[proposal-assembler]    → proposal-final.md
```

Each skill produces markdown files that feed into the next. Grounding is a first-class concern — every claim is either traced to evidence or flagged as an assertion. Gaps are surfaced, never papered over.

## Skills

### [Collateral Analyzer](./rfp-toolkit/collateral-analyzer/)

Reads all client-provided collateral and produces a structured brief and gap report. Categorizes collateral types, extracts client pain points, evaluation criteria, vocabulary signals, and cultural cues. Assigns confidence levels per RFP section.

**Input:** Any combination of RFP, PRD, org docs, prior proposals, case study notes
**Output:** `brief.md` + `gap-report.md`

### [Requirements Mapper](./rfp-toolkit/requirements-mapper/)

Maps every explicit and implicit RFP requirement to available evidence. Classifies each as Grounded (direct evidence), Assertable (reasonable claim, no evidence), or Gap (cannot credibly address). Assesses gap severity as disqualifying, manageable, or addressable.

**Input:** `brief.md` + `gap-report.md` + RFP
**Output:** `coverage-matrix.md`

### [Section Drafter](./rfp-toolkit/section-drafter/)

Writes one markdown file per RFP response section, grounded in the coverage matrix. Uses inline `[GROUNDED: source]` and `[ASSERTION: rationale]` markers so reviewers can trace every claim. Includes five section templates: org overview, technical architecture, security & compliance, team & pricing, and case studies.

**Input:** `brief.md` + `coverage-matrix.md` + `gap-report.md` + RFP
**Output:** `sections/[section-name].md` per RFP section

### [Empathy Reviewer](./rfp-toolkit/empathy-reviewer/)

Reviews each drafted section for tone, voice, and client-centricity. Flags vendor-centric framing, ungrounded superlatives, generic problem statements, vocabulary mismatches, and passive accountability. Produces annotated sections with inline `[REVIEW: note]` markers and specific rewrite suggestions.

**Input:** `sections/*.md` + `brief.md`
**Output:** `sections/[section-name]-reviewed.md` + `review-notes.md`

### [Compliance Validator](./rfp-toolkit/compliance-validator/)

Validates every reviewed section against the RFP's explicit requirements — page limits, required sections, mandatory certifications, submission format, appendices. Produces a pass/fail compliance report. Blocks assembly if mandatory requirements are not met.

**Input:** `sections/*-reviewed.md` + RFP + `brief.md` + `coverage-matrix.md`
**Output:** `compliance-report.md`

### [Proposal Assembler](./rfp-toolkit/proposal-assembler/)

Assembles all reviewed, validated sections into a single `proposal-final.md`. Generates front matter, enforces section order, handles appendices, strips internal markers, and produces a pre-flight checklist summarizing: sections included, compliance status, grounding ratio, unresolved gaps, and outstanding items for human review.

**Input:** `sections/*-reviewed.md` + `compliance-report.md` + `brief.md` + `gap-report.md` + `coverage-matrix.md`
**Output:** `proposal-final.md`

## Design Principles

- **Grounding is a first-class concern** — every claim is Grounded (traced to evidence), Assertable (reasonable but unsubstantiated), or Gap (cannot credibly address). The distinction is maintained through the entire pipeline.
- **Gaps are surfaced, never papered over** — missing evidence produces honest acknowledgment, not fabricated content.
- **Client vocabulary over vendor jargon** — the proposal mirrors the client's language, not ours.
- **Evaluators are skeptical and time-constrained** — write for specificity, not inspiration.
- **Compliance is binary** — non-compliant proposals are eliminated regardless of quality.
- **All output is markdown** — no DOCX, no PDF, no XLSX. Markdown is the interchange format.

## Project Structure

```
rfp-toolkit/
├── collateral-analyzer/
│   ├── SKILL.md                        # Collateral analysis skill
│   ├── assets/brief-template.md        # Brief structure template
│   └── references/analysis-patterns.md # How to read RFPs, PRDs, org docs
│
├── requirements-mapper/
│   ├── SKILL.md                        # Requirement mapping skill
│   ├── assets/coverage-matrix-template.md
│   └── references/rfp-section-taxonomy.md
│
├── section-drafter/
│   ├── SKILL.md                        # Section drafting skill
│   ├── assets/section-templates/       # Per-section-type templates
│   │   ├── org-overview.md
│   │   ├── technical-architecture.md
│   │   ├── security-compliance.md
│   │   ├── team-pricing.md
│   │   └── case-studies.md
│   └── references/drafting-patterns.md # How to open, close, cite, structure
│
├── empathy-reviewer/
│   ├── SKILL.md                        # Tone and voice review skill
│   └── references/tone-principles.md   # Client-centric vs vendor-centric framing
│
├── compliance-validator/
│   ├── SKILL.md                        # Compliance validation skill
│   ├── assets/validation-checklist-template.md
│   └── references/rfp-compliance-patterns.md
│
└── proposal-assembler/
    ├── SKILL.md                        # Final assembly skill
    └── assets/assembly-template.md     # Document structure and ordering
```

## Handoff Artifacts

When skills run, they produce artifacts in the working directory:

```
brief.md                              # Collateral analysis output
gap-report.md                         # Collateral analysis output
coverage-matrix.md                    # Requirements mapping output
sections/
  org-overview.md                     # Drafted sections
  technical-architecture.md
  security-compliance.md
  team-pricing.md
  case-studies.md
  org-overview-reviewed.md            # Reviewed sections
  technical-architecture-reviewed.md
  ...
review-notes.md                       # Empathy review summary
compliance-report.md                  # Compliance validation output
proposal-final.md                     # Assembled proposal
```

## License

[MIT](./LICENSE)

— gener8v
