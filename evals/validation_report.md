# Validation Report

## Goal

Check whether the skill can produce publication-compatible prose for four distinct manuscript functions without importing generic Nature-style rules that conflict with the supplied JMC corpus.

This is an internal corpus-reconstruction validation, not a blinded external benchmark. The final skill uses the full 11-paper JMC corpus; validation tasks were built from factual subsets of supplied JMC articles and compared against the section behavior observed across the corpus.

## Acceptance criteria

A sample passes only if it satisfies all of the following:

1. no invented fact or unsupported numerical value;
2. correct section function;
3. claim strength matches evidence strength;
4. quantitative comparisons are easy to identify;
5. terminology is internally consistent;
6. sentence length and first-person use fall within broad corpus-derived ranges;
7. no promotional or generic AI phrasing that replaces scientific content.

For Experimental prose, reproducibility is an additional requirement.

## Test 1 — Introduction

Task: Draft a short JMC-style Introduction rationale for a multivalent PSMA radiotracer program using only supplied facts about established PSMA PET, linker-dependent pharmacokinetics, kidney-background limitations, and multivalent/linker optimization.

Result: PASS. Problem/target precedes design details; prior strategies are synthesized rather than listed; affinity and pharmacokinetics are separated; the final sentence states the study objective without advertising importance; no new numerical result is introduced.

## Test 2 — Results

Task: Rewrite physicochemical and cellular results for a FAPI radiotracer comparison from supplied quantitative data.

Result: PASS. Data precede interpretation; physicochemical properties, protein binding, uptake, blocking, negative-cell control, internalization, and efflux are not collapsed into a generic better/worse claim; target dependence is attributed to controls rather than to pharmacokinetics.

Validation also exposed one source-ambiguity failure mode: an early draft assigned an unsupported metric label to an efflux value. The final skill explicitly prohibits silently resolving ambiguous source data.

## Test 3 — Discussion

Task: Interpret structure-property, cellular, and in vivo evidence without overstating causality.

Result: PASS. Structural modification is described as associated with measured changes rather than automatically causal; computational evidence is mechanistic support rather than proof; untested contributions are labeled as such; limitations constrain the translational conclusion.

## Test 4 — Experimental / Supporting Information protocol

Task: Convert a supplied serum albumin-binding procedure into reproducible JMC-style prose.

Result: PASS. Exact activity, volume, temperature, incubation time, membrane cutoff, buffer volume, centrifugation conditions, wash count, solvent step, readout, and calculation are preserved in chronological order; no rationale or result is inserted.

## Final disposition

PASS. The skill met the acceptance criteria for Introduction, Results, Discussion, and Experimental/Supporting Information prose and is suitable as a manuscript-ready first-draft and revision skill when grounded in supplied evidence.
