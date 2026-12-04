# M04 - Accounts Receivable

## 1. Objective, scope, out of scope

### 1.1 Objective

Quan ly quotation-to-collection, revenue recognition, customer invoice, cash-register invoice,
output invoice lifecycle, collection, credit limit, aging, agency sales, deposits, provider
integration va doubtful debt provision.

### 1.2 Scope

- Quotation, sales contract/order, delivery/completion and collection.
- Revenue recognition based on accounting evidence and separate invoice-timing rules.
- Output e-invoice under the applicable Decree 254/2026 text [VERIFY: articles, clauses, effective date].
- All applicable invoice types and symbols: electronic, cash-register, unprocessed [VERIFY],
  and adjustment/replacement/error notice workflows.
- Invoice adjustment/replacement, cancellation/error notice and provider status synchronization.
- Discounts, promotions, sales returns and credit notes.
- Agency sales, principal/agent and commission treatment [VERIFY].
- Customer deposits, prepayment, advance receipt and application to invoices.
- Provider integration by file export or on-demand connection, retry and idempotency.
- Credit limit, aging, customer reconciliation and doubtful debt provision.

### 1.3 Out of scope

- POS/retail operation beyond cash-register invoice intake/export [watch item].
- Inventory issuance and valuation detail -> M06/M07.
- Input VAT/AP supplier invoice -> M03.
- CIT/financial statement provision policy not supplied -> M10/M01.
- Banking, insurance, securities and household/micro invoicing.
- Permanent public invoice portal or provider exposure; on-premise controlled connection only.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve AR policy, credit limits and high-risk overrides | Cannot approve own sale and collection |
| Chief accountant | Revenue policy, invoice approval, doubtful provision and reopen | Cannot approve own transaction under strict SoD |
| Client-facing accountant | Prepare quotation, invoice, settlement, credit note and aging action | Cannot issue final invoice or approve own collection adjustment |
| Sales staff | Create quotation/order and customer request | Cannot create invoice from unauthorized price/credit change |
| Client director | Approve quotation, credit limit and material discount | Cannot alter posted invoice/evidence |
| Cashier | Receive collection/cash and issue cash-register invoice if delegated | Cannot change invoice tax/VAT or AR master |
| Auditor | Read-only invoice/AR/evidence/provision | Cannot edit/delete |
| Tax officer consumer | Receive approved invoice/tax output package | No direct AR edit |
| System admin | Provider integration, role and infrastructure | Cannot approve invoice or accounting |

### 2.1 Segregation of duties

| Action | Maker | Checker/approver | Hard block |
|---|---|---|---|
| Quotation/contract | Sales/accounting | Director/chief accountant by threshold | Unauthorized price/discount blocked |
| Revenue posting | Accountant | Chief accountant | Maker cannot approve own close-sensitive entry |
| Output invoice | Accountant/cashier | Authorized invoice issuer/reviewer | Invalid status/signature/duplicate cannot issue |
| Cash-register invoice | Cashier | Independent review/policy approval | Cashier cannot alter fiscal configuration |
| Invoice adjustment/replacement | Accountant | Chief accountant | Same-period linked correction required |
| Collection/application | Accountant/cashier | Independent reviewer | Maker cannot reconcile own material collection |
| Credit limit override | Sales/accountant | Director/chief accountant | Auto block if no approval |
| Doubtful provision | Accountant | Chief accountant/director | Unsupported provision blocked |
| Provider synchronization | Integration operator | Independent reviewer | Retry cannot create duplicate provider invoice |

## 3. Process flow

### 3.1 Quotation to collection

```mermaid
flowchart TD
  A[Quotation/contract/order] --> B{Credit and approval valid?}
  B -->|No| X1[Exception/approval queue]
  X1 --> B
  B -->|Yes| C[Delivery/service completion evidence]
  C --> D{Revenue recognized?}
  D -->|No| E[Hold recognition/record contract or deposit]
  D -->|Yes| F[Create output invoice]
  F --> G{Invoice timing and type valid?}
  G -->|No| X2[Exception]
  G -->|Yes| H[Issue/submit through provider]
  H --> I[Provider status and receipt]
  I --> J[Post AR/output VAT]
  J --> K[Customer collection]
  K --> L[Apply receipt/deposit; reconcile and close]
```

### 3.2 Revenue recognition vs invoice timing

```mermaid
sequenceDiagram
  actor Sales
  actor CA as Client-facing accountant
  actor CPA as Chief accountant
  participant rFin
  participant Invoice as Invoice provider

  Sales->>rFin: Contract/order/delivery/completion evidence
  rFin->>rFin: Determine accounting recognition basis [VERIFY standard/policy]
  rFin-->>CA: Recognition draft and invoice timing check
  CA->>rFin: Prepare accounting revenue and VAT/invoice draft separately
  CPA->>rFin: Approve revenue/VAT timing if policy requires
  rFin->>Invoice: Issue by effective invoice timing rule
  Invoice-->>rFin: Accepted/rejected/replacement status
  rFin->>rFin: Reconcile revenue, VAT, invoice and AR
```

### 3.3 Adjustment and replacement

```mermaid
flowchart TD
  P[Accepted original invoice] --> E{Issue error or transaction change?}
  E -->|Invoice error notice| N[Create error notice]
  E -->|Adjustment| A[Create linked adjustment invoice]
  E -->|Replacement| R[Create replacement invoice and cancel/invalid link]
  E -->|Return/discount| C[Create linked credit/deduction invoice]
  N --> V[Validate status and tax effect]
  A --> V
  R --> V
  C --> V
  V --> W[Independent approval]
  W --> H[Submit to provider]
  H --> I{Accepted?}
  I -->|No| X[Retry/exception]
  I -->|Yes| Z[Update original, AR, VAT and audit chain]
```

### 3.4 Provider integration

```mermaid
sequenceDiagram
  actor User
  participant rFin
  participant Queue
  participant Provider

  User->>rFin: Create invoice submission
  rFin->>rFin: Generate idempotency key = tenant+invoice UUID+version
  rFin->>Queue: Store pending payload and retry policy
  Queue->>Provider: Submit controlled connection/export
  alt Success
    Provider-->>Queue: Accepted receipt/status/number
    Queue->>rFin: Persist status and ack
  else Timeout/reject
    Provider-->>Queue: Reject/error or no response
    Queue->>rFin: Increment retry, preserve same idempotency key
  end
  rFin->>rFin: Never silently create duplicate or change invoice number
```

### 3.5 Collection, deposit and AR aging

```mermaid
flowchart LR
  A[Customer payment] --> B[Match to customer and amount]
  B --> C{Specific invoice or deposit?}
  C -->|Deposit| D[Customer advance]
  C -->|Invoice| E[Apply to open invoice]
  D --> F[Later invoice; apply deposit]
  E --> G[Update AR balance]
  F --> G
  G --> H[Reconcile to M02 bank/cash]
  H --> I[Age open items and provision]
```

## 4. Master data and field list

### 4.1 Customer master

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | Owning company | Yes | Active tenant and user scope | P0 tenancy |
| Customer code/name | Customer identity | Yes | Unique within tenant | P1 [VERIFY] |
| Tax code | Customer tax registration | Conditional | Format [VERIFY]; required for applicable invoice | P1 BR-LG-004/007 [VERIFY] |
| Invoice name/address | Buyer identity on invoice | Conditional | Required fields by invoice type [VERIFY] | P1 BR-LG-004 [VERIFY] |
| Payment terms | Due date basis | Yes | Effective date; non-negative periods | P1 [VERIFY] |
| Credit limit | Approved exposure cap | Yes | VND amount; default 0 if policy | Internal control [VERIFY] |
| Currency | Customer transaction currency | Yes | Eligible currency/FX package [VERIFY] | P1 BR-LG-017 [VERIFY] |
| Tax/VAT profile | Output VAT treatment | Yes | Date-effective profile | P1 BR-LG-009 [VERIFY] |
| Bank/cash method | Collection preference | Conditional | Controlled list | P1 [VERIFY] |
| Agency sales flag | Principal/agent relationship | Conditional | Approved agency agreement/profile | P1 [VERIFY] |
| Related-party flag | Disclosure relationship | Conditional | Effective relationship master | P1 BR-LG-015 [VERIFY] |

### 4.2 Quotation and order

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Quotation number/version | Sales proposal | Yes | Unique; version chain | P1 [VERIFY] |
| Customer | Quoted buyer | Yes | Active/effective | P1 [VERIFY] |
| Valid-to date | Offer validity | Yes | >= quotation date | P1 [VERIFY] |
| Currency/FX | Quote currency | Yes | Approved rate if foreign currency | P1 BR-LG-017 [VERIFY] |
| Item/service | Sold object | Yes | Valid item/service master | P1 [VERIFY] |
| Quantity/price/discount | Commercial line | Yes | Quantity >=0; discount rule | P1 [VERIFY] |
| VAT profile | Output VAT line | Yes | Date-effective | P1 BR-LG-009 [VERIFY] |
| Approval | Director/chief accountant | Conditional | Threshold and SoD | P1 BR-LG-018 |

### 4.3 Invoice master

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Invoice type | Applicable output invoice category | Yes | Controlled list [VERIFY] | Decree 254/2026 [VERIFY articles/clauses] |
| Symbol | Series/symbol | Yes | Active, tenant and effective period | Decree 254/2026 [VERIFY] |
| Invoice number | Sequential number | Yes | Unique provider/tenant/type/symbol | Decree 254/2026 [VERIFY] |
| Invoice date | Issue/accounting tax date [separate fields if rule differs] | Yes | Effective timing rule [VERIFY] | Decree 254/2026 [VERIFY] |
| Document date | Contract/delivery/completion date | Yes | Evidence date; separate from invoice date | P1 CON-003 |
| Buyer ID/name/address/tax code | Buyer identity | Conditional | Fields required by invoice type [VERIFY] | Decree 254/2026 [VERIFY] |
| Seller identity | Tenant identity | Yes | Match company profile | P1 BR-LG-004 [VERIFY] |
| Line description/quantity/unit price | Sold item/service | Yes | Math and approved item | P1 [VERIFY] |
| Before-tax/VAT/total | Invoice totals | Yes | Subtotal + VAT = total [precision VERIFY] | P1 BR-LG-009 [VERIFY] |
| Adjustment/replacement link | Amendment chain | Conditional | Linked original and provider status | P1 BR-LG-004 [VERIFY] |
| Error notice | Invoice error reason/document | Conditional | Approved notice content/process [VERIFY] | Decree 254/2026 [VERIFY] |
| Provider status | Draft/pending/accepted/rejected/void | Yes | Controlled status; provider receipt | P1 BR-LG-004 [VERIFY] |
| Idempotency key | Integration uniqueness | Yes | Tenant + invoice UUID + version | Internal control |

### 4.4 Cash-register invoice

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Cash-register device/terminal | Source device | Yes | Approved device/config | Decree 254/2026 [VERIFY] |
| Shift/session | Cashier shift | Yes | Sequential, open/closed status | P1 [VERIFY] |
| Transaction ID | Device/pos transaction | Yes | Unique provider and device | P1 [VERIFY] |
| Buyer | Individual/company | Conditional | Buyer fields only if required | Decree 254/2026 [VERIFY] |
| Symbol/number/status | Fiscal identity | Yes | Controlled by series/status | Decree 254/2026 [VERIFY] |
| Payment method | Cash/card/transfer/other | Yes | Reconcile to M02 | P1 [VERIFY] |
| Original/adjustment link | Amendment chain | Conditional | Linked and accepted before reissue | Decree 254/2026 [VERIFY] |

### 4.5 Credit, aging and doubtful debt

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Open invoice/age | Due date and unpaid amount | Yes | Aging as of cut-off date | P1 [VERIFY] |
| Credit exposure | Open invoice + approved deposit/other exposure | Yes | <= credit limit or override | P2/P1 control |
| Collection promise | Customer expected date | Conditional | >= current date [policy] | P1 [VERIFY] |
| Doubtful-debt schedule | Provision candidate | Conditional | Verified criteria and age | P1 BR-LG-010 [VERIFY] |
| Provision amount | Accounting/tax view | Conditional | Formula from approved policy/text | P1 BR-LG-010 [VERIFY] |
| Write-off | Approved bad-debt closure | Conditional | Legal support and SoD | P1 [VERIFY] |

## 5. Business rules, calculations and worked numeric examples

### 5.1 Core rules

1. rFin MUST maintain separate fields for accounting revenue date and invoice issue date.
2. rFin MUST use Decree 254/2026 only after the supplied text is loaded and article/clauses verified.
3. rFin MUST use effective invoice types and symbol ranges approved by the provider/authority [VERIFY].
4. rFin MUST block duplicate invoice number/type/symbol/provider submission.
5. rFin MUST preserve original invoice, adjustment, replacement, error notice and credit chain.
6. rFin MUST calculate VAT, revenue and AR separately for accounting and tax views [VERIFY tax rule].
7. rFin MUST apply credit limit before confirming quotation/order delivery or invoice [threshold policy].
8. rFin MUST aggregate and allocate collections/partial payments with 1 VND residual control [VERIFY].
9. rFin MUST not recognize revenue merely because an invoice exists, or invoice merely because
   revenue recognition occurs, if timing differs under the verified accounting/tax instrument.
10. rFin MUST support agency sales only after principal/agent basis is configured [VERIFY].
11. rFin MUST treat deposits as liability/advance until applied unless verified revenue rule differs.
12. rFin MUST prevent provider retry from creating duplicate invoice or changing accepted number.

### 5.2 Revenue recognition vs invoice timing

Service contract value 120,000,000 VND before VAT.

- Accounting recognition: 40,000,000 VND in January, 40,000,000 VND in February,
  40,000,000 VND in March if approved evidence supports monthly performance [VERIFY].
- Invoice timing: separate invoice issuance date can be January 31 or contract milestone [VERIFY under Decree 254/2026].
- VAT/tax timing: separate from accounting recognition [VERIFY].

Example AR/VAT posting cannot be fixed without the approved standard/rule:

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| January service recognition | Contract asset/AR or approved account [VERIFY] | Revenue [VERIFY] | 40,000,000 VND | Tax timing separate [VERIFY] | Contract, monthly completion evidence |
| January invoice issue | AR/customer [VERIFY] | Output VAT/revenue bridge [VERIFY] | 40,000,000 VND plus VAT [VERIFY] | VAT per Decree 254/2026 [VERIFY] | Invoice/acknowledgment |

This demonstrates the two views; it is not a declaration of the article or mapping.

### 5.3 Worked numeric example: collection allocation

Open invoices:

- INV-001 60,000,000 VND due 15-Jan-2028.
- INV-002 40,000,000 VND due 31-Jan-2028.

Collection 75,000,000 VND:

- Allocate oldest first by approved policy:
  - INV-001 60,000,000 VND -> zero.
  - INV-002 15,000,000 VND -> 25,000,000 VND outstanding.

If customer-specific instruction differs, rFin must honor approved application and retain audit trail.
If foreign-currency, use approved FX source [VERIFY].

### 5.4 Deposit

Customer deposit 30,000,000 VND.

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Receipt | Bank/cash [VERIFY] | Customer deposit/advance [VERIFY] | 30,000,000 VND | VAT effect only if verified rule [VERIFY] | Bank/cash evidence |
| Apply to invoice 100m | Customer advance [VERIFY] | AR [VERIFY] | 30,000,000 VND | No duplicate VAT if deposit/VAT timing [VERIFY] | Deposit and invoice |

### 5.5 Agency sales

Agency case: rFin tenant sells for principal and receives 220,000,000 VND gross.
Commission [VERIFY] = 20,000,000 VND.
Net remitted to principal = 200,000,000 VND.

Accounting/tax treatment depends on whether rFin is principal or agent [VERIFY]:

- Principal view: gross revenue and supplier/agency cost [VERIFY].
- Agent view: commission revenue and principal settlement [VERIFY].
- rFin must not select principal/agent solely from title; contract and legal/tax baseline control.

### 5.6 Adjustment/replacement

Original invoice total 110,000,000 VND, of which before-VAT 100m and VAT 10m [example only].

Error: quantity should be 9 instead of 10.

- Adjustment/replacement value is 10,000,000 VND before VAT and 11,000,000 VND total [illustrative].
- VAT adjustment = [VERIFY rate and adjustment method].
- Original may remain visible but new net AR is approved differential.
- The provider's replacement/error workflow must follow Decree 254/2026 [VERIFY].

### 5.7 Doubtful debt provision

Open receivable 500,000,000 VND.
Illustrative aging:

- 30 days: 300m
- 60 days: 150m
- 90+ days: 50m

rFin cannot apply a statutory or policy provision rate until supplied.

Required behavior:

- Calculate only from approved aging band and date-effective provision rule [VERIFY].
- Separate temporary/permanent tax treatment from accounting provision [VERIFY].
- Preserve base, percentage/rule version, approval and period.

Worked formula if a future approved rule states 10% on 90+ days:

- Provision = 50,000,000 x 10% = 5,000,000 VND.
- It is an illustrative formula only, not a regulatory conclusion.

### 5.8 Circular 99 and 133 differences

No mapping or accounting treatment is confirmed until official regime text and chart mapping are supplied.

| Event | Circular 99 | Circular 133 | Difference |
|---|---|---|---|
| Revenue/AR | [VERIFY] | [VERIFY] | [VERIFY] |
| Invoice timing output VAT | [VERIFY] | [VERIFY] | [VERIFY] |
| Deposit | [VERIFY] | [VERIFY] | [VERIFY] |
| Agency sales | [VERIFY] | [VERIFY] | [VERIFY] |
| Doubtful debt provision | [VERIFY] | [VERIFY] | [VERIFY] |
| Sales return/discount | [VERIFY] | [VERIFY] | [VERIFY] |

## 6. Journal entry matrix

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Revenue recognized, invoice not issued | Contract asset/AR or approved account [VERIFY] | Revenue [VERIFY] | Approved recognition amount | Revenue/VAT timing separate [VERIFY] | Contract/delivery/completion evidence |
| Invoice issued | Customer/AR [VERIFY] | Revenue/output VAT/revenue bridge [VERIFY] | Invoice before-tax + VAT | Output VAT per Decree 254/2026 [VERIFY] | Accepted/issued invoice |
| Collection against invoice | Cash/bank [VERIFY] | Customer/AR [VERIFY] | Collection amount | No duplicate revenue/VAT; evidence [VERIFY] | Receipt and bank/cash evidence |
| Customer deposit | Cash/bank [VERIFY] | Customer advance [VERIFY] | Deposit amount | VAT effect [VERIFY] | Receipt/deposit agreement |
| Deposit applied | Customer advance [VERIFY] | Customer/AR [VERIFY] | Applied amount | Duplicate VAT prevention [VERIFY] | Invoice and deposit application |
| Sales discount/credit | Sales discount/revenue/clearing [VERIFY] | Customer/AR [VERIFY] | Approved adjustment | VAT adjustment [VERIFY] | Credit/deduction invoice |
| Promotion free item | [VERIFY accounting/tax treatment] | [VERIFY] | Cost/value/discount basis | VAT/CIT [VERIFY] | Promotion policy and invoice |
| Sales return | Revenue/sales return/AR adjustment [VERIFY] | Inventory/expense/AR [VERIFY] | Approved return amount | Reverse VAT and revenue [VERIFY] | Credit invoice, return receipt |
| Agency principal view | AR/agent receivable [VERIFY] | Gross revenue and agency payable [VERIFY] | Gross amount | Output VAT [VERIFY] | Agency contract and settlement |
| Agency agent view | Agency receivable/net settlement [VERIFY] | Commission income [VERIFY] | Commission amount | Tax basis [VERIFY] | Agency contract and settlement |
| Doubtful provision | Provision expense [VERIFY] | Provision for doubtful debt [VERIFY] | Approved formula | Tax deductibility [VERIFY] | Aging and policy |
| Bad debt write-off | Provision/doubtful debt expense [VERIFY] | Customer/AR [VERIFY] | Approved written-off amount | CIT evidence [VERIFY] | Approval and legal evidence |
| Invoice adjustment/replacement | AR/revenue/output VAT or linked accounts [VERIFY] | Linked adjustment accounts [VERIFY] | Differential/adjusted amount | Decree 254/2026 and VAT rule [VERIFY] | Adjustment/replacement/error notice |

## 7. Tax impact and return mapping

| Tax area | AR behavior | Return mapping |
|---|---|---|
| VAT | Separate invoice, delivery/recognition and VAT timing; provider status is evidence | Output VAT schedule [VERIFY form/code] |
| CIT | Separate accounting revenue, tax revenue, bad-debt provision and permanent/temporary differences | CIT schedule/return [VERIFY] |
| Invoice | Maintain type, symbol, number, issue date, status and amendment chain | Invoice ledger/report [VERIFY form] |
| Cash-register | Retain device/session/transaction and export reconciliation | Cash-register invoice register [VERIFY] |
| Agency sales | Separate principal/agent basis and settlement | VAT/CIT/agency schedule [VERIFY] |
| Deposit | Preserve advance, application and VAT timing | AR/deposit reconciliation [VERIFY] |
| Credit provision | Calculate only by approved aging/basis and provider/document evidence | CIT/tax reconciliation [VERIFY] |

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Vouchers/documents

- Quotation and sales contract/order.
- Delivery/completion certificate.
- Output invoice and invoice PDF/XML.
- Cash-register invoice.
- Adjustment/replacement invoice.
- Error notice.
- Credit note/deduction invoice.
- Sales return record.
- Collection receipt.
- Deposit receipt/application.
- Agency settlement.
- Doubtful provision/workpaper and write-off approval.

Form names/codes and layouts are [VERIFY].

### 8.2 Ledgers and reports

- Sales ledger.
- Customer subledger.
- Open AR by invoice and aging.
- Quotation/order pipeline.
- Revenue recognition report.
- Invoice status/type/symbol register.
- Cash-register shift/device report.
- Adjustment/replacement/error notice report.
- Discount/promotion/return report.
- Agency sales/commission report.
- Customer deposit report.
- Credit limit/overdue exposure.
- Provider submission queue/retry.
- Customer reconciliation.
- Doubtful debt provision and tax reconciliation.
- Revenue-to-invoice-to-VAT reconciliation.

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| E-invoice provider | Export/on-demand connection | Idempotency key, retry, timeout, status and ack |
| File export | Export/import | Signed/approved file, checksum, control totals, provider result |
| Cash-register provider/device | On-demand/export | Device/session/transaction, duplicate and void chain |
| M01 GL | Bidirectional control | Revenue, AR, VAT, provision posting and control totals |
| M02 Cash | Interface | Receipt, deposit, collection and bank reconciliation |
| M06/M07 | Interface | Delivery/returns/inventory cost |
| CRM/order system | Import | Quotation/order/customer/price and approved master mapping |
| Tax schedule M10 | Export | Output invoice/VAT/agency/revenue data [VERIFY] |

### 9.1 Retry and idempotency

- Same invoice payload and idempotency key for every retry.
- No new invoice number or provider submission ID on retry.
- Retry with exponential/backoff policy [VERIFY maximum count].
- Timeout response stays Pending/Unknown, never assumes Accepted.
- Provider acknowledgement is persisted immutably.
- Duplicate detection also compares tenant, type, symbol, number and provider message.
- Rejected invoice remains rejected; correction creates linked amendment, not silent reuse.

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Customer, credit limit and duplicate invoice control.
- Type/symbol/number effective control.
- Provider signature/status/receipt and retry.
- Invoice math and VAT profile.
- Invoice timing and revenue-recognition separation.
- Cash-register device/session/transaction control.
- Deposit application and 1 VND residual.
- Agency principal/agent evidence.
- Aging and doubtful provision approval.
- Adjustment/replacement/error notice amendment chain.
- Period lock/reopen.

### 10.2 Audit trail

Retain tenant, period, user/role, timestamp, before/after values, quote/order/delivery source,
invoice XML/PDF, provider receipt/status, idempotency key, retry history, adjustment/replacement
chain, collection application, provision basis and approvers.

Posted invoice cannot be deleted; use provider-approved adjustment/replacement/error notice.

### 10.3 Period lock

- No posting or provider-issued invoice in a closed period except approved reopen.
- Invoice issue date, provider status and accounting posting date are snapshots.
- Reopening preserves original and amended reporting.
- Deferred provider confirmation does not bypass period lock.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-AR-001 | rFin MUST isolate customer/AR records per tenant. | Prevent cross-client exposure. | P0/P1 BR-LG-020/021 | P0 | Given Tenant A; When user queries Tenant B; Then denied and logged. | M12 |
| BR-AR-002 | rFin MUST support quotation to order/delivery/collection. | Complete sales cycle. | P1 BR-LG-023 | P0 | Given approved quote; When converted; Then original quote, order and delivery links remain. | Sales master |
| BR-AR-003 | rFin MUST keep revenue recognition date separate from invoice issue date. | Revenue/tax timing can differ. | P1 CON-003 [VERIFY] | P0 | Given recognition 31-Jan and invoice 02-Feb; When close; Then separate dates and reconciliation. | M01 |
| BR-AR-004 | rFin MUST use Decree 254/2026 timing only from verified text. | Avoid invented issuance deadlines. | Decree 254/2026 [VERIFY article/clause/effective date] | P0 | Given supplied text absent; When invoice timing validated; Then pending/VERIFY and no hard-coded deadline. | P1 |
| BR-AR-005 | rFin MUST support all applicable invoice types and symbols through controlled master. | Prevent wrong invoice category. | Decree 254/2026 [VERIFY] | P0 | Given active symbol S1; When symbol S2 is outside effective range; Then blocked. | Provider master |
| BR-AR-006 | rFin MUST enforce unique invoice number/type/symbol. | Prevent duplicate issue. | P1 BR-LG-004/023 [VERIFY] | P0 | Given duplicate key; When issue requested; Then blocked or existing invoice returned. | BR-AR-005 |
| BR-AR-007 | rFin MUST support cash-register invoice type and shift/device. | Cash sale control. | Decree 254/2026 [VERIFY] | P0 | Given device D1 shift S1; When invoice I1 posts; Then device/session/status retained. | Cash register |
| BR-AR-008 | rFin MUST link cash-register collection to M02. | Reconcile sales and cash. | P1 BR-LG-023/024 | P0 | Given 10m cash sales; When shift closes; Then M02 cash and AR show 10m unless refund/discount verified. | M02 |
| BR-AR-009 | rFin MUST support adjustment/replacement/error notice. | Invoice correction compliance. | Decree 254/2026 [VERIFY] | P0 | Given accepted original; When replacement requested; Then original, link and provider status remain. | Invoice master |
| BR-AR-010 | rFin MUST not delete or reuse an accepted invoice number silently. | Preserve official record. | P1 BR-LG-004/023 [VERIFY] | P0 | Given delete accepted invoice; When attempted; Then denied and adjustment workflow offered. | BR-AR-009 |
| BR-AR-011 | rFin MUST support sales discounts/promotions/returns. | Correct revenue, VAT and inventory. | P1 [VERIFY] | P0 | Given 10m before-tax return; When credit posted; Then AR/revenue/VAT reduce and original remains. | M06/M07 |
| BR-AR-012 | rFin MUST support agency principal/agent profiles. | Prevent wrong revenue/VAT. | P1 [VERIFY] | P0 | Given agency contract with unknown role; When invoice created; Then block until chief accountant confirms. | Agency master |
| BR-AR-013 | rFin MUST support customer deposits and application. | Avoid advance/AR duplication. | P1 [VERIFY] | P0 | Given 30m deposit applied 30m invoice; When posted; Then advance decreases 30m and AR increases/application net is no duplicate. | M02/M01 |
| BR-AR-014 | rFin MUST enforce credit limit unless approved override. | Credit risk control. | P2 internal control | P0 | Given limit 100m and open exposure 95m, order 10m; When confirm; Then block without approval. | Customer master |
| BR-AR-015 | rFin MUST support partial and full collection allocation. | Customer ledger accuracy. | P1 BR-LG-023 [VERIFY] | P0 | Given 75m applied to 60m+40m; When oldest-first policy; Then 60m closed and 15m applied to second. | M02 |
| BR-AR-016 | rFin MUST use 1 VND residual and approved rounding. | Prevent unallocated residual. | P1 [VERIFY] | P0 | Given allocation total differs by 1 VND; When submit; Then approved residual or block. | BR-AR-015 |
| BR-AR-017 | rFin MUST generate aging by due date/cut-off [bands VERIFY]. | Collection management. | P1 [VERIFY] | P0 | Given invoice due 31-Jan, cut-off 15-Feb; When report; Then 15+ day aging or approved band [VERIFY]. | Due-date master |
| BR-AR-018 | rFin SHOULD calculate doubtful-debt schedule. | Provision control. | P1 BR-LG-010 [VERIFY] | P1 | Given 50m 90+ exposure and approved 10% sample rule; When month-end; Then 5m provision; before baseline, HOLD. | Accounting policy |
| BR-AR-019 | rFin MUST keep accounting provision separate from tax CIT treatment. | Temporary/permanent difference. | P1 CON-002 | P0 | Given provision 5m but tax limit 0m [illustrative]; When reconciliation run; Then accounting/tax difference visible. | BR-AR-018 |
| BR-AR-020 | rFin MUST retain bad-debt write-off approval and evidence. | Audit control. | P1 [VERIFY] | P0 | Given unapproved write-off; When submit; Then block. | Provision |
| BR-AR-021 | rFin MUST integrate output provider through file or on-demand connection. | Operational flexibility. | P1 BR-LG-004/021 | P0 | Given file mode; When export; Then checksum/control totals/ack retained. | Provider |
| BR-AR-022 | rFin MUST use idempotency for every provider retry. | Prevent duplicate invoices. | P1 BR-LG-004/023 | P0 | Given timeout retry 3 times; When same payload; Then provider one logical invoice and same key. | BR-AR-021 |
| BR-AR-023 | rFin MUST retain unknown/pending provider status. | Avoid false accepted conclusion. | P1 BR-LG-004 [VERIFY] | P0 | Given timeout/no ack; When status queried; Then Pending/Unknown, not Accepted. | BR-AR-022 |
| BR-AR-024 | rFin MUST retry only approved attempts and backoff. | Stable on-premise integration. | P1 BR-LG-021 [VERIFY] | P1 | Given network unavailable; When retry limit reached; Then queue Exception and no duplicate issue. | BR-AR-022 |
| BR-AR-025 | rFin MUST block posting in locked period. | Period control. | P1 BR-LG-024 | P0 | Given January closed; When invoice posted 31-Jan; Then locked rejection. | M01 |
| BR-AR-026 | rFin MUST support reopen and preserve original invoice snapshot. | Amendment audit. | P1 BR-LG-022/024 | P0 | Given reopen approved; When invoice corrected; Then original and correction links available. | BR-AR-025 |
| BR-AR-027 | rFin MUST reconcile revenue, invoice, VAT and AR. | Financial control. | P1 BR-LG-009/024 [VERIFY] | P0 | Given invoice 110m and AR 110m, VAT 10m/revenue 100m; Then control totals reconcile or exception. | M01/M10 |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M04-001 | Decree 254/2026 instrument, articles/clauses, effective date and transition | Official text, amendments and implementation guidance | Critical |
| VFY-M04-002 | Output invoice timing and issuance deadline | Decree 254/2026 approved text/examples | Critical |
| VFY-M04-003 | Complete invoice types, symbols and electronic/cash-register categories | Official provider/authority baseline | Critical |
| VFY-M04-004 | Adjustment/replacement/error notice process and provider actions | Decree 254/2026 and provider rules | Critical |
| VFY-M04-005 | VAT/revenue timing and accounting recognition basis | VAT and accounting standards baseline | Critical |
| VFY-M04-006 | Cash-register invoice provider and fiscal device requirements | Decree 254/2026 and provider technical spec | High |
| VFY-M04-007 | Agency sales principal/agent accounting and VAT/CIT treatment | Contract/tax/standard text | Critical |
| VFY-M04-008 | Deposit recognition and application, VAT timing | Accounting/tax/text baseline | High |
| VFY-M04-009 | Credit limit, approval threshold and aging bands | CFO/chief accountant policy | High |
| VFY-M04-010 | Doubtful debt provision criteria, rates and tax deductibility | P1 BR-LG-010 official text/policy | Critical |
| VFY-M04-011 | Promotion/free goods VAT and inventory treatment | P1 tax/stock baseline | High |
| VFY-M04-012 | TT99/TT133 AR and invoice account mappings | Approved chart mapping | Critical |
| VFY-M04-013 | Provider retry limits, backoff and idempotency schema | Provider technical documentation | High |
| VFY-M04-014 | Printed invoice/register and control forms | Official forms/provider template | High |
