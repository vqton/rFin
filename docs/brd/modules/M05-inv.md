# M05 - Inventory

## 1. Objective, scope, out of scope

### 1.1 Objective

rFin MUST quan ly ton kho cho trading/services trong dung tenant, fiscal period va regime.
Module supports items, units/conversions, warehouses, lots/serials, receipts/issues/transfers,
consignment, promotional/internal-use goods, four approved costing methods, backdated
recalculation, negative-stock policy, stock count/variance, NRV provision and GL reconciliation.

### 1.2 Scope

- Item master, category, lot/serial, SKU and unit-of-measure.
- Warehouse, bin/location and stock ownership.
- Purchase receipt, sales issue, transfer, adjustment, opening stock.
- Consignment receipt/release and supplier-owned stock.
- Promotional goods, samples, gifts and internal-use goods.
- Costing: specific identification, moving weighted average, periodic weighted average and FIFO.
- Backdated transaction detection and downstream cost recalculation.
- Negative stock control and approved overrides.
- Physical count, variance, lot/serial reconciliation.
- Net realisable value provision and reversal.
- Inventory-to-GL and subledger reconciliation.

### 1.3 Out of scope

- Manufacturing, bill of materials, work-in-progress and production orders.
- Warehouse automation/IoT beyond file or API integration.
- Landed cost calculation detail -> M03 AP.
- Fixed asset stock-like usage -> M08 Fixed Assets.
- Micro/household, banking, insurance and securities.
- Tax valuation method or CIT rate not supplied by P1 baseline.
- Third-party consignment ownership legal interpretation [VERIFY].

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve inventory policy, NRV and residual risk | Cannot approve own stock adjustment |
| Chief accountant | Approve costing method, NRV provision, period close/reopen | Cannot approve own issue/receipt |
| Inventory accountant | Post/adjust stock, calculate cost and reconcile GL | Cannot approve own variance |
| Warehouse operator | Receive/issue/transfer/count and record lot/serial | Cannot change item cost or accounting mapping |
| Purchaser | Create/approve purchase depending SoD | Cannot receive own purchase under segregation policy |
| Sales staff | Create sales order/delivery request | Cannot bypass negative stock or issue consignment incorrectly |
| Junior data entry | Draft transactions/count sheets | Cannot post/approve or change costing |
| Client director | Approve material write-off/internal use/consignment | Cannot alter posted stock chain |
| Auditor | Read-only stock ledger, cost and evidence | Cannot edit/delete |
| System admin | Warehouse/item infrastructure and integration | Cannot approve accounting/costing |

### 2.1 Segregation of duties

| Action | Maker | Checker | Hard block |
|---|---|---|---|
| Stock receipt/issue | Warehouse/operator | Inventory accountant | Maker cannot approve own release |
| Stock transfer | Sending warehouse/user | Receiving warehouse/accounting reviewer | Source stock cannot be negative except approved |
| Stock count | Warehouse and independent counter | Inventory accountant/chief accountant | Counter cannot approve own large variance |
| Costing method change | Inventory accountant | Chief accountant | Effective date and historical snapshots required |
| NRV provision | Inventory accountant | Chief accountant/director | Unsupported market/NRV evidence blocked |
| Consignment ownership change | Accounting/warehouse | Chief accountant | Cannot treat supplier-owned stock as owned asset |
| Backdated correction | Accountant | Chief accountant | No silent recalculation without impact report |

## 3. Process flow

### 3.1 Normal receipt, issue and transfer

```mermaid
flowchart TD
  A[Source document PO/SO/adjustment] --> B[Create stock transaction draft]
  B --> C{Tenant warehouse item lot serial valid?}
  C -->|No| X[Exception queue]
  C -->|Yes| D{Negative stock policy permits?}
  D -->|No| X
  D -->|Yes| E{Costing and effective period valid?}
  E -->|No| X
  E -->|Yes| F[Maker-checker approval]
  F --> G[Post inventory ledger]
  G --> H[Update quantity, cost and lot/serial]
  H --> I[Create GL interface and audit record]
```

### 3.2 Transfer, consignment and ownership

```mermaid
flowchart LR
  A[Source warehouse] --> B[Create transfer out]
  B --> C{Stock available by lot serial?}
  C -->|No| X[Block or approved exception]
  C -->|Yes| D[In-transit transfer]
  D --> E[Destination receipt]
  E --> F[Cost/qty reconciliation]
  G[Supplier consignment] --> H[Separate ownership ledger]
  H --> I{Purchased/converted to ownership?}
  I -->|No| J[Remain off inventory-assets]
  I -->|Yes| K[Receipt and costing]
```

### 3.3 Count and variance

```mermaid
sequenceDiagram
  actor Counter
  actor Warehouse
  actor Accountant
  actor CPA as Chief accountant
  participant rFin

  Counter->>rFin: Enter freeze quantity and physical count
  Warehouse->>rFin: Confirm blind count/source evidence
  rFin->>rFin: Calculate quantity/value variance
  alt Zero
    rFin-->>Accountant: Count closed
  else Variance
    Accountant->>rFin: Root cause, lot/serial and proposed adjustment
    CPA->>rFin: Approve threshold adjustment
    rFin->>rFin: Recalculate cost if approved
  end
```

### 3.4 Backdated transaction and recalculation

```mermaid
flowchart TD
  A[New transaction date before current posting] --> B[Period open check]
  B -->|Closed| X[Approve reopen or reject]
  B -->|Open| C[Determine impacted costing period]
  C --> D[Create recalculation preview]
  D --> E[Compare old/new inventory cost and COGS]
  E --> F{Backdated impact accepted?}
  F -->|No| X
  F -->|Yes| G[Chief accountant approval]
  G --> H[Recalculate stock ledger and cost]
  H --> I[Post linked adjustment/reversal to GL]
```

### 3.5 NRV provision

```mermaid
flowchart LR
  A[Period-end inventory] --> B[Quantity and carrying cost]
  B --> C[Approved net realisable value source]
  C --> D[Calculate per-item provision]
  D --> E[Aggregate by account/item/warehouse]
  E --> F[Chief accountant approval]
  F --> G[Post provision/reversal; tax bridge separate]
```

## 4. Master data and field list

### 4.1 Item master

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | Owning company | Yes | Active tenant; user scope | P0 |
| Item code/name | Inventory identity | Yes | Unique tenant, active/effective | P1 [VERIFY] |
| Item category | Raw/material/service/resale/promo [VERIFY] | Yes | Controlled list | P1 [VERIFY] |
| Base unit | Primary stock unit | Yes | Valid UOM | P1 [VERIFY] |
| Conversion | Base-to-purchase/sales unit | Conditional | Factor >0 and no loop | P1 [VERIFY] |
| Lot/serial required | Traceability flag | Yes | Required by item policy | P1 [VERIFY] |
| Default warehouse | Normal stock location | Conditional | Active warehouse | P1 [VERIFY] |
| Costing method | Specific/MWA/PWA/FIFO | Yes | Effective date and approved policy | P1 [VERIFY] |
| Negative stock | Allow/block/approval | Yes | Default block | P2/P1 internal control |
| GL mapping | Inventory/expense/adjustment mapping | Yes | Effective regime mapping | P1 BR-LG-001/002 [VERIFY] |
| NRV method/source | Provision basis | Conditional | Approved evidence and effective date | P1 BR-LG-016 [VERIFY] |
| Consignment ownership | Owned/supplier-owned/consigned | Yes | Ownership master and legal type | P1 [VERIFY] |

### 4.2 Warehouse and location

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Warehouse code/name | Stock location | Yes | Unique tenant/effective | P1 [VERIFY] |
| Branch/analytic | Operating unit | Conditional | Valid branch and tenant | M01 |
| Address/type | Main/transit/consignment/return [VERIFY] | Yes | Controlled list | P1 [VERIFY] |
| In-transit flag | Transfer pending receipt | Conditional | Linked transfer | P1 [VERIFY] |
| Consignment flag | Supplier/third-party goods | Conditional | Ownership separation | P1 [VERIFY] |
| Allow negative | Warehouse override | Yes | Default No | Internal control |

### 4.3 Lot and serial

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Lot number | Batch identity | Conditional | Unique by item/warehouse/supplier/effective | P1 [VERIFY] |
| Expiry/manufacture date | Lot lifecycle | Conditional | Expiry >= manufacture | P1 [VERIFY] |
| Serial number | Individual asset-like unit | Conditional | Unique active serial | P1 [VERIFY] |
| Ownership | Owned/supplier/consignee | Yes | Cannot mix in one balance | P1 [VERIFY] |
| Status | Available/held/reserved/damaged/returned | Yes | Controlled transitions | P1 [VERIFY] |

### 4.4 Stock transactions

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Transaction ID | Unique inventory event | Yes | Immutable after post | P1 BR-LG-023 |
| Type | Receipt/issue/transfer/adjustment/count/NRV | Yes | Controlled list | P1 [VERIFY] |
| Tenant/warehouse/item | Stock identity | Yes | Scope match | P0 |
| Lot/serial | Traceability | Conditional | Required if item setting | P1 [VERIFY] |
| Quantity | Base or transaction unit | Yes | Quantity >0; conversion applied | P1 [VERIFY] |
| Unit conversion | Transaction to base unit | Conditional | Approved factor | P1 [VERIFY] |
| Transaction date/effective time | Cost period date | Yes | Open/locked period by policy | P1 BR-LG-024 |
| Source document | PO/GR/SO/delivery/count/approved journal | Yes | Existing and tenant match | P1 BR-LG-023 |
| Unit cost | Cost basis | Conditional | Method-approved, no manual unauthorized cost | P1 [VERIFY] |
| Total cost | Quantity x cost less residual | Yes | Rounding per approved precision | P1 [VERIFY] |
| Maker/checker | Identity and approval | Yes | SoD enforced | P1 BR-LG-018 |

### 4.5 Costing and provision

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Cost method effective period | Method by item/date | Yes | No overlap; historical snapshot | P1 [VERIFY] |
| Receipt layer | Quantity/cost/FIFO sequence | Conditional FIFO/specific | Positive balance and date | P1 [VERIFY] |
| Moving average | Running unit cost | Conditional MWA | Recalculate downstream [if backdated] | P1 [VERIFY] |
| Period average | Period opening+purchases/issues basis | Conditional PWA | Period close snapshot | P1 [VERIFY] |
| NRV source | Market/evidence/basis | Conditional | Date-effective and approved | P1 [VERIFY] |
| Provision/rule version | Policy and effective date | Conditional | Chief accountant approval | P1 BR-LG-010 [VERIFY] |

## 5. Business rules, calculations and numeric examples

### 5.1 Core rules

1. rFin MUST store quantity in base unit and retain original transaction unit/conversion.
2. rFin MUST require lot/serial when item master requires it.
3. rFin MUST prevent negative stock unless approved negative-stock policy/override.
4. rFin MUST not mix owned and supplier-owned consignment in available inventory.
5. rFin MUST calculate cost using exactly one effective costing method per item/period [VERIFY].
6. rFin MUST support specific, moving weighted average, periodic weighted average and FIFO.
7. rFin MUST detect backdated transactions and generate recalculation preview.
8. rFin MUST preserve original cost, amended cost and linked GL adjustment after backdate.
9. rFin MUST require independent approval for stock variance and NRV provision.
10. rFin MUST reconcile inventory subledger, valuation and GL.
11. rFin MUST separate VAT, ownership and cost/valuation views.
12. rFin MUST prohibit cost-method change retroactively without approved impact and snapshots.

### 5.2 Unit conversion example

One box = 12 pieces [approved item master].

- 5 boxes receipt = 5 x 12 = 60 pieces.
- Issue 18 pieces = 1.5 boxes.
- rFin MUST retain 5 boxes and 60 pieces or 18 pieces and 1.5 boxes as source/unit values.
- Fractional box or zero conversion is invalid unless item policy permits.

### 5.3 Moving weighted average

Opening:

- 100 units at 10,000 VND = 1,000,000 VND.

Receipt:

- 50 units at 12,000 VND = 600,000 VND.

Moving average cost:

- (1,000,000 + 600,000) / (100 + 50)
- 1,600,000 / 150 = 10,666.67 VND/unit [rounding [VERIFY]].

Issue 20 units:

- Cost = 20 x 10,666.67 = 213,333.40 VND [rounding may leave residual 0.40].
- rFin MUST apply approved rounding and residual rule, not silently discard it.

Alternative rounding to 10,667 VND/unit:

- Issue = 213,340 VND.
- The selected rounding method must be date-effective and disclosed.

### 5.4 Periodic weighted average

Opening quantity 100 x 10,000 = 1,000,000 VND.
Receipts 50 x 12,000 = 600,000 VND.
Closing quantity 120 units.

Periodic weighted average:

- Period cost pool = 1,600,000 VND.
- Period quantity = 150 units.
- Average = 10,666.67 VND/unit.
- Issues 30 units = 320,000.10 VND under unrounded result [rounding VERIFY].
- rFin MUST calculate period average consistently at close and post ending valuation.

### 5.5 FIFO

Opening layer: 100 units at 10,000 VND.
Receipt layer: 50 units at 12,000 VND.
Issue: 80 units.

- 80 units consume 80 of opening layer:
  - 80 x 10,000 = 800,000 VND COGS.
- Remaining opening = 20 units at 10,000.
- Remaining receipt = 50 units at 12,000.
- Ending quantity = 70 units.
- Ending cost = 200,000 + 600,000 = 800,000 VND.

Backdated receipt could change FIFO matching and COGS; preview and approval required.

### 5.6 Specific identification

Ten laptops serial S1-S10:

- S1-S5 unit cost 20,000,000 VND each.
- S6-S10 unit cost 21,000,000 VND each.
- Issue serial S3 and S8:
  - Cost = 20,000,000 + 21,000,000 = 41,000,000 VND.
- rFin MUST issue exact serial and preserve purchase/receipt layer.

### 5.7 Backdated recalculation

On 15-Feb-2028 a receipt dated 15-Jan-2028 costs 12,000 VND/unit.
It must change 30 issues made 20-Jan-2028 to 31-Jan-2028.

Business behavior:

- Block if January is closed unless approved reopen.
- Preview old and recalculated COGS/ending stock.
- Recalculate only under approved effective costing method.
- Chief accountant approves and rFin posts linked adjustment.
- Original and adjusted stock cost remain auditable.

### 5.8 Negative stock

Warehouse has 5 units.
Issue 6 units:

- Block.
- No negative quantity.
- If policy permits exception, require named approver/reason and flag.
- No automatic negative adjustment to hide shortage.

### 5.9 Stock count variance

System 1,000 units, physical 997 units:

- Variance = -3 units.
- If unit cost 20,000 VND, value variance = -60,000 VND [illustrative].
- rFin creates draft count variance; independent approver approves and posts linked adjustment.

### 5.10 NRV provision

Carrying cost 100,000,000 VND.
Approved NRV 85,000,000 VND.

- Provision = 100m - 85m = 15,000,000 VND.
- Accounting treatment: provision expense and inventory provision [VERIFY codes].
- Tax treatment: deductibility/temporary/permanent difference [VERIFY].
- NRV reversal cannot exceed original provision and requires evidence.

### 5.11 Circular 99 and 133 differences

All inventory accounts/cost valuation and provision mappings are [VERIFY].

| Event | Circular 99 | Circular 133 | Difference |
|---|---|---|---|
| Receipt | [VERIFY] | [VERIFY] | [VERIFY] |
| Issue/COGS | [VERIFY] | [VERIFY] | [VERIFY] |
| Transfer | [VERIFY] | [VERIFY] | [VERIFY] |
| Consignment | [VERIFY] | [VERIFY] | [VERIFY] |
| Promotion/internal use | [VERIFY] | [VERIFY] | [VERIFY] |
| NRV provision | [VERIFY] | [VERIFY] | [VERIFY] |

## 6. Journal entry matrix

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Purchase receipt | Inventory/in-transit [VERIFY] | AP/GR/clearing [VERIFY] | Accepted quantity x approved cost | VAT separately M03; CIT [VERIFY] | PO/GR/e-invoice |
| Sales issue | COGS/expense [VERIFY] | Inventory [VERIFY] | Method-approved unit cost | Revenue/VAT separate M04 | Delivery/invoice/source |
| Transfer out | In-transit inventory [VERIFY] | Source inventory [VERIFY] | Approved transfer cost | No standalone tax conclusion [VERIFY] | Transfer voucher |
| Transfer in | Destination inventory [VERIFY] | In-transit inventory [VERIFY] | Same approved transfer cost | Reconciliation only [VERIFY] | Destination GR |
| Consignment receipt | No asset recognition or approved memo [VERIFY] | Supplier consignment liability/memo [VERIFY] | Quantity/value controlled separately | Tax basis [VERIFY] | Consignment agreement |
| Purchase conversion from consignment | Inventory [VERIFY] | Supplier/AP [VERIFY] | Approved purchase/consignment cost | VAT M03 | PO/invoice/ownership evidence |
| Promotion/sample/internal use | Promotion/expense/other cost [VERIFY] | Inventory [VERIFY] | Approved cost/value | VAT/CIT [VERIFY] | Approval/list/issue voucher |
| Stock count shortage | Loss/expense/clearing [VERIFY] | Inventory [VERIFY] | 3 units x approved cost example | CIT/tax treatment [VERIFY] | Count sheet and approval |
| Stock count overage | Inventory [VERIFY] | Other income/clearing [VERIFY] | Approved cost/value | CIT/tax treatment [VERIFY] | Count sheet and approval |
| NRV provision | Provision expense [VERIFY] | Inventory provision [VERIFY] | Carrying cost minus NRV | Tax deductibility/temporary difference [VERIFY] | NRV workpaper |
| NRV reversal | Inventory provision [VERIFY] | Provision reversal/revenue [VERIFY] | Approved reversal <= provision | Tax bridge [VERIFY] | NRV workpaper |
| Backdated cost adjustment | COGS/ inventory/clearing [VERIFY] | Linked adjustment account [VERIFY] | Old/new cost differential | Tax adjustment [VERIFY] | Recalculation preview and approval |
| Opening inventory | Inventory [VERIFY] | Opening balance/other approved account [VERIFY] | Approved opening quantity/cost | Tax opening mapping [VERIFY] | M13 opening balance |

## 7. Tax impact and return mapping

| Tax area | Inventory behavior | Return mapping |
|---|---|---|
| VAT | Sales/purchase VAT linked to M03/M04; inventory quantity is not VAT amount | VAT schedule [VERIFY] |
| CIT | COGS, stock count, internal use/promotion and NRV provision require tax bridge | CIT schedule/return [VERIFY] |
| Customs/landed cost | Duty/freight/insurance allocation linked M03 | Import schedule [VERIFY] |
| NRV | Separate accounting provision and tax deductibility | CIT reconciliation [VERIFY] |
| Consignment | Ownership and tax recognition based on verified contract/tax instrument | [VERIFY] |
| Promotional goods | Cost/value/evidence and VAT/CIT treatment based on effective rule | [VERIFY form] |

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Vouchers/documents

- Goods receipt voucher.
- Goods issue voucher.
- Warehouse transfer.
- Consignment receipt/release.
- Promotion/internal-use issue.
- Stock adjustment/count sheet.
- Stock opening voucher.
- NRV provision/reversal.
- Lot/serial trace report.
- Backdated recalculation approval.

Form names/codes [VERIFY].

### 8.2 Ledgers and reports

- Stock card by item/warehouse/lot/serial.
- Stock balance quantity and value.
- Stock movement ledger.
- COGS and cost layer/FIFO report.
- Moving/periodic average history.
- Warehouse transfer and in-transit aging.
- Consignment ownership report.
- Negative stock/override report.
- Count variance by item/warehouse.
- Lot expiry/serial discrepancy.
- NRV provision/reversal.
- Inventory aging.
- Inventory-to-GL reconciliation.
- Backdated recalculation impact.

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| M03 AP/GR | Import | PO/GR/return and landed cost links |
| M04 AR/SO | Import | Sales delivery/return and costing |
| M01 GL | Interface | Quantity/cost posting and control totals |
| M08 Fixed Assets | Interface | High-value item or asset conversion [VERIFY] |
| Barcode/RFID [later] | Import | Device identity, duplicate event and lot/serial |
| Excel/CSV | Import/export | Template version, row rejection and no partial posting |
| Opening migration M13 | Import | Opening quantity/cost/lot/serial tie-out |

### 9.1 Import rules

- Duplicate key = tenant + warehouse + item + source document + source line [VERIFY].
- Backdated import cannot silently recalc; preview required.
- Lot/serial import must be unique and ownership consistent.
- Rejected rows remain with reason and no partial stock/GL posting.
- Export includes control totals quantity and value, by warehouse and period.

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Tenant isolation and warehouse/item scope.
- Unit conversion and lot/serial requirement.
- Negative stock and override.
- Cost method effective date.
- Backdate impact preview and approval.
- Count freeze and independent variance approval.
- Consignment ownership separation.
- NRV evidence and provision reversal limit.
- Inventory-GL reconciliation.
- Period lock and reopen.

### 10.2 Audit trail

Retain tenant, warehouse, item, lot/serial, user/role, timestamp, before/after quantity/value,
source document, unit conversion, costing rule/version, recalculation impact, NRV evidence,
approval/reopen reason and correction/reversal chain.

Posted stock transaction cannot be deleted; use reversal/correction/adjustment.

### 10.3 Period lock

- No stock posting in locked month/year except approved reopen.
- Period-end snapshot locks cost, quantity and valuation.
- Backdated posting in open period recalculates downstream cost and creates GL adjustment.
- Reopen requires reason, named approver and new snapshot.
- Consignment, NRV and cost change remain versioned.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-INV-001 | rFin MUST isolate inventory records per tenant and warehouse scope. | Prevent cross-client/warehouse access. | P0/P1 BR-LG-020/021 | P0 | Given Tenant A; When query Tenant B; Then denied and logged. | M12 |
| BR-INV-002 | rFin MUST support item base unit and controlled conversions. | Accurate quantity and valuation. | P1 [VERIFY] | P0 | Given box=12 pieces; When receive 5 boxes; Then stock=60 pieces and source=5 boxes retained. | Item master |
| BR-INV-003 | rFin MUST reject conversion factor zero or negative. | Prevent invalid stock. | P1 [VERIFY] | P0 | Given factor 0; When save; Then reject. | BR-INV-002 |
| BR-INV-004 | rFin MUST require lot/serial for configured items. | Traceability. | P1 [VERIFY] | P0 | Given lot-required item; When receipt lacks lot; Then block. | Lot master |
| BR-INV-005 | rFin MUST maintain warehouse and in-transit stock separately. | Ownership/location control. | P1 [VERIFY] | P0 | Given transfer 100 units; When source issue only; Then in-transit 100, destination 0 until receipt. | Warehouse master |
| BR-INV-006 | rFin MUST prevent negative stock by default. | Prevent phantom inventory. | P1 [VERIFY] | P0 | Given balance 5 and issue 6; When submit; Then block with insufficiency. | Stock ledger |
| BR-INV-007 | rFin MUST require approved negative-stock override. | Emergency exception. | P2 SoD/P1 [VERIFY] | P0 | Given override and no approver; When post; Then deny. | BR-INV-006 |
| BR-INV-008 | rFin MUST support specific identification. | Track exact serial/layer cost. | P1 [VERIFY] | P0 | Given serial S3 cost 20m and S8 cost 21m; When issue; Then COGS 41m. | Lot/serial |
| BR-INV-009 | rFin MUST support moving weighted average. | Recalculate effective moving cost. | P1 [VERIFY] | P0 | Given opening 100x10k and receipt 50x12k; When issue 20; Then average and issue cost follow approved rounding. | Cost setup |
| BR-INV-010 | rFin MUST support periodic weighted average. | Period-end valuation. | P1 [VERIFY] | P0 | Given opening 100 and receipts 50; When close; Then period average applied to issues as approved. | BR-INV-009 |
| BR-INV-011 | rFin MUST support FIFO lot/layer consumption. | Standard FIFO cost. | P1 [VERIFY] | P0 | Given 100x10k and 50x12k; When issue 80; Then COGS 800k and 70 units remain. | Cost setup |
| BR-INV-012 | rFin MUST allow cost method per item effective period. | Date-effective accounting. | P1 [VERIFY] | P0 | Given method change effective Feb; When January issue; Then January snapshot remains old method. | Method master |
| BR-INV-013 | rFin MUST prevent retroactive cost method change without approval. | Preserve history. | P1 [VERIFY] | P0 | Given posted history; When method changed to backdate; Then impact preview and approval required. | BR-INV-012 |
| BR-INV-014 | rFin MUST detect backdated stock transaction. | Recalculate impacted cost. | P1 BR-LG-024 [VERIFY] | P0 | Given transaction dated before last issue; When submitted; Then preview downstream impact. | Period master |
| BR-INV-015 | rFin MUST block backdated posting in closed period. | Period control. | P1 BR-LG-024 | P0 | Given January closed; When Jan stock transaction posts; Then locked rejection. | BR-INV-014 |
| BR-INV-016 | rFin MUST require approved reopen for backdated correction. | Controlled adjustment. | P1 BR-LG-024 | P0 | Given reopen request; When maker/approver same person; Then deny. | BR-INV-015 |
| BR-INV-017 | rFin MUST preserve original and recalculated cost. | Audit trail. | P1 BR-LG-022/023 | P0 | Given backdate recalculation; When report opens; Then old/new COGS and stock balance visible. | BR-INV-014 |
| BR-INV-018 | rFin MUST support physical count freeze and variance. | Stock control. | P1 [VERIFY] | P0 | Given system 1000 and physical 997; When variance approved; Then 3-unit adjustment posts once. | Warehouse |
| BR-INV-019 | rFin MUST require independent count variance approval. | Segregation. | P1 BR-LG-018 [VERIFY] | P0 | Given variance maker is approver; When submit; Then deny. | BR-INV-018 |
| BR-INV-020 | rFin MUST support NRV provision. | Lower-of-cost-and-NRV control. | P1 [VERIFY] | P1 | Given cost 100m, NRV 85m; When approved; Then provision 15m. | NRV master |
| BR-INV-021 | rFin MUST limit NRV reversal to approved provision. | Prevent invented write-up. | P1 [VERIFY] | P0 | Given provision 15m and reversal 16m; When submit; Then block. | BR-INV-020 |
| BR-INV-022 | rFin MUST separate supplier-owned consignment. | Ownership control. | P1 [VERIFY] | P0 | Given consignment item; When no purchase conversion; Then asset balance excludes item. | Consignment master |
| BR-INV-023 | rFin MUST support promotional/internal-use issue. | Correct expense/tax. | P1 [VERIFY] | P0 | Given approved promo issue; When posted; Then inventory decreases and tax/expense follows verified rule. | Item master |
| BR-INV-024 | rFin MUST reconcile stock subledger to GL. | Financial control. | P1 BR-LG-022/024 [VERIFY] | P0 | Given stock value 1bn and GL 999.5m; When reconciliation; Then 500k difference shown. | M01 |
| BR-INV-025 | rFin MUST support stock transfer control totals. | Transfer accuracy. | P1 [VERIFY] | P0 | Given source 100 units and destination 98; When transfer closes; Then in-transit 2 and exception. | Warehouse |
| BR-INV-026 | rFin MUST not delete posted stock transaction. | Audit trail. | P1 BR-LG-023/024 | P0 | Given posted issue; When delete attempted; Then deny and reversal/adjustment offered. | M01 |
| BR-INV-027 | rFin SHOULD export stock card/lot/serial and opening/movement/closing reports. | Audit and operations. | P1 BR-LG-022 [VERIFY] | P1 | Given 1000 lines; When export; Then quantity/value control totals match source. | Stock ledger |
| BR-INV-028 | rFin MUST reconcile lot/serial issue to inventory quantity. | Traceability. | P1 [VERIFY] | P0 | Given lot-required item and 5 issue lines; When serial count 4; Then block. | Lot/serial |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M05-001 | Accounting standard and tax valuation for inventory and changes | Official accounting/tax baseline | Critical |
| VFY-M05-002 | Allowed costing methods and effective policy requirements | Accounting instrument and company policy | Critical |
| VFY-M05-003 | Inventory account mapping TT99/TT133 | Approved chart package | Critical |
| VFY-M05-004 | Moving and periodic average rounding precision | CFO/chief accountant policy | High |
| VFY-M05-005 | FIFO/PWA/MWA backdated recalculation accounting/tax effect | P1 and accounting policy | Critical |
| VFY-M05-006 | Negative-stock policy and override threshold | Company internal control policy | High |
| VFY-M05-007 | Lot/expiry/serial mandatory item classes | Company operational policy | High |
| VFY-M05-008 | Consignment ownership and tax recognition | Contract/accounting/tax text | Critical |
| VFY-M05-009 | Promotion/sample/internal-use VAT/CIT treatment | P1 tax baseline | Critical |
| VFY-M05-010 | NRV criteria, evidence and provision deductibility | P1 accounting/tax text | Critical |
| VFY-M05-011 | Stock-count tolerance and approval threshold | Company policy | High |
| VFY-M05-012 | Inventory-book and printed voucher forms | Official forms and baseline | High |
| VFY-M05-013 | GL reconciliation tolerance and write-off approval | CFO/chief accountant policy | High |

