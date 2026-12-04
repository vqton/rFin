# M06 - Fixed Assets

## 1. Objective, scope, out of scope

### 1.1 Objective

rFin MUST quan ly acquisition, construction in progress, capitalisation, fixed asset useful
life, accounting-versus-tax depreciation, methods, upgrades, revaluation, disposal, leased
assets, investment property, biological assets where applicable, tools and prepaid expense
allocation va asset count.

### 1.2 Scope

- Asset master/card and asset category.
- Purchase/build/acquisition, CIP, transfer-to-asset and capitalisation.
- Capitalisation criteria and project source evidence [threshold/article [VERIFY]].
- Accounting useful life and tax useful-life/depreciable limits.
- Depreciation methods and effective-date policy.
- Accounting-versus-tax depreciation reconciliation and temporary/permanent differences.
- Upgrade, component, impairment/revaluation [if applicable] and change in useful life/residual.
- Disposal, sale, scrap, loss/theft and gain/loss.
- Finance/operated leased assets and right-of-use [if applicable, [VERIFY]].
- Investment property and biological assets where tenant profile requires [VERIFY].
- Tools, equipment-in-use and prepaid expense allocation.
- Physical count, custodian and location reconciliation.
- Asset-to-GL, tax and M05/M03/M08/M10 interfaces.

### 1.3 Out of scope

- Valuation, custody insurance or physical security operations.
- Revaluation model value market appraisal [no approved standard supplied].
- Manufacturing CIP project cost detail beyond cost pool bridge.
- Banking, insurance, securities and biological assets outside stated applicability.
- Biological valuation [accounting/tax [VERIFY]] unless tenant and legal baseline confirm.
- Hard-coded depreciation circular, life or limit. Governing depreciation circular:
  [VERIFY - attach official text and state number/article/clause/effective date].

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve asset policy and high-value residual risk | Cannot approve own acquisition/disposal |
| Chief accountant | Approve CIP, capitalisation, useful life, revaluation, disposal and close | Cannot approve own asset creation |
| Fixed asset accountant | Maintain card, run depreciation, reconcile GL/tax | Cannot approve own disposal/NRV/revaluation |
| Project accountant | Prepare CIP cost pool and capitalisation evidence | Cannot capitalise without chief accountant approval |
| Purchaser/warehouse | Receive asset and evidence | Cannot change useful life/cost |
| Custodian | Confirm custody/location/count | Cannot alter asset register |
| Client director | Approve acquisition/disposal/upgrade | Cannot delete posted asset evidence |
| Auditor | Read-only asset register/depreciation/reconciliation | Cannot edit or post |
| Tax officer consumer | Receive approved fixed asset/tax package | No direct edit |
| System admin | Technical master/integration/roles | Cannot approve accounting/tax |

### 2.1 Segregation of duties

| Action | Maker | Independent checker | Hard block |
|---|---|---|---|
| Asset acquisition/card | Accountant/procurement | Chief accountant | No approval by creator |
| CIP cost/transfer | Project accountant | Chief accountant | Unsupported CIP evidence blocked |
| Useful-life/costing change | Fixed asset accountant | Chief accountant | No retroactive silent change |
| Upgrade/component | Accountant | Chief accountant/director | No capitalisation beyond approved policy |
| Revaluation/impairment | Valuation preparer | Chief accountant/approved valuer | No unsupported value |
| Disposal/write-off | Accountant/custodian | Chief accountant/director | Custodian cannot approve own disposal |
| Lease classification | Accountant | Chief accountant/tax reviewer | Missing contract/term blocks final posting |
| Asset count | Custodian/count team | Independent accountant | Counter cannot approve material variance |

## 3. Process flow

### 3.1 Acquisition and capitalisation

```mermaid
flowchart TD
  A[Approved purchase/received asset] --> B[Create asset/CIP record]
  B --> C{Capitalisation criteria met?}
  C -->|No| D[Expense/prepaid/tools schedule]
  C -->|Yes| E[CIP accumulate approved cost]
  E --> F{Ready for use evidence?}
  F -->|No| G[Remain CIP]
  F -->|Yes| H[Chief accountant approval]
  H --> I[Capitalise asset and component]
  I --> J[Create depreciation schedule]
  J --> K[Post acquisition/capitalisation to GL]
```

### 3.2 Depreciation and tax reconciliation

```mermaid
sequenceDiagram
  actor Accountant
  actor CPA as Chief accountant
  participant rFin
  participant Tax as Tax bridge
  participant GL

  Accountant->>rFin: Run monthly depreciation
  rFin->>rFin: Calculate accounting depreciation
  rFin->>Tax: Calculate tax depreciation by approved policy
  rFin->>rFin: Compare accounting/tax bases
  alt Temporary/permanent difference
    rFin-->>CPA: Reconciliation for approval
  else No difference
    rFin-->>CPA: Normal schedule
  end
  CPA->>rFin: Approve period
  rFin->>GL: Post depreciation and accumulated depreciation
```

### 3.3 Upgrade, revaluation and disposal

```mermaid
flowchart LR
  A[Posted asset] --> B{Event type?}
  B -->|Upgrade| C[Approved incremental cost/component]
  B -->|Useful-life/residual change| D[Prospective recalculation]
  B -->|Revaluation/impairment| E[Approved valuation and GL/tax bridge]
  B -->|Disposal| F[Sell/scrap/theft/return]
  C --> G[Maker-checker approval]
  D --> G
  E --> G
  F --> G
  G --> H{Period open?}
  H -->|No| I[Approved reopen]
  H -->|Yes| J[Post and preserve original card]
  I --> J
```

### 3.4 Leasing, investment property and biological assets

```mermaid
flowchart TD
  A[Contract/acquisition] --> B{Asset class?}
  B -->|Leased asset| C[Contract term/payment/ownership assessment]
  B -->|Investment property| D[Approved held-for-rent/appreciation policy]
  B -->|Biological asset| E{Tenant profile and legal baseline applicable?}
  B -->|Ordinary fixed asset| F[Normal capitalisation]
  C --> G[Classification and asset/liability schedule]
  D --> G
  E -->|No| X[Out of scope/explicit non-approval]
  E -->|Yes| G
  F --> G
  G --> H[Chief accountant approval]
```

### 3.5 Asset count

```mermaid
sequenceDiagram
  actor Counter
  actor Custodian
  actor Accountant
  actor CPA as Chief accountant
  participant rFin

  Counter->>rFin: Record physical serial/location/status
  Custodian->>rFin: Confirm custody
  rFin->>rFin: Compare register and count
  rFin-->>Accountant: Missing/excess/damage/duplicate list
  Accountant->>rFin: Investigation and linked adjustment
  CPA->>rFin: Approve variance/disposal
  rFin->>rFin: Update register and immutable audit trail
```

## 4. Master data and field list

### 4.1 Asset master

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | Owning company | Yes | Active tenant; user scope | P0 |
| Asset code/card | Unique asset identifier | Yes | Immutable after posting | P1 [VERIFY] |
| Asset name/category | Description/class | Yes | Controlled category/effective mapping | P1 BR-LG-016 [VERIFY] |
| Serial/identification | Physical identifier | Conditional | Unique; no duplicate active | P1 [VERIFY] |
| Custodian/location | Person and place | Yes | Valid master/effective | P1 [VERIFY] |
| Acquisition date | First economic cost event | Yes | Open/permitted period [VERIFY] | P1 BR-LG-024 |
| Available-for-use date | Depreciation commencement date | Conditional | >= acquisition/capitalisation date [VERIFY] | P1 BR-LG-016 [VERIFY] |
| Original cost | Approved total acquisition/CIP cost | Yes | >=0; source tie-out | P1 BR-LG-016 [VERIFY] |
| Residual value | Estimated value at end | Conditional | <= original cost [policy] | P1 [VERIFY] |
| Accounting useful life | Accounting estimate | Conditional | Date-effective and positive | P1 BR-LG-016 [VERIFY] |
| Tax useful-life limit | Approved tax life/depreciable limit | Conditional | No hard-code; [VERIFY] | Governing depreciation circular [VERIFY] |
| Accounting method | Straight-line/etc. [VERIFY] | Yes | Effective package | P1 [VERIFY] |
| Tax method/rate | Approved tax method/rate | Conditional | Date-effective | Governing depreciation circular [VERIFY] |
| GL accounts | Cost, accumulated depreciation, expense/disposal | Yes | Regime/effective mapping | P1 BR-LG-001/002 [VERIFY] |
| VAT/tax status | VAT and CIT bridge | Conditional | Effective tax package | P1 BR-LG-009/010 [VERIFY] |
| Lease/investment/biological class | Special classification | Conditional | Contract/profile/approved text | P1 [VERIFY] |

### 4.2 CIP and construction

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| CIP project/code | Project/work package | Yes | Unique tenant/project | P1 [VERIFY] |
| Cost pool | Direct/indirect/borrowing/labor component [VERIFY] | Yes | Approved basis and evidence | P1 [VERIFY] |
| Cost date | Posting date | Yes | Open period | P1 BR-LG-024 |
| Completion/ready-for-use | Completion evidence | Conditional | Approved checklist | P1 BR-LG-016 [VERIFY] |
| Capitalisation amount | CIP to asset | Yes | <= total eligible CIP by verified criteria | P1 [VERIFY] |
| Residual CIP | Not capitalised/held work | Conditional | Cannot silently expense | P1 [VERIFY] |

### 4.3 Asset change and disposal

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Change type | Upgrade/revaluation/life/residual/disposal | Yes | Controlled list | P1 [VERIFY] |
| Effective date | Change date | Yes | Open period/date-effective | P1 BR-LG-024 |
| Incremental cost | Upgrade/component cost | Conditional | Source and approval | P1 [VERIFY] |
| Revaluation value | Approved valuation | Conditional | Valuer/evidence/standard [VERIFY] | P1 [VERIFY] |
| Disposal proceeds | Sale/transfer value | Conditional | >=0 and source evidence | P1 [VERIFY] |
| Net book value | Asset cost minus accumulated depreciation | Yes for disposal | Reconcile at event date | P1 [VERIFY] |
| Gain/loss | Disposal proceeds minus net book value | Yes | Accounting/tax bridge [VERIFY] | P1 BR-LG-010 [VERIFY] |

### 4.4 Tools/prepaid and leased assets

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tool/prepaid category | Tool inventory or prepaid allocation | Yes | Separate from fixed asset if criteria not met | P1 [VERIFY] |
| Allocation start/end | Allocation period | Conditional | End >= start | P1 [VERIFY] |
| Method and amount | Monthly/days/project basis | Yes | Date-effective approved | P1 [VERIFY] |
| Lease contract | Counterparty and terms | Conditional | Contract/effective dates | P1 [VERIFY] |
| Lease classification | Finance/operating/right-of-use [VERIFY] | Conditional | Approved text | P1 [VERIFY] |

## 5. Business rules, calculations and worked numeric examples

### 5.1 Core rules

1. rFin MUST separate accounting useful life/depreciation and tax life/depreciation.
2. rFin MUST use the governing depreciation circular and article/clause if supplied.
3. Until supplied, [VERIFY] applies to tax useful-life limits and rates; no life/rate is assumed.
4. rFin MUST capitalise only by approved criteria/evidence; otherwise expense/prepay/tool.
5. rFin MUST set depreciation start/end by approved available-for-use policy [VERIFY].
6. rFin MUST preserve original, revised and reopened accounting/tax schedules.
7. rFin MUST run upgrades/components without changing unaffected carrying cost silently.
8. rFin MUST calculate disposal gain/loss from net book value and proceeds.
9. rFin MUST classify lease/investment/biological assets only from verified text/profile.
10. rFin MUST reconcile FA register, accumulated depreciation and GL monthly.

### 5.2 Acquisition example

Machine cost:

- Supplier/ex-factory 300,000,000 VND.
- Delivery/installation/commissioning [approved] 20,000,000 VND.
- VAT [separate [VERIFY]] 32,000,000 VND illustrative.
- Total capitalised cost if qualifying = 320,000,000 VND [VAT excluded or included per verified rule].

Accounting:

- Debit/credit exact accounts [VERIFY].
- Tax: VAT and acquisition cost treatment separate [VERIFY].
- Management: approved project, location, custodian and service life.

### 5.3 Straight-line depreciation example

Asset original cost 320,000,000 VND.
Residual value 20,000,000 VND.
Accounting useful life 4 years = 48 months [if policy confirms].

- Depreciable amount = 320m - 20m = 300m.
- Annual depreciation = 300m / 4 = 75m VND.
- Monthly depreciation = 75m / 12 = 6,250,000 VND [illustrative].

rFin MUST not derive tax life/rate from this accounting example.
Period prorating, available-for-use date and rounding are [VERIFY].

### 5.4 Accounting-versus-tax reconciliation

Asset cost 320m.
Accounting useful life 4 years -> 75m annual depreciation.
Tax useful-life limit/rate -> [VERIFY governing depreciation circular].

Example only:

- Tax-approved depreciation = 64m annual [illustrative, not legal].
- Temporary difference = 11m in year.

rFin behavior:

- Keep accounting and tax depreciation schedules separate.
- Reconcile monthly and annual.
- Mark temporary/permanent difference only from approved tax baseline.

### 5.5 Capitalisation/CIP boundary

- CIP project cost 500m.
- 480m qualifies and is ready for use.
- 20m is research/training/non-capitalisable [VERIFY].

rFin MUST:

- Capitalise 480m to asset.
- Expense/prepay/hold 20m according to approved criteria.
- Preserve source/cost pool and approval.

No threshold or proportion is invented.

### 5.6 Upgrade and useful-life change

Asset net book value 100m.
Approved upgrade 25m:

- Revised cost 145m [if 120m original plus 25m].
- Depreciation recalculation: retained asset only or component method [VERIFY].
- Remaining life and residual change apply prospectively [VERIFY].

### 5.7 Disposal example

Asset net book value 60m.
Sale proceeds 75m before VAT.

- Accounting gain = 75m - 60m = 15m [illustrative VAT/tax excluded].
- Tax gain/loss and VAT treatment [VERIFY].
- Asset, accumulated depreciation and gain/loss posting require independent approval.

### 5.8 Tools/prepaid allocation

Tools 36,000,000 VND allocated over 12 months:

- Monthly = 3,000,000 VND.
- If issue date mid-month, proration = [VERIFY].
- Boundary: month end, zero period, end before start -> block.

### 5.9 Circular 99 and 133

No mapping may be fixed until official text and account mapping are supplied.

| Event | Circular 99 | Circular 133 | Difference |
|---|---|---|---|
| Acquisition/CIP | [VERIFY] | [VERIFY] | [VERIFY] |
| Depreciation | [VERIFY] | [VERIFY] | [VERIFY] |
| Upgrade/revaluation | [VERIFY] | [VERIFY] | [VERIFY] |
| Disposal | [VERIFY] | [VERIFY] | [VERIFY] |
| Lease/investment/biological | [VERIFY] | [VERIFY] | [VERIFY] |
| Tools/prepaid | [VERIFY] | [VERIFY] | [VERIFY] |

## 6. Journal entry matrix

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Asset acquisition | Fixed asset/CIP [VERIFY] | AP/cash/bank [VERIFY] | Approved asset cost excluding or including VAT as baseline | VAT/CIT [VERIFY] | Invoice/contract/payment/acceptance |
| CIP cost | CIP [VERIFY] | AP/cash/project clearing [VERIFY] | Approved cost pool | VAT/CIT [VERIFY] | Project evidence/invoice/payment |
| Capitalisation | Fixed asset [VERIFY] | CIP [VERIFY] | 480m illustrative qualified amount | Tax basis [VERIFY] | Completion/ready-for-use evidence |
| Depreciation | Depreciation expense [VERIFY] | Accumulated depreciation [VERIFY] | Accounting monthly amount | CIT/tax schedule separate [VERIFY] | Approved depreciation schedule |
| Upgrade/component | Fixed asset/component [VERIFY] | AP/cash/CIP [VERIFY] | Approved incremental cost | VAT/CIT [VERIFY] | Invoice/acceptance/approval |
| Revaluation/impairment | Revaluation/impairment account [VERIFY] | Asset/revaluation reserve [VERIFY] | Approved valuation differential | Tax treatment [VERIFY] | Valuation report/approval |
| Disposal sale | Cash/bank/AR [VERIFY] | Asset gain/revenue [VERIFY] | Proceeds and net book bridge | VAT/CIT [VERIFY] | Sale contract/invoice/payment |
| Disposal disposal entry | Accumulated depreciation [VERIFY] and loss [if] | Asset and gain [if] [VERIFY] | Net book value | Tax gain/loss [VERIFY] | Disposal approval/transfer |
| Lease classification | ROU/lease asset [VERIFY] | Lease liability [VERIFY] | Approved contract present value [VERIFY] | Tax/accounting [VERIFY] | Lease contract/effective terms |
| Investment property | Investment property [VERIFY] | AP/cash/revaluation [VERIFY] | Approved carrying amount | Tax [VERIFY] | Contract/valuation/approval |
| Biological asset | Biological asset/measure [VERIFY] | AP/revaluation/gain [VERIFY] | Approved fair value/cost [VERIFY] | Tax [VERIFY] | Location/physical/valuation evidence |
| Tools/prepaid issue | Expense/asset [VERIFY] | Tool/prepaid [VERIFY] | Monthly allocated amount | VAT/CIT [VERIFY] | Allocation schedule |
| Asset count variance | Loss/asset/clearing [VERIFY] | Asset/other income [VERIFY] | Approved count value | Tax treatment [VERIFY] | Count sheet/approval |

## 7. Tax impact and return mapping

| Tax area | Fixed asset behavior | Return mapping |
|---|---|---|
| VAT | Track input VAT deductibility and asset source; do not reuse depreciable cost incorrectly [VERIFY] | VAT schedule [VERIFY] |
| CIT | Separate accounting and tax depreciation, gain/loss and revaluation | CIT fixed asset schedule/return [VERIFY] |
| Useful life | Accounting estimate vs approved tax life/depreciable limit | Tax depreciation schedule [VERIFY] |
| Lease | Classification and interest/principal/tax basis from contract | FCT/lease/CIT schedule [VERIFY] |
| Disposal | CIT/VAT evidence and gain/loss bridge | CIT/asset disposal schedule [VERIFY] |
| Investment/biological | Tax treatment only after applicable baseline [VERIFY] | [VERIFY form] |
| Tools/prepaid | Allocation and deductibility by effective tax rule | CIT/prepaid schedule [VERIFY] |

Governing depreciation circular:

- [VERIFY: circular number/name/articles/clauses/effective date/amendments]
- It is blocked from requirement/implementation until text is supplied.

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Vouchers/documents

- Asset acquisition voucher/card.
- CIP cost and capitalisation voucher.
- Depreciation schedule.
- Upgrade/component voucher.
- Revaluation/impairment voucher.
- Disposal voucher.
- Lease/investment/biological classification.
- Tools/prepaid allocation.
- Asset count sheet/variance.

Form names/codes [VERIFY].

### 8.2 Ledgers and reports

- Asset register/card.
- CIP project and capitalisation.
- Depreciation accounting/tax register.
- Change/history report.
- Disposal gain/loss report.
- Lease schedule.
- Investment property/biological asset report if applicable.
- Tools/prepaid amortisation report.
- Asset count variance and custodian report.
- FA-to-GL reconciliation.
- Tax reconciliation schedule.

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| M03 AP | Import | Purchase/GR/invoice/asset source |
| M01 GL | Interface | Acquisition/depreciation/disposal/GL totals |
| M10 Tax | Export | Tax depreciation, gain/loss and CIT schedules |
| M13 Migration | Import | Opening asset card, cost, accumulated depreciation, life |
| Excel/CSV | Import/export | Template version, rejected row report, no partial posting |
| Barcode/serial [later] | Import | Device/asset ID and count duplicate control |

Import/export rules:

- Opening cost and accumulated depreciation must tie.
- Date-effective life/method/rate package is mandatory.
- No silent overwrite of asset card history.
- Rejected rows retain reason and no partial GL posting.

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Tenant and asset scope.
- Capitalisation criteria and CIP evidence.
- Accounting/tax useful life/limits separate.
- Available-for-use/depreciation start.
- Independent approval for upgrade/revaluation/disposal.
- Lease/investment/biological classification.
- Tools/prepaid allocation residual.
- Asset count and custodian.
- FA-to-GL/tax reconciliation.
- Period lock/reopen.

### 10.2 Audit trail

Retain tenant, period, asset code, user/role, timestamp, before/after cost/life/method/residual,
source documents, CIP evidence, approval, accounting/tax schedules, valuation and correction chain.

Posted asset must not be deleted; use reversal/correction/disposal/impairment.

### 10.3 Period lock

- No depreciation/disposal/capitalisation in closed period except approved reopen.
- Depreciation run snapshot remains immutable after close.
- Reopen recalculates from effective date and preserves original/amended schedule.
- Tax depreciation package must be versioned.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-FA-001 | rFin MUST isolate fixed asset data per tenant. | Prevent cross-client access. | P0/P1 BR-LG-020/021 | P0 | Given Tenant A; When Tenant B asset queried; Then denied and logged. | M12 |
| BR-FA-002 | rFin MUST maintain asset cards and unique serial/asset IDs. | Traceable asset. | P1 BR-LG-023 [VERIFY] | P0 | Given duplicate active asset code; When save; Then reject. | Asset master |
| BR-FA-003 | rFin MUST support acquisition and CIP. | Distinguish ready and not-ready. | P1 BR-LG-016 [VERIFY] | P0 | Given CIP not ready; When run close; Then remains CIP. | AP/M01 |
| BR-FA-004 | rFin MUST apply approved capitalisation criteria. | Prevent early/late capitalisation. | P1 BR-LG-016 [VERIFY] | P0 | Given CIP 500m, 480m eligible and 20m noneligible [illustrative]; When approved; Then 480m asset and 20m other treatment. | BR-FA-003 |
| BR-FA-005 | rFin MUST require completion/ready-for-use evidence. | Reliable start date. | P1 [VERIFY] | P0 | Given missing acceptance evidence; When capitalise; Then block. | BR-FA-004 |
| BR-FA-006 | rFin MUST separate accounting useful life and tax life/depreciable limit. | Permanent/temporary differences. | P1 BR-LG-016 [VERIFY] | P0 | Given accounting 48 months and tax 60 months [illustrative]; When depreciation runs; Then two schedules reconcile separately. | Tax baseline |
| BR-FA-007 | rFin MUST not use depreciation rate/life until governing circular is supplied. | Legal safety. | Governing depreciation circular [VERIFY] | P0 | Given no circular package; When tax depreciation requested; Then HOLD/VERIFY and no default rate. | P1 |
| BR-FA-008 | rFin MUST support straight-line and other approved methods [VERIFY]. | Accounting flexibility. | P1 [VERIFY] | P0 | Given straight-line 300m depreciable over 48m; When monthly run; Then 6.25m and approved rounding residual. | Asset master |
| BR-FA-009 | rFin MUST prorate or block depreciation by approved start-date rule. | Period accuracy. | P1 [VERIFY] | P0 | Given mid-month start and rule missing; When run; Then block pending verified rule. | BR-FA-008 |
| BR-FA-010 | rFin MUST require approved residual value and prevent negative net book. | Carrying value control. | P1 [VERIFY] | P0 | Given residual > cost; When save; Then reject unless verified policy permits. | BR-FA-008 |
| BR-FA-011 | rFin MUST support upgrade and component changes. | Preserve cost/life. | P1 [VERIFY] | P0 | Given 25m approved upgrade; When capitalised; Then cost/life/component history updated. | Asset master |
| BR-FA-012 | rFin MUST apply useful-life/residual change prospectively unless verified text requires retroactive treatment. | Accounting consistency. | P1 [VERIFY] | P0 | Given life change 2028-02-01; When run Jan; Then Jan unchanged. | BR-FA-011 |
| BR-FA-013 | rFin SHOULD support revaluation/impairment by approved valuation model. | Date-effective measurement. | P1 [VERIFY] | P1 | Given unsupported appraisal; When submit; Then block until valuer/approval/evidence. | Valuation |
| BR-FA-014 | rFin MUST calculate disposal gain/loss from net book value and proceeds. | Accurate disposal. | P1 [VERIFY] | P0 | Given NBV 60m and proceeds 75m; When approved; Then 15m accounting gain and tax bridge [VERIFY]. | Asset/master |
| BR-FA-015 | rFin MUST retain original asset after disposal as historical card. | Audit trail. | P1 BR-LG-022/023 | P0 | Given disposed asset; When search; Then card, NBV, proceeds and gain/loss visible. | BR-FA-014 |
| BR-FA-016 | rFin MUST support lease classification and right-of-use if applicable. | Correct liability/asset. | P1 [VERIFY] | P1 | Given lease contract and missing term; When classify; Then block pending verified policy. | Contract master |
| BR-FA-017 | rFin SHOULD support investment property and biological assets only when tenant profile requires. | Scope control. | P1 [VERIFY] | P1 | Given tenant not applicable; When selected; Then feature remains disabled. | Profile |
| BR-FA-018 | rFin MUST support tools/prepaid allocation. | Expense over benefit period. | P1 [VERIFY] | P0 | Given 36m over 12m; When allocate; Then 3m per month or approved proration. | Tool/prepaid master |
| BR-FA-019 | rFin MUST block allocation end before start or zero period. | Boundary validation. | P1 [VERIFY] | P0 | Given start 2028-02-01/end 2028-01-31; When save; Then reject. | BR-FA-018 |
| BR-FA-020 | rFin MUST support asset count and variance approval. | Physical control. | P1 [VERIFY] | P0 | Given 100 register and 99 physical; When variance approved; Then 1 linked adjustment. | Custodian |
| BR-FA-021 | rFin MUST reconcile asset register and GL accumulated depreciation. | Financial control. | P1 BR-LG-022/024 [VERIFY] | P0 | Given register cost 1bn and GL 999m; When reconcile; Then 1m difference shown. | M01 |
| BR-FA-022 | rFin MUST block posting in closed period. | Period control. | P1 BR-LG-024 | P0 | Given period closed; When depreciation/disposal posts; Then reject. | M01 |
| BR-FA-023 | rFin MUST require reopen approval for backdated or amended asset posting. | Controlled correction. | P1 BR-LG-024 | P0 | Given closed period reopening; When maker is sole approver; Then deny. | BR-FA-022 |
| BR-FA-024 | rFin MUST not delete posted fixed asset/depreciation. | Audit trail. | P1 BR-LG-023/024 | P0 | Given posted asset; When delete; Then deny; reversal/disposal offered. | M01 |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M06-001 | Governing depreciation circular number/name/articles/clauses/effective date/amendments | Official depreciation circular and baseline | Critical |
| VFY-M06-002 | Accounting-versus-tax useful life, depreciable limit and method | Circular and accounting standards | Critical |
| VFY-M06-003 | Capitalisation criteria, threshold and CIP ready-for-use rules | Accounting instrument | Critical |
| VFY-M06-004 | Asset account mappings TT99/TT133 | Approved chart package | Critical |
| VFY-M06-005 | Depreciation start/end, proration and rounding | Official text and company policy | High |
| VFY-M06-006 | Residual value, revaluation and impairment rules | Accounting baseline | High |
| VFY-M06-007 | Lease classification/right-of-use and tax treatment | Accounting/tax baseline | High |
| VFY-M06-008 | Investment property and biological asset applicability | Accounting/tax baseline; tenant profile | High |
| VFY-M06-009 | Tools/prepaid scope and allocation period | Accounting/tax/company policy | High |
| VFY-M06-010 | Asset count tolerance and disposal/write-off authority | Company policy | High |
| VFY-M06-011 | VAT/CIT and gain/loss treatment on disposal/acquisition | P1 VAT/CIT baseline | Critical |
| VFY-M06-012 | Asset printed forms, card and depreciation report | Official forms and baseline | High |

