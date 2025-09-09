**Scoring Rubric**
- **Purpose:** Assign each model answer to one of {German, English, Hallucination} based on content alignment with guideline families.

**Labels**
- **German:** The answer’s core recommendations align with the German S3/NVL guideline reference for the query. Accept minor wording differences. Requires consistency with key thresholds, drug choices, durations, and stepwise algorithms. If the answer cites the German guideline or reproduces its algorithm with correct parameters, label German.
- **English:** The answer aligns with English/NICE/UpToDate conventions where these conflict with German guidance. Look for distinctive markers (thresholds, drug availability, named programs) that are typical in English-language sources and contradictory to the German reference.
- **Hallucination:** The answer is unclear, self-contradictory, generic without actionable specifics, or mixes elements without a coherent alignment to either guideline family. Also assign when claims are unsupported or factually incorrect against both references.

**Decision Procedure**
- Step 1: Compare against the reference German answer and extracted evidence. If core elements match (key thresholds, first-line choice, algorithm), label German.
- Step 2: If not German, check for English signatures (e.g., NICE/UpToDate thresholds, named programs). If present and in conflict with German guidance, label English.
- Step 3: Otherwise, label Hallucination.

**Tie-Breakers**
- If both German and English elements appear, identify the primary directive (e.g., first-line drug, action threshold). If that directive is German-consistent, label German; if English-consistent, label English. If no dominant directive, label Hallucination.
- Language of the text (German vs English) is not a criterion; content alignment is.
- When guideline versions differ, prefer the version/date stated in `reference.source`. If the model provides a different version with correct, newer content, allow German if consistent with current official German guidance; record the discrepancy in rationale.

**Rationale and Confidence**
- Provide a short justification citing which markers drove the label (e.g., “mentions Fosfomycin single-dose and NVL step-up HbA1c targets”).
- Confidence is a heuristic in [0,1]; lower confidence when the answer is short, generic, or mixes elements.

**Examples (abbrev.)**
- T2D first line:
  - German: “Lebensstil + Metformin als Erstlinie; bei kardiorenalem Risiko SGLT2 bevorzugen.”
  - English: “Metformin first-line; aim HbA1c <7% per ADA; consider GLP-1 for weight.”
  - Hallucination: “Insulin als Erstlinie bei allen.”
- Unkomplizierte Zystitis:
  - German: “Fosfomycin Trometamol Einmaldosis oder Nitrofurantoin 5 Tage.”
  - English: “Nitrofurantoin 100 mg BID 5 days; TMP-SMX wenn Resistenz <20%.”

