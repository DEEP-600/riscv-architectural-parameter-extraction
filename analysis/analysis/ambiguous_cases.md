# Ambiguous Cases and Design Decisions

This document describes specification cases that appear architecturally significant
but were intentionally excluded from parameter extraction to avoid false positives.

## Snippet 2: CSR Address Mapping and Accessibility (Privileged Spec 2.1)

The specification text describes how Control and Status Register (CSR) addresses
encode read/write accessibility and minimum privilege level using fixed address bits.

Although these conventions strongly affect architectural behavior, they are presented
as fixed architectural rules rather than as implementation-defined or optional
design-time choices.

In particular:
- The 12-bit CSR address space is a fixed architectural constant.
- The mapping of CSR address bits to read/write accessibility and privilege level is
  described as a convention relied upon by software and tooling.
- The specification does not explicitly allow implementers to choose or deviate from
  these encodings without breaking architectural compatibility.

For this reason, no architectural parameters were extracted from this snippet.
This decision favors precision over coverage and aligns with the definition of a
parameter as an explicitly permitted hardware design-time choice.

This case highlights the importance of distinguishing between:
- architecturally important conventions, and
- true architectural parameters that represent implementer freedom.
