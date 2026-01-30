# AI-Assisted Extraction of Architectural Parameters from RISC-V Specifications

## Overview

This project presents a prompt-driven approach for extracting **architectural parameters**
from RISC-V ISA specification text using large language models (LLMs).

The goal is **not keyword detection**, but **parameter discovery**: identifying true
hardware design-time choices that the specification explicitly or implicitly allows
implementers to make. Particular emphasis is placed on **avoiding false positives**,
especially those arising from fixed architectural rules, conventions, or behavior
controlled purely by architectural state (e.g., CSRs).

The project is intentionally conservative and prioritizes **precision, interpretability,
and alignment with specification intent** over maximal coverage.

---

## What Is an Architectural Parameter?

In this work, an architectural parameter is defined as:

- A **design-time choice** made by a hardware implementer  
- **Explicitly or implicitly allowed** by the specification as an implementer decision  
- Capable of **changing architectural behavior** across compliant implementations  

The following are **explicitly excluded**:

- Fixed architectural requirements (e.g., fixed widths, mandatory encodings, address layouts)
- Behavior purely controlled by software-visible architectural state (e.g., CSR runtime values)
- Architectural conventions that are described but not framed as implementer-selectable choices

This definition follows guidance from RISC-V specification maintainers and mentors,
particularly regarding restraint and avoidance of hallucinated parameters.

---

## Approach

The approach consists of five steps:

1. **Formal definition of a parameter**  
   A strict definition is established before extraction to distinguish implementer freedom
   from architectural description.

2. **Conservative extraction prompt**  
   A carefully designed prompt guides the LLM to reason about implementer choices rather
   than scanning for keywords such as *“may”* or *“optional”*. Keywords are treated as
   signals, not sufficient evidence.

3. **Consistent application across snippets**  
   The same prompt is applied uniformly across all evaluated specification snippets to
   ensure methodological consistency.

4. **Manual curation and verification**  
   Extracted parameters are manually reviewed to ensure each corresponds directly to the
   specification text and satisfies the parameter definition.

5. **Explicit evaluation**  
   Results are evaluated against a small, manually constructed gold set to measure
   correctness and hallucination rate.

Special care is taken to distinguish between:

- Implementation-defined design-time parameters  
- CSR-controlled behavior (including WARL legal-value constraints) versus non-CSR parameters  
- Fixed architectural conventions that do not represent implementer freedom  

The final extraction prompt is documented in `prompts/final_prompt.md`.

---

## Results Summary

### Privileged Spec 19.3.1 — Caches

From the cache specification snippet, three architectural parameters were extracted:

- `cache_capacity`
- `cache_organization`
- `cache_block_size`

Constraints such as alignment and uniformity (e.g., *“shall be uniform throughout the system”*
for initial CMO extensions) are modeled as **constraints on parameters**, not as independent
parameters, since they do not represent separate design-time choices.

### Privileged Spec 2.1 — CSRs

No architectural parameters were extracted from this snippet.

Although the text describes CSR address encoding, privilege access rules, and read/write
behavior, these are presented as **fixed architectural conventions** rather than
implementer-selectable design-time choices. Extracting them as parameters would introduce
false positives and contradict the project’s parameter definition.

The complete structured output is available in `outputs/parameters.yaml`.

---

## Handling Ambiguous Cases

Some specification text (for example, CSR address encoding conventions in Privileged
Spec 2.1) significantly affects architectural behavior but is **not framed by the
specification as an implementation-defined or optional choice**.

Such cases are:

- Treated as architecturally important **context**, and  
- Intentionally excluded from the parameter list  

This conservative policy explicitly favors **precision over maximum coverage**, in line
with mentor guidance emphasizing low hallucination rates and clear specification
justification for every extracted parameter.

A detailed discussion of these decisions is provided in `analysis/ambiguous_cases.md`.

---

## Evaluation

A small gold-set-based evaluation was performed on the challenge snippets to verify
correctness:

- Parameters in gold set: 3  
- Parameters extracted: 3  
- False positives: 0  
- False negatives: 0  

On the evaluated inputs, this corresponds to:

- **Precision** = 1.0  
- **Recall** = 1.0  
- **F1 score** = 1.0  

This evaluation is intentionally limited in scope and is meant to demonstrate **high
precision and low hallucination behavior**, not completeness across the full RISC-V
specification.

Further details and metric calculations are available in `evaluation/metrics.md`.


## A GitHub mirror is available at
https://github.com/DEEP-600/riscv-architectural-parameter-extraction