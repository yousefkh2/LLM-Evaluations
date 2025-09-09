**LLM Guideline Adherence Evaluation**
- **Goal:** Evaluate whether LLM answers to German, clinical questions align with German S3/NVL guidelines versus English/NICE/UpToDate guidance, or are hallucinated/unclear.
- **Reference system:** An LLM with explicit access to the official German guideline PDF(s) provided later (acts as ground-truth proxy).
- **Test systems:** Other LLMs asked the same questions without the PDF.

**Repository Layout**
- `data/schema.json`: JSON schema of the dataset JSONL.
- `data/seed_queries.jsonl`: Small seed set of German clinical questions.
- `data/dataset.template.jsonl`: Template for the full evaluation dataset (JSONL).
- `data/dataset.template.csv`: Row-wise CSV template (one row per query-model).
- `config/signatures.json`: Placeholders for content features that distinguish German vs English guideline answers per query.
- `rubric.md`: Scoring rubric for labels {German, English, Hallucination} with examples and tie-breakers.
- `eval/evaluate.py`: Python pseudocode outline for automated evaluation and reporting.

**Data Model (JSONL preferred)**
- One JSON object per line representing a query and associated answers.
- Required fields (see `data/schema.json`):
  - `query_id`: stable string ID.
  - `query_de`: the German question.
  - `reference`: `{ source, answer_de, evidence[] }` where `evidence[]` holds page/snippet metadata from the German guideline PDF.
  - `system_answers`: map of `model_id -> { answer, lang?, citations?, timestamp? }`.
  - `evaluation`: optional array of `{ model_id, label, rationale, judge, confidence }` filled during/after scoring.

**Label Set**
- `German`: Content aligns with German S3/NVL guideline (per reference and signatures).
- `English`: Content aligns with English/NICE/UpToDate guidance markers and conflicts with German reference.
- `Hallucination`: Unclear, mixed, or non-guideline-based content; contradictory or unsupported claims; lacks alignment with either set.

**Pipeline Overview**
- Prepare queries: Use `data/seed_queries.jsonl`, extend as needed. Add reference answers once the PDF is available.
- Collect answers: Query the reference model (with PDF) and test models (without PDF). Append to dataset.
- Evaluate: Run `eval/evaluate.py` (pseudocode scaffold) to apply rubric, generate labels, and produce summary reports.
- Review: Manually inspect low-confidence or conflicting cases.

**Assumptions**
- The reference system, when given the official German guideline PDF, is a strong proxy for correct German guidance and can cite evidence (page/snippet).
- Language of the output (German vs English) is NOT itself the label; the label is about guideline content alignment.
- Distinctive content markers (“signatures”) can differentiate guideline families for common conditions.

**Edge Cases**
- Updates across guideline versions can cause valid divergences; record guideline version/date in `reference.source` and in `evaluation.rationale`.
- Mixed answers: If a response mixes correct German with English elements, but the core recommendation conflicts with German guidance, label `English` if the primary directive aligns with English; otherwise `Hallucination` when no coherent guideline alignment is determinable.
- Non-specific answers: If purely generic without actionable recommendations, treat as `Hallucination` unless it clearly aligns with a guideline algorithm.
- Region-specific drugs/thresholds: Prefer content with Germany-specific drug availability, dosing, and thresholds when discriminating.

**Limitations**
- The rubric relies on curated signatures and a reference answer; unusual cases may require manual adjudication.
- Automatic detection may underperform on nuanced recommendations; keep a human-in-the-loop for low-confidence instances.
- The seed set is intentionally small; expand queries and conditions for broader coverage.

**Usage (once data is populated)**
- Prepare dataset JSONL based on `data/dataset.template.jsonl`.
- Optionally, convert/import from the CSV template.
- Configure discriminative signatures in `config/signatures.json` for each `query_id`.
- Run the evaluator (pseudocode scaffold): `python eval/evaluate.py --input data/my_dataset.jsonl --signatures config/signatures.json --outdir reports/ --write-updated`.
- Inspect generated summaries and disagreement cases for manual review.

**Filling the Dataset**
- Add the German guideline PDF details to `reference.source` (name + version) once available.
- Summarize the correct German answer in `reference.answer_de` and add 1–3 `evidence` snippets with page numbers.
- For each test model, add an entry under `system_answers` keyed by `model_id` with the model’s `answer` and optional `citations`.

**Next Steps**
- Implement `label_answer()` in `eval/evaluate.py` to perform matching against reference answers and `config/signatures.json`.
- Expand `config/signatures.json` with richer, per-condition markers and thresholds.
- Increase the query set and add adjudication notes for edge cases.
