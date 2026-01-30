# Evaluation Metrics

This section reports a simple, explicit evaluation of the parameter extraction
results against a manually defined gold set.

## Gold Set Definition

The gold set was constructed directly from the provided specification snippets,
without exposing the extraction process to any external parameter databases.

- Snippet 1 (Privileged Spec 19.3.1):
  - cache_capacity
  - cache_organization
  - cache_block_size

- Snippet 2 (Privileged Spec 2.1):
  - No architectural parameters

Total gold parameters: 3

## Extraction Results

- Parameters extracted: 3
- False positives: 0
- False negatives: 0

## Metrics

- True Positives (TP): 3
- False Positives (FP): 0
- False Negatives (FN): 0

- Precision: 1.00
- Recall: 1.00

## Notes

This evaluation is intentionally small and conservative.
The goal is not to claim completeness, but to demonstrate that the extraction
method achieves high precision and avoids hallucinated parameters on the given inputs.
