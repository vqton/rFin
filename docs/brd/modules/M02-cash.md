# M02 - Cash and Banking

## 1. Objective, scope, out of scope

### 1.1 Objective

Mo-ta business requirements cho module Quan ly tien mat va ngan hang:

- Ghi nhan receipt, payment, advance, settlement, cash count va bank reconciliation.
- Quan ly nhieu tai khoan tien mat, tai khoan ngan hang va ngoai te.
- Nhap statement va auto-matching transaction.
- Quan ly loans va interest.
- Enforce non-cash payment evidence for VAT/CIT khi giao dich dat nguong VND 5,000,000 va same-day aggregation.
- Quan ly deferred payment va later adjustment when paid in cash.
- Prevent negative-cash; lock posting o closed period.

### 1.2 Scope

- Petty cash, cash books, bank accounts, bank statement import va bank reconciliation.
- Receipt/payment vouchers, advance and settlement vouchers.
- Cash count/safe count, variance approval va posting.
- Multi-account, multi-currency bank/cash ledger.
- Loans, principal, interest, due date and loan settlement.
- VAT/CIT non-cash evidence control and same-day aggregation.
- Deferred payment-to-cash adjustment workflow.
- Reversals, corrections, void, period lock and audit trail.

### 1.3 Out of scope

- Treasury investment, FX trading, securities, derivatives va overdraft facility pricing.
- Lending/credit decision cua ngan hang.
- Payroll net payment -> M05.
- Customer billing and customer credit -> M03/M04.
- Supplier PO/three-way match -> M03.
- Foreign contractor tax detailed filing -> M10.
- Micro/household, banking, insurance and securities industries.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Chief accountant | Approve treasury setup, cash count variance, loan, close/reopen | Cannot approve own payment and own reconciliation under strict SoD |
| Client-facing accountant | Prepare receipt/payment, reconcile bank, settle advance, prepare loan interest | Cannot approve own final payment or final bank close |
| Junior data entry | Draft voucher and import statement lines | Cannot post, approve or release payment |
| Cashier | Create cash receipt/payment draft, perform cash count, attach evidence | Cannot change bank account master or approve cash count variance |
| Client director | Approve material payment and deferred cash settlement | Cannot alter accounting evidence after approval |
| Firm owner | Approve policy, risk thresholds and emergency release | Residual risk only; no routine voucher entry |
| Auditor | Read-only evidence and reconciliation | Cannot edit, delete or post |
| Tax officer consumer | Receive approved tax reconciliation package | No direct edit role |
| System admin | Bank/cash infrastructure and roles | Cannot approve accounting or tax posting |

### 2.1 Segregation of duties

| Action | Maker | Checker/approver | Hard control |
|---|---|---|---|
| Receipt/payment voucher | Accountant/cashier | Chief accountant or delegated approver | Maker cannot approve own sensitive voucher |
| Cash count | Cashier and independent counter | Chief accountant/director by threshold | Variance cannot self-approve |
| Bank reconciliation | Accountant | Independent chief accountant/reviewer | Reconciler cannot change bank master/opening balance |
| Advance settlement | Staff | Accountant plus chief accountant when unresolved | Advance cannot remain negative/overdue indefinitely |
| Loan setup/interest | Accountant | Chief accountant/director | Principal/interest cannot be silently changed |
| Statement import | Accountant/import operator | Independent reviewer | Duplicate and unmatched line block final posting |
| Deferred-to-cash adjustment | Preparer | Chief accountant | Only linked amendment/reversal, no deletion |
| Break-glass payment | Named emergency user | Named owner, later independent review | Audit reason, MFA and post-event review |

## 3. Process flow

### 3.1 Receipt and payment normal flow

```mermaid
flowchart TD
  A[Source document or obligation] --> B[Create draft receipt/payment]
  B --> C{Tenant/account/currency/date valid?}
  C -->|No| X[Exception queue]
  X --> B
  C -->|Yes| D{Duplicate/evidence complete?}
  D -->|No| X
  D -->|Yes| E{Negative-cash risk?}
  E -->|Yes| X
  E -->|No| F{Non-cash evidence threshold met?}
  F -->|Yes| G[Require bank/transfer evidence]
  F -->|No| H[Apply standard cash control]
  G --> I[Maker-checker approval]
  H --> I
  I --> J{Approved and period open?}
  J -->|No| X
  J -->|Yes| K[Post payment/receipt to GL and subledger]
  K --> L[Update account/currency balance and audit record]
```

### 3.2 Bank statement import and matching

```mermaid
sequenceDiagram
  actor Accountant
  actor Reviewer
  participant Import as Statement Import
  participant rFin
  participant Bank as Bank Statement

  Import->>Bank: Import MT940/CSV/API [format VERIFY]
  Bank-->>Import: Raw transactions and opening/closing balance
  Import->>rFin: Map account/currency/date and validate control totals
  rFin->>rFin: Detect duplicates and exact/partial/fuzzy matches
  alt Exact match
    rFin->>Accountant: Match candidate
  else No match
    rFin->>Accountant: Exception queue
  end
  Accountant->>rFin: Accept, split or correct match
  rFin->>Reviewer: Pending bank reconciliation
  Reviewer->>rFin: Approve matched and unmatched items
  rFin->>rFin: Generate reconciliation and GL impact
```

### 3.3 Advance settlement

```mermaid
flowchart LR
  A[Employee/supplier advance issued] --> B[Advance ledger open]
  B --> C[Settlement with source document]
  C --> D{Actual approved amount valid?}
  D -->|No| E[Variance]
  D -->|Yes| F{Refund or additional payment?}
  F -->|Refund| G[Create receipt settlement]
  F -->|Additional| H[Create additional payment settlement]
  F -->|No variance| I[Close advance]
  G --> J[Approve and post]
  H --> J
  I --> J
  J --> K[Advance balance is zero or approved carried item]
```

### 3.4 Exception, correction and reversal

```mermaid
flowchart LR
  P[Posted cash/bank voucher] --> E{Error detected?}
  E -->|No| R[Normal reconciliation/reporting]
  E -->|Yes| L{Period open?}
  L -->|Yes| C[Create linked correction or reversal]
  L -->|No| O[Request reopen approval]
  O --> V{Approved?}
  V -->|No| X[Keep original and evidence]
  V -->|Yes| C
  C --> D[Maker-checker approval]
  D --> Z[Post correction/reversal; original remains]
```

### 3.5 Deferred payment and later cash adjustment

```mermaid
flowchart TD
  A[Invoice obligation created] --> B{Payment method = deferred/non-cash?}
  B -->|No| C[Normal receipt/payment]
  B -->|Yes| D[Post payable and defer settlement]
  D --> E[At later transaction date, payer pays in cash]
  E --> F{Same tenant and linked obligation?}
  F -->|No| X[Block; create exception]
  F -->|Yes| G[Reassess same-day cash aggregation]
  G --> H{Cash threshold exceeded/qualified under approved rule?}
  H -->|Yes| I[VAT/CIT later adjustment and evidence flag]
  H -->|No| J[Record cash settlement normally]
  I --> K[Create linked tax adjustment schedule]
  J --> K
  K --> L[Chief accountant approval and audit record]
```

## 4. Master data and field list

### 4.1 Cash and bank account

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | Owning company | Yes | Active tenant; user scope match | P0 tenancy |
| Account code | Cash/bank GL mapping | Yes | Effective, postable, account regime mapping | P1 BR-LG-001/002 [VERIFY] |
| Account name/type | Bank/cash/credit card/other | Yes | Controlled account type | P1 [VERIFY] |
| Currency | Account currency | Yes | VND or eligible foreign currency [VERIFY] | P1 BR-LG-017 [VERIFY] |
| Bank name/branch | Bank identity | Conditional for bank | Structured master; not used for tax conclusion | P1 [VERIFY] |
| Bank account number | Account number | Conditional | Masked display; format [VERIFY] | P1 [VERIFY] |
| Opening balance | Starting balance | Conditional | Tie-out and independent approval | P1 BR-LG-022/024 [VERIFY] |
| Negative-cash allowed | Policy override flag | Yes | Default No; exception approval named | Internal control |
| Allow overdraft | Policy flag | Yes | Default No; separate loan/credit mapping | P1 [VERIFY] |
| Effective period | Start/end account use | Yes | No overlap/expired posting | P1 BR-LG-001 |

### 4.2 Cash/bank voucher

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Voucher number | Sequential voucher | Yes | Unique tenant/year/series [VERIFY] | P1 BR-LG-023 [VERIFY] |
| Voucher date | Document date | Yes | Open period [VERIFY date rule] | P1 BR-LG-024 |
| Payment/receipt date | Actual economic date | Yes | Not earlier than source obligation rule [VERIFY] | P1 [VERIFY] |
| Cash/bank account | Source account | Yes | Active/currency match | P1 [VERIFY] |
| Counterparty | Customer/supplier/employee/other | Conditional | Valid party master | P1 [VERIFY] |
| Contract/invoice/order ID | Linked obligation | Conditional | Existing and tenant match | P1 BR-LG-023 |
| Transaction currency | Original currency | Yes | FX rate required for foreign currency | P1 BR-LG-017 |
| Exchange rate | Approved source/rate/date | Conditional | >0; source snapshot | P1 BR-LG-017 [VERIFY] |
| Amount original | Amount in transaction currency | Yes | >0 | P1 [VERIFY] |
| Amount VND | Reporting amount | Yes | Calculated per approved rounding/FX [VERIFY] | P1 BR-LG-017 [VERIFY] |
| Payment method | Cash/bank transfer/card/other | Yes | Controlled list | P1 [VERIFY] |
| Non-cash evidence | Bank slip/transfer statement/card evidence | Conditional | Required at [VERIFY legal exact scope] | P1 BR-LG-009/010 [VERIFY] |
| Advance/loan/settlement flag | Type link | Conditional | Valid master link | P1 [VERIFY] |
| Source document | Invoice/contract/slip/proof | Yes except approved types [VERIFY] | Readable and linked | P1 BR-LG-023 |
| Description | Business purpose | Yes | Minimum [VERIFY] characters | P1 [VERIFY] |

### 4.3 Cash count

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Count date/time | Audit snapshot | Yes | Cannot future-post [policy] | P1 BR-LG-024 [VERIFY] |
| Cash account/location | Account/cash box | Yes | Active and user scope | P1 [VERIFY] |
| Denomination/quantity | Manual count detail | Conditional | >=0 integer; sum equals stated amount | P1 [VERIFY] |
| System balance | rFin computed balance | Yes | Snapshot at count time | P1 [VERIFY] |
| Actual balance | Physical count | Yes | >=0 | P1 [VERIFY] |
| Variance | Actual minus system | Yes | 0 or approved adjustment | P1 [VERIFY] |
| Variance reason | Cause | Conditional | Required when variance !=0 | P1 [VERIFY] |
| Counter/approver | Names | Yes | Independent makers/checkers | P1 BR-LG-018/021 |

### 4.4 Loan and interest

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Loan party | Lender/borrower | Yes | Valid counterparty and relationship | P1 [VERIFY] |
| Principal amount | Original principal | Yes | >=0 | P1 [VERIFY] |
| Currency/rate | Loan currency | Yes | Approved FX source | P1 BR-LG-017 [VERIFY] |
| Start/due date | Loan lifecycle | Yes | Due >= start | P1 [VERIFY] |
| Interest basis/rate | Approved calculation | Conditional | Date-effective and no silent hard-code | P1 [VERIFY] |
| Payment schedule | Principal/interest dates | Conditional | Totals reconcile; no negative overdue? | P1 [VERIFY] |
| Related-party tag | Disclosure flag | Conditional | Effective relationship master | P1 BR-LG-015 [VERIFY] |

### 4.5 Statement line

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Bank account | Target account | Yes | Unique mapping | P1 [VERIFY] |
| Transaction date/time | Bank posting date | Yes | Valid date format | P1 [VERIFY] |
| Amount/sign | Debit/credit direction | Yes | Nonzero | P1 [VERIFY] |
| Reference | Bank reference | Conditional | Duplicate key part | P1 [VERIFY] |
| Description/purpose | Bank description | Conditional | Search/match; masked fields if PII | P1 BR-LG-020 |
| Currency | Statement currency | Yes | Match account or approved conversion | P1 BR-LG-017 |
| Match status | Matched/manual/unmatched/split | Yes | Controlled list | P1 [VERIFY] |

## 5. Business rules, calculations and worked numeric examples

### 5.1 Core rules

1. rFin MUST prevent a cash/bank posting that makes account balance negative unless Negative-cash allowed and approved [policy configurable].
2. rFin MUST use transaction date and actual payment date separately.
3. rFin MUST calculate balance in account currency and VND reporting basis [VERIFY].
4. rFin MUST compare bank opening/closing balances and debit/credit totals in reconciliation.
5. rFin MUST block duplicate statement lines using [tenant, bank account, date, amount, reference] key [VERIFY duplicate tolerance].
6. rFin MUST allow a voucher to match 1:N statement lines or N:1 voucher split [exact approval policy].
7. rFin MUST preserve original and correction/reversal chains.
8. rFin MUST aggregate same-day cash-paid transactions for non-cash evidence review at the VND 5,000,000 threshold supplied for this module.
9. The VND 5,000,000 threshold is date-effective configuration, not hard-coded; legal article/clauses and effective date are [VERIFY].
10. For a deferred obligation later paid in cash, rFin MUST link the later cash settlement and raise any required adjustment in accounting/tax schedules.
11. Same-day aggregation MUST use same tenant, same counterparty, same payment date and qualifying rule profile [VERIFY].
12. If evidence is missing or payment method changed to cash, rFin MUST block final tax treatment pending chief-accountant decision [compliant interim].

### 5.2 Worked example: same-day aggregation

On 15 January 2028, one counterparty has three invoices:

- Invoice A: 2,000,000 VND cash payment.
- Invoice B: 2,100,000 VND cash payment.
- Invoice C: 1,500,000 VND bank transfer.

Qualifying same-day cash aggregate = 2,000,000 + 2,100,000 = 4,100,000 VND.

- Threshold supplied: 5,000,000 VND.
- No cash payment aggregate exceeds threshold at this example level.
- Bank transfer of 1,500,000 VND is non-cash evidence; not included in cash aggregate unless legal baseline says [VERIFY].

Boundary case:

- Cash amounts 2,000,000 + 3,000,001 = 5,000,001 VND.
- Aggregate is above threshold by 1 VND.
- rFin MUST create a control exception and determine VAT/CIT evidence outcome under approved baseline.

Test exact threshold:

- Cash amounts 2,500,000 + 2,500,000 = 5,000,000 VND.
- rFin MUST apply inclusive/exclusive threshold rule exactly from verified legal text.
- This BRD does not assume whether equal to threshold is in scope [VERIFY].

### 5.3 Worked example: deferred payment then cash

Original payable:

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Deferred service purchase 20,000,000 VND | Expense/asset [VERIFY] | Accounts payable [VERIFY] | 20,000,000 VND | Initial VAT/CIT treatment per verified baseline | Invoice and contract |

At later date payer settles 20,000,000 VND in cash:

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Settle payable in cash | Accounts payable [VERIFY] | Cash [VERIFY] | 20,000,000 VND | Later cash-adjustment schedule [VERIFY] | Cash payment voucher, original invoice |

Required behavior:
- Keep original payable and later cash settlement linked.
- For tax, record an adjustment only if the approved baseline says cash payment changes the deduction or recognition.
- Do not assume CIT/VAT impact.
- Accounting and tax views remain reconciled.

### 5.4 Worked example: advance settlement

Advance issued 10,000,000 VND:

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---:|---|---|
| Advance issued | Advance/employee receivable [VERIFY] | Bank [VERIFY] | 10,000,000 VND | No final expense or deduction until approved evidence [VERIFY] | Advance request, bank evidence |

Actual expense 8,000,000 VND and refund 2,000,000 VND:

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---:|---|---|
| Expense settlement | Expense/asset [VERIFY] | Advance [VERIFY] | 8,000,000 VND | Tax treatment after source documents [VERIFY] | Settlement sheet, invoices |
| Refund to bank/cash | Cash/bank [VERIFY] | Advance [VERIFY] | 2,000,000 VND | No tax conclusion unless return/invoice rule applies [VERIFY] | Refund receipt |

### 5.5 Worked example: loan interest

Loan principal 1,200,000,000 VND for 12 months at an approved date-effective rate [VERIFY]. rFin must store rate, date and calculation method.

Example policy package provides annual interest calculation:

- Simple interest = principal x approved annual rate x approved day fraction.
- For a 30-day period, with [VERIFY] rate 12% annual and 365-day basis [VERIFY]:
  - 1,200,000,000 x 12% x 30/365 = 11,835,616 VND [rounded per approved precision].

This example shows calculation mechanics only. rFin MUST NOT assume rate or day-count convention until legal/company source is loaded.

### 5.6 Negative-cash example

Current cash account 3,000,000 VND.

- Payment 3,000,000 VND: allowed if exact balance reaches zero.
- Payment 3,000,001 VND: block unless approved negative-cash override with named approver and reason.
- An override MUST post in correct account/currency and create a flagged exceptional item.

### 5.6 Circular 99 and Circular 133

No account codes or differences may be hard-coded before P1 text is supplied.

| Event | Circular 99 mapping | Circular 133 mapping | Difference |
|---|---|---|---|
| Cash receipt/payment | [VERIFY approved account mapping] | [VERIFY approved account mapping] | [VERIFY only after text] |
| Advance | [VERIFY approved account mapping] | [VERIFY approved account mapping] | [VERIFY only after text] |
| Loan/principal/interest | [VERIFY approved account mapping] | [VERIFY approved account mapping] | [VERIFY only after text] |
| Cash count variance | [VERIFY approved account mapping] | [VERIFY approved account mapping] | [VERIFY only after text] |
| Deferred cash adjustment | [VERIFY approved account mapping] | [VERIFY approved account mapping] | [VERIFY only after text] |

## 6. Journal entry matrix

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Cash receipt | Cash [VERIFY code] | AR/revenue/other receivable [VERIFY] | Receipt in VND or foreign amount translated [VERIFY] | Invoice/AR and VAT status [VERIFY] | Receipt, invoice, bank/cash evidence |
| Bank receipt | Bank [VERIFY code] | AR/revenue/other receivable [VERIFY] | Bank-cleared or received basis [VERIFY] | VAT/CIT per linked invoice [VERIFY] | Statement, receipt/e-invoice |
| Cash payment | Expense/AP/asset/loan/advance [VERIFY] | Cash [VERIFY] | Payment amount VND | VAT/CIT evidence rule [VERIFY] | Payment voucher, invoice, cash proof |
| Bank payment | Expense/AP/asset/loan/advance [VERIFY] | Bank [VERIFY] | Payment amount original/VND | Non-cash evidence retained [VERIFY] | Transfer order and bank statement |
| Advance issue | Advance/employee receivable [VERIFY] | Cash/bank [VERIFY] | 10,000,000 VND example | No final deduction until evidence [VERIFY] | Advance request and bank/cash proof |
| Advance settlement expense | Expense/asset [VERIFY] | Advance [VERIFY] | Actual approved amount | Tax document/evidence check [VERIFY] | Settlement, invoice and approval |
| Advance refund | Cash/bank [VERIFY] | Advance [VERIFY] | Refund amount | [VERIFY] | Refund receipt |
| Cash count overage | Cash [VERIFY] | Other income/clearing [VERIFY] | Actual - system positive | CIT/tax treatment [VERIFY] | Count sheet and approval |
| Cash count shortage | Expense/other loss [VERIFY] | Cash [VERIFY] | System - actual positive | CIT/tax treatment [VERIFY] | Count sheet and approval |
| Loan principal disbursement | Loan receivable/settlement [VERIFY] | Bank/cash [VERIFY] | Principal amount | Interest/CIT effect [VERIFY] | Contract and payment proof |
| Loan principal repayment | Bank/cash [VERIFY] | Loan receivable/principal [VERIFY] | Principal amount | Principal generally [VERIFY], interest separate | Contract and statement |
| Interest accrual | Interest expense [VERIFY] | Interest payable/accrued [VERIFY] | Approved day/rate basis | CIT timing [VERIFY] | Loan contract and schedule |
| Interest receipt/payment | Cash/bank [VERIFY or payable] | Interest income/payable [VERIFY] | Interest amount | VAT/CIT/tax basis [VERIFY] | Bank statement and calculation |
| Deferred payable settlement in cash | Accounts payable [VERIFY] | Cash [VERIFY] | 20,000,000 VND example | Linked later adjustment [VERIFY] | Invoice, cash voucher |
| Reversal/correction | Reverse linked debit/credit [VERIFY] | Reverse linked debit/credit [VERIFY] | Original or differential | Reverse or adjust tax link [VERIFY] | Correction/reversal reason and approval |

## 7. Tax impact and return mapping

| Tax area | Cash/banking behavior | Return mapping |
|---|---|---|
| VAT | Link non-cash evidence and same-day aggregation; do not calculate deduction or payment status without approved baseline | VAT return schedule [VERIFY form/code] |
| CIT | Reconcile cash expense/advance/interest/loan/variance to accounting and tax adjustments | CIT schedule/return [VERIFY form/code] |
| PIT | Separate reimbursable employee advance from taxable payroll/benefit by approved baseline | PIT [VERIFY form/code] |
| Foreign contractor tax | Retain contract and payment evidence; no auto FCT conclusion | FCT return [VERIFY form/code] |
| Related parties | Tag loan, advance or payment to related party effective relationship | Related-party disclosure [VERIFY] |
| Deferred payment | Link original invoice and later cash settlement; create tax adjustment only if verified baseline requires | [VERIFY mapping/form] |

The VND 5,000,000 rule may affect VAT/CIT evidence. rFin MUST treat the threshold and same-day aggregation as date-effective configuration; no article number or range is stated until supplied text is attached.

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Vouchers

- Cash receipt voucher.
- Cash payment voucher.
- Bank receipt voucher.
- Bank payment voucher.
- Advance payment voucher.
- Advance settlement voucher.
- Cash count sheet and adjustment voucher.
- Loan principal/interest voucher.
- Reversal/correction voucher.
- Deferred payment/cash adjustment voucher [if approved].

Printed fields:

- tenant, voucher number/date, account, counterparty, amount, currency, VND amount, FX source/rate,
  payment method, non-cash evidence reference, linked invoice/contract, maker/checker,
  approval status and reversal/correction link.

Form names/codes are [VERIFY].

### 8.2 Ledgers and reports

- Cash/bank ledger.
- Cash daily report.
- Bank reconciliation.
- Statement unmatched/matched split report.
- Advance aging and unsettled advances.
- Loan principal/interest schedule.
- Cash count variance report.
- Negative-cash/override report.
- Same-day VND 5,000,000 aggregation report.
- Missing non-cash evidence report.
- Deferred-to-cash adjustment report.
- Reversal/correction report.
- GL-to-cash/bank reconciliation.

### 8.3 Books

Accounting book types and printing format are [VERIFY]. rFin MUST preserve open/close snapshot and source statement hash.

## 9. Integrations and import/export

| Interface | Direction | Control |
|---|---|---|
| Bank statement MT940/CSV/API [VERIFY] | Import | Account/currency/date/row control totals and duplicate detection |
| Payment file | Export | Maker-checker, approved account, checksum, no public exposure |
| AP/AR/GL | Bidirectional data link | Reconcile control totals and document IDs |
| Loan schedule | Import/export | Principal/interest schedule effective date and approval |
| FX source | Import/manual | Source/date/rate snapshot [VERIFY] |
| Tax/e-invoice/e-document | Read/import/export | Evidence status and document link [VERIFY] |
| Excel/CSV | Import/export | Template version, reject row report and no partial posting |

### 9.1 Import/export rules

- Import key includes tenant, account, statement date, amount, currency and reference [VERIFY final].
- Rejected lines are retained with reason and no partial posting.
- Export includes debit/credit or receipt/payment total, line count and SHA/checksum [format VERIFY].
- No automatic public network call unless approved; on-premise local/controlled channel only.

## 10. Controls, audit trail and period-lock behavior

### 10.1 Controls

- Tenant isolation and role-based access.
- No posting before source and mandatory evidence.
- Negative-cash prevention.
- Cash count and independent variance approval.
- Duplicate voucher/payment/statement detection.
- Same-day threshold aggregation.
- Missing non-cash evidence exception.
- Bank statement duplicate and match confidence.
- Deferred cash link and later adjustment.
- Advance aging and loan schedule reconciliation.
- Loan and interest maker-checker.
- FX source/rate/effective date control.
- Period lock, reopen and close snapshot.

### 10.2 Audit trail

Every create/edit/approve/import/match/post/reverse/export MUST retain:

- Tenant, company, period and account.
- User, role and approval.
- Timestamp.
- Before/after values.
- Source and statement evidence.
- Threshold result.
- Matching algorithm/rule and manual override reason.
- FX snapshot.
- Reversal/correction link.

### 10.3 Period lock

- No cash/bank posting after period close except approved reopen.
- Bank reconciliation snapshot is immutable after close.
- Reopen requires chief accountant or named approver, reason and reopening period.
- Deferred tax adjustment may require separate close-year package [VERIFY].
- Delete is prohibited; use reversal/correction.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-CASH-001 | rFin MUST isolate cash/bank data per tenant. | Prevent cross-client data access. | P0/P1 BR-LG-020/021 | P0 | Given user Tenant A; When queried Tenant B account; Then access denied and audit log created. | M12 |
| BR-CASH-002 | rFin MUST prevent negative cash unless approved override. | Protect cash control. | P1 BR-LG-021/023 [VERIFY] | P0 | Given balance 3,000,000 VND and payment 3,000,001 VND; When posted; Then rejected. | Account master |
| BR-CASH-003 | rFin SHOULD allow exact payment to zero with no override. | Valid cash disbursement. | P1 [VERIFY] | P0 | Given balance 3,000,000 VND and payment 3,000,000 VND; When approved; Then post and closing balance is zero. | BR-CASH-002 |
| BR-CASH-004 | rFin MUST require independent approval for negative-cash override. | Segregation. | P1 BR-LG-018/021 | P0 | Given maker requests override; When approver is absent or same user; Then rejected. | RACI |
| BR-CASH-005 | rFin MUST support receipt/payment in VND and eligible foreign currency [VERIFY]. | Multi-currency bank. | P1 BR-LG-017 | P0 | Given 10,000 USD at 25,000 VND/USD; When posted; Then original 10,000 USD and 250,000,000 VND are retained. | M01 FX |
| BR-CASH-006 | rFin MUST require approved FX source/rate/date for foreign posting. | Prevent wrong valuation. | P1 BR-LG-017 [VERIFY] | P0 | Given missing FX source; When submit; Then block. | BR-CASH-005 |
| BR-CASH-007 | rFin MUST support bank statement import and reconciliation. | Complete bank control. | P1 BR-LG-022/024 [VERIFY] | P0 | Given opening 100m, movements 30m debit/20m credit and closing 110m; When reconciliation run; Then balance is reconciled and variance zero. | Statement master |
| BR-CASH-008 | rFin MUST detect duplicate statement lines. | Prevent double matching/posting. | P1 BR-LG-023 [VERIFY] | P0 | Given same account/date/amount/reference twice; When imported; Then second line duplicate exception. | BR-CASH-007 |
| BR-CASH-009 | rFin SHOULD auto-match exact and near matches with confidence. | Reduce workload. | P0 benchmark need | P1 | Given exact amount/date/reference; When run; Then match confidence is 100% or approved threshold [VERIFY]. | BR-CASH-007 |
| BR-CASH-010 | rFin MUST require manual approval for split/partial match. | Correct reconciliation. | P1 BR-LG-023 | P0 | Given 1 voucher 20m and 2 statement lines 12m+8m; When matched; Then reviewer approval required. | BR-CASH-007 |
| BR-CASH-011 | rFin MUST support 1:N and N:1 statement matching. | Bank reconciliation. | P1 [VERIFY] | P1 | Given one bank line 20m and two voucher 12m/8m; When accepted by reviewer; Then totals reconcile. | BR-CASH-009 |
| BR-CASH-012 | rFin MUST aggregate same-day cash payments by qualifying counterparty and rule package. | VND 5,000,000 control. | Supplied business rule; legal article [VERIFY] | P0 | Given 2 cash payments 2m+3m on same day/counterparty; When checked; Then aggregate 5m and threshold/equality rule uses verified package. | Counterparty/date |
| BR-CASH-013 | rFin MUST create exception above/equal threshold according to verified inclusive rule. | VAT/CIT evidence control. | Supplied threshold, legal source [VERIFY] | P0 | Given 5,000,001 VND same-day cash aggregate; When finalization attempted; Then exception and missing-evidence hold as required. | BR-CASH-012 |
| BR-CASH-014 | rFin MUST require non-cash evidence for qualifying payments and not accept cash alone. | VAT/CIT evidence. | P1 BR-LG-009/010 [VERIFY] | P0 | Given qualifying 5m+ cash payment and no evidence; When posting; Then block tax effect and show exception, compliant interim. | BR-CASH-012 |
| BR-CASH-015 | rFin MUST retain bank evidence reference and statement match. | Audit evidence. | P1 BR-LG-022/023 | P0 | Given approved bank transfer; When audit view opens; Then transfer order, bank reference and statement line are available. | Import |
| BR-CASH-016 | rFin MUST support deferred obligation and later cash settlement. | Avoid lost link and tax adjustment. | P1 BR-LG-009/010 [VERIFY] | P0 | Given deferred payable 20m; When later cash payment 20m; Then payable is linked, settled and tax adjustment is separate. | AP |
| BR-CASH-017 | rFin MUST not assume tax consequence of later cash payment until baseline rule is loaded. | Legal compliance. | P1 [VERIFY] | P0 | Given no tax baseline; When cash settlement; Then tax adjustment is pending/hold and no invented conclusion is exposed. | BR-CASH-016 |
| BR-CASH-018 | rFin MUST support advance issue, settlement, refund and exception aging. | Advance control. | P1 BR-LG-023 [VERIFY] | P0 | Given advance 10m and expense 8m/refund 2m; When settlement approved; Then advance balance zero. | P5 |
| BR-CASH-019 | rFin MUST block advance remaining negative. | Control invalid settlement. | P1 [VERIFY] | P0 | Given advance 10m and expense 12m without additional approved amount; When settle; Then block. | BR-CASH-018 |
| BR-CASH-020 | rFin MUST support loan principal and interest schedules. | Loan control. | P1 [VERIFY] | P1 | Given principal 1.2bn and approved 30-day schedule; When generated; Then principal/interest rows tie to contract. | Loan master |
| BR-CASH-021 | rFin MUST use date-effective loan interest rule and approved rounding. | Prevent hard-coded calculation. | P1 [VERIFY] | P0 | Given rate effective 2028-01-01; When 2027-12-31 schedule; Then previous rule or blocked pending rule. | BR-CASH-020 |
| BR-CASH-022 | rFin MUST support cash count and independent variance approval. | Physical cash control. | P1 BR-LG-021/023 [VERIFY] | P0 | Given system 10m, actual 9.999m; When count; Then 1,000 VND variance and approval required. | Cash account |
| BR-CASH-023 | rFin MUST require variance reason and source voucher for positive/negative cash count. | Audit evidence. | P1 [VERIFY] | P0 | Given nonzero variance and missing reason; When submit; Then block. | BR-CASH-022 |
| BR-CASH-024 | rFin MUST not delete posted cash/bank voucher. | Audit trail. | P1 BR-LG-023/024 | P0 | Given posted voucher; When delete attempted; Then deny and offer reversal/correction. | M01 |
| BR-CASH-025 | rFin MUST preserve original and reversal/correction chain. | Reconciliation. | P1 BR-LG-022/023 | P0 | Given correction for voucher V1; When view; Then V1, correction and approval are visible. | BR-CASH-024 |
| BR-CASH-026 | rFin MUST block posting in locked period. | Period control. | P1 BR-LG-024 | P0 | Given January closed; When January payment posted; Then locked-period rejection. | M01 |
| BR-CASH-027 | rFin MUST require reopening approval for locked-period cash correction. | Controlled amendment. | P1 BR-LG-024 | P0 | Given locked period; When accountant requests reopen; Then chief accountant approval and reason required. | BR-CASH-026 |
| BR-CASH-028 | rFin SHOULD produce GL-to-cash/bank reconciliation and statement differences. | Financial control. | P1 BR-LG-022/024 [VERIFY] | P0 | Given GL 100m and statement 99.5m with 500k outstanding item; When run; Then explicit difference and unresolved item. | GL/subledger |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M02-001 | Legal instrument, article, clause and effective date for VND 5,000,000 non-cash evidence threshold | Official baseline instrument and amendments | Critical |
| VFY-M02-002 | Inclusive/exclusive threshold and same-day aggregation scope | Official text with examples/interpretation | Critical |
| VFY-M02-003 | Counterparty aggregation and which transactions qualify | Official text and approved tax memo | Critical |
| VFY-M02-004 | Deferred payment and later cash-adjustment tax consequences | Accounting/tax instrument and examples | Critical |
| VFY-M02-005 | Eligible accounting currency/translation and FX source | P1 BR-LG-017 instrument | Critical |
| VFY-M02-006 | Account codes and entries for Circular 99/133 | Approved chart-account mapping | Critical |
| VFY-M02-007 | Bank statement formats and approved on-premise integration | Infrastructure and bank capability | High |
| VFY-M02-008 | Voucher numbering, book and printed form codes | Accounting/tax instrument and company template | High |
| VFY-M02-009 | Negative-cash policy: exact balance allowed and emergency override | CFO/chief accountant policy | High |
| VFY-M02-010 | Loan interest rate source, day-count convention and rounding | Contract law and company policy | High |
| VFY-M02-011 | Cash-count denomination rules and variance threshold | Company internal policy | Medium |
| VFY-M02-012 | Advance aging and settlement deadline | Company policy and labor/contract requirements | Medium |
| VFY-M02-013 | Related-party and disclosure rules for loans/cash | P1 BR-LG-015 instrument | High |
| VFY-M02-014 | Audit retention period and bank statement checksum/archiving | P1 BR-LG-022 instrument | High |

