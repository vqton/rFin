# M13 - Migration and Cutover

## 1. Objective, scope, out of scope

### 1.1 Objective

rFin MUST provide controlled import/export, opening-balance loading, historical account
conversion, 133/99 regime switch, validation/rejection reports, parallel run, cutover,
rollback, training, UAT and sign-off.

### 1.2 Scope

- XLSX, CSV, XLS, JSON and XML import/export.
- Chart and master-data import/export.
- Opening balances for GL, AP, AR, cash/bank, inventory, fixed assets and payroll.
- Circular 200 to 99 account conversion under Article 29 [VERIFY].
- Regime switch between Circular 133 and Circular 99.
- Historical versus new-period mapping.
- Validation and rejection reports.
- Parallel run and tie-out.
- Cutover, rollback and data freeze.
- Training, UAT plan and role-based sign-off.

### 1.3 Out of scope

- Using repealed Circular 200 or Decree 123/70/13 as current law.
- Migration of banking/insurance/securities/micro/household data.
- Automatic legal interpretation of unmapped accounts.
- Destructive deletion of source files or opening-balance evidence.
- Permanent public migration portal.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve migration scope, risk and cutover | Cannot self-approve opening balance |
| Migration lead | Plan/load/validate/matrix and cutover | Cannot approve own opening balance |
| Chief accountant | Approve account mapping, opening balance and regime switch | Cannot be only maker/checker |
| Client-facing accountant | Prepare source mapping, UAT and tie-out | Cannot approve own migration |
| Junior data entry | Prepare staging rows and exceptions | Cannot post opening balance |
| Data owner | Provide source and correct rejection | Cannot modify target directly |
| Auditor | Read-only migration evidence | Cannot edit or approve |
| System admin | Technical import/backup/restore/role | Cannot approve accounting mapping |
| Trainer | Prepare training/UAT | Cannot approve production cutover |

### 2.1 Segregation of duties

| Action | Maker | Checker | Hard block |
|---|---|---|---|
| Account mapping | Migration accountant | Chief accountant | No unmapped posting |
| Opening balance | Migration owner | Chief accountant/independent reviewer | Maker cannot approve own opening |
| Regime switch | Migration accountant | Chief accountant/director | No retroactive silent mapping |
| Cutover | Migration lead/system admin | Firm owner/chief accountant | Checklist exit not complete blocks |
| Rollback | Migration/system | Firm owner/chief accountant/security | Rollback without backup/reason blocked |
| UAT/sign-off | UAT owner/trainer | Named client/chief accountant | No sign-off with critical rejection |

## 3. Process flow

### 3.1 Import and validation

```mermaid
flowchart TD
  A[Source file or database export] --> B[Upload staging with checksum]
  B --> C[Detect format and schema]
  C --> D{Supported and schema valid?}
  D -->|No| X[Reject file]
  D -->|Yes| E[Parse tenant/master/transactions]
  E --> F[Validate mandatory field, account, period, balance and duplicate]
  F --> G{No critical rejection?}
  G -->|No| H[Rejection report and corrective action]
  H --> E
  G -->|Yes| I[Preview control totals]
  I --> J[Maker-checker approval]
  J --> K[Post/import to target]
```

### 3.2 Opening balance load

```mermaid
sequenceDiagram
  actor Migration
  actor CPA as Chief accountant
  actor Auditor
  participant Source
  participant rFin

  Source-->>Migration: Trial balance, subledgers and source snapshot
  Migration->>rFin: Load staged opening records
  rFin->>rFin: Validate debit=credit and account mapping
  rFin-->>Migration: Opening tie-out exception
  Migration->>CPA: Submit balanced opening package
  CPA->>rFin: Approve independent opening
  Auditor->>rFin: Read-only evidence
  rFin->>rFin: Snapshot and activate opening period
```

### 3.3 Circular 200→99 historical conversion

```mermaid
flowchart LR
  C200[Historical Circular 200 chart/data] --> M[Verified mapping table]
  M --> V{Article 29 and mapping confirmed?}
  V -->|No| X[Block unmapped/ambiguous account]
  V -->|Yes| H[Convert historical snapshot only]
  H --> O[Create current 99 opening and historical labels]
  O --> T[Debit-credit/evidence tie-out]
  T --> A[Chief accountant approval]
```

Circular 200 is historical only. Circular 99/2025 [VERIFY] governs current mapping.
Article 29 is [VERIFY] from the supplied Circular 99 text.

### 3.4 Regime switch 133↔99

```mermaid
flowchart TD
  A[Approved fiscal year and effective date] --> B[Snapshot regime 133/99]
  B --> C[Load transition mapping package]
  C --> D{All accounts/mappings/periods valid?}
  D -->|No| X[Block switch]
  D -->|Yes| E[Parallel trial balance and tax bridge]
  E --> F{Tie-out approved?}
  F -->|No| X
  F -->|Yes| G[Activate regime and preserve history]
```

### 3.5 Parallel run and cutover

```mermaid
sequenceDiagram
  actor User
  actor Migration
  actor CPA
  participant Old as Legacy system
  participant rFin

  Migration->>rFin: Load opening/master/opening transactions
  User->>Old: Continue legacy operations
  User->>rFin: Enter same parallel transactions
  Old-->>Migration: Control totals/report
  rFin-->>Migration: Control totals/report
  Migration->>CPA: Variance/tie-out
  CPA->>rFin: Approve cutover
  rFin->>rFin: Freeze source, final import and activate
```

### 3.6 Rollback

```mermaid
flowchart TD
  A[Cutover fail criteria detected] --> B[Stop final activation]
  B --> C[Verify backup and source freeze]
  C --> D{Rollback window and approver valid?}
  D -->|No| X[Do not destructively rollback]
  D -->|Yes| E[Restore pre-cutover snapshot]
  E --> F[Reconcile user/transaction delta]
  F --> G[Resume legacy or reschedule cutover]
```

## 4. Master data and field list

### 4.1 Import batch

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | Target client | Yes | Exact tenant and user scope | P0 |
| Batch ID | Migration/import identity | Yes | Unique, checksum and version | P1 BR-LG-022/023 |
| Source format | XLSX/CSV/XLS/JSON/XML | Yes | Approved parser/schema | P1 [VERIFY] |
| Source file | Original source | Yes | Readable and retained | P1 BR-LG-022 |
| Source hash | Integrity | Yes | Recalculate | P1 BR-LG-022 |
| Entity/cutoff date | Migration boundary | Yes | Approved cutover date | P1 [VERIFY] |
| Regime/source version | 133/99/200 historical | Yes | Source classification | P1 BR-LG-001/002 |
| Row count/control total | Batch verification | Yes | Match source and rejection | P1 [VERIFY] |
| Approval | Maker/checker | Yes | SoD enforced | P2 RACI |

### 4.2 Opening balance

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant/account period | Opening scope | Yes | One period per effective regime | P1 BR-LG-024 [VERIFY] |
| Account code | Target 99/133 or mapping | Yes | Effective chart mapping | P1 BR-LG-001/002 [VERIFY] |
| Debit/credit/currency | Opening amount | Yes | Debit=credit and currency rule | P1 BR-LG-017 [VERIFY] |
| Analytic dimensions | Customer/supplier/project/etc. | Conditional | Valid dimension master | M01 |
| Source document | Trial balance/subledger | Yes | Approved source snapshot | P1 BR-LG-022/023 |
| Historical mapping | 200→99 or 133→99 | Conditional | Mapping table/approval | P1 [VERIFY] |
| Opening status | Draft/rejected/approved/posted | Yes | Controlled | P1 [VERIFY] |

### 4.3 Mapping table

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Source regime/account | Legacy/historical account | Yes | Source chart value | P1 [VERIFY] |
| Target regime/account | TT99/TT133 target | Yes | Effective target chart | P1 BR-LG-001/002 [VERIFY] |
| Mapping type | Direct/split/merged/manual | Yes | Approval and reason | P1 [VERIFY] |
| Effective period | Mapping date | Yes | No overlap | P1 [VERIFY] |
| Tax/VAT mapping | Tax impact | Conditional | Approved tax profile | M08 |
| Unmapped reason | Exception | Conditional | Chief accountant action | P1 [VERIFY] |

### 4.4 Rejection

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Batch/row | Rejected source location | Yes | Exact row/record | P1 [VERIFY] |
| Error code/category | Validation issue | Yes | Controlled list | P1 [VERIFY] |
| Message | User-readable reason | Yes | Field/rule/remedy | P1 [VERIFY] |
| Corrected value | Reconciliation change | Conditional | Audit trail | P1 BR-LG-023 |
| Disposition | Retry/reject/manual approved | Yes | Independent approval if critical | P2 RACI |

## 5. Circular 200→99 mapping and regime switch

### 5.1 Circular 200 historical conversion

This is historical conversion only:

- Circular 200/2014 and Decree 123/2020 are repealed and must not be treated as current.
- Source conversion table must come from Circular 99/2025 Article 29 or the officially
  supplied transition baseline [VERIFY].
- rFin MUST not invent account mappings or article-clause values.
- Mapping table MUST store source account, target account, effective date and approval.

Example mapping table structure:

| Source historical account | Target 99 account | Mapping type | Effective from/to | Legal source | Status |
|---|---|---|---|---|---|
| [VERIFY source code] | [VERIFY target code] | Direct/split/merge [VERIFY] | [VERIFY] | Circular 99/2025 Art.29 [VERIFY] | [VERIFY] |
| [VERIFY unmapped code] | None | Manual/hold | [VERIFY] | [VERIFY] | Block pending approval |

No actual account code is populated in this BRD.

### 5.2 Circular 99/200 tie-out

Opening balance conversion tie-out example:

- Historical debit 1,000,000,000 VND.
- Historical credit 999,990,000 VND.
- Direct conversion 1,000,000,000 and 999,990,000.
- Unresolved 10,000 VND difference.
- rFin MUST block opening post until difference is explained/mapped/approved.

Another tie-out:

- Direct mapping total debit 1,000m.
- Direct mapping total credit 1,000m.
- Split/merge map count and tax bridge reconcile zero difference.
- Historical data remains visible separate from opening balance.

### 5.3 Regime switch 133→99

Requirements:

- Switch only by approved fiscal-year/effective date.
- Preserve original 133 trial balance and transaction snapshots.
- Generate 133-to-99 mapping and accounting/tax bridge.
- Run parallel trial balance and VAT/CIT/PIT reconciliation.
- Opening 99 balances equal approved converted 133 closing balances unless verified adjustments.
- Historical posted journals remain unaltered; new mapping applies to later transactions.

Switch 99→133 follows the reverse only if legal baseline permits [VERIFY].

### 5.4 Straddle-period transaction

Example:

- Journal posted 31/12/2027 under 133.
- Opening/go-live 01/01/2028 under 99.
- Historical transaction remains 133.
- Opening balance uses 99 mapping.
- Any straddle split follows the verified transition text, not assumptions.

## 6. Validation, parallel run and cutover

### 6.1 Validation categories

1. Format/schema.
2. Tenant/client identity.
3. Mandatory field.
4. Account mapping/effective period.
5. Debit/credit balance.
6. Subledger/GL tie-out.
7. VAT/CIT/FX/inventory/FA/payroll mapping.
8. Duplicate source key.
9. Currency/rounding.
10. Period-lock and regime conflict.

### 6.2 Parallel run acceptance

| Check | Target | Acceptance |
|---|---|---|
| Trial balance | 0 debit-credit difference | Zero or approved 1-VND residual rule |
| AP/AR/subledger | 0 unexplained difference | [threshold VERIFY] |
| Inventory/FA/payroll | 0 unexplained difference | Approved data-owner sign-off |
| VAT/CIT/PIT | 0 unexplained tax period difference | Chief accountant sign-off |
| Document count/hash | 100% source retained | Reconciliation report |
| New system transaction count | 100% of parallel sample | Exception count = 0 |

### 6.3 Cutover

Cutover steps:

1. Freeze source and obtain snapshot.
2. Run final delta import.
3. Approve opening/masters/subledgers.
4. Run parallel control totals.
5. Activate users/roles.
6. Lock legacy write access.
7. Start rFin-only posting.
8. Monitor 1st close/tax period.

No cutover before all P0/P1 critical blockers and UAT sign-off.

### 6.4 Rollback

Rollback criteria:

- Opening debit/credit fails.
- Unmapped critical account.
- Subledger/GL difference beyond tolerance.
- Audit/hash/backup/restore failure.
- Wrong regime effective date.
- Critical UAT defect or period cannot close.

Rollback preserves source snapshot and any approved delta.
Rollback does not silently discard transactions posted after activation.

## 7. Training and UAT

### 7.1 Training plan

- Tenant and role isolation.
- Company/regime setup.
- Chart/mapping and opening.
- Voucher/post/review/reversal.
- AP/AR/cash/inventory/FA/payroll/tax.
- Close and reopen.
- Backup/update/export.
- Client practice and exit export.

### 7.2 UAT plan

| Phase | Data | Exit |
|---|---|---|
| Mapping UAT | Historical/133/99 sample | Zero unmapped critical account |
| Opening UAT | Trial/subledgers/assets/inventory | Debit=credit and tie-outs |
| Transaction UAT | AP/AR/cash/payroll/asset/tax | All critical scenarios pass |
| Exception UAT | Negative stock/duplicate/locked period | Correct block/report |
| Parallel UAT | Representative clients/month | No unexplained control difference |
| Cutover drill | Restore/backup/rollback | Restore pass and rollback pass |
| Security UAT | Tenant/role/audit/update | No cross-tenant or log bypass |

### 7.3 Sign-off criteria

- P0/P1 critical open items closed or formally accepted.
- 100% critical UAT pass.
- Opening balance tie-out.
- Mapping table approved.
- Parallel run control totals reconciled.
- Backup/restore and rollback evidence complete.
- Training completion and role assignment complete.
- Firm owner, chief accountant, migration lead and client owner approve in writing.

## 8. Vouchers, ledgers, reports and exported forms

### 8.1 Migration records

- Import batch and rejection report.
- Opening balance voucher.
- Mapping table.
- Source snapshot/hash.
- Reconciliation reports.
- Parallel-run report.
- Cutover/rollback log.
- UAT/training/sign-off.

### 8.2 Ledgers and reports

- Import summary/control totals.
- Rejected row report.
- Account mapping and unmapped account.
- Opening trial balance.
- Subledger-to-GL opening tie-out.
- Regime 133/99 bridge.
- Historical 200→99 mapping report.
- Parallel variance.
- Cutover readiness.
- Rollback readiness.

Official migration/export forms [VERIFY].

## 9. Integrations and import/export

| Interface | Direction | Requirement |
|---|---|---|
| XLSX | Import/export | Approved template/schema/checksum |
| CSV | Import/export | Encoding delimiter/number/date rules |
| XLS | Import/export | Legacy conversion and warning |
| JSON | Import/export | Schema/UTF-8/control totals |
| XML | Import/export | E-invoice/accounting schema [VERIFY] |
| Legacy DB/API | Import | Read-only snapshot/line ID/control total |
| rFin tenant export | Export | Complete client exit or migration package |

### 9.1 Format rules

- Unicode UTF-8 for JSON/XML/CSV.
- XLS/XLSX preserve numeric/VND precision.
- CSV delimiter/decimal/number/date [VERIFY].
- Duplicate key and source line retained.
- Partial post prohibited; batch must be transactional or compensating.
- Export checksum and manifest mandatory.

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Tenant and source isolation.
- Format/schema/mandatory/duplicate validation.
- Approved account mapping.
- Opening balance debit/credit tie-out.
- Regime switch effective period.
- Rejection and correction chain.
- Parallel run and cutover freeze.
- Backup/restore/rollback.
- UAT/training/sign-off.

### 10.2 Audit trail

Retain source file, hash, batch, row, mapping, rejection/correction, approver, opening snapshot,
regime switch, parallel totals, cutover/rollback, UAT/training/sign-off and restore evidence.

### 10.3 Period lock

- Opening posting only in approved opening period.
- Historical data remains read-only after activation.
- Regime switch cannot overwrite posted history.
- Cutover/rollback cannot bypass period lock.
- Reopen requires independent approval.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-MIG-001 | rFin MUST isolate migration data per tenant. | Prevent cross-client migration leakage. | P0/P1 BR-LG-020/021 | P0 | Given Tenant A; When batch for Tenant B uploaded; Then deny/no partial. | M12 |
| BR-MIG-002 | rFin MUST support XLSX, CSV, XLS, JSON and XML. | Source compatibility. | P0 migration scope | P0 | Given 5 valid formats; When imported; Then schema/count/total pass or controlled rejection. | Import engine |
| BR-MIG-003 | rFin MUST validate and return rejection reports. | Traceable corrections. | P1 BR-LG-023 [VERIFY] | P0 | Given 100 rows/3 invalid; When import; Then 97 staged and 3 rejection report with row/error. | BR-MIG-002 |
| BR-MIG-004 | rFin MUST reject partial batch posting if critical row fails. | Prevent incomplete migration. | P1 [VERIFY] | P0 | Given critical unmapped account; When batch submit; Then no rows post. | BR-MIG-003 |
| BR-MIG-005 | rFin MUST load opening balances with debit=credit tie-out. | Opening integrity. | P1 BR-LG-024 [VERIFY] | P0 | Given debit 1bn/credit 999.99bn; When submit; Then block and 10m difference report. | M01 |
| BR-MIG-006 | rFin MUST require independent opening approval. | SoD. | P1 BR-LG-018/024 | P0 | Given maker=approver; When approve; Then deny. | BR-MIG-005 |
| BR-MIG-007 | rFin MUST support historical 200→99 mapping under Article 29 [VERIFY]. | Historical conversion. | Circular 99/2025 Art.29 [VERIFY]; 200 only historical | P0 | Given supplied mapping table; When convert; Then no unmapped account and source/target visible. | P1 |
| BR-MIG-008 | rFin MUST classify repealed invoice instruments as historical-only when migrating invoice records. | Prevent applying superseded invoice rules to current records. | Decree 254/2026/NĐ-CP Art.43(1)-(2), Art.44; Circular 91/2026/TT-BTC Art.24-25, effective 01/07/2026; prior instruments named there are historical/transition references only | P0 | Given one invoice or receipt issued before 01/07/2026; When migrated; Then preserve source issue date, source instrument, original/replacement link and source file, label the record historical, and do not apply the repealed instrument to a post-effective-date record. | BR-MIG-002/003 |
| BR-MIG-009 | rFin MUST block unmapped/ambiguous account conversion. | Avoid invented mapping. | P1 [VERIFY] | P0 | Given no target account; When import; Then rejection pending chief accountant approval. | BR-MIG-007 |
| BR-MIG-010 | rFin MUST support 133→99 regime switch. | Go-live regime transition. | P1 BR-LG-001/002 [VERIFY] | P0 | Given 133 close; When effective 99 date; Then 133 history retained and 99 opening approved. | Mapping |
| BR-MIG-011 | rFin MUST support 99→133 switch only from verified baseline. | Bidirectional validation. | P1 [VERIFY] | P1 | Given no 99→133 transition text; When switch requested; Then blocked. | BR-MIG-010 |
| BR-MIG-012 | rFin MUST preserve posted history on regime switch. | Audit trail. | P1 BR-LG-022/023/024 | P0 | Given 133 posted journal; When switch; Then original mapping remains visible. | BR-MIG-010 |
| BR-MIG-013 | rFin MUST support opening subledger tie-out. | Master integrity. | P1 [VERIFY] | P0 | Given AP subledger 200m/GL 199m; When approve; Then 1m difference blocks. | M03 |
| BR-MIG-014 | rFin MUST support parallel run. | Cutover confidence. | P2/P1 [VERIFY] | P0 | Given legacy/new control totals; When difference unexplained; Then cutover blocked. | Legacy source |
| BR-MIG-015 | rFin MUST require cutover checklist and signed freeze. | Cutover control. | P1 BR-LG-024 [VERIFY] | P0 | Given source freeze missing; When cutover; Then deny. | BR-MIG-014 |
| BR-MIG-016 | rFin MUST support rollback only with approved snapshot. | Recovery. | M12 backup/restore [VERIFY] | P0 | Given no backup/check; When rollback; Then deny; with approved snapshot restore and reconcile. | M12 |
| BR-MIG-017 | rFin MUST preserve rollback delta and source freeze. | Data integrity. | P1 BR-LG-022/023 | P0 | Given transactions after activation; When rollback; Then delta report retained and reconciled. | BR-MIG-016 |
| BR-MIG-018 | rFin MUST support training plan and completion evidence. | User readiness. | P2 [VERIFY] | P1 | Given critical role untrained; When UAT sign-off; Then role blocked from cutover. | UAT |
| BR-MIG-019 | rFin MUST run UAT for all critical migration scenarios. | Defect control. | P2/P1 [VERIFY] | P0 | Given 100 critical tests/1 fail; When sign-off; Then blocked. | M01-M12 |
| BR-MIG-020 | rFin MUST require named UAT sign-off by firm/client roles. | Accountability. | P2 [VERIFY] | P0 | Given missing chief accountant/client; When cutover; Then blocked. | BR-MIG-019 |
| BR-MIG-021 | rFin MUST export control totals and source/checksum manifest. | Migration evidence. | P1 BR-LG-022 [VERIFY] | P0 | Given export 10k lines; When complete; Then count/total/checksum manifest visible. | Import engine |
| BR-MIG-022 | rFin MUST support tenant exit/migration export. | Portability. | P1 BR-LG-022/M11 | P1 | Given approved exit; When export; Then full data manifest and checksum complete. | M11/M12 |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M13-001 | Circular 99/2025 Article 29 exact mapping and effective text | Official Circular 99/2025 text | Critical |
| VFY-M13-002 | Historical Circular 200→99 conversion mapping table | Approved mapping baseline, historical rule | Critical |
| VFY-M13-003 | 133→99 and 99→133 switch legal/tax/accounting transition | Official TT133/TT99 text and amendment | Critical |
| VFY-M13-004 | Opening balance account/dimension/cutoff requirements | P1 accounting baseline/company policy | Critical |
| VFY-M13-005 | CSV delimiter/encoding/date/number conventions | Technical/source system spec | High |
| VFY-M13-006 | XLS legacy format and XLSX parser constraints | Source system and security policy | Medium |
| VFY-M13-007 | JSON/XML migration schemas and control totals | Source/target technical specification | High |
| VFY-M13-008 | Parallel-run tolerance and sign-off thresholds | CFO/chief accountant/pilot policy | Critical |
| VFY-M13-009 | Cutover/rollback window and source freeze authority | Company migration policy | Critical |
| VFY-M13-010 | Training/UAT critical scenario and sign-off authority | CFO/project/QA plan | High |
| VFY-M13-011 | Exit export and archive manifest format | M11/M12/personal-data baseline | High |
