# M01 - General Ledger and Accounting Foundation

## 1. Objective, scope, out of scope

### 1.1 Objective

- Lay nen tang but toan, tai khoan, ky ke toan, regimes, fiscal year, currency, dimensions, opening balances va period close cho rFin.
- Dam bao moi transaction deu hach toan trong dung tenancy, dung regime va dung effective date.
- Tach accounting view, tax view va management view; giu temporary/permanent differences neu co.
- Cung cap audit trail va period-lock behavior cho cac but ghi manual, recurring, allocation, closing va correction.

### 1.2 Scope

- Company profile va company-level setup.
- Regime selection and change: Circular 99/2025 va Circular 133/2016.
- Fiscal year; accounting period; accounting currency VND or eligible foreign currency [VERIFY] and translation to VND.
- Standard chart of accounts, controlled custom accounts va internal accounting policy document required by Circular 99 for chart-account changes [VERIFY: exact document, article and clause].
- Analytic dimensions: customer, supplier, employee, project, cost center, branch, contract, item and optional user-defined dimensions.
- Opening balances va opening balance mapping.
- Manual, recurring and reversing journals.
- Allocations va branch/intercompany elimination.
- Error correction after posting, numbering, accounting books, closing entries and period reopen.
- General-ledger reports, trial balance, account ledger, journal report va closing snapshot.

### 1.3 Out of scope

- VAT/VAT return detailed calculation -> M03/M10 [VERIFY].
- CIT scheduling and CIT return details -> M10.
- Foreign contractor tax -> M10.
- Subledger detailed AP/AR/business dimensions -> M03/M04/M06.
- Payroll, fixed asset, inventory and cash details -> M05/M07/M08/M09/M02.
- Consolidated financial statements beyond GL elimination basis -> out of scope unless later approved.
- Banking, insurance, securities and household/micro regimes.

## 2. Actors, permissions va segregation of duties

| Actor | Permissions | Restricted actions |
|---|---|---|
| Firm owner | View firm dashboard, approve policy/version; no routine journal posting by default | Cannot approve own posting under strict SoD |
| Chief accountant | Configure chart/dimensions/period, approve manual, close/reopen, change accounting policy | Cannot also act as system admin for unrestricted role grant |
| Client-facing accountant | Enter and prepare journals, import approved source, run reconciliations | Cannot final approve own sensitive journal |
| Junior data entry | Draft vouchers/manual journals within assigned company and account range | Cannot post, approve, close, reopen or change mapping |
| Client director | Approve sensitive transaction/report under tenant policy | Cannot alter posted accounting by default |
| Auditor | Read-only view, export evidence and snapshots | Cannot edit, delete, post or reopen |
| Tax officer (consumer) | Receive approved tax package externally | No direct rFin edit unless separately authorized |
| System admin | Platform and role infrastructure | Cannot approve chart/accounting policy unless separate Chief Accountant grant |

### 2.1 Segregation of duties

| Sensitive action | Maker | Checker | Hard block |
|---|---|---|---|
| Custom account creation/change | Accountant or master-data owner | Chief accountant | Account change cannot be used until policy approval/effective date |
| Regime change | Chief accountant | Firm owner and chief accountant if required by policy | No retroactive silent change; existing documents remain snapshot |
| Manual journal posting | Client-facing/junior | Chief accountant or independent reviewer | Maker cannot approve own final posting |
| Recurring journal | Accountant | Chief accountant | Template cannot change posting account/rate silently |
| Opening balance | Migration owner | Chief accountant | Opening balance cannot be posted without tie-out and approval |
| Close/reopen | Accountant | Chief accountant | Reopen only for approved reason; original snapshot retained |
| Intercompany elimination | One accountant | Independent chief accountant/reviewer | Unmatched counterpart and failed balance block posting |

## 3. Process flow

### 3.1 Normal journal process

```mermaid
flowchart TD
  A[Company profile and effective regime] --> B[Create draft journal]
  B --> C{Mandatory fields and source document valid?}
  C -->|No| D[Exception queue]
  D --> E[Correct draft]
  E --> C
  C -->|Yes| F{Debit total equals credit total?}
  F -->|No| D
  F -->|Yes| G{Account/dimension/date-effective mapping valid?}
  G -->|No| D
  G -->|Yes| H[Maker checker approval]
  H --> I{Approved?}
  I -->|No| D
  I -->|Yes| J[Post to GL and subledgers]
  J --> K[Immutable journal and audit record]
  K --> L[Update account and dimension balance]
```

### 3.2 Exception, correction and reversal

```mermaid
flowchart LR
  P[Posted journal] --> E{Posting error detected?}
  E -->|No| T[Normal reporting]
  E -->|Yes| C{Period open?}
  C -->|Yes| M[Use correction/amendment workflow]
  C -->|No| R[Request approved reopen]
  R --> Q{Reopen approved?}
  Q -->|No| X[Keep original and log rejection]
  Q -->|Yes| M
  M --> N{Correction or reversal?}
  N -->|Correction| O[Create linked correcting journal]
  N -->|Reversal| V[Create linked reversal with original relation]
  O --> H[Maker checker]
  V --> H
  H --> Z[Post; preserve original and chain]
```

### 3.3 Recurring, allocation and closing

```mermaid
sequenceDiagram
  actor Maker
  actor Checker
  participant Template
  participant Scheduler
  participant GL

  Maker->>Template: Maintain recurring rule
  Checker->>Template: Approve effective period and mapping
  Scheduler->>Template: Generate due journal
  Template-->>Scheduler: Account lines and allocation basis
  Scheduler->>GL: Create draft
  GL->>GL: Validate period, total, source and SoD
  alt Valid
    Scheduler->>Checker: Pending approval/posting
    Checker->>GL: Approve
  else Invalid
    GL-->>Maker: Exception
  end
```

## 4. Master data and field list

### 4.1 Company profile

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Company ID | Tenant unique identifier | Yes | System generated; immutable | P0 tenancy rule |
| Legal name | Vietnamese legal entity name | Yes | [VERIFY: tax registration format] | P1 [VERIFY] |
| Tax code | Company tax registration code | Yes | Format [VERIFY]; unique per tenant | P1 BR-LG-007 [VERIFY] |
| Address | Legal address | Yes | Structured fields; [VERIFY] | P1 [VERIFY] |
| Fiscal year | Start/end of annual reporting period | Yes | Effective-date policy [VERIFY] | P1 BR-LG-001/002 [VERIFY] |
| Accounting currency | VND or eligible foreign currency | Yes | VND default; foreign currency eligibility [VERIFY] | P1 BR-LG-017 [VERIFY] |
| Reporting currency | Currency used to translate to VND | Yes | VND mandatory if required [VERIFY] | P1 BR-LG-017 [VERIFY] |
| Regime | Circular 99/2025 or 133/2016 | Yes | Effective period and approval required | P1 BR-LG-001/002 [VERIFY] |
| Branch/unit | Entity branch or responsible unit | Conditional | Must belong to company | P0/P1 [VERIFY] |
| Internal policy document | Controlled record for accounting policy and account change | Yes for change under Circular 99 [VERIFY] | Document ID/version/effective date/approval | Circular 99 [VERIFY: article/clause] |

### 4.2 Chart of accounts

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Account code | [VERIFY: account code from approved mapping] | Yes | Unique, effective period, permitted character/level [VERIFY] | Circular 99/133 text [VERIFY] |
| Account name VN | Vietnamese accounting name | Yes | Unique in chart and effective period | P1 [VERIFY] |
| Account name EN | Technical English name | Recommended | Optional bilingual display | P0 output language |
| Parent account | Hierarchy parent | Conditional | Valid parent and level | P1 [VERIFY] |
| Nature | Debit/credit/dual/both [VERIFY] | Yes | Posting rule not encoded incorrectly | P1 [VERIFY] |
| Postable | Whether direct manual posting is allowed | Yes | Leaf account normally postable [VERIFY] | P1 [VERIFY] |
| Regime | TT99/TT133 mapping | Yes | Valid date-effective selection | P1 BR-LG-001/002 |
| Currency | Functional/subledger currency | Yes | VND or eligible currency [VERIFY] | P1 BR-LG-017 |
| Tax mapping | VAT/CIT/withholding mapping | Conditional | Valid effective package [VERIFY] | P1 BR-LG-009/010 |
| Custom account | Not standard mapping | Conditional | Justification, policy document, approval, effective date | Circular 99 policy requirement [VERIFY] |

### 4.3 Analytic dimensions

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Dimension code/name | Cost center/project/customer/etc. | Yes | Unique effective code | P1 [VERIFY] |
| Dimension scope | Accounts eligible for dimension | Yes | Account/dimension compatibility | P1 [VERIFY] |
| Requirement level | Mandatory/optional/conditional | Yes | Rule by account and transaction type | P1 [VERIFY] |
| Branch | Operating unit | Conditional | Valid branch in company | P0/P1 [VERIFY] |
| Intercompany partner | Counterparty company/entity | Conditional | Partner ID and matching elimination group | P2 scope |
| Project/contract | Project or contract reference | Conditional | Valid source relationship | P1 [VERIFY] |
| Active period | Date effective | Yes | no overlap ambiguity | P1 BR-LG-001 |

### 4.4 Journal and lines

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | Client company | Yes | User and tenant match | P0 tenancy |
| Voucher number | Sequential document number | Yes | Unique by tenant/regime/year/series [VERIFY] | P1 BR-LG-003/023 |
| Voucher date | Document date | Yes | Valid fiscal period | P1 BR-LG-024 |
| Posting date | GL posting date | Yes | >= document date rule [VERIFY], open period | P1 BR-LG-024 |
| Document type | Source/manual/recurring/allocation | Yes | Controlled list | P1 [VERIFY] |
| Source document ID | Supporting evidence | Yes except approved opening/closing [VERIFY] | Existing, readable, no duplicate [VERIFY] | P1 BR-LG-023 |
| Description | Accounting explanation | Yes | Minimum 5 characters [configurable] | P1 [VERIFY] |
| Debit/credit account | GL account code | Yes per line | Valid mapping/effective period | P1 [VERIFY] |
| Debit amount | Amount in transaction/currency basis | Conditional | >=0; debit and credit independent | P1 [VERIFY] |
| Credit amount | Amount in transaction/currency basis | Conditional | >=0 | P1 [VERIFY] |
| Currency | Transaction or document currency | Yes | Functional and eligible [VERIFY] | P1 BR-LG-017 |
| Exchange rate | Date-effective rate | Conditional | Source, date, >0 [VERIFY] | P1 BR-LG-017 |
| VND amount | Reporting amount | Yes | Foreign amount translated per approved source [VERIFY] | P1 BR-LG-017 |
| Dimensions | Analytic tags | Conditional | Rules by account | P1 [VERIFY] |
| Tax mapping | VAT/CIT/withholding tag | Conditional | Effective package | P1 BR-LG-009/010 |
| Maker/checker | Identity and approval | Yes | SoD enforced | P1 BR-LG-018/021 |

### 4.5 Recurring and allocation master

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Template code/name | Recurring journal identity | Yes | Unique tenant | P1 [VERIFY] |
| Start/end date | Effective schedule | Yes | End >= start | P1 [VERIFY] |
| Frequency | Monthly/quarterly/custom [VERIFY] | Yes | Configured calendar | P1 [VERIFY] |
| Template lines | Debit/credit account and basis | Yes | Balanced, valid effective mappings | P1 [VERIFY] |
| Allocation basis | Fixed/ratio/driver [VERIFY] | Yes | Valid dimension and no zero denominator | P1 [VERIFY] |
| Source snapshot | Budget/actual/metric date | Yes for allocation | Traceable and locked if needed | P1 [VERIFY] |

## 5. Business rules, calculations and numeric examples

### 5.1 Core rules

1. Each posting MUST leave journal debit total equal credit total in the journal reporting currency, with rounding per [VERIFY].
2. Posting date MUST belong to an open fiscal period, or require approved reopen.
3. The transaction MUST use the effective chart mapping and regime snapshot for its posting date.
4. Regime change MUST be effective from an approved date; no existing posted line is silently re-mapped.
5. Fiscal year MUST be config per company; overlapping or missing period is blocked.
6. VND is reporting/legal currency [VERIFY]; foreign-currency eligibility and required translation are [VERIFY].
7. Standard account mapping changes by Circular 99 require the internal policy document [VERIFY].
8. Custom account can be created only by approved change, effective date and controlled account policy.
9. Opening balance cannot bypass journal balance and source tie-out.
10. Branch and intercompany entries cannot post to elimination without paired entity evidence [VERIFY].

### 5.2 Worked examples

#### Example 1: Manual journal balanced

Business event: office service expense paid in cash, 100,000,000 VND; no VAT/tax treatment assumed [VERIFY].

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---:|---|
| Record office service cost | Expense account [VERIFY code] | Cash or settlement account [VERIFY code] | 100,000,000 VND | [VERIFY: VAT/CIT treatment and deduction] | Contract, invoice, payment evidence |

Accounting:
- Debit expense 100,000,000 VND.
- Credit cash/settlement 100,000,000 VND.
- Tax: no conclusion until tax invoice and VAT/CIT rules [VERIFY].
- Management: shows cost by branch/cost center.

#### Example 2: Allocation

Allocate 600,000,000 VND shared cost by Branch ratio 5:3:2.

- Branch A = 600,000,000 x 50% = 300,000,000 VND.
- Branch B = 600,000,000 x 30% = 180,000,000 VND.
- Branch C = 600,000,000 x 20% = 120,000,000 VND.
- Total = 600,000,000 VND.

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Allocate shared cost | Branch A/B/C cost account [VERIFY] | Shared cost clearing account [VERIFY] | 300m / 180m / 120m VND | Management allocation; CIT effect [VERIFY] | Approved allocation basis and cost pool |

Boundary test:
- Ratio sum 99.999% or 100.001% => block and ask for recalibration [VERIFY rounding].
- Ratio sum 100% and sum of rounded lines differs by 1 VND => residual 1 VND goes to approved default rule or blocks [VERIFY].

#### Example 3: Foreign-currency translation

A foreign-currency liability is 10,000 USD:

- Initial recognized rate 25,000 VND/USD => 250,000,000 VND.
- Period-end rate 25,200 VND/USD => 252,000,000 VND.
- Unrealized/realized FX difference and tax treatment = [VERIFY].

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Initial recognition | Asset or expense [VERIFY] | Foreign-currency liability [VERIFY] | 10,000 USD x 25,000 = 250,000,000 VND | [VERIFY] | Contract/invoice/bank evidence |
| Period-end revaluation | [VERIFY treatment] | [VERIFY treatment] | 10,000 USD x (25,200 - 25,000) = 2,000,000 VND | [VERIFY] | Approved FX source and period-end snapshot |

The system MUST store source/rate/date and translation basis. It MUST NOT hard-code the rate or tax conclusion.

#### Example 4: Reversal

A 1,000,000 VND manual cost journal was posted incorrectly. One reversal journal reverses debit/credit and links to original.

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---:|---|---|
| Original | Expense [VERIFY] | Cash [VERIFY] | 1,000,000 VND | [VERIFY] | Journal J-001 |
| Reversal | Cash [VERIFY] | Expense [VERIFY] | 1,000,000 VND | Reverse accounting/tax effect consistent with linked transaction [VERIFY] | J-001 reversal record |

### 5.3 Circular 99 and 133 differences

No difference table may state a mapping or rule until P1 text is supplied. At design level:

- Both require date-effective regime selection.
- Existing posted entries retain regime snapshot.
- Circular 99 requires internal policy control for approved changes to accounting accounts/policy [VERIFY: exact Circular 99 article/clause].
- Circular 133 mapping, eligible account/custom-account behavior and transitional treatment are [VERIFY].
- If the same event differs, accounting treatment is versioned separately and reconciliation is mandatory.

## 6. Journal entry matrix

### 6.1 Circular 99

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Opening balance post | Opening balance or approved mapping accounts [VERIFY codes] | Opening balance or approved mapping accounts [VERIFY codes] | Net opening amount in VND; foreign-currency component separately [VERIFY] | No immediate tax conclusion unless tax opening mapping is required [VERIFY] | Approved opening balance, trial balance and tie-out |
| Manual service cost voucher | Expense/cost account [VERIFY] | Cash/bank/payable account [VERIFY] | 100,000,000 VND in example | VAT/CIT only after invoice and baseline confirmation [VERIFY] | Contract/invoice/payment evidence |
| Recurring prepayment amortization | Expense account [VERIFY] | Prepayment account [VERIFY] | Approved period allocation amount | Tax accounting permanent/temporary difference [VERIFY] | Recurring template/contract |
| Monthly allocation | Branch/cost-center account [VERIFY] | Clearing/shared-cost account [VERIFY] | 600,000,000 VND allocated 300/180/120m | Management accounting; tax treatment [VERIFY] | Approved allocation basis |
| FX revaluation | [VERIFY debit account] | [VERIFY credit account] | 2,000,000 VND from 10,000 USD difference | [VERIFY tax accounting/tax timing] | Contract, invoice, bank and FX source |
| Intercompany elimination | Elimination debit/credit accounts [VERIFY] | Elimination debit/credit accounts [VERIFY] | Matched intercompany amount | Consolidation only; no standalone tax posting unless approved [VERIFY] | Counterpart confirmation and signed/approved policy |
| Closing entry | Profit/loss/closing accounts [VERIFY] | Profit/loss/closing accounts [VERIFY] | Approved period result | CIT provision/tax entries kept in separate tax schedule [VERIFY] | Closing checklist and chief accountant approval |
| Reversal/correction | Reverse or correcting mapping [VERIFY] | Reverse or correcting mapping [VERIFY] | Original amount or approved differential | Preserve original tax effect or adjustment record [VERIFY] | Reversal/correction reason and approval |

### 6.2 Circular 133

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| All events above | [VERIFY approved TT133 account mapping] | [VERIFY approved TT133 account mapping] | Same amount; date-effective mapping may differ | [VERIFY] | Same source document plus TT133 snapshot |

[VERIFY]: Before P1 text supplies account numbers and effective mapping, no claim that TT99 and TT133 require materially different entry pairs is allowed. rFin MUST show [Circular 99 mapping / Circular 133 mapping] in configuration and block posting if mapping is missing.

### 6.3 Straddle-change behavior

- Transaction with document/posting date on both sides of an approved regime change is split only if legal text requires.
- Default: transaction snapshot uses accounting date [VERIFY] and regime effective date [VERIFY]; no automatic split without explicit rule.
- Opening balance after migration retains original source and the new effective mapping.
- Regime change cannot alter already posted journal lines silently.

## 7. Tax impact and return mapping

| Tax area | GL behavior | Return mapping | [VERIFY source] |
|---|---|---|---|
| VAT | Capture VAT input/output mapping and invoice status; do not calculate or post without effective VAT package | VAT return schedule [VERIFY form/code] | P1 BR-LG-009 |
| CIT | Separate accounting profit, tax adjustment and temporary/permanent differences | CIT return [VERIFY form/code] | P1 BR-LG-010 |
| PIT/insurance | Payroll balances reconcile to payroll subledger and employee/insurance schedules | PIT/insurance returns [VERIFY form/code] | P1 BR-LG-011/012 |
| Foreign contractor tax | GL withholding bridge and tax schedule by contract; no default treatment | FCT return [VERIFY form/code] | P1 BR-LG-013 |
| Special sales tax | Account mapping only for qualifying transaction/asset/item | SST return [VERIFY form/code] | P1 BR-LG-014 |
| FX | Store real/unrealized FX bridge and tax adjustment separately | Reconciliation or CIT schedule [VERIFY] | P1 BR-LG-017 |
| Related party | Dimension tag and disclosure export | [VERIFY] | P1 BR-LG-015 |

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Vouchers

- General journal voucher.
- Opening balance voucher.
- Allocation voucher.
- Recurring journal voucher.
- Correction/reversal voucher.
- Period closing voucher.
- Branch/intercompany elimination voucher.

Each printed voucher MUST show: tenant, voucher number/date, document date, description, debit/credit lines, dimensions, amount in VND/foreign currency, FX source/rate if applicable, maker/checker, source document links, posting status and reversal/correction link.

Printed form code/header/footer are [VERIFY] from the supplied baseline.

### 8.2 Ledgers and reports

- General journal.
- General ledger by account.
- Account ledger by period and dimension.
- Trial balance by opening/movement/closing.
- Voucher register.
- Recurring journal status.
- Allocation detail and residual.
- Opening balance tie-out.
- Branch trial balance.
- Intercompany matching/elimination report.
- Manual journal exception and SoD exception.
- Period lock/reopen log.
- Accounting-to-tax reconciliation.
- FX revaluation report.
- Custom-account policy change report.

### 8.3 Books

- Accounting book structure and format [VERIFY].
- Each book retains tenant, regime, fiscal year, effective period, sequence and close snapshot.
- Export/print must be reproducible from source and not alter source.

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| Bank statement/cash | Import | Reconcile by date/amount/reference; no duplicate posting |
| Tax/e-invoice/e-document | Read/import or export | Status and source snapshot, legal format [VERIFY] |
| AP/AR/subledger | GL interface | Control totals by period/account/dimension |
| Payroll | Import | Reconcile net/gross/deductions before GL posting |
| Fixed asset | Import | Asset transaction to GL; opening balances and disposal tie-out |
| FX source | Import/manual approved | Source, date, rate and approval; no silent overwrite |
| Excel/CSV | Import/export | Template version, mandatory validation, row rejection report and audit log |
| Other benchmark ERP | Import/export only | Field mapping by approved migration package [VERIFY] |
| On-premise API | Optional | No permanent public exposure; authentication and tenant isolation [VERIFY] |

### 9.1 Import rules

- Duplicate key = tenant + source system + source document ID + line ID [VERIFY].
- Any rejected row MUST remain identifiable and not partially post.
- Control total = number of rows + debit total + credit total + per-currency total [VERIFY].
- FX source and date MUST be included for foreign-currency import.
- Import is a draft and needs posting approval under SoD.

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Tenant isolation and user/role scope.
- Mandatory source document for posted manual journal [VERIFY exceptions].
- Debit-credit balance.
- Account mapping, period, currency, dimension and regime validation.
- Duplicate voucher/document detection.
- Recurring template approval and effective date.
- Allocation residual control.
- Opening balance tie-out.
- Intercompany matching/elimination control.
- Reversal/correction link.
- Close/reopen approval.
- Custom account change policy and document.

### 10.2 Audit trail

For every create/edit/delete/approve/post/reopen/export, retain:

- Tenant and fiscal period.
- User and role.
- Timestamp.
- Before/after values.
- Source document link.
- Reason and approval.
- Regime, mapping version and FX source snapshot.
- Result and control failures.

Deletion of posted records is not permitted; reversal/correction only.

### 10.3 Period lock

- Month-end and year-end close lock period by tenant.
- No posting, except approved reopen or system migration snapshot.
- Reopen requires named approver, reason and time window.
- Reopen and close changes create new snapshot and preserve original report/hash [VERIFY].
- Future-dated journal enters period [VERIFY] only if approved by policy.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-GL-001 | rFin MUST maintain one company profile and effective regime per tenancy. | Prevent wrong chart and policy. | P1 BR-LG-001/002 | P0 | Given Tenant A; When profile has overlapping regimes; Then save blocked and exception identifies conflict. | P1/P0 |
| BR-GL-002 | rFin MUST prevent silent regime change on posted transactions. | Preserve original accounting basis. | P1 BR-LG-001/002/024 | P0 | Given posted journal; When regime effective date changes; Then journal retains original mapping and report logs mapping version. | BR-GL-001 |
| BR-GL-003 | rFin MUST support fiscal period setup by company. | Control period and close. | P1 BR-LG-024 [VERIFY] | P0 | Given period 2028-01; When overlapping 2028-01 setup added; Then duplicate or overlap is rejected. | BR-GL-001 |
| BR-GL-004 | rFin MUST store VND as reporting currency and foreign currency in separate fields [VERIFY]. | Preserve original and reporting amount. | P1 BR-LG-017 [VERIFY] | P0 | Given 10,000 USD at 25,000 VND/USD; When posted; Then 250,000,000 VND and 10,000 USD are both retained. | FX source |
| BR-GL-005 | rFin MUST prohibit account posting outside effective date and regime. | Prevent stale mapping. | P1 BR-LG-001/002/023 | P0 | Given account effective from 2028-02-01; When posting 2028-01-31; Then block. | Chart mapping |
| BR-GL-006 | rFin MUST require controlled approval for custom accounts and policy changes. | Circular 99 change control [VERIFY]. | P1 BR-LG-001/003 [VERIFY] | P0 | Given custom account; When maker creates and policy document missing; Then save/activation blocked. | Company policy |
| BR-GL-007 | rFin MUST retain internal accounting policy document/version for account changes. | Audit and internal policy traceability. | Circular 99 [VERIFY: exact source] | P0 | Given activated account; When auditor opens history; Then policy document ID/version/effective date/approval is visible. | BR-GL-006 |
| BR-GL-008 | rFin MUST support dimension rules on account, branch and optional dimensions. | Enable management control and reporting. | P1 [VERIFY] | P0 | Given account requiring project; When line lacks project; Then reject. | Master data |
| BR-GL-009 | rFin MUST require debit total equal credit total before posting. | Accounting balance control. | P1 BR-LG-003 [VERIFY] | P0 | Given debit 99, credit 100 VND; When submit; Then block. | Journal |
| BR-GL-010 | rFin MUST reject zero-amount or negative journal amount unless approved document type [VERIFY]. | Prevent invalid posting. | P1 [VERIFY] | P0 | Given debit 0 and credit 0; When submit; Then reject. | Journal |
| BR-GL-011 | rFin MUST support opening balance import and tie-out. | Reliable migration. | P1 BR-LG-022/024 [VERIFY] | P0 | Given opening debit 1,000,000,000 and credit 999,999,999 VND; When post attempt; Then block. | M13 |
| BR-GL-012 | rFin MUST support opening balance approval independent from migration user. | Segregation. | P1 BR-LG-018/024 | P0 | Given migration owner enters opening balance; When migration owner approves; Then system rejects conflict. | BR-GL-011 |
| BR-GL-013 | rFin MUST support manual and recurring journals. | Operational accounting. | P1 [VERIFY] | P0 | Given recurring template due 2028-01-31; When generated; Then draft uses 2028-01 mapping and is balanced. | M01 |
| BR-GL-014 | rFin MUST support allocation with documented basis and residual validation. | Accurate cost distribution. | P1 [VERIFY] | P1 | Given 600,000,000 VND and ratios 50/30/20%; When allocate; Then 300/180/120m and no residual. | Allocation template |
| BR-GL-015 | rFin MUST reject allocation with zero denominator or ratio sum not 100% [rounding rule to confirm]. | Prevent misallocation. | P1 [VERIFY] | P0 | Given denominator 0; When run; Then block and log. | BR-GL-014 |
| BR-GL-016 | rFin MUST support branch accounting and intercompany elimination. | Group visibility. | P1 [VERIFY] | P1 | Given matched intercompany debit/credit 100m; When elimination run; Then source entries remain and elimination is separate. | Dimensions |
| BR-GL-017 | rFin MUST block unmatched intercompany elimination. | Avoid false consolidation. | P1 [VERIFY] | P0 | Given debit 100m no matching credit; When elimination post; Then block. | BR-GL-016 |
| BR-GL-018 | rFin MUST use reversal or linked correction, never delete posted journal. | Preserve audit trail. | P1 BR-LG-023/024 | P0 | Given posted journal J1; When user chooses delete; Then denied and reversal/correction option shown. | Journal |
| BR-GL-019 | rFin MUST preserve original journal and full correction/reversal chain. | External audit evidence. | P1 BR-LG-022/023 | P0 | Given reversal of J1; When report queried; Then original, reversal and link ID are visible. | BR-GL-018 |
| BR-GL-020 | rFin MUST block posting in a locked period. | Period control. | P1 BR-LG-024 | P0 | Given closed January; When 2028-01-31 posting submitted; Then block with locked-period reason. | Period close |
| BR-GL-021 | rFin MUST require approved reopen for locked-period change. | Controlled amendment. | P1 BR-LG-024 | P0 | Given locked period; When reopen requested; Then user cannot reopen own period and audit reason/approval is required. | BR-GL-020 |
| BR-GL-022 | rFin MUST retain close snapshots and reopen changes. | Auditable year/month end. | P1 BR-LG-022/024 | P0 | Given January close and reopened correction; When auditor opens; Then original snapshot and amended snapshot are both available. | BR-GL-020 |
| BR-GL-023 | rFin MUST sequentially number approved voucher series without gaps masking reversal [specific gap policy VERIFY]. | Ledger numbering. | P1 BR-LG-023 [VERIFY] | P0 | Given voucher JV-001; When another user creates concurrent voucher; Then unique JV-002 is assigned and no duplicate. | Journal |
| BR-GL-024 | rFin SHOULD test boundary rounding to 1 VND and configured currency precision. | Prevent residual/reconciliation. | P1 [VERIFY] | P0 | Given 1 VND journal and 0.01 rounding difference [VERIFY precision]; When allocated; Then rule is applied consistently or transaction blocked. | Currency setup |
| BR-GL-025 | rFin MUST provide trial balance and GL by account/dimension/period/tenant. | Reporting and reconciliation. | P1 BR-LG-003/024 [VERIFY] | P0 | Given 2,000 posted lines; When report is run; Then opening, movement, closing and debit/credit totals reconcile. | GL posting |
| BR-GL-026 | rFin MUST reject cross-tenant GL line and import. | Multi-tenancy control. | P1 BR-LG-020/021 | P0 | Given user has Tenant A and import includes Tenant B ID; When import; Then rejected 100%; no partial posting. | Tenant security |
| BR-GL-027 | rFin SHOULD provide export in approved text/CSV/print formats with control totals. | Audit and migration. | P1 BR-LG-022 | P1 | Given 1,000 lines; When export; Then debit/credit totals and line count equal source and export log is retained. | Reporting |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M01-001 | Effective articles/clauses and effective date of TT99/2025 and TT133/2016 for regime selection | Official text and amendment baseline | Critical |
| VFY-M01-002 | Exact internal accounting policy document, article and clause required by TT99 for custom account/change | Circular 99 official text | Critical |
| VFY-M01-003 | Standard chart-account mapping and controlled custom-account rules | Approved chart mapping per regime/effective date | Critical |
| VFY-M01-004 | Fiscal year start/end and period structure | Legal and company policy evidence | High |
| VFY-M01-005 | Eligibility of accounting in a foreign currency and translation method/to-VND requirement | Accounting instrument and tax regulation | Critical |
| VFY-M01-006 | Approved FX source, rate timing and period-end revaluation treatment | P1 baseline and tax source | Critical |
| VFY-M01-007 | VAT/CIT effect of GL examples | Tax baseline | High |
| VFY-M01-008 | Accounting/tax treatment and tax return mapping for closing entries | P1 baseline and approved forms | High |
| VFY-M01-009 | Eligible journal numbering and gap policy | Accounting/tax baseline | Medium |
| VFY-M01-010 | Required accounting book forms and printed voucher forms | Official forms and baseline | High |
| VFY-M01-011 | Reversal timing and period-close treatment | P1 text and company policy | High |
| VFY-M01-012 | Intercompany elimination standalone vs consolidated reporting scope | CFO/accounting policy | High |
| VFY-M01-013 | Allocation residual, rounding and 100% ratio rule | Approved policy | Medium |
| VFY-M01-014 | Source-document exceptions for opening/closing/manual journals | P1 text and company policy | High |
| VFY-M01-015 | Future-dated posting allowance | Accounting/tax baseline | Medium |

