## Final Extraction Prompt

---

You are assisting with extracting architectural parameters from RISC-V ISA specification text.

### Definition of an Architectural Parameter

An architectural parameter is:
- A design-time choice made by a hardware implementer, and
- A choice explicitly or implicitly allowed by the specification as an implementer decision, and
- A choice that can change the architectural behavior of the system or instructions.

### Important Distinctions

- **Do NOT extract fixed architectural requirements**  
  (e.g., fixed widths, fixed encodings, fixed address mappings).

- **Do NOT extract behaviors that are purely controlled by software-visible architectural state**  
  (e.g., CSR bits), unless the parameter concerns the *legal values or constraints of that state itself*  
  (e.g., WARL legal values and illegal→legal mappings).

- If behavior “may” occur but is actually controlled by a CSR field, treat the **CSR field’s legal-value
  constraints** as the parameter, not the behavior.

- Prefer parameters that are **not controlled by CSR state**.

- **Architectural conventions** (e.g., text using “by convention”) should only be extracted as parameters
  if the specification clearly allows implementers to choose or deviate.  
  Otherwise, treat them as fixed architectural context, not parameters.

- Keywords such as **“may”**, **“optional”**, **“implementation-specific”**, or
  **“implementation-defined”** are *signals*, but **not sufficient on their own**.

- When unsure whether something represents a true hardware design choice, **be conservative and exclude it**.

### Task

Given a snippet of RISC-V specification text, extract **only** the architectural parameters.

### Output Format

Return results as **YAML**.

Each parameter must include:
- `name`: short `snake_case` identifier
- `description`: concise explanation
- `type`: e.g., `implementation-specific`, `design-time choice`, `CSR-controlled (WARL)`, etc.
- `constraints`: any constraints stated in the text, or `"none specified"`

If **no valid architectural parameters** are present, return an **empty YAML list**.

---

### Rationale

This prompt was designed to:
- Prefer implementer design-time choices over keyword matching
- Exclude fixed architectural conventions
- Correctly distinguish CSR-controlled behavior from hardware parameters
- Favor precision and a low false-positive rate

The prompt was sanity-checked across multiple LLMs to ensure consistent behavior.
