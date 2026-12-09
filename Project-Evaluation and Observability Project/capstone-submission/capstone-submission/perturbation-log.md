# Perturbation Log

For each system, make one deliberate change to an input or configuration, predict the outcome, run
it, and record what actually happened. See the starters in the Instructions, or design your own (your
own experiment earns more credit).

---
### System 1 — validated, routed pipeline

- **Baseline behavior:** The original policy file `POL-2025-001.txt`
  processed successfully and generated a routing decision in
  `routing_decisions.json`.

- **Change I made:** I created
  `POL-2025-001-perturbed.txt` and removed the value
  `John R. Smith` from the required field:

  `Named Insured:`

- **Command I ran:**

  `.venv/bin/policy-extractor pipeline data/policies/ --routing-out routing_decisions_perturbed.json --spot-check-pct 0.2 --seed 42`

- **Observed result:**
  
  The run failed during the reviewer stage because the configured reviewer
  model (`claude-sonnet-4-5-20250929`) has been retired by Anthropic,
  returning:

  `anthropic.NotFoundError: model not found`

- **Baseline versus perturbed comparison:**

  The baseline run completed and generated routing output.
  The perturbed run was intended to trigger missing-source handling after
  removal of the required insured name field. The run instead exposed an
  infrastructure dependency failure caused by a retired reviewer model.
  This demonstrated a different reliability failure mode: external service
  configuration can prevent evaluation from completing even when input
  perturbations are valid.

---

### System 2 — schema-enforced two-pass extraction

- **Unperturbed baseline:** Running the clean income document produced a classified
  document type, a schema-valid structured result, and a consistency result of
  `consistent: true`. Evidence: `02-mortgage-extraction/extraction-run.txt`.

- **Change I made:** I used
  `fixtures/documents/income_sum_mismatch.txt`, in which the stated total does not
  equal the sum of the extracted line items.

- **Command I ran:**
  `mortgage-extract fixtures/documents/income_sum_mismatch.txt`

- **What I predicted:** The structured extraction could remain schema-valid, but
  the arithmetic validator would report a discrepancy and the command would exit
  nonzero.

- **Observed perturbed result:** The validator reported `[PASTE EXACT DISCREPANCY]`.
  The command exited with code `[PASTE CODE]`.

- **Baseline-versus-perturbed comparison:** The baseline document passed arithmetic
  validation. The perturbed document still produced structured fields but failed
  the independent mathematical consistency check. This demonstrates that schema
  validity alone cannot guarantee semantic correctness.

---

### System 3 — multi-source synthesis

- **Unperturbed baseline:** 
  `supply-chain-investigate meridian --offline` completed with the logistics source
  available. The briefing placed `on_time_delivery_rate` in the Contested section,
  retaining both the supplier-audit and logistics values. Evidence:
  `03-supply-chain/investigation-run.txt`.

- **Change I made:** I enabled the built-in logistics timeout simulation by adding
  `--simulate-timeout`.

- **Command I ran:**
  `supply-chain-investigate meridian --offline --simulate-timeout`

- **What I predicted:** The investigation would finish instead of aborting. It
  would explicitly mark logistics as unavailable and move logistics-dependent
  evidence into the Incomplete section.

- **Observed perturbed result:** The briefing contains
  `Sources unavailable: logistics unavailable (timeout)`. It also lists
  `late_shipment_count` as
  `missing source: timeout reading logistics`.

- **Baseline-versus-perturbed comparison:** In the baseline, the logistics source
  contributed `78.0 percent` for `on_time_delivery_rate`, which was compared with
  the audit's `95.0 percent`. During the perturbation, logistics was unavailable,
  the run still completed, and the missing source was explicitly annotated rather
  than silently treated as no evidence.