# Automated 3-Way Match for Vendor Invoices

## 1) Problem & Evidence
- AP teams manually key invoices and chase POs/GRNs → long cycle times, costly, error‑prone.
- Evidence (Ardent Partners 2024): avg cost < $10 per invoice, ~9.2 days cycle time; best‑in‑class are 78% cheaper, 82% faster.
- Duplicate/erroneous payments avg ~1.5% (APQC via Corcentric).

## 2) Stakeholders
AP staff, procurement, warehouse/receiving, vendors, finance controller, IT team, audit/compliance.

## 3) KPIs
- Reduce cost per invoice 50–70%.
- Cut cycle time 60–70%.
- Reduce duplicate/fraud payments from 1.5% → ≤0.5%.
- Increase STP (straight‑through processing) ≥60%.

## 4) Multi-Step Workflow
1. Invoice intake (PDF/e‑invoice).
2. Data capture (OCR/IDP).
3. Normalize & validate schema.
4. 3‑way match logic (Invoice ↔ PO ↔ GRN).
5. Exceptions routed to buyers/receivers.
6. Approval & posting to ERP.
7. Payment scheduling.
8. Audit & analytics.

```mermaid
flowchart LR
  Supplier --> Intake[Invoice Intake]
  Intake --> IDP[IDP/OCR]
  IDP --> Norm[Normalize Schema]
  Norm --> Match[3-Way Match]
  ERP[(ERP)] --> Match
  Match -->|OK| Post[Post to ERP]
  Match -->|Exception| Route[Route Case]
  Route --> Review{Resolve?}
  Review --Yes--> Post
  Review --No--> Escalate[Controller Approval]
  Post --> Pay[Payment Run]
  Post --> Audit[Audit Log]
```

## 5) Development Plan
Event‑driven microservices: intake, IDP adapter, normalizer, match engine, approval service, ERP connector, duplicate guard, case router, observability.

## 6) Failure Modes & Recovery
- API downtime → retry/backoff, DLQ.
- Missing data → fuzzy matching, exception routing.
- Duplicate/fraud → hash + quarantine.
- Currency/tax mismatch → normalization + tax engine.

## 7) Security & Privacy
- SSO, RBAC, SoD, encryption at rest/in‑transit.
- Mask sensitive vendor data in logs.
- Secrets in KMS/vault.
- GDPR/DPDP compliance.

## 8) Rollout Plan
- Phase 0: Discovery (2–3 wks).
- Phase 1: Pilot (4–6 wks) ~30–40% STP.
- Phase 2: Scale (6–8 wks) ≥60% STP.
- Phase 3: Optimize (ongoing) ≥70–80% STP.

## References
- Ardent Partners 2024 (AP Metrics, ePayables).
- Bottomline summary of Ardent 2024.
- APQC cost per invoice benchmarks.
- Corcentric citing APQC on duplicates.
- DocuWare: 3‑way match benefits.
- Appvizer: 3‑way match explainer.
