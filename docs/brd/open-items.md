# Open items

## OPEN-P0-001
- **Noi dung:** Ten san pham chinh thuc va ten doanh nghiep dich vu ke toan dang dung BRD.
- **Trang thai:** CLOSED
- **Can giai quyet bang:** Thong tin cau hinh project.
- **Hanh dong hoan tat:** San pham chinh thuc la rFin. Ten doanh nghiep dich vu ke toan van con o muc target va can xac nhan rieng.

## VERIFY-P0-001
- **Noi dung:** TT99/2025 va TT133/2016 base texts are attached; amendment/current-status and transition evidence is not complete.
- **Trang thai:** PARTIAL
- **Can giai quyet bang:** TT99/2025 source check is recorded in Audit A01; original TT133/2016 text is checked in Audit A02; still require TT133 amendments/current status, SME eligibility basis and approved transition mapping.
- **Hanh dong tam thoi:** Khong viet requirement khoi luong phap ly chi tiet.

## VERIFY-P0-002
- **Noi dung:** Ngay hieu luc cua cac regime, quy dinh chuyen doi va cach xu ly giao dich gan moc thay doi chua duoc xac nhan.
- **Trang thai:** PARTIAL
- **Can giai quyet bang:** TT99 effective date and specified transitions verified in Audit A01; TT133 and transaction-specific tax/accounting boundaries remain open.
- **Hanh dong tam thoi:** Mieng config theo ngay va tranh hard-code.

## OPEN-P0-003
- **Noi dung:** Benchmark va danh muc uu tien can xac dinh cho tung module.
- **Trang thai:** OPEN
- **Can giai quyet bang:** Tieu chi benchmark va so sach tham khao tu cac san pham/MISA/Fast/Bravo.
- **Hanh dong tam thoi:** Chi dung benchmark sau khi P1-P2 duoc chap thuan.

## OPEN-P0-001A
- **Noi dung:** Ten san pham da duoc xac nhan la rFin.
- **Trang thai:** CLOSED
- **Can giai quyet bang:** P0 confirmation.
- **Hanh dong hoan tat:** San pham da duoc thay the bang rFin trong P0.

## 1. Ranked verification backlog P1

| Rank | ID | Risk | [VERIFY] item | Required legal text / evidence | Deliverable blocker |
|---:|---|---|---|---|---|
| 1 | VFY-P1-001 | Critical | Regime eligibility, effective date and replacement of TT99/2025 va TT133/2016 | TT99 checked in A01; original TT133 scope/effective date checked in A02; still require TT133 amendments/current status, SME classification basis and approved account/transition mapping. | Block final BR-LG-001/002 regime matrix. |
| 2 | VFY-P1-002 | Critical | VAT and CIT rules with rates, thresholds, tax dates, account and return mappings | Luat/Nghi dinh/Thong tu hien hanh trong baseline, phu luc va effective date. | Block VAT/CIT postings, forms and reconciliation. |
| 3 | VFY-P1-003 | Critical | E-invoice/e-documents and tax authority status integration scope | Van ban hien hanh ve hoa don dien tu; dinh dang, XML/PDF, chu ky, luu tru va status. | Block P1 evidence and AR/AP invoice posting. |
| 4 | VFY-P1-004 | Critical | Tax administration deadlines and filing/amendment rules | Luat quan ly thue; quy dinh nop tra so khai; muc phat va han [VERIFY]. | Block tax calendar and submission workflow. |
| 5 | VFY-P1-005 | Critical | Data protection, cybersecurity and retention scope | Luat du lieu ca nhan; cybersecurity/archiving rules; retention periods. | Block security, audit, access and archival design. |
| 6 | VFY-P1-006 | High | Foreign contractor tax and special sales tax applicability | Baseline instrument and article for each tax component and effective date. | Block transaction tax determination. |
| 7 | VFY-P1-007 | High | Payroll/PIT/social insurance rates and caps | Luat va phu luc ngay hieu luc cho PIT, bao hiem, muc dong va khau tru. | Block payroll calculations and GL. |
| 8 | VFY-P1-008 | High | Fixed asset and FX mapping | Accounting standards/articles, tax rules, effective dates and source of FX. | Block asset/FX modules and close. |
| 9 | VFY-P1-009 | High | Accounting service business conditions and AML scope | Accounting Law Articles 56, 59-68 checked in A02; delegated licensing/insurance rules and separate AML instruments remain required. | Block onboarding and client risk controls. |
| 10 | VFY-P1-010 | Medium | Related-party and disclosure obligations | Accounting/tax instruments, applicability and disclosure thresholds. | Block related-party module. |
| 11 | VFY-P1-011 | Medium | E-signature/e-transaction legal validity | Instrument on certificate, signature, timestamp and verification. | Block e-signature integration. |
| 12 | VFY-P1-012 | Medium | Historical transition and repealed texts | TT99/TT133 original texts checked in A01/A02; amendments/current status and approved historical account mappings remain. | Block migration and opening balances. |

## 2. Change calendar for next 18 months

| Period | Change | Confidence / action |
|---|---|---|
| 2026-12 to 2027-01 | Baseline freeze: attach TT99/2025, TT133/2016 va cac van ban thay the hien hanh; mo legal register. | [VERIFY] - nang all [VERIFY] only after text confirmation. |
| 2027-01 to 2027-03 | Confirm VAT/CIT/PIT/insurance/e-invoice effective dates for go-live; xac dinh tax year and regime per company. | [VERIFY] - must align to 01/01/2028. |
| 2027-03 to 2027-06 | Run gap and mapping: accounting accounts, tax mappings, forms, deadlines and approval controls. | Draft watch items allowed; no production assumptions. |
| 2027-06 to 2027-09 | Freeze legal configuration version 1.0; prepare straddle-period test cases. | [VERIFY] by CFO and legal advisor. |
| 2027-09 to 2027-12 | Test mid-year/effective-date changes; verify opening balances and migration. | Must include transaction before/after change date. |
| 2027-12 to 2028-01 | Dry-run cutover at 01/01/2028; snapshot regime and tax configuration. | [VERIFY] final legal register. |
| 2028-01 to 2028-03 | Production stabilization and post-go-live compliance review. | Monitor amendments, no silent updates. |
| 2028-03 to 2028-06 | 18-month horizon ends: perform legal impact review and versioned re-approval. | [VERIFY] all amending instruments. |

## 3. Instrument conflicts

| Conflict ID | Instruments | Conflict to settle | Interim compliant behavior |
|---|---|---|---|
| CON-001 | TT99/2025 vs TT133/2016 | Do regimes overlap for a company/year; can both apply, and whether transition rule exists. | Store both candidates and block final posting until regime/period is approved. |
| CON-002 | Accounting treatment vs tax treatment | CIT/VAT/asset/FX/PIT timing or method differs. | Maintain separate accounting and tax bases; calculate both but do not force tax journal into accounting journal. |
| CON-003 | Tax date vs accounting recognition date | Varying treatment based on delivery, invoice, payment or accrual. | Snapshot each date and source separately; no fallback hard-coded. |
| CON-004 | E-invoice status vs GL posting | Invoice may be draft, rejected or adjusted. | Preserve status and block final recognition if baseline disallows it. |
| CON-005 | Close/lock vs post-amendment event | Events after close alter tax or accounting period. | Require reopen approval and maintain amendment chain. |
| CON-006 | Personal data retention vs audit archiving | Retention periods and legal hold may conflict. | Apply legal hold, then separate restricted deletion workflow approved by counsel. |
| CON-007 | AML/KYC vs tenancy isolation | Due diligence evidence may need cross-tenant review. | Keep per-tenant evidence and enforce controlled central review, never bulk cross-client access. |

## 4. P2 open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-P2-001 | Pilot baselines for 10-tenancy capacity, close time and exception rates | OPEN | 3 months of operating data or agreed pilot design | Medium |
| VFY-P2-002 | ROI financial assumptions: cost, headcount, discount rate, benefit ramp | OPEN | CFO-approved finance model | Medium |
| VFY-P2-003 | Persona count and role matrix per firm | OPEN | Signoff from firm owner and chief accountant | High |
| VFY-P2-004 | Legal and tax owner, SLA and change approval authority | OPEN | Named owners and escalation policy | Critical |
| VFY-P2-005 | On-premise backup, restore, remote support and public exposure policy | OPEN | Infrastructure and security architecture approval | Critical |
| VFY-P2-006 | Tax officer submission channel and package format | OPEN | P1 baseline text and operational process | High |
| VFY-P2-007 | Client director approval thresholds and delegated authority | OPEN | Approved policy per tenancy | High |
| VFY-P2-008 | Capacity and SLA for 10-client staff workload | OPEN | Pilot workload model and staffing plan | Medium |

## 5. M01 GL open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M01-001 | TT99/2025 and TT133/2016 effective articles, clauses and mapping | PARTIAL | TT99 Articles 31(1)-(3) and original TT133 Articles 1-3/93 checked in A01/A02; amendments, current status, SME eligibility and approved mappings remain | Critical |
| VFY-M01-002 | Circular 99 policy-document requirements by change type | PARTIAL | Account changes: TT99 Article 11(2) confirmed; voucher/book/report-form changes: Articles 9(2), 12(2), 18(1)-(2) require separate acceptance controls in Audit A01 | Critical |
| VFY-M01-003 | Chart of accounts and custom-account control | OPEN | Approved chart packages for TT99 and TT133 | Critical |
| VFY-M01-004 | Fiscal year and period configuration | OPEN | Legal/company policy | High |
| VFY-M01-005 | Foreign-currency accounting and translation to VND | OPEN | Accounting and tax instruments | Critical |
| VFY-M01-006 | FX source/rate/timing and period-end treatment | OPEN | Approved source and tax treatment | Critical |
| VFY-M01-007 | GL-to-VAT/CIT mapping and return schedules | OPEN | P1 baseline, forms and effective date | High |
| VFY-M01-008 | Printed forms, accounting books and voucher numbering | OPEN | Official forms and numbering policy | High |
| VFY-M01-009 | Allocation residual and rounding | OPEN | Chief accountant-approved policy | Medium |
| VFY-M01-010 | Intercompany elimination scope | OPEN | CFO policy and reporting scope | High |

## 6. M02 CASH open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M02-001 | VND 5,000,000 threshold legal article, clause, effective date and inclusivity | OPEN | Official baseline instrument/amendments | Critical |
| VFY-M02-002 | Same-day aggregation scope and counterparty grouping | OPEN | Official text and approved tax memo | Critical |
| VFY-M02-003 | Deferred payment and later cash tax adjustment | OPEN | Accounting/tax instrument and worked examples | Critical |
| VFY-M02-004 | Foreign currency, FX source/rate and VND translation | OPEN | P1 BR-LG-017 instrument | Critical |
| VFY-M02-005 | Circular 99/133 account mappings | OPEN | Approved chart package | Critical |
| VFY-M02-006 | Statement formats, matching keys and auto-match threshold | OPEN | Bank capability and system policy | High |
| VFY-M02-007 | Negative-cash, advance and cash-count policies | OPEN | Chief accountant/CFO policy | High |
| VFY-M02-008 | Loan interest, day count and rounding | OPEN | Contract law and company policy | High |
| VFY-M02-009 | Voucher, ledger, book and printed-form formats | OPEN | Official forms and company template | High |

## 7. M03 AP open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M03-001 | XML schema, signature, seller status and authority interface | PARTIAL | Circular 91/2026/TT-BTC Art.3-4 confirms XML invoice structure and identifiers; third-party integration is confirmed, but the provider is not named and its interface schema, signature vectors and seller-status service remain required. | Critical |
| VFY-M03-002 | Duplicate invoice key and provider amendment/replacement statuses | PARTIAL | Circular 91/2026/TT-BTC Art.10(1)-(7), Art.24(2), effective 01/07/2026, maps current correction branches and specified historical chains; obtain duplicate-key policy and provider statuses/interface from the not-yet-named third-party provider. | Critical |
| VFY-M03-003 | Three-way match tolerances and approval thresholds | OPEN | Chief accountant/CFO policy | High |
| VFY-M03-004 | Goods-in-transit recognition | OPEN | Accounting/tax instruments | Critical |
| VFY-M03-005 | Landed cost, customs duty/import VAT and FX | OPEN | Customs/tax/FX baseline | Critical |
| VFY-M03-006 | FCT method, components and rates | OPEN | P1 BR-LG-013 official text | Critical |
| VFY-M03-007 | Purchases-without-invoice recognition/schedule | OPEN | P1 tax/accounting text | Critical |
| VFY-M03-008 | Input VAT deductibility and split/non-deductible treatment | OPEN | P1 BR-LG-009 official text | Critical |
| VFY-M03-009 | TT99/TT133 AP account mappings | OPEN | Approved chart package | Critical |
| VFY-M03-010 | Supplier aging, return and printed forms | OPEN | Company policy and official forms | High |

## 8. M04 AR open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M04-001 | Decree 254/2026 remaining invoice/e-document article mapping | PARTIAL | Official Gazette text confirms Art.43(1), Art.44(1)-(3), and Article 9 timing map in A02 §1.2; review remaining non-timing provisions by workflow. | Critical |
| VFY-M04-002 | Client-scope approval for conditional Article 9 profiles | PARTIAL | Owner confirmed on 2026-12-04 that baseline client companies are engaged in general trading or provision of services; conditional profiles remain held until a specific client activity and effective profile are approved. | Critical |
| VFY-M04-003 | Invoice types, symbols and cash-register requirements | OPEN | Official/authority/provider baseline | Critical |
| VFY-M04-004 | Legal adjustment/replacement/error notice rules | PARTIAL | Circular 91/2026/TT-BTC Art.10(1)(a)-(c), (3), (5)-(7), Art.24(2), effective 01/07/2026, mapped to BR-AR-009/028; business owner validates examples for applicable client profiles. | Critical |
| VFY-M04-005 | Revenue recognition vs invoice/VAT timing | OPEN | Accounting/VAT instruments | Critical |
| VFY-M04-006 | Cash-register invoice provider and fiscal device requirements | OPEN | Decree 254/2026 and selected provider/device technical specification | High |
| VFY-M04-007 | Agency sales principal/agent treatment | OPEN | Contract/tax/accounting baseline | Critical |
| VFY-M04-008 | Deposit recognition/application and VAT timing | OPEN | Accounting/tax baseline | High |
| VFY-M04-009 | Credit limit, aging bands and approval thresholds | OPEN | CFO/chief accountant policy | High |
| VFY-M04-010 | Doubtful debt provision criteria/rates/tax treatment | OPEN | P1 BR-LG-010 and approved policy | Critical |
| VFY-M04-011 | Promotion/free goods VAT and inventory treatment | OPEN | P1 tax/stock baseline | High |
| VFY-M04-012 | TT99/TT133 AR mappings | OPEN | Approved chart package | Critical |
| VFY-M04-013 | Third-party provider identity, protocol, correction statuses, acknowledgements, retry/idempotency and output test vectors | OPEN | Third-party integration model confirmed, but provider not yet named. Obtain its contract, implementation guide and accepted/rejected/timeout samples; legislation does not define the integrator's vendor-specific protocol. | High |
| VFY-M04-014 | Printed invoice/register and control forms | OPEN | Official forms/provider template | High |

## 9. M05 INV open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M05-001 | Inventory valuation and accounting/tax regime | OPEN | Official accounting/tax baseline | Critical |
| VFY-M05-002 | Costing methods and effective-date policy | OPEN | Company policy + accounting instrument | Critical |
| VFY-M05-003 | TT99/TT133 inventory and provision account mappings | OPEN | Approved chart package | Critical |
| VFY-M05-004 | MWA/PWA rounding and residual policy | OPEN | Chief accountant policy | High |
| VFY-M05-005 | Backdated recalculation and GL adjustment | OPEN | Accounting/tax policy | Critical |
| VFY-M05-006 | Negative-stock and count-variance approval thresholds | OPEN | CFO/internal control policy | High |
| VFY-M05-007 | Consignment ownership and tax recognition | OPEN | Contract/accounting/tax text | Critical |
| VFY-M05-008 | Promotion/internal-use VAT/CIT treatment | OPEN | P1 tax baseline | Critical |
| VFY-M05-009 | NRV provision criteria/deductibility | OPEN | P1 accounting/tax text | Critical |
| VFY-M05-010 | Lot/serial and inventory forms | OPEN | Company policy and official forms | High |

## 10. M06 FA open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M06-001 | Governing depreciation circular number/article/clause/effective date | OPEN | Official depreciation circular | Critical |
| VFY-M06-002 | Accounting-versus-tax useful life/depreciable limit/method | OPEN | Circular/accounting/tax baseline | Critical |
| VFY-M06-003 | Capitalisation criteria/CIP ready-for-use | OPEN | Official accounting instrument | Critical |
| VFY-M06-004 | TT99/TT133 fixed asset account mappings | OPEN | Approved chart package | Critical |
| VFY-M06-005 | Depreciation proration, rounding and residual value | OPEN | Official text/company policy | High |
| VFY-M06-006 | Revaluation, impairment and disposal | OPEN | Accounting/tax baseline | High |
| VFY-M06-007 | Lease, investment property and biological asset applicability | OPEN | Accounting/tax baseline/tenant profile | High |
| VFY-M06-008 | Tools/prepaid allocation and VAT/CIT | OPEN | Accounting/tax/company policy | High |
| VFY-M06-009 | Asset count/disposal authority and printed forms | OPEN | Company policy/official forms | High |

## 11. M07 PAY open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M07-001 | PIT resident/non-resident brackets/deductions/effective date | OPEN | PIT official text and amendments | Critical |
| VFY-M07-002 | Insurance/union rates/caps/effective date | OPEN | Insurance/union official text | Critical |
| VFY-M07-003 | Dependant/exempt income evidence and limits | OPEN | PIT official text and evidence rules | Critical |
| VFY-M07-004 | PIT finalisation/withholding forms | OPEN | Tax/official form baseline | Critical |
| VFY-M07-005 | Gross/net rounding and insurance base rules | OPEN | CFO/payroll policy + legal baseline | High |
| VFY-M07-006 | TT99/TT133 payroll account mappings | OPEN | Approved chart package | Critical |
| VFY-M07-007 | Bank file format/security and timekeeping import | OPEN | Bank/provider/HR technical specs | High |
| VFY-M07-008 | Employee PII minimisation, encryption and retention | OPEN | P1 BR-LG-020/021 approved text | Critical |
| VFY-M07-009 | Payslip/finalisation/insurance printed forms | OPEN | Official forms and company template | High |

## 12. M08 TAX open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M08-001 | VAT credit/direct, rates 0/5/8/10, exempt/non-declarable and effective dates | OPEN | Official VAT text/amendments | Critical |
| VFY-M08-002 | 8% to 10% boundary at 01/01/2027 exact scope | OPEN | Official VAT text/article/clause | Critical |
| VFY-M08-003 | Mixed-use apportionment/refund/supplementary procedure | OPEN | VAT and tax administration text | Critical |
| VFY-M08-004 | CIT rate/exemption/30% reduction/loss/deferred tax | OPEN | CIT official text/accounting baseline | Critical |
| VFY-M08-005 | Related-party/interest cap | OPEN | CIT/transfer-pricing official text | Critical |
| VFY-M08-006 | PIT and FCT rates/forms | OPEN | PIT/FCT official text/forms | Critical |
| VFY-M08-007 | Authority export schemas/forms and conditional Article 9(4)(r) transaction-detail dataset | PARTIAL | Decree 254/2026/NĐ-CP Art.9(4)(r), Art.16(3)(a.2), Art.43(1), and Circular 91/2026/TT-BTC Art.10(2) map conditional scope, deadline and correction path; official schema/template and transmission channel remain required, including confirmation of the not-yet-named third-party provider's support. | Critical |

## 13. M09 COST open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M09-001 | Cost centre/project account and period mapping | OPEN | Accounting baseline/company policy | Critical |
| VFY-M09-002 | WIP recognition/release/completion basis | OPEN | Accounting/tax instruments | Critical |
| VFY-M09-003 | Overhead allocation basis/residual/rounding | OPEN | CFO/chief accountant policy | High |
| VFY-M09-004 | Contract profitability/completion/forecast basis | OPEN | Accounting/contract/tax baseline | Critical |
| VFY-M09-005 | Trading margin net revenue/COGS definitions | OPEN | Management/VAT/GL policy | High |
| VFY-M09-006 | Budget ownership/revision/approval | OPEN | CFO/company policy | High |
| VFY-M09-007 | Cost-to-GL and tax mapping | OPEN | P1 GL/TAX baseline | Critical |

## 14. M10 CLOSE open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M10-001 | 90-day annual financial-statement filing deadline | CLOSED | TT99 Article 25 confirms 90 days from fiscal-year end; tax returns and other-law exceptions remain separate | Critical |
| VFY-M10-002 | Close checklist statutory dependencies/reconciliations | OPEN | P1 accounting/tax baseline | Critical |
| VFY-M10-003 | FX/accrual/provision accounting and tax treatment | OPEN | P1 accounting/tax/FX text | Critical |
| VFY-M10-004 | Financial statement forms/direct-indirect cash flow mapping | OPEN | Official TT99/TT133 format baseline | Critical |
| VFY-M10-005 | Comparative restatement for regime change | PARTIAL | TT99 Article 31(3) confirms restatement and note disclosure for its eligible adopters; TT133 transition text remains required | Critical |
| VFY-M10-006 | Signatures/e-signature/approval date | OPEN | P1 BR-LG-006 official text | Critical |
| VFY-M10-007 | Formula editor, reopen window and authority export | OPEN | CFO/accounting/tax authority policy | High |

## 15. M11 PRACTICE open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M11-001 | Accounting service conditions and engagement scope | PARTIAL | Accounting Law Articles 56, 59-61, 67-68 checked in A02; delegated licensing/insurance rules and product acceptance controls remain | Critical |
| VFY-M11-002 | AML scope/UBO/reporting/recordkeeping | OPEN | P1 BR-LG-019 official text | Critical |
| VFY-M11-003 | Client approver/e-signature validity | OPEN | P1 BR-LG-006 official text | High |
| VFY-M11-004 | Email/chat and document personal-data retention | OPEN | P1 BR-LG-020/022 text | High |
| VFY-M11-005 | Per-client statutory deadlines | PARTIAL | TT99 Article 25 confirms annual financial statements at 90 days; tax and other entity-specific deadlines remain open | Critical |
| VFY-M11-006 | Staff offboarding revocation/reassignment SLA | OPEN | Company security/HR policy | High |
| VFY-M11-007 | Full client exit export/retention/deletion | OPEN | Contract/accounting/tax/data text | Critical |
| VFY-M11-008 | AML provider integration and record format | OPEN | Compliance/provider technical baseline | High |
| VFY-M11-009 | 10-client staff capacity thresholds | OPEN | Pilot data and CFO approval | Medium |

## 16. M12 NFR open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M12-001 | Circular 99 Article 28 exact text/effective date | CLOSED | TT99 Article 28(1)(a)-(f), (2); see scope and coverage gaps in Audit A01 | Critical |
| VFY-M12-002 | RPO/RTO/backup restore-test frequency | OPEN | CFO/security/operations policy | Critical |
| VFY-M12-003 | Encryption/key/MFA/security standards | OPEN | P1 security/data text and approved standard | Critical |
| VFY-M12-004 | Accounting and personal-data retention/destruction/legal hold | PARTIAL | Accounting Law Article 41 checked in A02; delegated archive rules and personal-data retention/destruction instruments remain | Critical |
| VFY-M12-005 | E-signature validity and audit | PARTIAL | Accounting Law Article 19(4) requires electronic signature or confirmation on electronic accounting documents; e-transactions validity rules remain | Critical |
| VFY-M12-006 | Performance/concurrency benchmark volumes | OPEN | Pilot/architecture/SLA approval | High |
| VFY-M12-007 | Vietnamese locale and VND rounding | OPEN | UI/accounting/tax specification | High |
| VFY-M12-008 | Offline update signing/rollback/licensing/support | OPEN | Release/security/vendor contract | Critical |

## 17. M13 MIG open items

| ID | Topic | Status | Required decision/evidence | Risk |
|---|---|---|---|---|
| VFY-M13-001 | Circular 99/2025 Article 29 balance-conversion text | CLOSED | TT99 Article 29(1)-(2); enumerated conversions are recorded in Audit A01; not a universal account map | Critical |
| VFY-M13-002 | Historical Circular 200→99 mapping table | OPEN | Approved historical mapping baseline | Critical |
| VFY-M13-003 | 133↔99 legal/accounting/tax switch | PARTIAL | TT99 Article 31(3) and original TT133 Articles 2-3/93 checked in A01/A02; amendments, eligibility and approved full conversion remain | Critical |
| VFY-M13-004 | Opening balance/subledger/cutoff requirements | OPEN | P1 accounting baseline/company policy | Critical |
| VFY-M13-005 | File format/schema/number/date conventions | OPEN | Source/target technical spec | High |
| VFY-M13-006 | Parallel-run/tolerance/cutover/rollback thresholds | OPEN | CFO/chief accountant/pilot policy | Critical |
| VFY-M13-007 | UAT/training/sign-off authority | OPEN | Project/QA/company policy | High |

## 18. Audit A01 - Circular 99 source check

| ID | Topic | Status | Evidence / next action | Risk |
|---|---|---|---|---|
| VFY-A01-001 | Complete TT99 Gazette source sequence | CLOSED | Ten consecutive parts 1563+1564 through 1581+1582 supplied under `docs/official_text`; see A01 audit report. | Low |
| VFY-A01-002 | TT99 effective date and Circular 200 replacement scope | CLOSED | TT99 Articles 31(1)-(2); retain the State-owned-enterprise equitisation exception. | High |
| VFY-A01-003 | TT99 Article 28 exact software requirements | CLOSED | Article 28(1)(a)-(f) and (2); see citation table and coverage gaps in A01 report. | High |
| VFY-A01-004 | TT99 account policy and account change conditions | CLOSED | Article 11(2); add all safeguards to BR-GL-006/007 acceptance criteria. | Critical |
| VFY-A01-005 | TT99 Article 29 conversion details | CLOSED | Article 29(1)-(2); implement enumerated conversions; no universal 200-to-99 map is supplied. | Critical |
| VFY-A01-006 | TT99 general annual financial-statement filing deadline | PARTIAL | Article 25 confirms 90 days; distinguish annual financial statements from tax returns and verify separate-law exceptions/recipient rules. | Critical |
| VFY-A01-007 | TT133/2016 eligibility, effective status and regime transition | PARTIAL | Original TT133 text checked in A02; amendments, current status and SME eligibility instrument remain open. | Critical |
| VFY-A01-008 | Remaining P1 legal source pack | OPEN | Use the point-in-time list in A01 section 5 and source-availability updates in A02 section 4. | Critical |

## 19. Audit A02 - Newly supplied source texts

| ID | Topic | Status | Evidence / next action | Risk |
|---|---|---|---|---|
| VFY-A02-001 | Circular 133 original source completeness | CLOSED | Five parts cover consecutive Gazette pairs 1099+1100 through 1107+1108; see A02. Amendments/current status remain separately tracked below. | High |
| VFY-A02-002 | TT133 amendments, eligibility and current status | OPEN | Supply official amendments/replacements and SME classification basis; do not assume original 2016 text is the full current baseline. | Critical |
| VFY-A02-003 | Consolidated Accounting Law text | PARTIAL | 41/VBHN-VPQH dated 16 March 2026 is text-searchable; supply delegated implementation rules and separate e-transactions text. | High |
| VFY-A02-004 | Decree 254 body and article verification | PARTIAL | Official Gazette text confirms Art.43(1) effective 01/07/2026, Art.43(2) repeals listed prior provisions, and Art.44(1)-(3) transitions; Art.9 invoice timing is identified. Detailed in-scope transaction mapping remains open; see A02 §§1.1-3. | Critical |
| VFY-A02-005 | Circular 91 identity and article verification | PARTIAL | Official Gazette text confirms Art.25(1) effective 01/07/2026, Art.25(2) repeals listed prior instruments, and Art.24(1)-(2) transition rules; see A02 §§1.1-3. Broader article-to-requirement mapping remains open. | High |
| VFY-A02-006 | Accounting service eligibility and conflict controls | PARTIAL | Accounting Law Articles 56, 59-61, 67-68 located; implement provider eligibility, contract, professional responsibility and conflict checks; delegated rules remain. | Critical |
| VFY-A02-007 | Accounting-record retention | PARTIAL | Accounting Law Article 41 periods and archive timing located; implement classes and obtain delegated archive/destruction rules; personal-data rules remain. | Critical |
| VFY-A02-008 | AML applicability to accounting service firms | OPEN | None of the newly supplied readable texts establishes the AML duties; supply AML law and implementing rules. | Critical |

