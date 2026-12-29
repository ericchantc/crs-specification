# Integration Guide

This guide describes an unfinished draft. Nothing in it gives permission to implement or pilot CRS, and the example record below is illustrative: its values are invented.

A CRS attestation record is a JSON document conforming to [`crs-v0.1-schema.json`](../crs-v0.1-schema.json). The deploying institution compiles the measurement and disclosure fields (`agent_did` through `reattestation_event_log`) after a calibration measurement period, and an independent third-party attester completes the governance fields (`attester_did`, `attestation_date`, `regulatory_jurisdiction`). The schema contains no signature property, and the distribution of records is outside the scope of CRS v0.1.

## Attestation lifecycle

```
1. MEASURE     Deploying institution collects prediction/outcome pairs
               over the reporting period (a 90-calendar-day period is preferred).
               Computes the calibration rate (CR), false positive rate (FPR),
               expected calibration error (ECE) and human_review_rate.

2. ATTEST      An independent third party
               completes the attester DID, attestation date and
               jurisdiction fields.
               v0.1 defines no procedure by which the attester recomputes or checks the fields the deploying
               institution fills in.

3. DELIVER     The completed record is provided to the party that asked for it.
               Whoever relies on a record computes the compliance state
               from calibration_rate and expected_calibration_error
               (docs/compliance-states.md).

4. RE-ATTEST   A re-attestation trigger starts a new cycle. The windows in
               docs/compliance-states.md are the author's proposal.
```

## Example attestation record

```json
{
  "agent_did": "did:web:agents.bank.example.com:trade-execution-v3-f788623a",
  "reporting_period_start": "2026-07-01",
  "reporting_period_end": "2026-09-28",
  "system_scope": {
    "decision_categories": ["equity_trade_execution", "portfolio_rebalancing"],
    "deployer_did": "did:web:bank.example.com",
    "authorization_chain_reference": "sha256:c2f02b0e098f344593ccf86647c4ce727d5f927df1de0ae24224846fe66ab90f"
  },
  "calibration_rate": 0.87,
  "false_positive_rate": 0.04,
  "expected_calibration_error": 0.032,
  "human_review_rate": 0.005,
  "systematic_failure_disclosures": [],
  "reattestation_event_log": [],
  "attester_did": "did:web:auditor.example.org",
  "attestation_date": "2026-09-30",
  "regulatory_jurisdiction": ["MAS", "HKMA"]
}
```

Compliance state for this record: **COMPLIANT** (CR = 0.87 >= 0.80; ECE = 0.032 < 0.05).

## DID infrastructure

Both `agent_did` and `deployer_did` (inside `system_scope`) use W3C Decentralized Identifiers (DIDs). The schema checks the DID format only; it does not resolve DIDs.

DID specification: https://www.w3.org/TR/did-core/
