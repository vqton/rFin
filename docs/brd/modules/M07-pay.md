# M07 - Payroll

## 1. Objective, scope, out of scope

### 1.1 Objective

rFin MUST quan ly contracts, timekeeping import, gross-to-net and net-to-gross payroll,
insurance and union contributions with date-effective rates/caps, resident/non-resident PIT,
dependants, exempt income, PIT finalisation and withholding documents, accrual journals,
cost allocation, bank payment file, data minimisation and encryption.

### 1.2 Scope

- Employee and employment contract master.
- Timekeeping import and attendance-derived earnings/deductions.
- Gross-to-net calculation and net-to-gross estimation.
- Social, health, unemployment and applicable union contributions.
- Resident and non-resident PIT.
- Dependants and exempt income evidence.
- PIT annual finalisation and withholding documents.
- Payroll period close, accrual and payment.
- Cost allocation by branch/cost centre/project/employee.
- Bank payment file and payment reconciliation.
- Personal-data minimisation, masked access and encryption.

### 1.3 Out of scope

- Recruitment, talent management and performance.
- Benefit management outside approved payroll earning/deduction categories.
- Bank credit/lending and payment execution detail; M02 handles reconciliation.
- Insurance claim settlement/healthcare operations.
- Micro/household and banking/insurance/securities employment scope.
- Hard-coded PIT/insurance/union rates, caps and dependants.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve payroll policy and risk tolerance | Cannot approve own payroll |
| Chief accountant | Approve payroll, PIT/insurance reconciliation and close/reopen | Cannot edit/approve own calculated payroll under strict SoD |
| Payroll accountant | Prepare payroll, contracts, PIT and withholding documents | Cannot approve final payroll/payment |
| HR/contract owner | Maintain contracts and attendance | Cannot change tax/insurance formula or net pay |
| Timekeeping operator | Import attendance/time data | Cannot alter approved earnings or PIT profile |
| Employee | View payslip and submit dependant/exempt evidence | Cannot edit employer-side payroll master |
| Client director | Approve payroll bank release | Cannot alter tax/insurance evidence after approval |
| Auditor | Read-only payroll evidence | Cannot edit/delete |
| Tax officer consumer | Receive approved PIT/insurance package | No direct rFin edit |
| System admin | Platform and role infrastructure | Cannot approve payroll or see unmasked personal data unless emergency approved |

### 2.1 Segregation of duties

| Action | Maker | Checker/approver | Hard block |
|---|---|---|---|
| Contract/employee master | HR/payroll | Chief accountant/payroll reviewer | Unapproved rate or residency cannot post |
| Timekeeping import | Timekeeping operator | Payroll accountant | Duplicate/invalid row rejected |
| Payroll calculation | Payroll accountant | Chief accountant | Maker cannot approve own final run |
| PIT/insurance deductions | Payroll accountant | Chief accountant/tax reviewer | Rate/cap package missing blocks run |
| Bank file | Payroll accountant | Client director/chief accountant | Maker cannot approve and release own file |
| PIT finalisation | Payroll accountant | Chief accountant | No unverified dependant/exempt income |
| Payroll reopen | Accountant | Chief accountant | Own reopen blocked |

## 3. Process flow

### 3.1 Normal payroll flow

```mermaid
flowchart TD
  A[Contract and employee master] --> B[Timekeeping import]
  B --> C{Employee residency, contract, earnings and attendance valid?}
  C -->|No| X[Exception queue]
  C -->|Yes| D[Load date-effective insurance/PIT package]
  D --> E{Gross-to-net or net-to-gross mode?}
  E -->|Gross-to-net| F[Calculate employer/employee deductions]
  E -->|Net-to-gross| G[Calculate target gross with approved package]
  F --> H[Independent payroll review]
  G --> H
  H --> I{Approved?}
  I -->|No| X
  I -->|Yes| J[Post accrual and cost allocation]
  J --> K[Create withholding documents/PIT schedule]
  K --> L[Create bank payment file]
  L --> M[Reconcile M02 and close period]
```

### 3.2 Timekeeping import

```mermaid
sequenceDiagram
  actor HR
  actor Payroll
  participant Import
  participant rFin

  HR->>Import: Upload timekeeping file
  Import->>rFin: Validate employee/date/shift/leave/overtime
  rFin->>rFin: Detect duplicate key and invalid period
  alt Valid
    rFin-->>Payroll: Pending payroll inputs
  else Invalid
    rFin-->>HR: Reject row and retain reason
  end
  Payroll->>rFin: Approve and lock timekeeping snapshot
```

### 3.3 PIT finalisation

```mermaid
flowchart LR
  A[Monthly PIT withholding] --> B[Annual/monthly income aggregation]
  B --> C[Deduct approved personal/dependant/exempt evidence]
  C --> D[Apply resident/non-resident package]
  D --> E[Compare tax paid and tax payable]
  E --> F{Final difference?}
  F -->|Refund| G[Create employee refund or approved offset]
  F -->|Additional| H[Create PIT payable/withholding adjustment]
  F -->|Zero| I[Close finalisation]
  G --> J[Chief accountant approval]
  H --> J
  I --> J
  J --> K[Generate PIT withholding/finalisation documents]
```

### 3.4 Exception and reversal

```mermaid
flowchart LR
  P[Posted payroll] --> E{Error detected?}
  E -->|No| N[Normal close/payment]
  E -->|Yes| L{Period open?}
  L -->|Yes| C[Linked payroll correction/reversal]
  L -->|No| O[Approved reopen]
  O --> C
  C --> A[Independent approval]
  A --> Z[Preserve original run and correction chain]
```

## 4. Master data and field list

### 4.1 Employee master

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant/employee ID | Company and employee identity | Yes | Unique; least privilege | P0/P1 BR-LG-020 |
| Full name/identity | Personal identity | Yes | Minimised/verified/evidence | P1 BR-LG-020 [VERIFY] |
| Tax code/residence status | PIT classification | Conditional | Resident/non-resident package [VERIFY] | P1 BR-LG-011 [VERIFY] |
| Bank account | Salary payment | Conditional | Masked display; valid format [VERIFY] | P1 BR-LG-020/023 |
| Contract | Employment contract/term | Yes | Effective dates and valid type | P1 [VERIFY] |
| Base salary and allowances | Gross payroll components | Yes | Date-effective, no silent change | P1 [VERIFY] |
| Dependants | Approved dependent count | Conditional | Evidence/effective date [VERIFY] | P1 BR-LG-011 [VERIFY] |
| Exempt income/evidence | Approved exempt classification | Conditional | Evidence and effective period | P1 BR-LG-011 [VERIFY] |
| Insurance participant | Required insurance classes | Conditional | Contract/class/effective period | P1 BR-LG-012 [VERIFY] |
| Cost centre/project/branch | Allocation dimensions | Yes | Valid M01 dimension | P1 [VERIFY] |

### 4.2 Contract and timekeeping

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Contract number/type/start/end | Employment terms | Yes | End >= start; approved amendment chain | P1 [VERIFY] |
| Working regime | Full/part-time/overtime/other | Yes | Package effective and consistent | P1 [VERIFY] |
| Gross salary basis | Monthly/hourly/daily/other | Yes | >0 approved basis | P1 [VERIFY] |
| Timekeeping date/employee/shift | Attendance row | Yes | Unique tenant/employee/date/shift | P1 [VERIFY] |
| Worked hours/overtime/leave | Earnings input | Yes | Nonnegative; approved limits | P1 [VERIFY] |
| Import batch ID | Traceability | Yes | Control totals; duplicate detection | P1 BR-LG-022/023 |

### 4.3 Payroll calculation package

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Effective date package | PIT/insurance/union package | Yes | Approved, no gap/overlap | P1 BR-LG-011/012 |
| Insurance employee/employer rates | Date-effective contributions | Conditional | >=0; approved cap package | P1 BR-LG-012 [VERIFY] |
| Insurance salary base/cap | Salary basis and statutory cap | Conditional | Date-effective no hard-code | P1 BR-LG-012 [VERIFY] |
| Union contribution rate/base | Union/association package | Conditional | Approved; no unverified default | P1 [VERIFY] |
| PIT resident schedule | Tax bracket/deduction package | Conditional | Date-effective | P1 BR-LG-011 [VERIFY] |
| PIT non-resident method | Approved withholding method/rate | Conditional | Date-effective and classification | P1 BR-LG-011 [VERIFY] |
| Rounding | Payroll/PIT/insurance precision | Yes | Consistent approved VND precision | P1 [VERIFY] |
| Tax finalisation year | PIT final period | Conditional | Valid fiscal/year package | P1 BR-LG-011 [VERIFY] |

### 4.4 Bank payment file

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Bank account employee | Payee identity | Conditional | Masked and approved | P1 BR-LG-020/023 |
| Net pay amount | Final pay | Yes | >=0 | P1 [VERIFY] |
| Payment reference | Payroll run/document | Yes | Unique run/employee | P1 [VERIFY] |
| Run ID/control total | Batch evidence | Yes | Employee count and net total | P1 [VERIFY] |
| File format/checksum | Bank submission | Yes | Approved format; no public exposure | P1 BR-LG-021 |

## 5. Business rules, calculations and worked numeric examples

### 5.1 Core rules

1. rFin MUST load PIT/insurance/union rates, bases and caps as date-effective packages.
2. rFin MUST not use a rate/cap or PIT bracket not supplied in verified baseline.
3. rFin MUST distinguish resident and non-resident PIT.
4. rFin MUST retain dependant/exempt income evidence and effective period.
5. rFin MUST calculate employer and employee insurance contributions separately.
6. rFin MUST show gross, deductions, PIT, net pay and employer cost.
7. rFin MUST support gross-to-net and net-to-gross.
8. rFin MUST reconcile bank file net total to payroll register and M02.
9. rFin MUST keep withholding documents and PIT finalisation immutable after approval.
10. rFin MUST minimise personal data and encrypt stored/transmitted data per approved policy.

### 5.2 Example 15,000,000 VND gross

Illustrative resident employee, no dependants, no exempt income.
All insurance/PIT values are [VERIFY]; values below show calculation flow only.

- Gross salary: 15,000,000 VND.
- Employee insurance base = 15,000,000 VND unless lower/upper cap applies [VERIFY].
- Employee insurance contributions = 15m x approved employee rate(s) [VERIFY].
- Taxable income = 15m - approved mandatory insurance - approved personal deduction [VERIFY].
- PIT = approved resident bracket schedule [VERIFY].
- Net = 15m - insurance - PIT - approved other deductions.

| Component | Amount basis |
|---|---:|
| Gross | 15,000,000 VND |
| Employee insurance | [15m x verified employee rate/cap] VND |
| Personal deduction | [VERIFY] |
| PIT taxable income | [GROSS - insurance - deductions] VND |
| PIT | [Verified bracket result] VND |
| Net pay | [15m - insurance - PIT - other deductions] VND |

No final net or PIT amount is stated.

### 5.3 Example 40,000,000 VND gross

Illustrative resident employee with [VERIFY] approved dependant/exempt evidence.

- Gross salary: 40,000,000 VND.
- Mandatory insurance may apply subject to effective caps [VERIFY].
- Employee insurance = capped/uncapped base x approved employee rate [VERIFY].
- Taxable income = 40m - insurance - personal deduction - approved dependant/exempt deductions [VERIFY].
- PIT = progressive schedule [VERIFY].
- Net = gross - insurance - PIT - other approved deductions.

Boundary:

- If gross exceeds insurance salary cap, insurance base = approved cap [VERIFY].
- PIT taxable income cannot reduce below 0; negative taxable income is 0 [VERIFY final rule].
- Rounding = approved VND precision [VERIFY].

### 5.4 Example 120,000,000 VND gross

Illustrative resident employee with high-income profile.

- Gross salary: 120,000,000 VND.
- Insurance base is capped by [VERIFY] date-effective cap.
- Employee insurance = approved capped base x approved employee rate(s) [VERIFY].
- PIT taxable income = 120m - insurance - approved personal/dependant/exempt deductions [VERIFY].
- PIT = progressive brackets [VERIFY].
- Net = gross - insurance - PIT - other deductions.

No bracket or tax amount is inferred.

### 5.5 Net-to-gross example

Target net: 20,000,000 VND.

Given only:

- Target net = gross - employee insurance - PIT - other deductions.

The system MUST solve gross iteratively using the loaded insurance/PIT package.

Worked boundary:

- Starting gross = 20m.
- Test package calculation.
- Adjust gross until net >= target and approved rounding [VERIFY].
- If exact target cannot be achieved due to rounding, create residual of [VERIFY] and require approval.

### 5.6 Resident vs non-resident

Resident:

- Apply progressive PIT and approved deductions [VERIFY].
- Apply dependant/exempt evidence [VERIFY].

Non-resident:

- Classification and withholding method/rate [VERIFY].
- Do not apply resident deductions without verified eligibility [VERIFY].
- Generate separate withholding record/document [VERIFY].

### 5.7 Exempt income and dependant

The system MUST store evidence, type and period:

- Exempt income code [VERIFY].
- Exemption amount/rule [VERIFY].
- Dependant ID/minimised personal data [VERIFY].
- Effective start/end and documentation status.

No amount or eligibility is assumed.

### 5.8 PIT finalisation

At finalisation:

- Aggregate all monthly resident/non-resident taxable income.
- Compare withheld PIT to final PIT.
- Apply refund/additional withholding only under approved method [VERIFY].
- Create employee and company withholding documents.
- Preserve monthly and annual tie-out.

### 5.9 Circular 99 and 133

No payroll account mapping may be hard-coded until P1 text and chart mapping are supplied.

| Event | Circular 99 | Circular 133 | Difference |
|---|---|---|---|
| Salary expense/accrual | [VERIFY] | [VERIFY] | [VERIFY] |
| Employee insurance/PIT payable | [VERIFY] | [VERIFY] | [VERIFY] |
| Employer insurance expense | [VERIFY] | [VERIFY] | [VERIFY] |
| Bank salary payment | [VERIFY] | [VERIFY] | [VERIFY] |

## 6. Journal entry matrix

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Payroll accrual gross | Salary/expense/cost centre [VERIFY] | Salary payable/PIT/insurance payable [VERIFY] | Gross employer payroll | CIT allocation [VERIFY] | Approved payroll register |
| Employee insurance deduction | Salary payable/PIT/insurance bridge [VERIFY] | Employee insurance payable [VERIFY] | Approved employee rate/base/cap | CIT [VERIFY] | Payroll register/insurance schedule |
| Employer insurance expense | Insurance expense [VERIFY] | Employer insurance payable [VERIFY] | Approved employer rate/base/cap | CIT [VERIFY] | Insurance schedule |
| Union contribution | Union expense/payable [VERIFY] | Union payable [VERIFY] | Approved package | CIT [VERIFY] | Company package/payroll register |
| PIT payable/accrued | Salary payable/PIT clearing [VERIFY] | PIT payable [VERIFY] | Resident/non-resident verified PIT | Tax withholding | Payroll/PIT schedule |
| Salary bank payment | Salary payable [VERIFY] | Bank [VERIFY] | Net pay | No income tax posting [VERIFY] | Bank file and statement |
| PIT withholding document | PIT payable/clearing [VERIFY] | Bank/PIT authority payable [VERIFY] | Withheld amount | PIT remittance | PIT document/payment evidence |
| PIT final refund | PIT payable/expense/clearing [VERIFY] | Employee payable/bank [VERIFY] | Approved refund | Tax effect [VERIFY] | Finalisation and approval |
| PIT final additional | Employee/PIT clearing [VERIFY] | PIT payable [VERIFY] | Approved additional PIT | Tax effect [VERIFY] | Finalisation and approval |
| Payroll reversal | Reverse linked debit/credit [VERIFY] | Reverse linked debit/credit [VERIFY] | Original or differential | Reverse tax bridge [VERIFY] | Correction/reopen approval |

## 7. Tax impact and return mapping

| Tax area | Payroll behavior | Return mapping |
|---|---|---|
| PIT resident | Apply approved brackets/deductions/dependants/exempt income | PIT withholding/finalisation [VERIFY form/code] |
| PIT non-resident | Apply approved withholding method and documents | Withholding document/return [VERIFY] |
| Social/health/unemployment | Employer/employee contributions and cap | Insurance declarations [VERIFY] |
| Union | Apply approved union/association contribution | Schedule [VERIFY] |
| PIT finalisation | Annual/monthly aggregation and refund/additional tax | Finalisation documents [VERIFY] |
| Employer cost allocation | Cost centre/project/branch payroll allocation | Management/CIT reconciliation [VERIFY] |
| Personal data | Minimise fields and encrypt PIT/employee bank data | Data inventory/breach evidence [VERIFY] |

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Documents

- Employment contract and amendment.
- Timekeeping import and approval.
- Payroll register/payslip.
- PIT withholding documents.
- PIT finalisation statement.
- Insurance/union declarations.
- Payroll bank payment file.
- Payroll accrual/cost allocation journal.
- Correction/reversal/workpaper.

Form names/codes [VERIFY].

### 8.2 Ledgers and reports

- Employee payroll subledger.
- Gross-to-net/net-to-gross report.
- Insurance employer/employee/cap reconciliation.
- Union contribution report.
- Resident/non-resident PIT schedule.
- Dependent/exempt income report.
- PIT finalisation/refund/additional tax.
- Cost allocation report.
- Payroll bank payment reconciliation.
- Payroll-to-GL and insurance/PIT payable reconciliation.
- Personal-data access/export audit.

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| Timekeeping | Import | Duplicate employee/date/shift and control totals |
| HR/contract | Import/export | Contract, rate and effective-date snapshot |
| M01 GL | Export/interface | Salary/accrual/allocation and control totals |
| M02 Cash/bank | Export/interface | Net pay file, checksum and bank reconciliation |
| PIT/insurance authority | Export [verify channel] | Approved form/data, receipt and retry |
| Excel/CSV | Import/export | Template version, row reject, no partial payroll |

Export rules:

- Bank file includes no unnecessary personal data.
- Mask identity/bank in UI; encrypt file at rest and transport.
- Any reject row remains identifiable and no partial payroll posting.
- No public exposure by default.

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Employee/contract residency and effective date.
- Timekeeping control totals and duplicates.
- Date-effective PIT/insurance/union package.
- Gross/net balance and rounding.
- Independent payroll and bank release.
- PIT dependant/exempt evidence.
- Finalisation tie-out.
- Cost allocation reconciliation.
- Payroll personal data minimisation/encryption.
- Period lock/reopen.

### 10.2 Audit trail

Retain tenant, period, employee ID, run ID, user/role, timestamp, before/after earnings/deductions,
timekeeping source, PIT/insurance package version, dependant/exempt evidence ID,
approval/payment/bank checksum and correction/reversal chain.

Do not log unmasked tax identity/bank/medical/personal data in general logs.

### 10.3 Period lock

- No payroll posting/payment in closed period except approved reopen.
- Payroll run snapshot immutable after close.
- Reopen requires chief accountant approval and reason.
- PIT finalisation/withholding changes preserve original snapshot.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-PAY-001 | rFin MUST isolate payroll data per tenant. | Prevent cross-client PII exposure. | P1 BR-LG-020/021 | P0 | Given Tenant A; When Tenant B employee is queried; Then denied and logged. | M12 |
| BR-PAY-002 | rFin MUST support employment contracts and effective amendments. | Payroll basis. | P1 [VERIFY] | P0 | Given contract amendment effective Feb; When Jan run; Then Jan old salary, Feb new salary. | Employee master |
| BR-PAY-003 | rFin MUST import timekeeping with duplicate control. | Accurate earnings. | P1 [VERIFY] | P0 | Given employee E1/date D1/shift S1 twice; When import; Then second row duplicate rejected. | Timekeeping |
| BR-PAY-004 | rFin MUST gross-to-net with date-effective packages. | Regulatory and accounting accuracy. | P1 BR-LG-011/012 [VERIFY] | P0 | Given 15m gross; When package missing; Then payroll HOLD; no hard-coded PIT/insurance. | Effective package |
| BR-PAY-005 | rFin MUST net-to-gross solve target net via approved package. | Employee offer/payroll target. | P1 [VERIFY] | P1 | Given 20m target net; When package loaded; Then gross iteration and net residual within approved rounding. | BR-PAY-004 |
| BR-PAY-006 | rFin MUST classify resident/non-resident PIT. | PIT method differs. | P1 BR-LG-011 [VERIFY] | P0 | Given unknown residence; When run; Then block until classification and evidence are approved. | Employee master |
| BR-PAY-007 | rFin MUST apply dependant/exempt income evidence. | PIT deductions. | P1 BR-LG-011 [VERIFY] | P0 | Given dependant evidence missing; When final PIT; Then no deduction and exception. | Employee master |
| BR-PAY-008 | rFin MUST support 15m gross example without invented tax result. | Boundary test. | P1 [VERIFY] | P0 | Given 15m gross/package loaded; When run; Then gross 15m and exact PIT/insurance from package. | BR-PAY-004 |
| BR-PAY-009 | rFin MUST support 40m gross package and insurance cap. | High income boundary. | P1 BR-LG-012 [VERIFY] | P0 | Given 40m gross and cap [VERIFY]; When run; Then insurance base/cap applies exactly. | BR-PAY-004 |
| BR-PAY-010 | rFin MUST support 120m gross package and insurance cap. | High income boundary. | P1 BR-LG-011/012 [VERIFY] | P0 | Given 120m gross; When package loaded; Then PIT/insurance from verified package and gross/net tie-out. | BR-PAY-004 |
| BR-PAY-011 | rFin MUST support employer and employee insurance separately. | Accounting and cash reconciliation. | P1 BR-LG-012 [VERIFY] | P0 | Given package; When run; Then employer/employee amounts and GL/payable differ as package. | Effective package |
| BR-PAY-012 | rFin MUST support union contribution if applicable. | Regulatory/company requirement. | P1 [VERIFY] | P1 | Given approved union package; When run; Then contribution; when missing and employee eligible [VERIFY]; Then HOLD. | Contract/master |
| BR-PAY-013 | rFin MUST support PIT finalisation and withholding documents. | Year-end tax closure. | P1 BR-LG-011 [VERIFY] | P0 | Given annual income and withheld tax; When finalise; Then refund/additional/zero and documents reconcile. | Monthly payroll |
| BR-PAY-014 | rFin MUST retain PIT finalisation approval and original. | Audit trail. | P1 BR-LG-022/023 | P0 | Given finalisation amended; When view; Then original and amendment visible. | BR-PAY-013 |
| BR-PAY-015 | rFin MUST allocate payroll cost by branch/cost centre/project. | Management and GL. | P1 [VERIFY] | P0 | Given 100m payroll split 60/40; When post; Then 60m/40m dimensions and no residual. | M01 |
| BR-PAY-016 | rFin MUST post accrual and salary/PIT/insurance payables. | Accounting close. | P1 [VERIFY] | P0 | Given approved run; When close; Then payroll register and GL control totals match. | M01 |
| BR-PAY-017 | rFin MUST generate bank file with employee net totals. | Payment control. | P1 BR-LG-021/023 | P0 | Given 100 employees net 1bn; When file generated; Then count 100, total 1bn and checksum. | M02 |
| BR-PAY-018 | rFin MUST require independent payroll and bank release. | Segregation. | P1 BR-LG-018/021 | P0 | Given preparer is releaser; When submit; Then denied. | BR-PAY-017 |
| BR-PAY-019 | rFin MUST reconcile bank file to M02 statement. | Cash control. | P1 BR-LG-022/024 [VERIFY] | P0 | Given file 1bn and 500k unmatched; When reconcile; Then unmatched 500k and exception. | M02 |
| BR-PAY-020 | rFin MUST minimise employee PII and mask sensitive fields. | Data protection. | P1 BR-LG-020 | P0 | Given employee list; When ordinary user view; Then tax/identity/bank only according to role. | RBAC |
| BR-PAY-021 | rFin MUST encrypt sensitive payroll data at rest and transport. | Cybersecurity. | P1 BR-LG-021 [VERIFY] | P0 | Given sensitive payroll export; When exported; Then approved encryption and checksum. | M12 |
| BR-PAY-022 | rFin MUST not delete posted payroll. | Audit trail. | P1 BR-LG-023/024 | P0 | Given posted run; When delete; Then denied and reversal offered. | M01 |
| BR-PAY-023 | rFin MUST block posting in locked period. | Period control. | P1 BR-LG-024 | P0 | Given period closed; When payroll posts; Then reject. | M01 |
| BR-PAY-024 | rFin MUST require approved reopen for payroll correction. | Controlled amendment. | P1 BR-LG-024 | P0 | Given closed period; When reopen requested; Then approver != preparer and reason required. | BR-PAY-023 |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M07-001 | PIT resident/non-resident law, articles/clauses/effective date and brackets | PIT official text and amendments | Critical |
| VFY-M07-002 | Personal/dependant deduction and exempt income rules | PIT official text and evidence requirements | Critical |
| VFY-M07-003 | Employee/employer insurance and union rates/caps/effective date | Insurance/union official text and amendments | Critical |
| VFY-M07-004 | PIT finalisation and withholding document forms/rules | Tax/official form baseline | Critical |
| VFY-M07-005 | Gross-to-net and net-to-gross rounding precision | CFO/payroll policy | High |
| VFY-M07-006 | Resident/non-resident classification evidence | PIT/HR policy and official guidance | Critical |
| VFY-M07-007 | Cost allocation and payroll account mapping TT99/TT133 | Approved chart package | Critical |
| VFY-M07-008 | Bank file format, security and reconciliation | Bank/provider technical spec | High |
| VFY-M07-009 | Timekeeping import format and overtime/leave rules | HR/company policy and labor baseline | High |
| VFY-M07-010 | Employee PII data retention, masking and encryption | P1 BR-LG-020/021 approved text | Critical |
| VFY-M07-011 | Union applicability and employer contribution scope | Official text/company profile | High |
| VFY-M07-012 | Payroll printed payslip and finalisation forms | Official forms and company template | High |

