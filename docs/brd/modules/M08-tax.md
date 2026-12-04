# M08 - Tax

## 1. Objective, scope, out of scope

### 1.1 Objective

rFin MUST calculate, reconcile and export VAT, CIT, PIT and foreign contractor tax returns
for trading/services companies. Calculation and return outputs MUST use date-effective,
versioned tax packages and the original transaction evidence.

### 1.2 Scope

- VAT credit method and direct method.
- 0%, 5%, 8%, 10%, exempt and non-declarable VAT classifications.
- Mixed use apportionment and VAT refunds.
- VAT rate boundary 8% to 10% effective 01/01/2027 [VERIFY exact legal scope, period, goods/services and legal instrument].
- CIT quarterly provisional and annual finalisation.
- CIT rate bands, exemption, 30% reduction, loss carry-forward and tax incentive [VERIFY].
- Non-deductible expense register.
- Deferred tax and accounting-tax reconciliation.
- Related-party schedule and interest cap.
- PIT monthly/finalization and withholding documents.
- Foreign contractor tax.
- Supplementary returns and replacement/correction.
- Accepted authority export format and form version by period.
- Return-line-to-data-source mapping.

### 1.3 Out of scope

- Micro/household tax regimes.
- Banking, insurance and securities.
- Special consumption tax final calculation unless later approved.
- Tax authority submission by permanent public exposure; on-premise controlled export only.
- Hard-coded tax rates, thresholds, forms or article references.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve tax policy, risk acceptance and filing scope | Cannot prepare and approve own high-risk filing |
| Chief accountant | Approve tax packages, adjustments, filings and reopen | Cannot approve own tax work with no review |
| Client-facing accountant | Prepare VAT/CIT/PIT/FCT schedules and drafts | Cannot approve own filing |
| Junior tax entry | Input/validate source tax data | Cannot approve, submit or change tax package |
| Client director | Approve filing/payment according to authority policy | Cannot alter source tax evidence |
| Auditor | Read-only tax schedules/evidence/return | Cannot edit or submit |
| Tax officer (consumer) | Receive approved return/export package | No direct rFin edit |
| System admin | Technical form configuration and export | Cannot change tax rules or approve filing |

### 2.1 Segregation of duties

| Action | Maker | Checker/approver | Hard block |
|---|---|---|---|
| VAT return prepare | Accountant | Chief accountant | Missing invoice or period exception blocks final |
| CIT provisional/final | Accountant | Chief accountant/director | Maker cannot approve own final |
| PIT/FCT withholding | Accountant | Chief accountant/tax reviewer | Resident/contract classification required |
| Tax package maintenance | Tax owner | Independent CFO/chief accountant | No retroactive silent package |
| Supplementary return | Accountant | Chief accountant/director | Original/adjustment chain retained |
| Export/submission | Operator | Independent approver | Export cannot bypass final approval |

## 3. Process flow

### 3.1 Tax cycle

```mermaid
flowchart TD
  A[Transactional data and effective tax packages] --> B[Build VAT input/output schedules]
  B --> C[Build PIT/CIT/FCT schedules]
  C --> D[Reconcile accounting tax accounts]
  D --> E[Prepare draft return]
  E --> F{Return data and evidence complete?}
  F -->|No| X[Exception queue]
  F -->|Yes| G[Maker-checker approval]
  G --> H{Accepted?}
  H -->|No| X
  H -->|Yes| I[Export authority format]
  I --> J[Submit through approved channel]
  J --> K[Persist authority receipt/status]
  K --> L[Archive return and reconciliation]
```

### 3.2 VAT calculation

```mermaid
flowchart LR
  A[Output invoice/sale schedule] --> D[Apply VAT profile and rate package]
  B[Input invoice/AP schedule] --> E[Deductibility and evidence flag]
  C[Mixed-use/direct-method profile] --> F[Apportionment package]
  D --> G[VAT payable by period]
  E --> G
  F --> G
  G --> H{Refund claim/normal/other?}
  H -->|Refund| I[Refund evidence and return]
  H -->|Normal| J[VAT return]
```

### 3.3 CIT provisional and annual

```mermaid
sequenceDiagram
  actor Accountant
  actor CPA as Chief accountant
  participant GL
  participant CIT as CIT schedule
  participant Return

  Accountant->>GL: Load accounting profit and provisions
  GL-->>CIT: Accounting profit and tax adjustments
  CIT->>CIT: Apply non-deductible items, loss, incentive/rate
  CIT->>CIT: Calculate quarterly provisional and annual tax
  CIT-->>CPA: Temporary/permanent/deferred tax reconciliation
  CPA->>CIT: Approve adjustment and return
  CIT->>Return: Generate period/versioned form
```

### 3.4 Supplementary return

```mermaid
flowchart LR
  O[Original return and receipt] --> E{Correction/error?}
  E -->|No| N[No supplementary return]
  E -->|Yes| S[Create supplementary draft]
  S --> A[Link original period/return/line]
  A --> R[Calculate differential]
  R --> C[Maker-checker approval]
  C --> X[Export and submit new authority format]
  X --> Y[Update tax liability/status and archive]
```

## 4. Master data and field list

### 4.1 Tax profile

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant/tax period | Tax identity and period | Yes | Active tenant and approved period | P1 BR-LG-007 [VERIFY] |
| VAT method | Credit/direct [VERIFY values] | Yes | Effective date, tenant/year/industry | P1 BR-LG-009 [VERIFY] |
| VAT profile | 0/5/8/10/exempt/non-declarable/mixed [VERIFY] | Yes | Effective date and transaction scope | P1 BR-LG-009 [VERIFY] |
| CIT rate band | Applicable annual/rate package | Conditional | Date-effective | P1 BR-LG-010 [VERIFY] |
| CIT exemption/reduction | Approved exemption/30% reduction [VERIFY] | Conditional | Evidence/effective period | P1 BR-LG-010 [VERIFY] |
| PIT method | Resident/non-resident/withholding/final | Conditional | Effective date | P1 BR-LG-011 [VERIFY] |
| FCT method | Foreign contractor method/component | Conditional | Contract/effective package | P1 BR-LG-013 [VERIFY] |
| Related-party profile | Relationship/interest/transaction | Conditional | Effective relationship master | P1 BR-LG-015 [VERIFY] |
| Form version | Authority form and period | Yes | No gap/overlap | P1 BR-LG-007/008 [VERIFY] |

### 4.2 VAT schedules

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Invoice XML/key/status | Output/input evidence | Yes | Accepted/valid/duplicate rules | P1 BR-LG-004/005/009 [VERIFY] |
| Taxable value by rate | 0/5/8/10/exempt/non-declarable | Yes | Profile/effective date | P1 BR-LG-009 [VERIFY] |
| Output VAT | VAT from output sales | Conditional | Link invoice/AR | P1 BR-LG-009 [VERIFY] |
| Input VAT deductible | Eligible input VAT | Conditional | Evidence/deductibility/status | P1 BR-LG-009 [VERIFY] |
| Input VAT non-deductible | Ineligible/split | Conditional | Accounting/tax bridge | P1 BR-LG-009/010 [VERIFY] |
| Mixed-use apportionment | Shared-input allocation | Conditional | Approved basis/period | P1 BR-LG-009 [VERIFY] |
| Refund claim | Refund eligibility/amount | Conditional | Evidence and return package | P1 BR-LG-009 [VERIFY] |

### 4.3 CIT schedules

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Accounting profit | Pre-tax GL profit | Yes | Tie to GL/financial statements | P1 BR-LG-010 [VERIFY] |
| Permanent adjustment | Never-reversing tax adjustment | Conditional | Approval/evidence | P1 BR-LG-010 [VERIFY] |
| Temporary adjustment | Timing difference | Conditional | Year/reversal schedule | P1 BR-LG-010 [VERIFY] |
| Non-deductible expense | Expense registry | Conditional | Effective tax rule | P1 BR-LG-010 [VERIFY] |
| Loss carry-forward | Opening and current-period loss | Conditional | Eligible period/amount/chain | P1 BR-LG-010 [VERIFY] |
| Incentive/exemption/reduction | Approved CIT benefit | Conditional | Evidence/effective period | P1 BR-LG-010 [VERIFY] |
| Deferred tax | Temporary difference/current rate | Conditional | Package and GL bridge | P1 BR-LG-010 [VERIFY] |
| Related-party interest | Debt/interest/interest cap schedule | Conditional | Effective relationship/debt cap | P1 BR-LG-015 [VERIFY] |

### 4.4 PIT and FCT schedules

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Resident/non-resident/PIT status | Individual tax classification | Yes | Approved evidence | P1 BR-LG-011 [VERIFY] |
| Taxable income/deductions | PIT calculation base | Conditional | Effective package | P1 BR-LG-011 [VERIFY] |
| Withholding amount/document | PIT withholding evidence | Conditional | Link payment/employee | P1 BR-LG-011 [VERIFY] |
| Contractor/country/contract | FCT classification | Conditional | Verified residence/service/component | P1 BR-LG-013 [VERIFY] |
| FCT taxable base/withholding | Component-level schedule | Conditional | Date-effective package | P1 BR-LG-013 [VERIFY] |

## 5. Business rules and worked numeric examples

### 5.1 VAT rules

1. rFin MUST support credit and direct methods as separate effective tax profiles.
2. rFin MUST apply 0/5/8/10/exempt/non-declarable classifications by date and item/service.
3. rFin MUST not hard-code 8% or 10%; every line stores source, effective date and package version.
4. The 8% to 10% boundary at 01/01/2027 MUST be applied strictly only after [VERIFY] text confirms scope.
5. rFin MUST split mixed-use input VAT only using an approved apportionment basis.
6. rFin MUST not deduct input VAT on invalid signature, duplicate or missing required evidence.
7. Refund claims MUST keep tax, accounting and evidence reconciliation.

### 5.2 8% to 10% boundary example

Example invoices:

- Invoice dated 31/12/2026: effective package [8% if explicitly verified for item].
- Invoice dated 01/01/2027: effective package [10% or approved transitional rule [VERIFY]].

rFin behavior:

- Apply tax date and item/service profile.
- Snapshot the package used.
- No automatic change by calendar only until legal scope is verified.
- Straddle-period transaction is split only if verified legal rules require.

Example:

- One invoice 100,000,000 VND before VAT, all qualifying.
- VAT under verified 8% package = 8,000,000 VND.
- VAT under verified 10% package = 10,000,000 VND.
- rFin MUST not choose 8 or 10 without effective package; both values remain examples.

### 5.3 Mixed-use apportionment

Shared input VAT 20,000,000 VND.
Qualifying taxable-use revenue 70,000,000 VND.
Total taxable plus exempt revenue 100,000,000 VND.

Illustrative deductible VAT = 20m x 70m / 100m = 14m VND.
Non-deductible amount = 6m VND.

This formula is an example only; actual mixed-use formula/rounding [VERIFY].
rFin MUST maintain total, deductible, non-deductible and source evidence.

### 5.4 VAT refund

Refund claim amount = deductible input VAT - approved offsets/used credit [VERIFY].

rFin behavior:

- Export refund schedule only after evidence and reconciliation.
- Carry forward prior credit where no refund eligibility [VERIFY].
- Supplementary return adjusts refund/credit by differential.

### 5.5 CIT worked example

Accounting profit = 1,000,000,000 VND.
Permanent non-deductible expense = 100,000,000 VND.
Temporary adjustment = [approved, 50m example].
Loss carry-forward = [approved, 200m example].

Illustrative taxable profit:

- 1,000m + 100m + temporary adjustment - eligible loss 200m
- = 950m if temporary adjustment 50m [illustrative].

CIT:

- 950m x approved rate/band [VERIFY] = [calculated only after package].

No 30% reduction or exemption is assumed.

### 5.6 30% CIT reduction example

Original CIT amount = 100,000,000 VND [illustrative].
Approved reduction [30% if verified for tenant and period] = 30,000,000 VND.
Reduced CIT = 70,000,000 VND [illustrative].

rFin MUST verify eligibility and effective period; no 30% benefit is applied without package evidence.

### 5.7 Loss carry-forward

Opening tax losses = 300,000,000 VND [illustrative].
Annual eligible loss = [verify].
Current taxable profit = 500,000,000 VND.
Offset = min(approved loss, current taxable profit, approved limit) [VERIFY].

rFin MUST store opening, applied, remaining and expiry period separately.

### 5.8 Deferred tax

Accounting depreciation 75m.
Tax depreciation 64m [illustrative].
Temporary difference 11m.
Deferred tax = 11m x approved CIT rate [VERIFY].

Permanent/non-deductible items do not create deferred tax.

### 5.9 Related party and interest cap

Related-party debt = 2,000,000,000 VND [illustrative].
Interest cost = 180,000,000 VND.
Approved interest deduction/cap = [VERIFY effective rule].

rFin behavior:

- Create related-party party/transaction/debt schedule.
- Apply the approved interest cap and carry-forward rule [if verified].
- Reconcile accounting interest, tax interest and non-deductible interest.

### 5.10 PIT/FCT

- Resident PIT: apply resident PIT package and withholding/finalisation.
- Non-resident PIT: apply verified withholding package and separate document.
- FCT: classify contractor, contract, country and service; calculate only component/rates supplied by P1.

## 6. Journal entry matrix

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| VAT payable accrual | VAT clearing/output VAT [VERIFY] | VAT payable [VERIFY] | Net VAT by period | VAT return line | VAT schedule/invoices |
| VAT refund claim | VAT receivable/refund [VERIFY] | VAT payable/credit [VERIFY] | Approved claim | VAT return/refund evidence | Refund claim and return |
| CIT quarterly provision | CIT expense/provision [VERIFY] | CIT payable [VERIFY] | Approved provisional basis | Quarterly return | CIT schedule/approval |
| CIT annual final | CIT expense/adjustment [VERIFY] | CIT payable/asset [VERIFY] | Annual final differential | Annual return | Final schedule/proof |
| Deferred tax | Deferred tax expense/asset [VERIFY] | Deferred tax liability/asset [VERIFY] | Approved temporary differences/rate | CIT reconciliation | Tax schedule |
| Non-deductible expense | Expense/clearing [VERIFY] | Normal expense or tax adjustment [VERIFY] | Approved tax adjustment | Permanent CIT adjustment | Expense source and reason |
| Related-party interest cap | Interest expense/clearing [VERIFY] | Tax adjustment/non-deductible interest [VERIFY] | Cap/differential | CIT schedule | Debt/interest contract |
| PIT withholding | Salary/PIT clearing [VERIFY] | PIT payable [VERIFY] | Verified withholding | PIT return/document | Payroll/PIT schedule |
| FCT withholding | Expense/service/AP [VERIFY] | FCT payable [VERIFY] | Verified FCT component | FCT return/document | Contract/invoice/payment |
| Supplementary adjustment | Tax payable/receivable/expense [VERIFY] | Linked clearing/reversal [VERIFY] | Differential | Supplementary return | Original and amendment |

## 7. Tax impact and return mapping

### 7.1 VAT return line mapping

| Return area | Source data | Key mapping rule | Evidence |
|---|---|---|---|
| Output sales by VAT rate | M04 invoice/AR; VAT profile | Invoice accepted status, tax date, item/rate effective | Invoice XML/PDF/ack |
| Input VAT deductible | M03 XML/AP; deductibility | Signature/status/duplicate/effective profile | XML/signature/payment |
| Input VAT non-deductible | M03/AP expense | Approved non-deductible/split | Invoice/policy |
| Mixed-use input VAT | M03/M04 revenue | Approved apportionment | Revenue base and calculation |
| Refund/credit | VAT ledger and prior return | Period, approved claim/offset | Return/prior receipt |
| Adjustment/supplementary | Original return + differential | Linked period/line/amendment | Original/supplementary |

No form codes or line numbers are stated until the authoritative form version is attached [VERIFY].

### 7.2 CIT return mapping

| Return area | Source data | Key mapping rule | Evidence |
|---|---|---|---|
| Accounting profit | M01 trial balance/financial statements | Closing period and approved accounts | Trial balance/close |
| Tax adjustments | Non-deductible/temporary/permanent schedules | Effective tax rules | Expense/correction evidence |
| Loss carry-forward | Loss ledger | Period eligibility/used/remaining | Prior returns/approval |
| Incentive/reduction/exemption | Contract/authority approvals | Effective period/tenant profile | Approval/document |
| Quarterly provisional | CIT schedule/YTD profit | Period and approved package | Quarterly workpaper |
| Deferred tax | Deferred tax schedule | Temporary differences/rate | GL/tax reconciliation |
| Related party/interest | M03/M04/M02/party master | Relationship, debt and interest | Contracts/statements |

### 7.3 PIT/FCT mapping

| Return area | Source data | Key mapping rule | Evidence |
|---|---|---|---|
| PIT resident monthly/final | M07 payroll/payroll finalisation | Residency/status/deductions/effective year | Contract/PIT docs |
| PIT non-resident | M07/M02 withholding | Residency and withholding package | Contract/payment |
| FCT contract/payment | M03/AP contract/payment | Foreign residence/service/component | Contract/invoice/payment |
| Supplementary PIT/FCT | Original return/differential | Linked period/document | Original and correction |

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Documents

- VAT schedule and return workpaper.
- CIT quarterly provision and annual finalisation.
- Deferred tax schedule.
- Non-deductible expense register.
- Loss carry-forward ledger.
- Related-party/interest schedule.
- PIT/FCT schedule and withholding documents.
- Supplementary tax return and amendment chain.

Official form names/codes/layout [VERIFY].

### 8.2 Reports

- VAT input/output by period/rate.
- VAT refund/credit carry-forward.
- VAT mixed-use apportionment.
- CIT accounting-profit-to-taxable-profit reconciliation.
- Quarterly provisional and annual final.
- Loss and incentive/reduction/exemption.
- Deferred tax.
- Related-party/interest cap.
- PIT/FCT.
- Supplementary/return approval status.
- Tax authority export validation.

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| M01 GL | Import | Tax accounts, temporary/permanent adjustment and control totals |
| M03 AP | Import | Input VAT, import, FCT and purchases without invoices |
| M04 AR | Import | Output VAT, invoice status and revenue |
| M07 PAY | Import | PIT/insurance/withholding |
| M02 Cash | Import | Payment and refund evidence |
| Tax authority format | Export | Authority-accepted format, period and form version |
| XML/Excel/CSV | Import/export | Schema, checksum, row reject and no partial return |

### 9.1 Export and supplementary rules

- Export format is selected only from approved, period-effective authority package.
- Export MUST include form version, tax period, tenant and checksum.
- Supplementary export references original return ID/period/sequence.
- Timeout/unknown authority status stays pending, never assumed accepted.
- Retry uses same idempotency key and original payload.
- Rejected export preserves original and correction line/differential.

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Tenant isolation and maker-checker.
- VAT profile/deductibility/date-effective rate.
- 8% to 10% boundary package.
- CIT rate, loss, exemption/reduction and interest cap.
- Deferred tax and related-party evidence.
- Form version and authority schema.
- Supplementary return link.
- Export validation and receipt.
- Period lock/reopen.

### 10.2 Audit trail

Retain tenant, period, form version, tax package version, user/role, timestamp,
before/after return lines, source transactions, adjustments, evidence, approval,
export checksum, original/supplementary link and authority receipt/status.

### 10.3 Period lock

- Original return in closed period requires approved reopen/supplementary return.
- Reopen preserves original schedule and return.
- CIT/PIT/VAT package cannot change silently after filing; create new effective version.
- No deletion of filed return.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-TAX-001 | rFin MUST isolate tax data per tenant. | Prevent cross-client tax leakage. | P0/P1 BR-LG-020/021 | P0 | Given Tenant A; When query Tenant B tax; Then denied and logged. | M12 |
| BR-TAX-002 | rFin MUST support VAT credit and direct methods. | Required tax method profiles. | P1 BR-LG-009 [VERIFY] | P0 | Given credit/direct profile; When period starts; Then only effective method is used. | Tax profile |
| BR-TAX-003 | rFin MUST support 0/5/8/10/exempt/non-declarable classifications. | VAT line mapping. | P1 BR-LG-009 [VERIFY] | P0 | Given line 8/10 profile; When date/rule missing; Then HOLD. | VAT package |
| BR-TAX-004 | rFin MUST apply 8% to 10% boundary 01/01/2027 by verified scope. | Avoid wrong boundary. | Official text [VERIFY article/clause/effective date] | P0 | Given 31/12/2026 and 01/01/2027; When package differs; Then each line uses its effective package. | Tax package |
| BR-TAX-005 | rFin MUST support mixed-use VAT apportionment. | Shared input VAT. | P1 BR-LG-009 [VERIFY] | P0 | Given 20m input and 70/100 taxable ratio; When approved formula; Then 14m deductible/6m non-deductible; otherwise HOLD. | Mixed-use |
| BR-TAX-006 | rFin MUST support VAT refund/credit carry-forward. | Return lifecycle. | P1 BR-LG-009 [VERIFY] | P0 | Given 50m credit and 20m refund approved; When return runs; Then 20m refund/30m credit or verified rule. | VAT ledger |
| BR-TAX-007 | rFin MUST generate CIT quarterly provisional and annual finalisation. | CIT cycle. | P1 BR-LG-010 [VERIFY] | P0 | Given Q1/Q2/Q3 and annual period; When run; Then each correct form/period snapshot. | CIT data |
| BR-TAX-008 | rFin MUST support CIT rate bands and exemption. | CIT calculation. | P1 BR-LG-010 [VERIFY] | P0 | Given eligible exemption; When no evidence; Then no exemption and exception. | Tax package |
| BR-TAX-009 | rFin MUST support 30% CIT reduction only by verified package. | Prevent assumed reduction. | Official text [VERIFY] | P0 | Given 100m CIT and eligible package; When run; Then reduced CIT 70m [illustrative]; absent package HOLD. | CIT eligibility |
| BR-TAX-010 | rFin MUST maintain loss carry-forward opening, applied and remaining. | Tax loss compliance. | P1 BR-LG-010 [VERIFY] | P0 | Given 300m opening loss and 500m profit; When limit approved; Then applied loss and remaining reconcile. | Loss ledger |
| BR-TAX-011 | rFin MUST maintain non-deductible expense register. | CIT adjustment evidence. | P1 BR-LG-010 [VERIFY] | P0 | Given expense 100m; When rule marks permanent; Then 100m permanent adjustment and evidence. | GL |
| BR-TAX-012 | rFin MUST calculate deferred tax by approved temporary differences/rate. | Accounting-tax reconciliation. | P1 BR-LG-010 [VERIFY] | P1 | Given 11m temporary difference and approved 20% [illustrative]; When run; Then 2.2m deferred tax or HOLD. | CIT package |
| BR-TAX-013 | rFin MUST maintain related-party schedule and interest cap. | CIT compliance. | P1 BR-LG-015 [VERIFY] | P0 | Given related-party debt/interest; When cap package missing; Then HOLD. | Relationship master |
| BR-TAX-014 | rFin MUST support PIT resident/non-resident and withholding/finalisation. | PIT cycle. | P1 BR-LG-011 [VERIFY] | P0 | Given M07 resident/non-resident data; When package missing; Then HOLD. | M07 |
| BR-TAX-015 | rFin MUST support FCT. | Foreign contractor tax. | P1 BR-LG-013 [VERIFY] | P0 | Given contract and missing method/rate; When prepare; Then HOLD and exception. | M03 |
| BR-TAX-016 | rFin MUST map every return line to source data, including invoice correction chains. | Auditability and prevention of duplicate or unsupported tax amounts. | P1 BR-LG-022/023 [VERIFY]; Circular 91/2026/TT-BTC Art.10(1)-(7), Art.24(2), Art.25(1), effective 01/07/2026 | P0 | Given one return line sourced from an invoice with a correction or replacement; When auditor opens the line; Then original invoice, correction evidence, applicable current or historical path and tax period are visible, and the amount is counted once. | Schedules; BR-AP-031; BR-AR-009/028 |
| BR-TAX-017 | rFin MUST support supplementary returns. | Correction lifecycle. | P1 BR-LG-007/008 [VERIFY] | P0 | Given original return; When correction; Then original and differential/supplementary linked. | Return master |
| BR-TAX-018 | rFin MUST export the authority-accepted format. | Filing compatibility. | P1 BR-LG-007/008 [VERIFY] | P0 | Given approved XML/schema; When export; Then zero schema errors and checksum. | Form package |
| BR-TAX-019 | rFin MUST version forms by tax period. | Avoid wrong form. | P1 BR-LG-007/008 [VERIFY] | P0 | Given period Jan-Dec 2026 and Jan-Mar 2027; When form versions differ; Then correct version used. | Form master |
| BR-TAX-020 | rFin MUST retain authority receipt/status. | Filing evidence. | P1 BR-LG-007/008 [VERIFY] | P0 | Given timeout; When status unknown; Then Pending/Unknown, not Accepted. | Export |
| BR-TAX-021 | rFin MUST block filing in locked period. | Period control. | P1 BR-LG-024 | P0 | Given locked period; When original return posted; Then locked rejection. | M01 |
| BR-TAX-022 | rFin MUST require approved reopen/supplementary return for closed period. | Amendment control. | P1 BR-LG-024 | P0 | Given closed period correction; When reopen request lacks approver; Then deny. | BR-TAX-021 |
| BR-TAX-023 | rFin MUST export and reconcile detailed transaction data when a client meets the statutory B2C service conditions. | Support required transaction-level reporting without treating all service firms as in scope. | Decree 254/2026/NĐ-CP Art.9(4)(r), Art.16(3)(a.2), Art.43(1); Circular 91/2026/TT-BTC Art.10(2), Art.25(1), effective 01/07/2026 | P0 | Given a client activity and system profile confirmed to meet Art.9(4)(r), with 100 transactions in the reporting period; When its applicable monthly/quarterly dataset is prepared; Then the detail is traceable to source transactions, counts and values reconcile exactly, and the transfer deadline is no later than the VAT-return filing deadline. Given a correction to previously transferred detail; When the source record is corrected; Then create a linked supplemental detail dataset and retain both versions. Given the authority-required schema or transfer method is not approved; When export is attempted; Then hold and identify the missing specification rather than invent fields or submit an unverified format. | BR-TAX-016/018; M04; M12 |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M08-001 | VAT credit/direct scope, 0/5/8/10/exempt/non-declarable values and effective dates | VAT official text and amendments | Critical |
| VFY-M08-002 | 8% to 10% boundary 01/01/2027 exact legal scope and article/clause | Official VAT text effective at boundary | Critical |
| VFY-M08-003 | Mixed-use apportionment formula, rounding and evidence | VAT official text/policy | Critical |
| VFY-M08-004 | VAT refund eligibility, carry-forward and supplementary procedure | VAT and tax administration text | Critical |
| VFY-M08-005 | CIT rate bands, exemption, 30% reduction and eligibility | CIT official text/amendments | Critical |
| VFY-M08-006 | CIT loss carry-forward limits/period/expiry | CIT official text | Critical |
| VFY-M08-007 | Non-deductible expense categories and deferred tax rules | CIT/accounting baseline | Critical |
| VFY-M08-008 | Related-party and interest cap rules | CIT/TP official text | Critical |
| VFY-M08-009 | PIT withholding/finalisation forms and effective schedule | PIT official text/forms | Critical |
| VFY-M08-010 | FCT method/components/rates and foreign residence evidence | FCT official text | Critical |
| VFY-M08-011 | Authority-accepted VAT/CIT/PIT/FCT schemas, forms and conditional Article 9(4)(r) transaction-detail dataset | Official authority schema/template and transmission/correction procedure; confirm whether the not-yet-named third-party provider supports the required format/channel. Legal deadline and conditional scope are mapped in BR-TAX-023. | Critical |
| VFY-M08-012 | Quarterly/annual CIT deadlines and form version | Tax administration/authority forms | High |

