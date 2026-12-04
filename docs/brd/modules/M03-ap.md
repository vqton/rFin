# M03 - Accounts Payable

## 1. Objective, scope, out of scope

### 1.1 Objective

Quan ly purchase order, goods receipt, input e-invoice, three-way match, goods in transit,
landed cost, returns, discounts, imports, foreign contractor tax, purchases without invoices,
aging, supplier reconciliation va input VAT deductibility.

### 1.2 Scope

- Supplier master va supplier tax identity.
- Purchase requisition/PO approval and PO-to-GR-to-invoice workflow.
- Import XML input e-invoice; validate structure, signature, seller status, duplicate, math.
- Three-way matching by PO, goods receipt and invoice.
- Goods in transit and landed cost allocation.
- Purchase return and supplier credit note.
- Discounts, rebates and post-invoice deductions.
- Customs duty and import VAT.
- Foreign contractor tax and withholding evidence.
- Purchases without invoices: controlled schedule and missing-document follow-up.
- Aging, due-date management, supplier reconciliation and input VAT flags.
- Interface to M02 Cash, M01 GL, M07 Inventory [watch], M10 Tax.

### 1.3 Out of scope

- Supplier risk score/AML onboarding beyond P1 [VERIFY].
- Bank payment execution; M02 prepares and reconciles payment evidence.
- Inventory valuation method detail; M07 owns valuation and posts approved accounting bridge.
- Fixed asset capitalization; M08 owns asset receipt/capitalization.
- Foreign-currency revaluation detail; M01/M17 [VERIFY] owns basis.
- CIT schedule/FCT return final filing detail; M10 owns forms and return mapping.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve policy/overrides and purchasing risk | Cannot self-approve own PO and payment |
| Chief accountant | Approve tax and accounting treatment, match override, close/reopen | Cannot approve purchase it independently initiated if strict SoD |
| Client-facing accountant | Maintain supplier, enter PO/GR/invoice, reconcile supplier, prepare tax flags | Cannot approve own match exception and payment |
| Buyer/purchaser | Create PO and amendment; select supplier/item | Cannot approve PO without independent authority |
| Warehouse/receiving clerk | Record goods receipt and return | Cannot change PO price or invoice tax amount |
| Junior data entry | Enter supplier invoice/XML metadata and drafts | Cannot post, match override or final VAT approval |
| Client director | Approve material PO/payment exception | Cannot alter posted voucher by default |
| Auditor | Read-only AP evidence, aging and reconciliation | Cannot edit or delete |
| Tax officer consumer | Receive approved tax package | No direct rFin edit |
| System admin | Technical XML/import and roles | Cannot approve tax/accounting or override match |

### 2.1 Segregation of duties

| Sensitive action | Maker | Independent checker | Hard block |
|---|---|---|---|
| PO create/approve | Buyer | Purchasing authority/director | Creator cannot final approve above threshold [VERIFY] |
| Goods receipt | Warehouse | Buyer/accounting reviewer | Receiver cannot change PO commercial term |
| XML invoice intake | Junior/accountant | Reviewer | Invalid signature/status/duplicate cannot post |
| Three-way match override | Accountant | Chief accountant | Maker cannot approve own override |
| Import duty/import VAT entry | Accountant | Chief accountant | Missing customs document blocks posting |
| FCT withholding | Accountant | Chief accountant/tax reviewer | No unverified FCT conclusion |
| Purchase without invoice | Accountant | Chief accountant and director if threshold | Missing schedule/document cannot remain indefinite |
| Supplier reconciliation | Accountant | Independent reviewer | Reconciler cannot alter bank/payment master |

## 3. Process flow

### 3.1 Normal purchase-to-pay flow

```mermaid
flowchart TD
  A[Purchase requisition/contract] --> B[Purchase order]
  B --> C{PO approved?}
  C -->|No| X1[Return for approval]
  C -->|Yes| D[Goods/services receipt]
  D --> E[Input XML e-invoice receipt]
  E --> F{XML structure, signature, seller, duplicate, math valid?}
  F -->|No| X2[Exception queue]
  X2 --> E
  F -->|Yes| G[Three-way match]
  G --> H{PO-GR-Invoice match?}
  H -->|No| X3[Match exception]
  X3 --> G
  H -->|Yes| I[VAT deductibility and tax flags]
  I --> J[Chief accountant approval]
  J --> K[Post invoice, AP, inventory/expense/asset bridge]
  K --> L[Due-date and aging schedule]
  L --> M[Payment prepared in M02]
```

### 3.2 E-invoice XML validation

```mermaid
sequenceDiagram
  actor Importer
  actor Reviewer
  participant rFin
  participant XML as XML files
  participant Tax as Authority/seller status [VERIFY]

  Importer->>rFin: Upload XML/PDF bundle
  rFin->>XML: Parse approved schema/version [VERIFY]
  rFin->>rFin: Validate mandatory fields and math totals
  rFin->>rFin: Verify XML hash/signature via approved verifier [VERIFY]
  rFin->>Tax: Check seller/tax status where interface approved [VERIFY]
  rFin->>rFin: Duplicate key: tenant/seller/tax code/template/serial/number [VERIFY]
  alt Any critical error
    rFin-->>Importer: Rejected record and reason
  else Valid
    rFin->>Reviewer: Pending AP and VAT review
    Reviewer->>rFin: Approve/match
  end
```

### 3.3 Goods in transit and landed cost

```mermaid
flowchart LR
  A[PO issued] --> B[Goods shipped]
  B --> C[In-transit record]
  C --> D[Import/customs documents]
  D --> E{Goods received?}
  E -->|No| F[Track in-transit by ETA/period]
  E -->|Yes| G[Goods receipt]
  G --> H[Allocate freight, insurance and duty]
  H --> I[Inventory/expense/asset cost]
  I --> J[Supplier and customs reconciliation]
```

### 3.4 Return, discount and correction

```mermaid
flowchart LR
  P[Posted invoice] --> R{Return/discount?}
  R -->|Return| T[Goods return and credit invoice]
  R -->|Discount| D[Debit/credit note or approved deduction]
  R -->|Correction| C[Linked amendment/reversal]
  T --> U[Re-open no; create linked correction]
  D --> U
  C --> U
  U --> V[Maker-checker approval]
  V --> W[Update AP, VAT, inventory and GL]
```

### 3.5 Exception and reversal

```mermaid
flowchart LR
  I[Posted AP invoice] --> E{Error detected?}
  E -->|No| N[Normal aging/payment]
  E -->|Yes| P{Period open?}
  P -->|Yes| C[Linked correction/reversal]
  P -->|No| O[Approved reopen]
  O --> C
  C --> A[Independent approval]
  A --> Z[Preserve original, amendment and audit trail]
```

## 4. Master data and field list

### 4.1 Supplier master

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | Owning company | Yes | Active tenant; user scope | P0 tenancy |
| Supplier code/name | Unique supplier identity | Yes | Unique; active/effective dates | P1 [VERIFY] |
| Tax code | Seller VAT/tax identifier | Conditional domestic | Format [VERIFY]; duplicate review | P1 BR-LG-007 [VERIFY] |
| Legal address | Invoice/supplier address | Conditional | XML and master reconciled | P1 BR-LG-004 [VERIFY] |
| Country/residence | Domestic/foreign classification | Yes | Valid country master | P1 BR-LG-013 [VERIFY] |
| Payment terms | Due date basis | Yes | Effective date; no negative due period | P1 [VERIFY] |
| Currency | Default transaction currency | Yes | Approved currency/FX package | P1 BR-LG-017 [VERIFY] |
| Bank account | Supplier payment account | Conditional | Masked, maker-checker change | P1 BR-LG-020/023 |
| FCT method | Foreign contractor tax treatment | Conditional | Approved tax package; no default | P1 BR-LG-013 [VERIFY] |
| Related-party | Relationship effective period | Conditional | Linked disclosure register | P1 BR-LG-015 [VERIFY] |
| Purchase without invoice flag | Supplier permitted under schedule | Conditional | Chief-accountant approval and expiry | P1 [VERIFY] |

### 4.2 Purchase order

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| PO number | Sequential purchase identifier | Yes | Unique tenant/year/series [VERIFY] | P1 BR-LG-023 [VERIFY] |
| Supplier | Approved supplier | Yes | Active/effective | P1 [VERIFY] |
| PO date/delivery date | Commercial timing | Yes | Delivery >= PO date [VERIFY policy] | P1 [VERIFY] |
| Currency/FX | PO currency and approved rate | Yes | >0 rate; source snapshot | P1 BR-LG-017 [VERIFY] |
| Item/service/asset | Purchased object | Yes | Valid item/master mapping | P1 [VERIFY] |
| Quantity/amount | PO line basis | Yes | Quantity >=0, amount [precision] | P1 [VERIFY] |
| Tax/VAT profile | Input VAT treatment | Conditional | Effective date and deductibility flag | P1 BR-LG-009 [VERIFY] |
| Landed cost pool | Freight/duty/insurance allocation | Conditional | Valid basis and counterparty | P1 [VERIFY] |
| Approval threshold | Approval authority | Yes | SoD and limit [VERIFY] | P1 BR-LG-018 |

### 4.3 XML e-invoice and document

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Invoice template/serial | Invoice identifiers | Yes | Format [VERIFY] | P1 BR-LG-004 [VERIFY] |
| Invoice number | Invoice identifier | Yes | Format and duplicate key | P1 BR-LG-004 [VERIFY] |
| Invoice issue date | Tax invoice date | Yes | Open period/effective date | P1 BR-LG-007/009 [VERIFY] |
| Seller tax code/name/address | Seller identity | Yes | Match XML and seller status | P1 BR-LG-004 [VERIFY] |
| Buyer tax code/name | Buyer identity | Yes | Must match tenant | P1 BR-LG-004 [VERIFY] |
| Line quantity/unit price | Invoice line basis | Yes | Quantity/unit/line math | P1 [VERIFY] |
| Before-tax/VAT/total | Invoice math amounts | Yes | Subtotal+VAT=total [precision VERIFY] | P1 BR-LG-009 [VERIFY] |
| XML hash/checksum | Original file integrity | Yes | Recalculate and retain | P1 BR-LG-005/022 |
| Signature/certificate | Digital signature status | Conditional for e-invoice | Valid/invalid/unknown; no invalid posting | P1 BR-LG-005/006 [VERIFY] |
| Authority status | Seller/validity/status | Conditional | Approved authority/interface status | P1 BR-LG-004 [VERIFY] |

### 4.4 Goods receipt and landed cost

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| GR number | Receiving document | Yes | Unique tenant/year/series [VERIFY] | P1 BR-LG-023 |
| PO reference | Source PO | Yes | Active and line match | P1 [VERIFY] |
| Quantity received/rejected | Physical quantities | Yes | Rejected <= received [VERIFY policy] | P1 [VERIFY] |
| Receipt date | Actual receipt date | Yes | Open period; >= PO date [VERIFY] | P1 BR-LG-024 |
| Goods in transit | Shipped-not-received status | Conditional | Link shipping/customs evidence | P1 [VERIFY] |
| Freight/insurance/duty | Landed cost components | Conditional | Separate supplier/customs evidence | P1 [VERIFY] |
| Allocation basis | Quantity/value/weight/customs basis | Yes | 100% total, no zero denominator | P1 [VERIFY] |

### 4.5 VAT, FCT and missing-invoice schedule

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| VAT deductibility flag | Deductible/pending/non-deductible/split [VERIFY values] | Yes | Effective rule and evidence complete | P1 BR-LG-009 [VERIFY] |
| Deductible VAT amount | VAT amount eligible for approved tax treatment | Conditional | Cannot exceed invoice VAT and legal rule | P1 BR-LG-009 [VERIFY] |
| Non-deductible VAT/VAT expense | Portion not allowed [VERIFY] | Conditional | Linked CIT/permanent difference policy | P1 BR-LG-009/010 [VERIFY] |
| FCT contractor/contract | Foreign supplier and scope | Conditional | Country/residence and contract classification | P1 BR-LG-013 [VERIFY] |
| FCT withholding amount/rate | Verified withholding result | Conditional | Date-effective package; no default | P1 BR-LG-013 [VERIFY] |
| Missing-invoice schedule ID | Purchase not supported by valid invoice | Conditional | Approved schedule ID and period | P1 [VERIFY] |
| Purchase evidence | Contract, payment, delivery or approved other evidence | Conditional | Chief-accountant approved | P1 [VERIFY] |

## 5. Business rules, calculations and worked numeric examples

### 5.1 Core rules

1. rFin MUST import XML from approved schema and retain original file/checksum.
2. rFin MUST mark signature valid/invalid/unknown based on approved verifier [VERIFY].
3. rFin MUST block posting when critical invoice fields fail math or identity validation.
4. rFin MUST detect duplicate invoice by tenant/seller/tax code/serial/number/date [VERIFY key].
5. rFin MUST three-way match PO quantity/value, GR quantity/value and invoice line [tolerance VERIFY].
6. rFin MUST block goods receipt without valid PO or approved direct-receipt reason [VERIFY].
7. rFin MUST identify goods in transit separately until actual receipt.
8. rFin MUST allocate landed cost by approved basis and reconcile to original component.
9. rFin MUST link purchase return to original invoice/PO/GR and preserve adjustment chain.
10. rFin MUST compute import duty and import VAT only from date-effective tax package [VERIFY].
11. rFin MUST not apply FCT without approved contractor, contract and tax method [VERIFY].
12. rFin MUST keep purchases without invoices in a controlled schedule and prevent indefinite carry.
13. rFin MUST calculate supplier aging on due date and/or invoice date by approved company policy.
14. rFin MUST preserve accounting/tax/management views; input VAT flag is not accounting-only.

### 5.2 Three-way match example

PO: 100 units at 1,000,000 VND/unit = 100,000,000 VND.

Goods receipt: 98 units at accepted quantity = 98,000,000 VND.
Invoice: 98 units at 1,000,000 VND/unit = 98,000,000 VND.

Before-tax invoice = 98,000,000 VND.
VAT = [approved tax package/rate VERIFY].
Invoice total = 98,000,000 + VAT [VERIFY].

Matching result:

- PO quantity 100 vs GR 98: 2 units open PO.
- PO amount 100m vs received 98m: within PO but not fully invoiced.
- No match if invoice > 98m or quantity >98.
- Example tolerance cannot be invented; compare by approved business rule [VERIFY].

### 5.3 Landed cost allocation

Purchases:

- Line A: 600,000,000 VND.
- Line B: 400,000,000 VND.
- Freight: 50,000,000 VND.

Allocation by value:

- Line A = 50m x 600m / 1,000m = 30,000,000 VND.
- Line B = 50m x 400m / 1,000m = 20,000,000 VND.
- Total = 50,000,000 VND.

Rules:

- Cost basis should exclude/ include VAT only by approved tax/accounting package [VERIFY].
- Duty/import VAT are separate components until verified treatment.
- Residual 1 VND must be allocated or blocked under approved rounding policy [VERIFY].

### 5.4 Goods in transit

Shipped 200,000,000 VND but not received:

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---:|---|---|
| Goods in transit | In-transit account [VERIFY] | AP/supplier clearing [VERIFY] | 200,000,000 VND | VAT deductibility [VERIFY]; freight/duty separate | PO, bill of lading, shipping document |
| Final goods receipt | Inventory/expense/asset [VERIFY] | In-transit [VERIFY] | Approved received amount | Follow input VAT and CIT evidence | GR and customs/transport evidence |

### 5.5 Purchase return

Original 30,000,000 VND before VAT.

VAT original = [VERIFY].
Returned quantity 3 units from 10 units = 30% reduction.

Credit amount before VAT = 9,000,000 VND.
VAT credit = [approved VAT amount VERIFY].

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---:|---|---|
| Purchase return | AP/supplier or credit [VERIFY] | Inventory/expense/asset [VERIFY] | 9,000,000 VND before VAT example | Reverse linked VAT and tax deduction [VERIFY] | Credit note, GR reversal, XML if e-document |

### 5.6 Import duty and import VAT

Shipment landed value = 1,000,000,000 VND [excluding tax components].
Customs duty = [approved rate x customs value, VERIFY].
Import VAT = [approved calculation, VERIFY].

rFin behavior:

- Store customs declaration, HS code/classification [VERIFY], customs value and exchange rate separately.
- Duty, import VAT and landed cost are not hard-coded percentages.
- Import VAT deductibility flag is set only with approved evidence and effective rule.
- Customs duty may be capitalized/expensed by approved accounting/tax rule [VERIFY].

### 5.7 Foreign contractor tax

Foreign service contract 1,000,000,000 VND.

- FCT method/rates/taxable base = [VERIFY legal text].
- If package says withholding of each component, rFin creates components separately.
- rFin MUST not divide VAT/CIT/PIT into invented percentages.
- Worked numeric example is available only after P1 supplies the method/rates.

### 5.8 Purchases without invoices

Purchases 15,000,000 VND with contract/payment/delivery evidence but missing valid invoice.

Accounting treatment:

- Temporarily post to approved purchase/schedule account [VERIFY] or hold in exception if source does not permit recognition.
- No input VAT deductibility until evidence/status is approved.
- Add to missing-invoice schedule and aging.
- CIT treatment must be assessed separately; no assumption in this BRD.

The schedule MUST show period, supplier, amount, evidence, reason, owner, due date and closure.

### 5.9 Circular 99 and Circular 133 differences

No account mapping/difference can be confirmed until official text and mapping are supplied.

| Event | Circular 99 mapping | Circular 133 mapping | Difference |
|---|---|---|---|
| Domestic purchase | [VERIFY] | [VERIFY] | [VERIFY] |
| Goods in transit | [VERIFY] | [VERIFY] | [VERIFY] |
| Landed cost | [VERIFY] | [VERIFY] | [VERIFY] |
| Import duty/import VAT | [VERIFY] | [VERIFY] | [VERIFY] |
| FCT | [VERIFY] | [VERIFY] | [VERIFY] |
| Purchase without invoice | [VERIFY] | [VERIFY] | [VERIFY] |

## 6. Journal entry matrix

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Goods receipt without invoice | Inventory/in-transit/expense/asset [VERIFY] | GR/clearing/AP [VERIFY] | Accepted quantity/value | VAT pending; CIT [VERIFY] | PO, GR, transport evidence |
| Valid domestic purchase | Inventory/expense/asset [VERIFY] | AP [VERIFY] | Invoice before-tax amount | VAT per deductibility flag [VERIFY] | Valid XML/credit invoice |
| Input VAT deductible | VAT deductible account [VERIFY] | AP or VAT clearing [VERIFY] | Approved deductible VAT | VAT schedule; CIT view separate | Valid invoice and evidence |
| Input VAT non-deductible | Expense/asset/inventory [VERIFY] | AP [VERIFY] | Approved non-deductible VAT portion | Permanent/tax difference [VERIFY] | Invoice and policy |
| Goods in transit | In-transit [VERIFY] | AP/supplier clearing [VERIFY] | Shipped-not-received amount | VAT [VERIFY]; CIT [VERIFY] | PO, transport, customs |
| Landed cost | Inventory/expense/asset [VERIFY] | AP/customs/cash/bank [VERIFY] | Approved allocated cost | Duty/import VAT treatment [VERIFY] | Freight invoice, customs declaration |
| Customs duty | Inventory/expense/asset [VERIFY] | Customs payable/AP [VERIFY] | Verified customs duty | CIT/asset treatment [VERIFY] | Customs declaration and receipt |
| Import VAT | Import VAT deductible account [VERIFY] | Customs/AP/cash [VERIFY] | Verified import VAT | Add to VAT deductibility schedule if eligible | Customs declaration, payment |
| Purchase return | AP/supplier/credit [VERIFY] | Inventory/expense/asset [VERIFY] | Approved credit before VAT | Reverse VAT/CIT [VERIFY] | Credit note and return GR |
| Supplier discount | AP/supplier [VERIFY] | Discount/clearing/inventory [VERIFY] | Approved discount | VAT/CIT adjustment [VERIFY] | Credit note/contract |
| FCT withholding | Expense/service/asset [VERIFY] | FCT payable/AP netting [VERIFY] | FCT taxable base | Withholding and return [VERIFY] | Contract/invoice/payment evidence |
| FCT cash payment | FCT payable/AP [VERIFY] | Cash/bank [VERIFY] | Withholding amount | Payment/reconciliation evidence | Bank voucher and tax receipt |
| Purchase without invoice | Approved purchase/schedule account [VERIFY] | AP/other payable/clearing [VERIFY] | Supported amount; not invented invoice | VAT no deductible flag; CIT [VERIFY] | Missing-invoice schedule and evidence |
| Return/reversal/correction | Reverse linked debit/credit [VERIFY] | Reverse linked debit/credit [VERIFY] | Original or differential | Reverse or adjust linked tax | Correction approval |

## 7. Tax impact and return mapping

| Tax area | AP behavior | Return mapping |
|---|---|---|
| VAT | Store supplier, invoice, VAT amount, signature/status and deductibility flag | VAT input schedule [VERIFY form/code/date] |
| CIT | Track expense/asset/inventory basis and non-deductible portions | CIT schedule/return [VERIFY] |
| Customs/import VAT | Link customs declaration and payment, FX and HS classification | Import tax schedule [VERIFY] |
| FCT | Store contract/service/residence and withholding component schedule | FCT declaration [VERIFY form/code] |
| Purchases without invoice | Controlled missing-invoice schedule; no auto deductible VAT | Schedule [VERIFY form/code] |
| Goods in transit | Link receipt period and ownership/accrual basis | [VERIFY] accounting/tax reconciliation |
| Foreign currency | Store original currency, FX source/rate and VND amount | FX/CIT bridge [VERIFY] |
| Related party | Tag purchase/loan/FCT event and effective relationship | Disclosure [VERIFY] |

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Vouchers and documents

- Purchase requisition/PO.
- Goods receipt voucher.
- Input invoice intake record.
- Three-way match exception.
- Purchase return/credit note.
- Import customs declaration allocation.
- Landed cost voucher.
- FCT withholding voucher.
- Purchases-without-invoice schedule.
- Supplier reconciliation statement.

Printed form names/codes and mandatory fields are [VERIFY].

### 8.2 Ledgers and reports

- AP subledger by supplier and document.
- Aging: current, 1-30, 31-60, 61-90, >90 [day bands [VERIFY]].
- Supplier statement reconciliation.
- PO open commitment and GR receiving.
- Three-way match exception.
- Invoice duplicate/invalid signature/status report.
- VAT input deductibility/non-deductible report.
- Goods in transit aging.
- Landed cost allocation and residual.
- Purchase return/credit report.
- Import duty/import VAT report.
- FCT schedule.
- Purchases without invoice schedule.
- AP-to-GL reconciliation.

### 8.3 Accounting books

Supplier ledger, purchase journal and VAT input schedule format [VERIFY].
Printed/exports must remain reproducible from source and retain original XML/PDF.

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| XML input e-invoice | Import | Approved schema, signature verifier, hash, duplicate key and authority status |
| PDF image | Optional attach | Linked to XML; no source-only assumed signature |
| PO/GR | Internal interface | PO line, GR line, price/quantity and tolerance |
| Customs declaration | Import/manual | Customs value/duty/import VAT and FX snapshot |
| Bank/cash M02 | Interface | Payment record and non-cash evidence |
| GL M01 | Interface | Control totals, dimensions, account mapping and period |
| Inventory M07 | Interface | GR/return/landed cost and quantity/value |
| Tax M10 | Export | VAT/FCT/missing-invoice schedules [VERIFY] |
| Excel/CSV | Import/export | Template version, reject file and no partial post |

Import rules:

- XML bundle must retain tenant and original file hash.
- Duplicate keys must not partially post.
- Critical parsing failure must create rejected record.
- Any manual override must be independent of maker.
- Export totals must reconcile to source and retain audit log.

## 10. Controls, audit trail and period lock

### 10.1 Controls

- Supplier and tax identity validation.
- XML signature/schema/status/duplicate/math validation.
- Three-way match and tolerance.
- Direct receipt/purchase exception.
- Goods in transit and landed cost residual.
- Purchase return linked to original.
- VAT deductibility and evidence.
- FCT method/rates date-effective.
- Missing-invoice schedule aging and closure.
- Supplier reconciliation and AP aging.
- Negative AP balance [policy may require block].
- Period lock and reopen.

### 10.2 Audit trail

Retain user, role, tenant, period, timestamp, before/after values, PO/GR/invoice links,
XML hash/signature/status, match tolerance, override reason/approver, FX snapshot,
tax flags and correction/reversal chain.

Posted invoice cannot be deleted; use reversal/correction or linked credit note.

### 10.3 Period lock

- No AP posting or VAT deductible flag change after close unless approved reopen.
- Reopen requires reason, named approver and snapshot.
- XML/status amendment after close must follow correction chain.
- Supplier reconciliation snapshot remains immutable.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-AP-001 | rFin MUST isolate supplier/AP records per tenant. | Prevent cross-client leakage. | P0/P1 BR-LG-020/021 | P0 | Given user Tenant A; When access Tenant B supplier/AP; Then denied and logged. | M12 |
| BR-AP-002 | rFin MUST support PO approval and line-level receiving. | Trace purchase commitment. | P1 BR-LG-023 | P0 | Given PO 100 units; When GR 98 units; Then open PO quantity is 2 and invoice matching uses 98. | PO/GR |
| BR-AP-003 | rFin MUST create PO amendment chain. | Preserve commercial history. | P1 BR-LG-023 | P0 | Given approved PO line 100m changed to 120m; When approved; Then original and amendment history remain visible. | BR-AP-002 |
| BR-AP-004 | rFin MUST import XML input invoices from approved schema. | Accurate structured intake. | P1 BR-LG-004/005 | P0 | Given valid XML; When imported; Then original, parsed fields and hash are retained. | XML baseline |
| BR-AP-005 | rFin MUST validate mandatory XML fields and math. | Prevent invalid invoice. | P1 BR-LG-004/009 [VERIFY] | P0 | Given total != subtotal+VAT; When imported; Then rejected and no AP line posted. | BR-AP-004 |
| BR-AP-006 | rFin MUST verify signature/certificate using approved method. | E-invoice integrity. | P1 BR-LG-005/006 [VERIFY] | P0 | Given invalid signature; When submit; Then no posting and status Invalid. | BR-AP-004 |
| BR-AP-007 | rFin MUST distinguish valid, invalid and unknown seller/status. | Avoid unsupported deduction. | P1 BR-LG-004 [VERIFY] | P0 | Given unknown status and no authority result; When posting; Then deductible VAT blocked pending reviewer. | BR-AP-006 |
| BR-AP-008 | rFin MUST detect duplicate invoice. | Prevent duplicate AP/VAT. | P1 BR-LG-004/023 [VERIFY] | P0 | Given same tenant/seller/template/serial/number; When import; Then duplicate exception and second line blocked. | BR-AP-004 |
| BR-AP-009 | rFin MUST three-way match PO/GR/invoice. | Purchasing and accounting control. | P1 BR-LG-023 [VERIFY] | P0 | Given PO 100m, GR 98m and invoice 98m; When tolerance passes; Then match eligible. | BR-AP-002/004 |
| BR-AP-010 | rFin MUST block match above approved tolerance. | Prevent unauthorized value. | P1 [VERIFY] | P0 | Given PO 100m, invoice 101m and 0.5% tolerance [VERIFY]; When submitted; Then match exception. | BR-AP-009 |
| BR-AP-011 | rFin MUST require independent override approval. | SoD. | P1 BR-LG-018/023 | P0 | Given maker requests match override; When same maker approves; Then denied. | BR-AP-010 |
| BR-AP-012 | rFin MUST create goods-in-transit until receipt. | Recognize shipment accurately. | P1 [VERIFY] | P0 | Given shipped 200m not received; When period close; Then in-transit report is separate and reconciled. | PO/GR |
| BR-AP-013 | rFin MUST allocate landed cost to approved basis and residual control. | Accurate landed cost. | P1 [VERIFY] | P0 | Given 600m/400m lines and 50m freight; When allocated; Then 30m/20m and zero residual. | M07 |
| BR-AP-014 | rFin MUST block landed-cost allocation with zero denominator or unapproved basis. | Avoid arbitrary cost. | P1 [VERIFY] | P0 | Given total allocation basis zero; When run; Then block. | BR-AP-013 |
| BR-AP-015 | rFin MUST link purchase return to original invoice/PO/GR. | Preserve amendment chain. | P1 BR-LG-023 | P0 | Given return 9m from 30m original; When posted; Then original and credit links visible. | Invoice master |
| BR-AP-016 | rFin MUST support supplier discount/rebate/cash discount. | Correct AP/tax amount. | P1 [VERIFY] | P1 | Given approved 1m credit; When matched; Then AP decreases 1m and VAT/CIT effect follows verified rule. | Invoice master |
| BR-AP-017 | rFin MUST import customs declaration and import VAT/duty separately. | Import accounting. | P1 [VERIFY] | P0 | Given customs duty 100m and import VAT 110m [figures examples]; When imported; Then duty and import VAT remain separate evidence. | Customs interface |
| BR-AP-018 | rFin MUST require approved customs classification/duty/VAT package. | Avoid invented tax. | P1 [VERIFY] | P0 | Given missing HS/duty package; When post; Then block tax calculation and show missing field. | BR-AP-017 |
| BR-AP-019 | rFin MUST support foreign supplier and FCT withholding components. | Foreign contractor tax control. | P1 BR-LG-013 [VERIFY] | P0 | Given foreign contract; When tax package missing; Then block FCT conclusion and retain pending. | Supplier/FCT |
| BR-AP-020 | rFin MUST calculate FCT only from date-effective package. | Prevent wrong withholding. | P1 BR-LG-013 [VERIFY] | P0 | Given pre-effective contract posting; When rate package unavailable; Then block or apply previous verified package explicitly. | BR-AP-019 |
| BR-AP-021 | rFin MUST maintain purchases-without-invoice schedule. | Control missing evidence. | P1 [VERIFY] | P0 | Given purchase 15m no valid invoice; When posted to approved schedule; Then VAT deductible flag is pending/non-deductible per verified rule. | Evidence master |
| BR-AP-022 | rFin MUST age missing-invoice purchases and set closure owner/due date. | Follow up missing evidence. | P1 [VERIFY] | P1 | Given 45-day aged unsupported purchase; When month-end; Then schedule escalates to chief accountant. | BR-AP-021 |
| BR-AP-023 | rFin MUST support supplier aging and reconciliation. | AP control. | P1 BR-LG-022/024 [VERIFY] | P0 | Given supplier statement 100m and AP 98m plus 2m unmatched; When reconciled; Then difference 2m identified. | AP subledger |
| BR-AP-024 | rFin MUST provide input VAT deductibility flags. | VAT reporting and audit. | P1 BR-LG-009 [VERIFY] | P0 | Given valid XML and deductible evidence; When approved; Then deductible; when evidence missing; Then pending. | Invoice master |
| BR-AP-025 | rFin MUST prevent final VAT deduction on invalid signature/status or duplicate. | Compliance. | P1 BR-LG-004/006/009 | P0 | Given invalid signature and duplicate; When approval attempted; Then VAT deduction blocked. | BR-AP-006/008 |
| BR-AP-026 | rFin MUST prevent negative supplier payment after AP settlement [policy verify]. | AP balance control. | P1 [VERIFY] | P0 | Given AP 10m and credit/return 12m; When not approved; Then block negative or refund exception. | Supplier ledger |
| BR-AP-027 | rFin MUST not delete posted AP invoice. | Audit trail. | P1 BR-LG-023/024 | P0 | Given posted invoice; When delete; Then denied; reversal/credit available. | M01 |
| BR-AP-028 | rFin MUST block posting in locked period. | Period control. | P1 BR-LG-024 | P0 | Given period closed; When invoice 2028-01-31 posted; Then locked-period rejection. | M01 |
| BR-AP-029 | rFin MUST support reopened-period correction with original snapshot. | Amendment audit. | P1 BR-LG-022/024 | P0 | Given reopened invoice; When corrected; Then original, amendment and approver remain. | BR-AP-027/28 |
| BR-AP-030 | rFin MUST export XML-to-AP and VAT control totals. | Return reconciliation. | P1 BR-LG-022 [VERIFY] | P1 | Given 100 invoices; When export; Then source count/total/line VAT total reconcile to AP/VAT report. | BR-AP-004/024 |
| BR-AP-031 | rFin MUST preserve the correction chain when a supplier replaces a historical invoice. | Prevent duplicate or unsupported input-VAT treatment across invoice-rule transitions. | Circular 91/2026/TT-BTC Art.24(2), effective 01/07/2026; Decree 254/2026/NĐ-CP Art.43(1) | P0 | Given one supplier invoice and its replacement plus written agreement; When the replacement is imported; Then the original, agreement, replacement, issue date and applicable transition path are linked, the prescribed replacement reference text is preserved where required, and the original is not counted again in AP/VAT totals. | BR-AP-004/008/024 |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M03-001 | E-invoice XML schema, signature verification, seller status and authority interface | Circular 91/2026/TT-BTC Art.3-4 confirms XML invoice structure and identifiers; third-party integration model is confirmed, but the provider is not yet named and its interface schema, signature vectors and seller-status service remain required. | Critical |
| VFY-M03-002 | Duplicate invoice key, current correction statuses and provider amendment/replacement interface | Circular 91/2026/TT-BTC Art.10(1)-(7), Art.24(2), effective 01/07/2026, maps current correction branches and specified historical chains; obtain duplicate-key policy, provider status values and interface behavior from the selected third-party provider. | Critical |
| VFY-M03-003 | Three-way match tolerances and approval thresholds | Company policy plus accounting baseline | High |
| VFY-M03-004 | Goods-in-transit recognition and period-end treatment | Accounting/tax instruments | Critical |
| VFY-M03-005 | Landed-cost allocation basis, rounding and residual | Accounting/tax policy | High |
| VFY-M03-006 | Customs HS/duty/import VAT rates and effective dates | Customs/tax baseline | Critical |
| VFY-M03-007 | Foreign contractor tax method, components and rates | P1 BR-LG-013 official text | Critical |
| VFY-M03-008 | Purchases-without-invoice recognition, schedule and closure | P1 tax/accounting text | Critical |
| VFY-M03-009 | Input VAT deductibility conditions and split/non-deductible treatment | P1 BR-LG-009 official text | Critical |
| VFY-M03-010 | Supplier aging bands and due-date calculation | Company policy; legal effective date | Medium |
| VFY-M03-011 | PO/GR/invoice printed forms and numbering | P1/official forms | High |
| VFY-M03-012 | Account mapping TT99/TT133 for all AP journal entries | Approved chart package | Critical |
| VFY-M03-013 | Return/discount VAT and CIT adjustment method | P1 invoice/tax text | High |
| VFY-M03-014 | Related-party purchase and FCT disclosure | P1 BR-LG-015 | High |

