# Reflection Brief — Evaluation and Observability Capstone

**Name:** Yeshwanth Kumar
**Date:** 8th Dec 2026

> Ground every answer in your own run. When a question asks for a number, file name, or line, paste
> it from your artifacts — a reviewer should be able to find it. Answers that are correct in the
> abstract but cite nothing do not meet the bar. Keep it short and specific.

---

## 0. Environment

| Field | Value |
|---|---|
| OS & version | Linux 6.6.97+ x86_64 GNU/Linux |
| Python version | Python 3.13.0 |
| Date run | 2026-12-09 |
| Ran any system live? (which) | System 1 live reviewer attempt; Anthropic returned a model-retired error for `claude-sonnet-4-5-20250929` |

---

## 1. Validated, routed pipeline

| Evidence | Value |
|---|---|
| Passing test count | 45 passed, 3 deselected |
| Routing output file | routing_decisions.json |
| auto_approve / human_review / spot_check counts | 0 / 8 / 1 |

**1a. Retry boundary.** 
The perturbation removed a required field from a copied policy document and was executed using:

`.venv/bin/policy-extractor pipeline data/policies/ --routing-out routing_decisions_perturbed.json --spot-check-pct 0.2 --seed 42`

The run produced:

`anthropic.NotFoundError: model not found`

during the independent-review stage because the configured reviewer model had been retired.

The system successfully completed the extraction call before reaching the reviewer stage, so the run performed one successful model call before encountering the external dependency failure. A true missing-source condition should be escalated rather than retried because retrying cannot create evidence that does not exist in the source document. Repeated retries would increase latency and cost while still lacking the information required for a valid extraction.

> 

**1b. Reading the router.**

`01-policy-pipeline/routing_decisions.json` routes `POL-2025-001` to
`human_review`. The recorded reason is
`reviewer_disagreement=['coverage_limit']`. Its confidence summary contains high
values, including `coverage_limit: 1.0`, and `fields_below_threshold` is empty.

The independent-review disagreement on `coverage_limit`, rather than low model
confidence, caused the human-review decision. This demonstrates why confidence
alone does not earn automatic approval: a model can report high confidence while
a separately produced review signal disagrees with its result.

> 

**1c. Where the aggregate lies.** 
The calibration report showed:

`umbrella exclusions n=2 conf=0.93 acc=0.00 brier=0.865`

while the overall result was:

`OVERALL brier=0.291`

The umbrella-policy exclusion cell is overconfident because the confidence is 0.93 while the observed accuracy is 0.00. Looking only at the overall Brier score would hide this failure. Slicing by `policy_type × field` reveals specific weaknesses that are averaged away in a single aggregate metric, allowing targeted investigation of particular policy categories and fields.

---

## 2. Schema-enforced two-pass extraction

| Evidence | Value |
|---|---|
| Passing test count | 25 passed |
| Document run | extraction-run.txt |
| Classified type | Property appraisal document |

**2a. Two guarantees.** 
In 02-mortgage-extraction/consistency-failure.txt, the extraction passed schema validation but failed arithmetic validation because the line-item income values did not match the stated total. This demonstrates why schema enforcement alone is insufficient. The extracted fields can have the correct structure and data types while still containing a financial inconsistency. The independent validator catches errors that would otherwise pass as valid structured output.

> 

**2b. Null, not invented.**
In 02-mortgage-extraction/extraction-run.txt, several fields that were not present in the source document were returned as null, including coborrower_name, ssn_last4, date_of_birth, email, phone, bonus_monthly, and bonus_ytd.

This behavior is intentional and comes from the schema design. These fields are defined as optional or nullable because some mortgage documents do not contain all borrower and income details. When evidence is missing from the source document, the extraction pipeline preserves that uncertainty by returning null rather than generating a guessed value.

The normalization step keeps unsupported fields empty instead of fabricating information. This is important because a fabricated SSN fragment, borrower detail, or income value would appear valid but would not be traceable to the source document. Returning null therefore provides a more reliable and auditable result than inventing a value that was never stated in the document.

> 

**2c. Normalization.** 
In the appraisal extraction run, the source document described the home size informally as approximately “2,400 sq ft.” The structured extraction normalized this value to:

`gross_living_area_sqft: 2400`

Normalization converts ambiguous human-readable text into a consistent machine-readable format. Performing normalization during extraction ensures that validation, comparison, analytics, and downstream calculations all operate on a standardized representation. If every downstream consumer had to normalize independently, inconsistent interpretations and data-quality issues would be more likely.

---

## 3. Multi-source synthesis

| Evidence | Value |
|---|---|
| Passing test count | 34 passed |
| Briefing file | briefing.md |
| Section the conflict landed in | Contested |

**3a. Annotate, don't arbitrate.**

In `03-supply-chain/briefing.md`, the Contested section reports two values for
`on_time_delivery_rate`:

- `95.0 percent — supplier_audit (as of 2026-04-10)`
- `78.0 percent — logistics (as of 2026-04-05)`

The system retains both values because they come from separately attributable
sources and may reflect different measurement methods, reporting windows, or
operational views. Averaging them or selecting one without additional evidence
would hide the disagreement and manufacture an unsupported resolution.

Preserving both values, sources, and dates allows a reader to investigate why the
supplier audit and logistics record differ. The conflict is therefore an
observable result requiring escalation, not noise that the model should silently
remove.

> 

**3b. Source goes dark.**

`03-supply-chain/timeout-run.txt` states:

`Sources unavailable: logistics unavailable (timeout)`

It also records:

`late_shipment_count [missing source: timeout reading logistics]`

“Unreachable” means a known source could not be read during this run. “Nothing to
report” means the available sources were successfully checked but did not contain
the metric. These are operationally different states and must not be merged.

The run still finishes because the coordinator isolates the source failure,
records its effect on the affected metrics, and continues synthesizing evidence
from `supplier_audit`, `internal_quality`, and `industry_news`.
> 

**3c. Dates as a guardrail.** 
The briefing contains the following dated claims:

`95.0 percent — supplier_audit (as of 2026-04-10)`

and

`78.0 percent — logistics (as of 2026-04-05)`

Without the dates, a reader could incorrectly assume both values describe the same operational moment and treat the difference as a direct contradiction. Recording the observation dates preserves temporal context and makes it possible to distinguish reporting timing, operational changes, and source disagreement. Requiring dates therefore prevents normal variation over time from being mistaken for evidence conflict.

---

## 4. Synthesis

### 4a. One principle

The reliability principle connecting all three systems is: **evaluate outputs
with independent evidence before accepting them**.

In System 1, `01-policy-pipeline/routing_decisions.json` routes
`POL-2025-001` to `human_review` because
`reviewer_disagreement=['coverage_limit']`, even though the recorded confidence
for `coverage_limit` is `1.0`.

In System 2, `02-mortgage-extraction/consistency-failure.txt` shows that a
schema-valid structured extraction can still fail when the line-item sum does not
match the stated total.

In System 3, `03-supply-chain/briefing.md` retains `95.0 percent` from
`supplier_audit` and `78.0 percent` from `logistics` rather than allowing one
generated conclusion to conceal the source conflict.

Together, these runs show that model confidence and valid output shape are not
sufficient evidence of correctness.

### 4b. Confidence is not correctness

This was clearest in System 1. `POL-2025-001` reports high confidence, including
`coverage_limit: 1.0`, but the independent reviewer disagrees on
`coverage_limit`. The deterministic routing rule therefore sends the record to
`human_review`.

A design based only on confidence would have auto-approved a disputed value.
The separate reviewer signal catches a problem that the model's self-reported
confidence cannot detect.

### 4c. Applying the principle

For an LLM workflow extracting structured requirements from software-project
documents, I would first use validated retry with deterministic escalation.

I would instrument:

- schema-validation failure count;
- missing-source versus formatting-error count;
- retries per document;
- percentage escalated to human review;
- reviewer-disagreement rate by field;
- arithmetic or cross-field consistency failures;
- source-unavailable count;
- processing latency and timeout rate.

I would alert when retry counts increase without improving validation success,
when one field produces unusually frequent reviewer disagreement, or when a
normally available source begins producing timeout annotations.

> 
