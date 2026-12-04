# M10 - Close and Financial Statements

## 1. Objective, scope, out of scope

### 1.1 Objective

rFin MUST control monthly/year-end close, closing adjustments, reconciliations, financial
statement generation and controlled reopening for each tenant. Every financial statement
line MUST support drill-down to source voucher and formula version.

### 1.2 Scope

- Close checklist with task dependencies.
- FX revaluation.
- Accruals and provisions.
- Bank/AP/AR/inventory/asset/payroll/tax reconciliations.
- Trial balance and closing entries.
- Lock period and controlled reopen.
- Statement of Financial Position.
- Income statement.
- Direct and indirect cash flow statements.
- Notes to financial statements.
- Comparatives restated for the selected new regime.
- Signatures and approval date.
- 90-day annual filing deadline and entity-type confirmation [VERIFY].
- Formula editor with version history.
- Drill-down from report line to voucher, journal and source document.

### 1.3 Out of scope

- External audit opinion issuance.
- Tax authority filing format beyond M08.
- Consolidated group reporting beyond optional intercompany elimination in M01.
- XBRL/authority statement format unless baseline [VERIFY].
- Final entity-type 90-day deadline until legal text confirms.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve close policy and residual risk | Cannot approve own close adjustments |
| Chief accountant | Approve close, accrual/provision, reopen and sign-off | Cannot be sole maker and checker for material adjustments |
| Client-facing accountant | Complete tasks, reconcile and prepare close drafts | Cannot close or reopen own work |
| Junior data entry | Update source and draft evidence | Cannot approve close or formula |
| Client director | Approve financial statements/signatures | Cannot alter closed source journal |
| Auditor | Read-only evidence and drill-down | Cannot edit/reopen/sign |
| Tax officer consumer | Receive approved filing package | No direct edit |
| System admin | Platform and role infrastructure | Cannot approve accounting close |

### 2.1 Segregation of duties

| Action | Maker | Independent checker | Hard block |
|---|---|---|---|
| Close checklist | Accountant | Chief accountant | Open dependency cannot close |
| FX/accrual/provision | Accountant | Chief accountant | Maker cannot approve own material entry |
| Trial balance review | Accountant | Chief accountant | Unsigned/uncorrected difference blocked |
| Formula/report line | Report preparer | Chief accountant | Formula activation by independent approval |
| Lock | Chief accountant | Firm owner/director by policy | Lock without checklist/signature blocked |
| Reopen | Requester | Chief accountant/director | Reopen maker cannot approve own |
| Financial statement sign | Preparer | Chief accountant/director/legal signatory | Missing signature/date blocked |

## 3. Process flow

### 3.1 Close checklist

```mermaid
flowchart TD
  A[Close period] --> B[Generate dependency checklist]
  B --> C{Source modules complete?}
  C -->|No| X[Exception/dependency block]
  C -->|Yes| D[FX revaluation]
  D --> E[Accruals/provisions]
  E --> F[Reconciliations]
  F --> G[Trial balance review]
  G --> H{Differences zero and checklist complete?}
  H -->|No| X
  H -->|Yes| I[Closing entries]
  I --> J[Generate financial statements]
  J --> K[Independent review/signature]
  K --> L{Approved?}
  L -->|No| X
  L -->|Yes| M[Snapshot and lock period]
```

### 3.2 FX revaluation

```mermaid
sequenceDiagram
  actor Accountant
  actor CPA as Chief accountant
  participant rFin
  participant FX as Approved FX source
  participant GL

  Accountant->>rFin: Select open monetary balances
  rFin->>FX: Load date-effective approved rate
  FX-->>rFin: Rate/source snapshot
  rFin->>rFin: Calculate realized/unrealized difference
  rFin-->>CPA: Review FX workpaper
  CPA->>rFin: Approve journal
  rFin->>GL: Post revaluation
```

### 3.3 Reconciliation and exception

```mermaid
flowchart LR
  B[Bank] --> R[Reconciliation]
  AP[AP] --> R
  AR[AR] --> R
  INV[Inventory] --> R
  FA[Fixed assets] --> R
  PAY[Payroll/tax] --> R
  R --> C{Difference within policy?}
  C -->|No| X[Exception/adjustment]
  C -->|Yes| Y[Approved reconciliation]
  X --> Z[Accrual/correction journal]
  Z --> R
```

### 3.4 Lock and controlled reopen

```mermaid
flowchart TD
  A[Close checklist complete] --> B[Final statement sign-off]
  B --> C[Snapshot formula/report/voucher state]
  C --> D[Lock period and year]
  D --> E{Correction needed?}
  E -->|No| F[Read-only close]
  E -->|Yes| G[Reopen request]
  G --> H{Approver != requester?}
  H -->|No| X[Reject]
  H -->|Yes| I[Time-bounded reopen]
  I --> J[Correction with original snapshot]
  J --> K[Re-sign and re-lock]
```

### 3.5 Financial statement generation

```mermaid
sequenceDiagram
  actor Preparer
  actor Reviewer
  participant Formula as Formula engine
  participant GL
  participant Reports

  Preparer->>Formula: Select approved report template/version
  Formula->>GL: Read trial balance and approved mappings
  GL-->>Formula: Period/current/prior data
  Formula->>Reports: Generate SFP, income, cash flow and notes
  Reports-->>Reviewer: Drill-down and variance checks
  Reviewer->>Reports: Approve/sign
  Reports->>Reports: Snapshot and archive with signatures
```

## 4. Master data and field list

### 4.1 Close task

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant/period | Close scope | Yes | Active period and user scope | P0/P1 BR-LG-024 |
| Task code/name | Close activity | Yes | Unique by period | P1 [VERIFY] |
| Dependency | Predecessor tasks | Conditional | No cycle; dependency complete | P1 [VERIFY] |
| Owner/checker | Responsibility | Yes | Different role for material task | P2 RACI |
| Due date/status | Scheduling | Yes | Open/draft/approved/blocked | P1 [VERIFY] |
| Evidence | Source/reconciliation/workpaper | Conditional | Source document and approval | P1 BR-LG-023 |
| Sign-off | Approver/date | Conditional | Maker-checker independent | P1 [VERIFY] |

### 4.2 Revaluation, accrual and provision

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Adjustment type | FX/accrual/provision/other | Yes | Controlled list | P1 [VERIFY] |
| Effective date/period | Accounting date | Yes | Open period | P1 BR-LG-024 |
| Source/driver | Balance/cost/contract/basis | Yes | Traceable | P1 [VERIFY] |
| FX source/rate | Approved date-effective rate | Conditional | >0, source snapshot | P1 BR-LG-017 [VERIFY] |
| Accounting amount | GL amount | Yes | >=0 or approved direction | P1 [VERIFY] |
| Tax amount/difference | Tax treatment | Conditional | Separate CIT/VAT bridge | P1 BR-LG-010 [VERIFY] |
| Approver/evidence | Independent review | Yes | SoD enforced | P2 RACI |

### 4.3 Report formula

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Report/template/code | SFP/income/cash flow/notes | Yes | Approved period/regime | P1 [VERIFY] |
| Report line | Output line identity | Yes | Unique by template/version | P1 [VERIFY] |
| Formula expression | Account/dimension/time logic | Yes | Syntax, division, period and account checks | P1 [VERIFY] |
| Formula version | Immutable change chain | Yes | Effective date/approval | P1 [VERIFY] |
| Drill-down mapping | Account/voucher/source | Yes | Zero unresolved lines | P1 BR-LG-023 |
| Comparative/restatement | Prior-period mapping | Conditional | Retrospective/new regime policy [VERIFY] | P1 [VERIFY] |

### 4.4 Signatures and approvals

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Preparer | Named preparer | Yes | Active role | P1 [VERIFY] |
| Chief accountant signature | Accounting approval | Yes | Signature/electronic status [VERIFY] | P1 BR-LG-006 [VERIFY] |
| Director/other authority | Entity approval | Conditional by entity | Approved identity/date | P1 [VERIFY] |
| Approval date | Formal sign-off date | Yes | >= report period end [VERIFY] | P1 [VERIFY] |
| Filing date/deadline | Annual report deadline | Conditional | Entity-type package [VERIFY] | P1 [VERIFY] |
| Snapshot/hash | Immutable report state | Yes | Source formula/voucher hashes | P1 BR-LG-022 |

## 5. Business rules, calculations and worked numeric examples

### 5.1 Core rules

1. rFin MUST execute close tasks in dependency order.
2. rFin MUST prevent period lock until material reconciling differences are resolved or approved.
3. rFin MUST recalculate FX revaluation using the approved date-effective rate/source.
4. rFin MUST link accrual/provision to source, period and tax treatment.
5. rFin MUST reconcile trial balance and subledgers before statement generation.
6. rFin MUST support new-regime historical comparatives restatement where verified.
7. rFin MUST produce direct and indirect cash flow from approved definitions.
8. rFin MUST preserve formula/report version and prior comparative mapping.
9. rFin MUST let every statement line drill to account, journal, voucher and source.
10. rFin MUST retain 90-day annual filing deadline only as entity-type date-effective rule [VERIFY].

### 5.2 FX revaluation example

Foreign-currency liability 10,000 USD:

- Opening recognition 25,000 VND/USD = 250,000,000 VND.
- Period-end 25,200 VND/USD = 252,000,000 VND.
- Revaluation difference = 2,000,000 VND.

rFin MUST:

- Use approved FX source and date.
- Post or hold unverified tax/GL treatment based on P1.
- Store old/new balance and journal.

### 5.3 Accrual and provision example

December electricity expense 20,000,000 VND, invoice in January.

December accrual:

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---:|---|---|
| Accrual | Expense [VERIFY] | Accrued payable [VERIFY] | 20,000,000 VND | VAT/CIT [VERIFY] | Estimation and approval |

January reversal/accrual settlement:

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---:|---|---|
| Reversal/settlement | Accrued payable/VAT bridge [VERIFY] | Cash/AP/VAT [VERIFY] | 20,000,000 VND | Follow invoice/evidence [VERIFY] | Invoice/payment |

Provision example:

- Opening provision 30m.
- Current estimate 35m.
- Increment = 5m.
- The tax deductibility/deferred difference is [VERIFY].

### 5.4 Trial balance and reconciliation

Reconciliation:

- GL trial balance debit 1,000,000,000 VND.
- GL credit 1,000,000,000 VND.
- AP subledger 200m and GL AP 199m -> 1m difference.
- AR subledger 300m and GL AR 300m -> zero.

rFin MUST block close until 1m AP difference is adjusted or approved exception.

### 5.5 Closing entries

Illustrative:

- Close revenue to profit/loss [VERIFY account].
- Close expenses to profit/loss [VERIFY account].
- Close profit/loss to retained earnings [VERIFY account].

rFin MUST not infer account codes.
Each closing entry links to trial balance snapshot and source.

### 5.6 Financial statements

Statement of Financial Position:

- Opening assets/liabilities/equity.
- Current/period movement.
- Comparative prior period/restatement.
- Drill-down per line.

Income statement:

- Revenue, COGS, operating expense, finance and tax lines [exact form [VERIFY]].
- Account mapping and formula version.

Cash flow:

- Direct: operating receipts/payments, investing and financing by approved method [VERIFY].
- Indirect: operating profit plus non-cash/working-capital adjustments [VERIFY].
- Reconcile ending cash to M02 and GL.

Notes:

- Accounting policies, assets, provisions, contingencies, related parties, events and tax [VERIFY].
- Every note line links to schedules and vouchers.

### 5.7 New-regime comparative restatement

When TT99/TT133 selection or policy change requires comparative restatement [VERIFY]:

- Preserve original closing basis.
- Create restated line and restatement adjustment.
- Label original/restated/prior-year differences.
- Generate explanation and approval.
- Do not overwrite prior-period source.

### 5.8 90-day annual filing

The 90-day period appears in the supplied request but must be confirmed by entity type.

- Entity type A: [VERIFY].
- Entity type B: [VERIFY].
- Public-interest/other: [VERIFY].

rFin MUST store deadline rule from official text, fiscal year and entity profile.
No generic 90-day hard-code is allowed until the baseline is supplied.

### 5.9 Formula engine

Example formula:

- Report line Revenue = SUM(GL account class [VERIFY]) - approved return/discount lines [VERIFY].

Formula editor MUST:

- Validate account/dimension syntax.
- Prevent circular formula.
- Store input, owner and effective version.
- Recalculate whole report and detect variance.
- Require independent approval for formula activation.

## 6. Journal entry matrix

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| FX revaluation | FX gain/loss or monetary account [VERIFY] | Monetary account/FX gain/loss [VERIFY] | Approved difference | Tax bridge [VERIFY] | FX workpaper/source |
| Accrual | Expense/asset/contract cost [VERIFY] | Accrued payable [VERIFY] | Approved estimate | VAT/CIT [VERIFY] | Estimate/approval |
| Provision | Provision expense [VERIFY] | Provision liability [VERIFY] | Approved provision | Tax deductibility [VERIFY] | Workpaper/evidence |
| Provision reversal | Provision liability [VERIFY] | Provision reversal/expense [VERIFY] | Approved reversal | Tax bridge [VERIFY] | Workpaper/approval |
| Closing revenue | Revenue [VERIFY] | Profit/loss [VERIFY] | Period revenue | Separate tax [VERIFY] | Trial balance |
| Closing expense | Profit/loss [VERIFY] | Expense accounts [VERIFY] | Period expenses | Separate tax [VERIFY] | Trial balance |
| Closing profit | Profit/loss [VERIFY] | Retained earnings [VERIFY] | Period net profit | CIT separate [VERIFY] | Approved statements |
| Closing loss | Retained earnings [VERIFY] | Profit/loss [VERIFY] | Period net loss | CIT separate [VERIFY] | Approved statements |
| Comparative restatement | Original/restated equity/revenue/expense [VERIFY] | Linked restatement account [VERIFY] | Differential | Tax restatement [VERIFY] | Restatement workpaper |
| Reversal/correction | Reverse linked debit/credit [VERIFY] | Reverse linked debit/credit [VERIFY] | Original/differential | Linked tax [VERIFY] | Reopen/correction approval |

## 7. Tax impact and return mapping

| Tax area | Close behavior | Return/report mapping |
|---|---|---|
| VAT | Reconcile output/input/credit/refund; close VAT payable | M08 VAT schedule |
| CIT | Reconcile accounting profit, tax adjustment and deferred tax | M08 CIT annual/final |
| PIT | Reconcile payroll PIT and withheld payable | M07/M08 |
| FX | Separate accounting and tax treatment | M01/M08 |
| Provision/accrual | Separate deductible/non-deductible treatment | M08 CIT schedule |
| Financial statements | Map report lines to GL and tax-related note | SFP/income/notes [VERIFY] |
| 90-day filing | Entity and period-specific deadline | Filing register [VERIFY] |

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Documents

- Monthly/year-end close checklist.
- FX revaluation workpaper.
- Accrual and provision workpaper.
- Reconciliation pack.
- Trial balance.
- Closing journal.
- SFP/income/cash flow/notes.
- Comparative restatement workpaper.
- Signature/approval record.
- Filing deadline calendar.

Official form names/codes/layout [VERIFY].

### 8.2 Ledgers and reports

- Close task/exception.
- Reconciliation status.
- Trial balance opening/movement/closing.
- SFP.
- Income statement.
- Direct cash flow.
- Indirect cash flow.
- Notes and roll-forward.
- Comparative/restatement.
- Formula/line drill-down.
- Filing calendar and sign-off.

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| M01 GL | Import | Trial balance/journal/account mapping |
| M02-M09 | Import | Reconciliation source and closing adjustment |
| M08 Tax | Import/export | CIT/VAT/PIT and filing evidence |
| Excel/CSV/PDF | Export | Template/checksum/signature and no silent changes |
| Authority reporting | Export [VERIFY] | Accepted format and period-effective form |

### 9.1 Formula/drill-down export

- Export may include report snapshot, formula version and line-to-voucher mapping.
- PDF/print preserves approval/signature state.
- Recalculation outside close period is explicit and logged.
- External export format is period-effective [VERIFY].

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Close dependency and checklist.
- Reconciliation/tolerance.
- Trial balance balance.
- FX/accrual/provision approval.
- Formula syntax/circular/version.
- Drill-down completeness.
- Re-signature after reopen.
- Filing deadline/entity package.
- Period/year lock.

### 10.2 Audit trail

Retain tenant, period, close task, user/role, timestamp, before/after values,
reconciliation, journal, formula version, source/voucher mapping, comparative/restatement,
signature, approval date, snapshot hash and reopen/correction chain.

### 10.3 Period lock

- Lock only after all critical tasks approved.
- Lock snapshot includes trial balance, statements, formulas and signatures.
- Reopen requires approved reason/time window and independent checker.
- Reopen invalidates prior final signature and requires re-sign.
- No delete; use linked correction and restatement chain.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-CLOSE-001 | rFin MUST isolate close data per tenant. | Prevent cross-client close leakage. | P0/P1 BR-LG-020/021 | P0 | Given Tenant A; When Tenant B close queried; Then denied and logged. | M12 |
| BR-CLOSE-002 | rFin MUST generate close checklist with dependencies. | Prevent out-of-order close. | P1 BR-LG-024 [VERIFY] | P0 | Given bank task dependent on import; When import pending; Then bank task blocked. | M01-M09 |
| BR-CLOSE-003 | rFin MUST require source-module completion for close. | Reliable closing. | P1 [VERIFY] | P0 | Given AP reconciliation open; When lock request; Then lock denied. | M03 |
| BR-CLOSE-004 | rFin MUST support FX revaluation by approved source/rate/date. | Period-end accuracy. | P1 BR-LG-017 [VERIFY] | P0 | Given 10k USD and 25.0/25.2k source; When period run; Then 2m difference workpaper and approved journal. | M01/M02 |
| BR-CLOSE-005 | rFin MUST support accrual and provision estimates. | Period cut-off. | P1 [VERIFY] | P0 | Given 20m December expense paid January; When close; Then 20m accrual and reversal chain. | M01 |
| BR-CLOSE-006 | rFin MUST reconcile all required subledgers to GL. | Trial balance integrity. | P1 BR-LG-022/024 [VERIFY] | P0 | Given AP 1m difference; When close; Then block unless approved. | M02-M07 |
| BR-CLOSE-007 | rFin MUST generate balanced trial balance. | Financial statement basis. | P1 BR-LG-003/024 [VERIFY] | P0 | Given debit 100m and credit 99m; When close; Then block. | M01 |
| BR-CLOSE-008 | rFin MUST prevent lock while critical task/dependency remains. | Complete close. | P1 BR-LG-024 | P0 | Given task status Blocked; When lock; Then deny. | BR-CLOSE-002 |
| BR-CLOSE-009 | rFin MUST snapshot formula, trial balance and source before lock. | Reproducible close. | P1 BR-LG-022/023 | P0 | Given close lock; When auditor opens snapshot; Then formula/report/voucher state is identical. | Formula engine |
| BR-CLOSE-010 | rFin MUST support controlled reopen. | Correct closed entries. | P1 BR-LG-024 | P0 | Given closed period; When reopen requested; Then reason, approver and time window required. | BR-CLOSE-008 |
| BR-CLOSE-011 | rFin MUST require re-signature after reopen/correction. | Approval integrity. | P1 [VERIFY] | P0 | Given reopened statement; When corrected; Then old final signature invalid until re-signed. | BR-CLOSE-010 |
| BR-CLOSE-012 | rFin MUST generate Statement of Financial Position. | Financial reporting. | P1 [VERIFY] | P0 | Given approved TB; When report; Then assets/liabilities/equity formula reconciles. | Formula engine |
| BR-CLOSE-013 | rFin MUST generate income statement. | Financial reporting. | P1 [VERIFY] | P0 | Given approved TB; When report; Then revenue/expense/tax lines tie to TB. | Formula engine |
| BR-CLOSE-014 | rFin MUST generate direct and indirect cash flow. | Cash reporting. | P1 [VERIFY] | P0 | Given M02/GL; When run; Then both reconcile ending cash or formula exception. | M02/M01 |
| BR-CLOSE-015 | rFin MUST generate notes and roll-forwards. | Disclosure evidence. | P1 [VERIFY] | P1 | Given asset/AP/related-party note; When report; Then source schedule and drill-down exist. | M06/M03 |
| BR-CLOSE-016 | rFin MUST preserve new-regime comparatives/restatement. | Period transition. | P1 BR-LG-001/002 [VERIFY] | P0 | Given regime change; When comparative; Then original/restated and adjustment visible. | M01 |
| BR-CLOSE-017 | rFin MUST support formula editor and version history. | Controlled reporting. | P1 [VERIFY] | P0 | Given formula V1 changed to V2; When activated; Then V1 retained and V2 approved. | Formula engine |
| BR-CLOSE-018 | rFin MUST block circular or invalid formula. | Report integrity. | P1 [VERIFY] | P0 | Given A=B and B=A; When save; Then reject. | BR-CLOSE-017 |
| BR-CLOSE-019 | rFin MUST drill-down every report line to voucher/source. | Audit evidence. | P1 BR-LG-022/023 | P0 | Given 100m revenue line; When drill; Then account/voucher/source and total 100m. | All modules |
| BR-CLOSE-020 | rFin MUST retain signatures and approval date. | Formal sign-off. | P1 [VERIFY] | P0 | Given statement pending director; When export PDF; Then signature/date absent as pending and export controlled. | e-signature |
| BR-CLOSE-021 | rFin MUST apply annual filing deadline by verified entity type. | Timely filing. | Official text [VERIFY] | P0 | Given entity type missing; When deadline requested; Then [VERIFY] and no hard-coded 90-day date. | P1 |
| BR-CLOSE-022 | rFin MUST version reports and forms by period/regime. | Avoid wrong report. | P1 [VERIFY] | P0 | Given Dec-2026 TT133 and Jan-2027 TT99 package; When run; Then correct period/form. | P1 |
| BR-CLOSE-023 | rFin MUST support direct and indirect cash flow methods. | Reporting choice. | P1 [VERIFY] | P1 | Given approved direct/indirect profile; When run; Then ending cash reconciles in both. | M02/M01 |
| BR-CLOSE-024 | rFin MUST not delete closed journal/report/formula. | Audit trail. | P1 BR-LG-022/023/024 | P0 | Given closed period; When delete; Then denied and reversal/correction offered. | M01 |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M10-001 | 90-day annual filing deadline by entity type and article/clause/effective date | Official annual filing/accounting/tax text | Critical |
| VFY-M10-002 | Close checklist statutory dependencies and reconciliation requirements | P1 accounting/tax baseline | Critical |
| VFY-M10-003 | FX revaluation accounting/tax source and period rules | P1 BR-LG-017 and FX text | Critical |
| VFY-M10-004 | Accrual/provision recognition and CIT deductibility | P1 accounting/tax baseline | Critical |
| VFY-M10-005 | Statement of Financial Position/income/cash-flow forms | Official TT99/TT133 format baseline | Critical |
| VFY-M10-006 | Direct/indirect cash flow method and mapping | Accounting baseline | High |
| VFY-M10-007 | Comparative restatement for TT99/TT133 change | P1 transition text | Critical |
| VFY-M10-008 | Signature/e-signature/e-transaction requirement | P1 BR-LG-006 official text | Critical |
| VFY-M10-009 | Formula editor account classes and division/rounding rules | CFO/accounting policy | High |
| VFY-M10-010 | Reopen time window and approval authority | P1/accounting policy | High |
| VFY-M10-011 | Filing/export authority format | Tax authority technical baseline | High |

