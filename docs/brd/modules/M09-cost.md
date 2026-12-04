# M09 - Cost Management

## 1. Objective, scope, out of scope

### 1.1 Objective

rFin MUST cung cap cost centres, project/service-job costing, work-in-progress (WIP),
overhead allocation, contract profitability, trading margin analysis and budget-versus-actual
reporting for trading/services companies.

### 1.2 Scope

- Cost-centre master and dimension hierarchy.
- Project/service-job master, stage and contract link.
- Direct and indirect cost capture.
- WIP valuation and release.
- Overhead allocation by approved drivers.
- Contract revenue/cost/profit and forecast-at-completion.
- Trading-company margin by item/customer/warehouse/channel.
- Budget setup, period forecast and budget-versus-actual variance.
- Cost vs GL and subledger reconciliation.

### 1.3 Out of scope

- Manufacturing BOM/routing/production order.
- Activity-based costing full engine unless later approved.
- Tax return line calculation beyond M08.
- Payroll rate/effective rule calculation beyond M07.
- Inventory valuation method beyond M05.
- Public/biometric/CRM functions.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve costing policy, budget and risk thresholds | Cannot approve own project cost or margin |
| Chief accountant | Approve overhead/WIP/contract close and GL reconciliation | Cannot approve own allocation |
| Cost accountant | Maintain cost centre/project, capture cost and run allocation | Cannot approve own allocation journal |
| Project/service manager | Maintain project stage, effort and forecast | Cannot change approved cost pool or accounting mapping |
| Sales manager | Maintain commercial budget and contract value | Cannot alter actual cost or project close |
| Junior data entry | Enter draft actuals and coding | Cannot approve cost allocation or WIP |
| Client director | Approve contract, budget and material adjustment | Cannot alter posted cost evidence |
| Auditor | Read-only cost, WIP and budget evidence | Cannot edit or post |
| System admin | Platform, role and interface infrastructure | Cannot approve cost allocation |

### 2.1 Segregation of duties

| Action | Maker | Checker/approver | Hard block |
|---|---|---|---|
| Cost-centre/project master | Cost accountant | Chief accountant/project owner | Creator cannot approve own master |
| Direct cost capture | Accountant/project manager | Cost accountant | Invalid project/closed period blocked |
| Overhead allocation | Cost accountant | Chief accountant | Maker cannot approve own journal |
| WIP close/release | Project accountant | Chief accountant/director | Missing completion evidence blocked |
| Contract forecast | Project manager | Chief accountant/client director | Maker cannot approve own profit forecast |
| Trading margin | Accountant/sales | Chief accountant | Cost/VAT/tax basis mismatched blocks final |
| Budget upload | Budget owner | CFO/chief accountant | Same approver/maker conflict blocked |

## 3. Process flow

### 3.1 Project/service-job costing

```mermaid
flowchart TD
  A[Contract/project/service job] --> B[Create work breakdown and cost budget]
  B --> C[Capture purchase/payroll/inventory/FA/GL actual cost]
  C --> D{Cost coding and period valid?}
  D -->|No| X[Exception queue]
  D -->|Yes| E[Calculate direct cost]
  E --> F[Allocate approved overhead]
  F --> G[Update project WIP or completed cost]
  G --> H{Project complete?}
  H -->|No| I[WIP and forecast report]
  H -->|Yes| J[Release WIP and calculate contract result]
  I --> K[Chief accountant review]
  J --> K
```

### 3.2 Overhead allocation

```mermaid
flowchart TD
  A[Period overhead pool] --> B[Approved allocation basis]
  B --> C{Basis and denominator valid?}
  C -->|No| X[Block/exception]
  C -->|Yes| D[Calculate line allocation]
  D --> E[Residual and rounding check]
  E --> F{Residual accepted?}
  F -->|No| X
  F -->|Yes| G[Maker-checker approval]
  G --> H[Post allocation journal and cost ledger]
```

### 3.3 Contract profitability

```mermaid
sequenceDiagram
  actor ProjectMgr
  actor CostAcct
  actor CPA as Chief accountant
  participant rFin
  participant GL

  ProjectMgr->>rFin: Contract value, stage and forecast
  CostAcct->>rFin: Direct cost, overhead and WIP
  rFin->>rFin: Revenue/cost/profit and variance
  rFin-->>CPA: Contract margin review
  CPA->>rFin: Approve close/forecast
  rFin->>GL: Reconcile accounting result and management cost
```

### 3.4 Trading margin and budget

```mermaid
flowchart LR
  A[Budget version] --> D[Budget actual map]
  B[Sales/AR] --> C[Revenue net of tax/discount]
  E[Inventory/AP/FA/payroll] --> F[Allocated COGS/cost]
  C --> G[Margin analysis]
  F --> G
  D --> H[Budget versus actual variance]
  G --> I[Period close/report]
  H --> I
```

### 3.5 Exception and reversal

```mermaid
flowchart LR
  P[Posted cost allocation/WIP] --> E{Error or period closed?}
  E -->|Open correction| C[Linked correction/reversal]
  E -->|Closed| R[Approved reopen]
  R --> C
  C --> A[Independent approval]
  A --> Z[Preserve original and chain]
```

## 4. Master data and field list

### 4.1 Cost centre

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | Owning company | Yes | Active tenant scope | P0 |
| Cost-centre code/name | Cost reporting identity | Yes | Unique/effective hierarchy | P1 [VERIFY] |
| Parent/level | Hierarchy | Conditional | No cycle/overlap | P1 [VERIFY] |
| Branch/dimension | Legal/management unit | Conditional | Valid M01 dimension | M01 |
| Responsible manager | Cost owner | Yes | Active role | P2 RACI |
| Effective period | Start/end | Yes | No overlap | P1 BR-LG-024 [VERIFY] |
| Budget owner | Budget accountability | Conditional | Approved role | P2 |

### 4.2 Project/service job

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Project/job code/name | Traceable service or contract | Yes | Unique tenant/effective | P1 [VERIFY] |
| Customer/contract | Commercial relationship | Conditional | Valid AR contract | M04 |
| Start/end | Lifecycle | Yes | End >= start unless open-ended [VERIFY] | P1 [VERIFY] |
| Stage/status | Quotation/WIP/completed/closed | Yes | Controlled transitions | P1 [VERIFY] |
| Contract value/currency | Approved contract | Conditional | FX source if foreign [VERIFY] | M01/M04 |
| Budget cost/revenue | Approved baseline | Conditional | Budget version | P2 |
| Completion evidence | Service/delivery/milestone evidence | Conditional | Required to release WIP | P1 [VERIFY] |
| Responsible manager | Cost/forecast owner | Yes | Active role | P2 |

### 4.3 Overhead and allocation

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Allocation pool | Overhead cost category | Yes | GL mapping/effective | P1 [VERIFY] |
| Basis | Direct labour/hours/revenue/cost/quantity [VERIFY] | Yes | Approved denominator and period | P1 [VERIFY] |
| Target | Cost centre/project/job | Yes | Active/effective | P1 [VERIFY] |
| Weight/source snapshot | Allocation data | Yes | Traceable and approved | P1 [VERIFY] |
| Residual rule | Last/blocked/prorata/approved account [VERIFY] | Yes | 1 VND residual handling | M01/M09 |
| Effective period | Start/end | Yes | No overlap | P1 BR-LG-024 |

### 4.4 WIP and contract profitability

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| WIP opening/current | Cost accumulated | Yes | Tie to GL/project ledger | P1 [VERIFY] |
| Completed cost/revenue | Project close amount | Conditional | Source evidence | P1 [VERIFY] |
| Forecast at completion | Remaining cost/revenue | Conditional | Version/approval | P2 |
| Margin and margin % | Contract profit and ratio | Yes | Revenue and cost basis clear | P1 [VERIFY] |
| Accounting basis | Percentage completion/accrual/contract event [VERIFY] | Conditional | Approved accounting method | P1 [VERIFY] |

### 4.5 Trading margin

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Item/category/customer/channel | Margin dimensions | Yes | Valid M01/M05/M04 master | M01/M04/M05 |
| Net sales | Revenue net approved discounts/tax per policy | Yes | Reconcile AR/VAT | M04/M08 |
| COGS | Approved inventory/landed cost | Yes | M05 costing snapshot | M05 |
| Gross margin | Net sales less COGS | Yes | 1 VND rounding rule | M01 |
| Net margin | Gross margin less service/overhead | Conditional | Allocation/evidence | M09 |

### 4.6 Budget

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Budget version | Approved plan | Yes | Unique tenant/year/version | P2 |
| Period/account/dimension | Budget target | Yes | Valid M01 master | M01 |
| Budget amount | Plan | Yes | >=0 unless approved allowance | P2 |
| Actual source | GL/subledger/cost ledger | Yes | Period and account mapping | M01 |
| Variance | Actual minus budget | Yes | Favorable/unfavorable label [policy] | P2 |

## 5. Business rules, calculations and worked numeric examples

### 5.1 Core rules

1. rFin MUST record direct cost to one project/job/cost centre or approved shared pool.
2. rFin MUST not allocate overhead before approved pool/basis/source snapshot.
3. rFin MUST keep WIP, completed cost and COGS/expense views separate.
4. rFin MUST calculate contract margin from a documented accounting basis [VERIFY].
5. rFin MUST reconcile trading margin to sales, COGS and GL.
6. rFin MUST support budget vs actual by period/account/dimension.
7. rFin MUST preserve allocation preview, approval and linked journal.
8. rFin MUST block allocation denominator zero or basis sum mismatch.
9. rFin MUST handle residual 1 VND under approved rounding policy.
10. rFin MUST separate management allocation from statutory financial statement posting [unless approved].

### 5.2 Overhead allocation example

Overhead pool = 120,000,000 VND.
Approved basis = direct labour hours:

- Project A: 600 hours.
- Project B: 300 hours.
- Project C: 100 hours.
- Total: 1,000 hours.

Allocations:

- A = 120m x 600/1000 = 72m.
- B = 120m x 300/1000 = 36m.
- C = 120m x 100/1000 = 12m.
- Total = 120m.

If rounding creates 1 VND residual, apply approved residual rule or block [VERIFY].

### 5.3 Project WIP example

Project P100 contract value 300m.
Direct cost to date 180m.
Approved overhead 20m.
WIP/cost accumulated 200m.
Invoice/AR maybe 120m [accounting and invoice timing separate].

rFin behavior:

- WIP opening/current 200m pending approved completion/recognition.
- Service revenue recognition follows approved accounting basis [M04/M08].
- Completion WIP release is not based solely on invoice.
- Final profit = approved contract revenue - total approved cost [verify VAT excluded].

### 5.4 Contract profitability example

Contract revenue 300m.
Direct cost 180m.
Overhead 30m.
Forecast remaining cost 40m.

- Cost at completion = 180m + 30m + 40m = 250m.
- Forecast profit = 300m - 250m = 50m.
- Forecast margin = 50m / 300m = 16.67%.

Rounding, revenue recognition and unbillable cost treatment [VERIFY].

### 5.5 Trading margin example

Sales net revenue 1,000,000,000 VND.
Inventory COGS 700,000,000 VND.
Direct freight/discount [approved] 50,000,000 VND.

- Gross margin = 1,000m - 700m - 50m = 250m.
- Gross margin % = 250m / 1,000m = 25%.

rFin MUST reconcile net sales to M04 and COGS to M05/GL.
VAT excluded unless the management report explicitly defines inclusive/revenue-net basis [VERIFY].

### 5.6 Budget vs actual example

Cost centre HR budget 120m.
Actual:

- Salary 70m.
- Travel 20m.
- Other 25m.
- Total actual 115m.

- Variance = 115m - 120m = -5m.
- Favorable/unfavorable classification follows approved convention [VERIFY].

Project P100 budget:

- Revenue budget 300m.
- Cost budget 250m.
- Actual revenue 280m.
- Actual cost 220m.
- Revenue variance -20m; cost variance -30m favorable; final analysis requires basis.

### 5.7 Circular 99 and 133

Costing and management allocation mappings [VERIFY].

| Event | Circular 99 | Circular 133 | Difference |
|---|---|---|---|
| WIP | [VERIFY] | [VERIFY] | [VERIFY] |
| Overhead allocation | [VERIFY] | [VERIFY] | [VERIFY] |
| Contract result | [VERIFY] | [VERIFY] | [VERIFY] |
| Trading COGS/margin | [VERIFY] | [VERIFY] | [VERIFY] |

## 6. Journal entry matrix

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Direct project cost | WIP/project cost [VERIFY] | AP/cash/payroll/inventory [VERIFY] | Approved source amount | VAT/CIT [VERIFY] | Invoice/payroll/stock/GL evidence |
| Overhead pool | Cost pool/overhead [VERIFY] | AP/payroll/GL clearing [VERIFY] | Period overhead | Management/tax [VERIFY] | Approved period cost |
| Overhead allocation | WIP/project/cost centre [VERIFY] | Overhead pool [VERIFY] | Approved driver amount | CIT effect [VERIFY] | Allocation run and approval |
| WIP close/release | COGS/expense/completed cost [VERIFY] | WIP [VERIFY] | Approved completed cost | Revenue/tax timing [VERIFY] | Completion evidence/approval |
| Contract revenue recognition | Contract asset/AR [VERIFY] | Contract revenue [VERIFY] | Approved accounting basis | VAT/tax separate [VERIFY] | Contract/completion/invoice |
| Budget journal | Budget control accounts [management only] [VERIFY] | Budget control [VERIFY] | Approved budget | No statutory CIT/VAT posting unless policy | Approved budget |
| Trading margin close | COGS/other cost [VERIFY] | Inventory/clearing [VERIFY] | Approved COGS | VAT/CIT separate M08 | M05/M04 reconciliation |
| Allocation reversal | Reverse linked cost/WIP accounts [VERIFY] | Reverse linked account [VERIFY] | Original/differential | Linked tax [VERIFY] | Correction/reopen approval |

## 7. Tax impact and return mapping

| Tax area | Cost behavior | Return mapping |
|---|---|---|
| CIT | Management allocations must not create unsupported tax deduction | CIT cost adjustment [VERIFY] |
| VAT | COGS/cost/revenue must reconcile to invoice/VAT status | VAT schedule M08 [VERIFY] |
| Payroll cost | M07 cost allocation separate from employee PIT/insurance | M07/M08 |
| WIP/contract | Accounting/tax recognition may differ | CIT reconciliation [VERIFY] |
| Trading margin | COGS and discounts based on approved M05/M04 | CIT/VAT [VERIFY] |
| Budget | Management-only unless statutory budget posting approved | No tax return unless mapped |

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Documents

- Cost-centre/project master.
- Direct cost allocation sheet.
- Overhead allocation run.
- WIP/completion evidence.
- Contract forecast.
- Trading margin workpaper.
- Budget and budget revision.
- Reversal/correction record.

### 8.2 Ledgers and reports

- Project/job cost ledger.
- Cost-centre ledger.
- WIP opening/movement/closing.
- Overhead pool and allocation.
- Contract profitability and forecast.
- Trading margin by item/customer/warehouse.
- Budget vs actual by account/dimension.
- Cost-to-GL reconciliation.
- Period allocation and residual report.

Official printed forms [VERIFY].

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| M01 GL | Import/export | GL actual, dimensions and control totals |
| M03 AP | Import | Direct supplier cost |
| M04 AR | Import | Contract revenue/invoice status |
| M05 Inventory | Import | COGS/stock issue/valuation |
| M07 Payroll | Import | Labour cost and cost allocation |
| M06 FA | Import | Asset/depreciation cost allocation |
| M08 Tax | Export | Tax adjustment only after mapping |
| Excel/CSV | Import/export | Template version, reject row and no partial posting |

### 9.1 Import/export rules

- Budget actual source uses same period/account/dimension mapping.
- Allocation preview and source snapshot are retained.
- Rejected rows remain with reason and no partial allocation.
- Export includes pool total, target total, residual and control hash.

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Tenant/cost-centre/project scope.
- Direct cost and WIP evidence.
- Overhead pool/basis/denominator.
- Residual and 1 VND rounding.
- Contract profitability approval.
- Trading margin GL tie-out.
- Budget version/actual lock.
- Period lock/reopen.

### 10.2 Audit trail

Retain tenant, period, project/cost centre, user/role, timestamp, before/after cost,
source documents, allocation basis/weights, forecast version, budget version,
approval, linked journal and correction/reversal chain.

### 10.3 Period lock

- No WIP/allocation/budget actual posting in locked period.
- Reopen requires approved reason and separate snapshot.
- Cost recalculation preserves original and amended versions.
- Budget changes after lock remain versioned and unposted unless approved.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-COST-001 | rFin MUST isolate cost data per tenant. | Prevent cross-client leakage. | P0/P1 BR-LG-020/021 | P0 | Given Tenant A; When Tenant B project queried; Then denied and logged. | M12 |
| BR-COST-002 | rFin MUST support cost-centre hierarchy and effective period. | Cost coding and reporting. | P1 [VERIFY] | P0 | Given overlapping effective periods; When save; Then reject. | M01 |
| BR-COST-003 | rFin MUST support project/service-job master and contract link. | Job profitability. | P1 [VERIFY] | P0 | Given project P100; When contract C1 linked; Then one contract ID and project chain visible. | M04 |
| BR-COST-004 | rFin MUST capture direct cost from AP/payroll/inventory/FA/GL. | Complete job cost. | P1 [VERIFY] | P0 | Given 180m AP, 20m payroll and 10m inventory; When job report; Then direct cost 210m reconciles sources. | M01/M03/M05/M07 |
| BR-COST-005 | rFin MUST require valid cost dimension on direct cost. | Prevent unallocated cost. | P1 [VERIFY] | P0 | Given missing project/cost centre; When post; Then block or approved shared pool. | BR-COST-002 |
| BR-COST-006 | rFin MUST support overhead pool and approved basis. | Accurate allocation. | P1 [VERIFY] | P0 | Given 120m pool and 600/300/100 hours; When run; Then 72m/36m/12m. | Overhead master |
| BR-COST-007 | rFin MUST block zero denominator or basis mismatch. | Avoid false allocation. | P1 [VERIFY] | P0 | Given 0 total hours; When run; Then block. | BR-COST-006 |
| BR-COST-008 | rFin MUST preserve allocation residual and approval. | 1 VND residual control. | M01/P1 [VERIFY] | P0 | Given 1 VND residual; When run; Then approved residual or block. | BR-COST-006 |
| BR-COST-009 | rFin MUST support WIP opening/movement/closing. | Project accounting. | P1 [VERIFY] | P0 | Given opening 50m and direct cost 150m; When no completion; Then WIP 200m. | Project master |
| BR-COST-010 | rFin MUST require completion evidence before WIP release. | Avoid premature COGS/revenue. | P1 [VERIFY] | P0 | Given no completion evidence; When close; Then block WIP release. | BR-COST-009 |
| BR-COST-011 | rFin MUST calculate contract profitability. | Management decision. | P1 [VERIFY] | P0 | Given contract 300m, cost completion 250m; When forecast; Then profit 50m/margin 16.67%. | Project/WIP |
| BR-COST-012 | rFin MUST allow forecast-at-completion version and approval. | Estimate audit trail. | P2/P1 [VERIFY] | P0 | Given forecast changed 10m; When unapproved; Then draft only. | BR-COST-011 |
| BR-COST-013 | rFin MUST reconcile trading margin to AR/inventory/GL. | Financial accuracy. | P1 [VERIFY] | P0 | Given net sales 1bn and COGS 700m/freight 50m; When margin; Then 250m and reconcile. | M04/M05/M01 |
| BR-COST-014 | rFin MUST provide budget vs actual by period/account/dimension. | Variance control. | P2/P1 [VERIFY] | P0 | Given budget 120m and actual 115m; When report; Then variance -5m and convention visible. | M01/Budget |
| BR-COST-015 | rFin MUST support budget revision version. | Preserve plan history. | P2/P1 [VERIFY] | P1 | Given version V1 and revision V2; When report; Then both and effective date visible. | BR-COST-014 |
| BR-COST-016 | rFin MUST not let management allocation alter tax return without mapping. | Tax compliance. | P1 BR-LG-010/M08 | P0 | Given overhead allocation only; When CIT return; Then no tax line unless approved M08 mapping. | M08 |
| BR-COST-017 | rFin MUST reconcile project/WIP cost to GL. | Financial control. | P1 [VERIFY] | P0 | Given project ledger 200m and GL 190m; When close; Then 10m difference exception. | M01 |
| BR-COST-018 | rFin MUST not delete posted cost/WIP/allocation. | Audit trail. | P1 BR-LG-023/024 | P0 | Given posted allocation; When delete; Then deny and reversal offered. | M01 |
| BR-COST-019 | rFin MUST block posting in locked period. | Period control. | P1 BR-LG-024 | P0 | Given period closed; When allocation posts; Then reject. | M01 |
| BR-COST-020 | rFin MUST require reopen approval for closed-period cost correction. | Controlled amendment. | P1 BR-LG-024 | P0 | Given closed period; When correction requested; Then approver != maker and reason required. | BR-COST-019 |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M09-001 | Cost centre/project cost mapping and account/period rules | Accounting baseline and company policy | Critical |
| VFY-M09-002 | WIP recognition/release and completion criteria | Accounting/tax instruments | Critical |
| VFY-M09-003 | Overhead allocation bases and residual/rounding policy | CFO/Chief accountant policy | High |
| VFY-M09-004 | Contract profitability/completion basis | Accounting/contract/tax baseline | Critical |
| VFY-M09-005 | Trading margin revenue/net-cost definitions | Management policy and VAT/GL baseline | High |
| VFY-M09-006 | Budget ownership, revision and approval threshold | CFO/company policy | High |
| VFY-M09-007 | Cost-to-GL and tax mapping | P1 GL/TAX baseline | Critical |
| VFY-M09-008 | Official cost/voucher/report forms | P1 official forms baseline | Medium |

