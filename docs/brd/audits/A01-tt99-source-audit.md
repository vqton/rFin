# A01 - Circular 99/2025 Source Audit

**Status:** Draft
**Date:** 2026-12-04
**Scope:** Circular 99/2025/TT-BTC citations and provisions only. This is not a full legal audit of other instruments cited by the BRD.

**Snapshot note:** This report records the source set available before the later uploads reviewed in A02. Section 5 is a point-in-time gap list; use [A02](./A02-new-source-review.md) for updated source availability.

## 1. Source pack and completeness

The supplied `docs/official_text` folder contains ten consecutive Công báo part-pairs: 1563+1564, 1565+1566, 1567+1568, 1569+1570, 1571+1572, 1573+1574, 1575+1576, 1577+1578, 1579+1580, and 1581+1582. The supplied DOC files continue through the final part, with no missing issue-pair detected. PDF copies are also present for the first three pairs; later pairs are supplied as DOC files.

The part sequence and continuation text indicate that the supplied copy contains the Circular 99 text and annexes. This checks the files provided in the workspace; it does not independently authenticate their provenance against a separate official repository.

## 2. Confirmed provisions

- **Article 31(1):** Circular 99 takes effect on **01/01/2026** and applies to fiscal years beginning on or after that date. It replaces Circular 200/2014/TT-BTC, Circular 75/2015/TT-BTC, Circular 53/2016/TT-BTC and Circular 195/2012/TT-BTC, subject to Article 31(2).
- **Article 31(2):** Specific provisions on equitisation of State-owned enterprises carried forward from Circular 200 continue until replaced. Therefore, “Circular 200 is repealed” needs this express qualification.
- **Article 31(3):** SMEs, non-public units and other accounting units may choose Circular 99. An adopting unit must apply it consistently for at least one accounting year. A change of accounting regime requires comparative information to be restated and the reason and effect explained in the financial-statement notes.
- **Article 28(1)(a)-(f), (2):** The software requirements and management/accounting responsibility are summarized in section 3 below.
- **Article 29(1)-(2):** Specific opening-balance conversions and treatment of other account details are prescribed. This is not a complete conversion table for every Circular 200 account.
- **Article 11(2):** Account-name, account-number, structure or content changes/additions are allowed only subject to classification/systematisation, no duplicate objects, compliance with accounting principles, and no change to or effect on financial-statement indicators/information. The enterprise must issue a “Quy chế hạch toán kế toán” or equivalent stating necessity and the enterprise's legal responsibility.
- **Article 25:** An enterprise must submit its annual financial statements to competent authorities no later than 90 days after the end of the accounting year. Parent companies/conglomerates set subsidiary/unit deadlines for consolidation or aggregation in line with applicable law and management needs. Other-period statements follow relevant law.
- **Articles 4-6:** VND is the normal accounting currency. A foreign currency may be selected only when the enterprise principally receives and pays in that currency and satisfies the prescribed criteria. The rule addresses changing the accounting currency and conversion of financial statements to VND; statutory/public filing statements are in VND unless another law provides otherwise.

## 3. Citation audit

Verdicts use the requested categories. “Supported” may have a scope limitation explained in the correct-text column.

| Requirement ID | Cited source | Verdict | Correct text located in supplied Circular 99 | Severity |
|---|---|---|---|---|
| BR-LG-001; BR-GL-001 | Circular 99/2025; no article stated | supported | Articles 31(1) and 31(3): effective date is 01/01/2026 for fiscal years starting on/after that date; specified entity groups may choose Circular 99, must apply it consistently for at least one accounting year, and must restate/explain comparatives when changing regime. Eligibility under Circular 133 still needs that instrument. | High |
| BR-LG-002 | Circular 133/2016 | not found | Circular 99 does not establish Circular 133's current status, scope, amendments or transition rules. | Critical |
| BR-GL-006 | Circular 99 change-control requirement | supported | Article 11(2) permits specified account changes/additions only subject to the stated accounting/reporting safeguards and a policy document. “Custom account” must not imply unrestricted account creation. | High |
| BR-GL-007 | Circular 99 internal accounting policy document | supported | Article 11(2) requires the policy document for changes/additions to account name, number, structure or content, including necessity and legal responsibility. | High |
| BR-NFR-001 | Circular 99 Article 28 | supported | Article 28(1)(a)-(f) sets the minimum software requirements; Article 28(2) assigns responsibility for accuracy and truthfulness of software-provided accounting information/data to enterprise management, chief accountant/person in charge, and related people. | Critical |
| BR-NFR-002 | Circular 99 Article 28 | supported | Article 28(1)(b) requires related processing to be accurate, appropriate and non-duplicative. | High |
| BR-NFR-003 | Circular 99 Article 28 narrative | supported | Article 28(1)(b) requires a chronological trace of corrections to information already recorded in the books. It does not expressly require an immutable/append-only technical log. | High |
| BR-NFR-004 | Circular 99 Article 28 | supported | Article 28(1)(c) requires information security and a system capable of warning or preventing deliberate interference that changes recorded accounting data. A checksum/hash-chain is a design choice, not text stated in this article. | High |
| BR-NFR-005 | Circular 99 Article 28 | supported | Article 28(1)(d) requires complete and timely output information/data for competent authorities and users. It does not prescribe rFin's internal response-time target. | High |
| BR-NFR-007 | Circular 99 Article 28 | supported | Article 28(1)(e)-(f) requires ability/readiness to connect with related software, including e-invoice and digital-signature software, and ability to upgrade/change/add to reflect legal changes. Offline delivery and signed update packages are not specified by this article. | High |
| BR-MIG-007 | Circular 99 Article 29 | supported | Article 29(1)-(2) requires specified balance-conversion treatments and adjustment of other details that differ from Circular 99. It does not supply a universal 200-to-99 mapping for every account. | Critical |
| BR-MIG-008 | Circular 200/2014 treated as historical | repealed | Article 31(1) replaces Circular 200, subject to Article 31(2)'s continuing specified State-owned-enterprise equitisation provisions. | High |
| BR-MIG-008 | Decrees 123/2020, 70/2025 and 13/2023 | not found | These decrees are not established as repealed/current by Circular 99. Their status must be checked against their own official repeal/amendment texts. | High |
| BR-MIG-010; BR-CLOSE-016 | Circular 99 transition/regime change | supported | Article 31(3) supports eligible-unit choice of Circular 99, minimum one-year consistency and comparative restatement with explanation on regime change. Circular 133's corresponding rules remain unverified. | Critical |
| BR-MIG-011 | 99-to-133 switch | not found | Article 31(3) permits specified entities to choose Circular 99; it does not establish a right or process to switch back to Circular 133. Keep that route blocked until Circular 133 and transition text are supplied. | High |
| BR-MIG-012 | Circular 99 historical-journal preservation | not found | Articles 30-31 provide accounting-policy/regime transition treatment, but do not expressly state the BRD's technical requirement to preserve every posted historical journal unchanged. That remains an internal-control requirement, not a confirmed quotation from Circular 99. | Medium |
| BR-CLOSE-021; VFY-M10-001 | Annual filing “90 days,” with entity-type confirmation | supported | Article 25 confirms a 90-day deadline for annual financial statements of enterprises, counted from the end of the accounting year. It is not proof of a 90-day tax-return deadline; other-period statements and subsidiary consolidation deadlines may follow other rules. | Critical |

## 4. Circular 99 obligations missing or insufficiently specified in the BRD

| Source | Missing or incomplete BRD coverage | Related requirement(s) | Severity |
|---|---|---|---|
| Article 28(2) | Assign the statutory responsibility for accuracy/truthfulness of software-produced accounting data to management, chief accountant/person in charge and relevant personnel. Existing role/SoD tables do not state this responsibility explicitly. | BR-NFR-001, M01/M12 governance | High |
| Article 11(2) | Add acceptance controls for permitted account changes: classify/systematise transactions, prohibit duplicate objects, comply with accounting principles, and prevent changes affecting financial-statement indicators/information. | BR-GL-006/007 | Critical |
| Articles 9(2), 12(2) | If the product permits custom voucher or book formats, require the prescribed completeness, timeliness, truthfulness, transparency, checkability/control/reconciliation safeguards and the required policy document. | M01 voucher/books requirements | High |
| Article 18(1)-(2) | Control additions/changes to financial-statement indicators; require disclosure of additions and policy documentation, and route cases that cannot be handled under the prescribed forms to the Ministry of Finance for guidance. A formula editor must not silently alter prescribed statements. | BR-CLOSE-017/022 | High |
| Articles 4-6 | Replace generic “eligible foreign currency” [VERIFY] with the legal eligibility test, currency-change-at-new-year rule, VND statutory-reporting conversion and date-effective translation rules. | M01 currency fields and rules; BR-LG-017 | Critical |
| Article 10(1), (3)-(4) | Explicitly enforce one accounting voucher per economic/financial operation and the statutory signing/delegation restrictions, including the chief accountant's restriction on signing under the manager's delegated title. | M01 voucher/signature controls | High |
| Article 29(1)-(2) | Include the enumerated opening balance conversions in migration acceptance, rather than only a generic mapping-table requirement: detailed balances for accounts 111, 112, 113, 121, 153, 154, 156, 211, 212 and 213; qualifying BCC contribution balance 138 to 2281; unfinished upgrade/improvement balance 2413 to 2414; dividend/profit payable balance 338 to 332; balances 441 and 466 to 4118; and adjustment of other details that differ from Circular 99. | BR-MIG-005/007/009/013 | Critical |
| Article 30(1)(a)-(c) | Specify the applicable retrospective, simplified-retrospective or prospective accounting-policy-change route; voluntary policy changes require retrospective application under the article. Existing comparative-restatement language does not define the route. | BR-MIG-010/012; BR-CLOSE-016 | Critical |
| Article 31(1)-(3) | Add the 01/01/2026 effective boundary, the Circular 200 replacement exception, one-year minimum consistency for eligible units, and comparative restatement/reasons/effects on regime change. | BR-LG-001; BR-MIG-008/010; BR-CLOSE-016 | Critical |
| Article 25 | Replace the open “90-day by entity type” assumption for annual financial statements with the verified 90-day rule and separate it from tax-return deadlines. Keep separate-law exceptions and parent/subsidiary consolidation timing configurable. | BR-CLOSE-021; VFY-M10-001 | Critical |

## 5. Source texts missing at the time of Audit A01

Circular 99/2025 was supplied in the folder. The following texts were missing at the time of Audit A01; A02 records subsequently supplied files. Exact instrument numbers, amendments and effective dates must be taken from official documents, not inferred here.

| Rank | BR-LG ID / area | Missing official text or evidence |
|---:|---|---|
| 1 | BR-LG-002 | Circular 133/2016, all amendments/replacements, current effective status, eligible entities and 99/133 transition rules. |
| 2 | BR-LG-003, 023 | Accounting Law and amendments/replacement text; current implementing instruments for vouchers, books, records, signing, corrections, retention and source-document duties. |
| 3 | BR-LG-004, 005 | Current e-invoice/e-document laws and implementing instruments, including the user-referenced Decree 254/2026; invoice issue timing, types/symbols, correction/replacement, XML/schema, status, storage and transition clauses. |
| 4 | BR-LG-006 | E-transactions and digital-signature laws/instruments: signer authority, certificate/signature validity, timestamps, verification, retention and evidential effect. |
| 5 | BR-LG-007, 008 | Tax administration laws and implementing instruments: filing/payment deadlines, amendments/supplementary returns, receipts, authority interface/schema, records and penalties. |
| 6 | BR-LG-009 | VAT laws, amendments, decrees/circulars and effective-dated rate/eligibility schedules, including the 2027 rate-boundary claim and payment-evidence conditions. |
| 7 | BR-LG-010 | CIT laws and current implementing instruments for rates, exemptions, incentives/reductions, deductibility, loss carry-forward, deferred tax schedules and returns. |
| 8 | BR-LG-011 | PIT laws/instruments for resident/non-resident status, tax bands, exemptions, dependants, withholding, finalisation and forms. |
| 9 | BR-LG-012 | Current social, health and unemployment insurance and trade-union contribution texts, including contribution base, rate, cap, worker category and effective dates through go-live. |
| 10 | BR-LG-013 | Foreign-contractor-tax instruments and current VAT/CIT/PIT components, methods, rates, thresholds, withholding and filing rules. |
| 11 | BR-LG-014 | Special consumption tax instruments, scope/classification, rates, calculation and returns, or an official applicability basis for the scoped clients. |
| 12 | BR-LG-015 | Related-party/transfer-pricing instruments, relationship tests, disclosure schedules, documentation thresholds and interest-deduction cap. |
| 13 | BR-LG-016 | Fixed-asset accounting and tax depreciation instruments, capitalisation/useful-life rules and tax depreciation limits. The governing depreciation circular is absent. |
| 14 | BR-LG-017 | Current foreign-currency accounting/FX instruments and separate tax rules for transaction, settlement and period-end rates. |
| 15 | BR-LG-018 | Accounting-service business-condition and practitioner qualification/licensing instruments. |
| 16 | BR-LG-019 | AML instruments applicable to accounting service firms: covered-entity scope, customer/beneficial-owner due diligence, risk controls, reporting triggers, recordkeeping and retention. |
| 17 | BR-LG-020 | Personal-data instruments effective for the relevant periods: lawful basis, notices/consent where required, sensitive data, processors, cross-border transfer, incident response, data-subject rights and retention/deletion. |
| 18 | BR-LG-021 | Cybersecurity/information-system instruments applicable to the on-premise deployment, including incident, access, backup and security duties. |
| 19 | BR-LG-022 | Accounting/tax/electronic-record archiving instruments: record classes, required form, retention periods, access and lawful destruction. |
| 20 | BR-LG-024 | Financial-statement recipient/form rules and other entity- or period-specific submission deadlines. Circular 99 Article 25 now confirms the general annual financial-statement 90-day rule only. |
| 21 | Cross-cutting | Official penalty instruments for each covered accounting, invoice, tax, payroll, privacy, cybersecurity, AML and archiving obligation. |
| 22 | Cross-cutting | Date-effective official forms and machine-readable filing schemas accepted by the tax/accounting authorities for each return and reporting period. |

## 6. Audit limits and next action

No obligation or citation from the missing instruments above is accepted or marked confirmed by this report. The initial request to audit every BRD citation and identify every obligation missing from all applicable laws remains incomplete until those texts are supplied. The next audit pass should verify each remaining source against the BRD, then amend the legal matrix and modules only after article/clause/effective-date confirmation.

**Audit result:** 6 sections; 17 citation rows; 0 new BRD requirements created.
