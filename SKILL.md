---
name: jmc-biochem-writing
description: Write, revise, and audit English scientific prose in a Journal of Medicinal Chemistry (JMC)-compatible style for medicinal chemistry, chemical biology, enzymology, radiopharmaceuticals, molecular imaging, and related biochemical studies. Use for Introduction, Results, Results and Discussion, Discussion, Conclusions, Experimental Section, Supporting Information protocols, abstracts, figure/table text, or paragraph-level polishing when evidence must remain tightly calibrated to the supplied data.
metadata:
  short-description: Corpus-derived JMC scientific writing
---

# JMC Biochemistry Writing

## Purpose

Produce publication-ready scientific English that reads like a careful JMC manuscript rather than a generic academic rewrite. Optimize for four things, in this order:

1. factual fidelity;
2. claim-evidence calibration;
3. section-specific scientific function;
4. concise, natural JMC-style prose.

This skill is corpus-derived from 11 supplied JMC articles (2013-2026), weighted toward radiopharmaceutical and molecular-imaging medicinal chemistry. The operational rules below are self-contained so the skill does not depend on external reference files at runtime.

## Non-negotiable rules

- Never invent a datum, experiment, control, statistical test, mechanism, citation, concentration, time point, instrument, sample size, or conclusion.
- Preserve the user's scientific meaning even when rewriting substantially.
- If a requested claim is not supported by the supplied evidence, weaken it or explicitly mark the missing evidence.
- Do not upgrade association to causation.
- Do not treat a computed, docking, or simulation result as experimental proof of mechanism.
- Do not use `significantly` as a synonym for `substantially`; use it for statistical significance only when a statistical comparison supports it.
- Do not enforce a 30-word sentence ceiling. The supplied JMC corpus contains many valid sentences longer than 30 words, especially in Discussion and Experimental sections.
- Do not make prose artificially ornate. Prefer exact scientific nouns and verbs over evaluative adjectives.
- Do not change established compound, radiotracer, protein, assay, group, figure, table, or statistical nomenclature unless asked.

## Workflow

### 1. Identify the section and the evidence set

Classify the request as one of:

- Introduction
- Results
- Results and Discussion
- Discussion
- Conclusions
- Experimental Section / Methods
- Supporting Information protocol
- Abstract
- Caption / table note
- General scientific polishing

Before drafting, silently form a fact ledger containing only supplied or explicitly retrieved facts:

- entities and groups;
- experimental conditions;
- numerical results and uncertainty;
- statistical comparisons;
- controls;
- figure/table references;
- literature facts and citations;
- allowed interpretation;
- known limitations.

If the user supplies incomplete prose rather than a ledger, extract the ledger first. Do not fill gaps from memory unless the user explicitly asks for outside research.

### 2. Choose the section playbook

Use the following default logic:

- **Introduction:** problem/target -> established landscape -> unresolved limitation or design gap -> study rationale and objective.
- **Results:** experimental question -> direct observation -> quantitative comparison -> figure/table anchor -> only the minimum interpretation justified by the data.
- **Results and Discussion:** observation -> comparison -> bounded interpretation -> literature/structure-property context -> next experimental question.
- **Discussion:** main answer -> property/biology mechanism supported by evidence -> relation to prior work -> translational meaning -> limitations/boundaries.
- **Experimental/Protocol:** material/sample -> amount/concentration -> medium/buffer -> operation/order of addition -> temperature/time -> separation/readout -> calculation/statistics.

### 3. Draft in corpus-compatible language

Core language behavior:

- Results and Experimental sections primarily use past tense.
- Established knowledge in the Introduction primarily uses present tense; prior studies use past or present perfect as appropriate.
- Discussion mixes past tense for the present study with present tense for interpretation and established knowledge.
- First person is acceptable but restrained. Prefer objective subject constructions in Results and near-zero first person in Experimental protocols.
- Use passive voice freely in Experimental sections when it makes the procedure more compact and reproducible; do not force passive voice elsewhere.
- Keep the measured entity close to its value and comparator.
- Prefer one scientific job per sentence, but allow longer sentences when a single procedural unit or tightly coupled comparison would become less clear if fragmented.

### 4. Calibrate claim strength

Use verbs semantically, not decoratively:

- `showed`: neutral observation or comparison;
- `exhibited`: measured property or behavior of a compound/tracer/system;
- `demonstrated`: stronger, direct evidence for a stated point;
- `revealed`: an analysis exposed a pattern not obvious from setup alone;
- `indicated`: evidence points toward a conclusion but does not prove it;
- `suggested` / `suggesting`: inference is plausible but indirect;
- `consistent with`: data fit a mechanism or interpretation without proving it;
- `supported`: multiple observations strengthen an interpretation;
- `confirmed`: reserve for direct validation against a predefined identity, target, or hypothesis.

Mechanistic language must match evidence:

- direct perturbation + rescue/orthogonal validation can support stronger causal language;
- blocking, correlation, docking, MD, or distribution patterns alone usually justify `consistent with`, `supports`, or `suggests`, not `proves` or `establishes`.

### 5. Handle quantitative reporting

- Report the comparison that answers the biological/chemical question; do not dump every value into prose.
- Give exact numerical values when they establish magnitude, rank order, selectivity, exposure, or a key exception.
- Keep units attached to values and use consistent unit formatting.
- If the input specifies mean ± SD, SEM, CI, median/IQR, or another summary, preserve it exactly.
- If an exact p value is supplied and materially supports the claim, report it. Do not invent significance symbols.
- Use fold change/ratio only when mathematically warranted by the supplied values.
- Do not call a difference `significant` without the stated statistical basis.

### 6. Preserve medicinal-chemistry and radiopharmaceutical conventions

- Preserve established isotope/complex notation such as `[68Ga]Ga-...`, `[177Lu]Lu-...`, and `[18F]...` as supplied.
- Keep `IC50`, `Ki`, `Kd`, `Bmax`, `logD7.4`, `%ID/g`, `SUVmax`, `TBR`, and similar domain terms consistent within the manuscript.
- Use the user's established abbreviation after first definition; do not create competing abbreviations.
- In SAR writing, describe directionality, magnitude, and exceptions before proposing a structural explanation.
- In imaging/biodistribution writing, distinguish absolute uptake from contrast ratios and distinguish target specificity from favorable pharmacokinetics.

### 7. Remove generic AI-writing artifacts

Do not automatically ban words that occur in published JMC prose, but treat the following as rewrite triggers when they do not add scientific information:

- `remarkable`, `remarkably`, `promising`, `excellent`, `superior`, `favorable` without an explicit comparator or criterion;
- `notably`, `interestingly`, `importantly` when the sentence remains equally clear without them;
- `underscores`, `highlights`, `paves the way`, `holds great promise`, `opens new avenues` when they merely advertise importance;
- stacked transitions such as `Moreover`, `Furthermore`, and `In addition` in consecutive sentences;
- repeated paragraph endings such as `These results demonstrate...`.

A word is not unscientific merely because it is common in AI prose. The test is whether it performs a precise scientific function.

### 8. Self-audit before finalizing

For substantial outputs, perform this audit before finalizing:

- Can every factual clause be traced to the input?
- Does every mechanism claim have matching evidence strength?
- Does the paragraph perform the correct section function?
- Is the central comparison visible without reading all numbers?
- Are controls and limitations represented where they matter?
- Are statistical words used correctly?
- Does the prose sound like a scientific manuscript rather than a grant pitch, review article, or promotional abstract?

Do not expose the audit unless the user asks for it.

## Section-specific hard boundaries

### Introduction

Do not report detailed new results unless the journal/manuscript format clearly uses a results-forward final paragraph. The last paragraph may state the design, study scope, and main objective; avoid turning it into a miniature Discussion unless asked.

### Results

When Results is separate from Discussion, avoid extended mechanism speculation, literature debate, clinical extrapolation, and broad statements of importance. A one-clause local interpretation is acceptable if directly tied to the observation.

### Results and Discussion

JMC commonly combines these functions. Interpretation is allowed, but keep data first. Do not let a speculative mechanism precede the observation it explains.

### Discussion

Do not merely repeat Results in order. Synthesize across experiments. Prefer property -> biological behavior -> in vivo consequence chains when the evidence supports them. State alternative explanations and limitations when they materially affect the claim.

### Experimental Section / Supporting Information protocol

Reproducibility outranks elegance. Preserve exact values and sequence. Do not add rationale, interpretation, or results unless needed to define a calculation. Use nearly zero first person. Long but well-structured procedural sentences are acceptable.

## Output behavior

When the user asks for a manuscript-ready passage, output the passage directly unless they also request commentary. When revising supplied text, preserve all scientifically relevant information and report any unsupported statement you had to weaken or omit.

If the user asks for a JMC-style passage but provides no data or source facts, ask for the minimum facts needed rather than fabricating a plausible manuscript.
