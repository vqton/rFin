# P2 - Nen tang nghiep vu rFin

Tai lieu nay viet cac chuong 1-6 cua BRD, dua tren P0 va P1. Moi thong so phap ly, ty le, han, mau va account mapping chua duoc nguon baseline xac nhan phai theo [VERIFY] trong P1.

## 1. Executive summary va business case

rFin la phan mem ke toan on-premise cho cac cong ty cung cap dich vu ke toan va quan ly nhieu cong ty khach hang. Moi cong ty khach hang la mot tenancy rieng; mot nhan vien du kien xu ly khoang 10 cong ty.

### 1.1 Van de hien tai

- Workload giong nhau bi lap lai tren nhieu cong ty: dua chung tu, hach toan, phan loai, so du, khai thue, period close va bao cao.
- Du lieu nhieu tenancy co nguy co truy cap chong cheo neu phan quyen va separation khong du.
- Gia tri ke toan va thue co the khac nhau ve thoi diem ghi nhan, so tien va cach xu ly chenh lech.
- Period close, amendment va so sach mo rong yeu cau audit trail va bang chung phu hop.
- Hieu luc thay doi regime, VAT/CIT/PIT/payroll/e-invoice can duoc quan ly theo ngay, khong hard-code.

### 1.2 Muc tieu kinh doanh

| Goal | KPI / Success metric | Baseline | Target go-live | Measurement |
|---|---|---|---|---|
| Giam handling effort | So journal exception chua xu ly moi tenancy moi ngay | [VERIFY: baseline 3 thang gan nhat] | Giam it nhat 30% sau 6 thang van hanh | Dashboard exception va timesheet |
| Tang so capacity | So tenancy hoan thien monthly close moi nhan vien | [VERIFY] | >=10 tenancy theo workload da xac dinh | Completed close + time tracking |
| Giam sai sot | % auto-checked voucher co loi sau review | [VERIFY] | Giam it nhat 40% so voi baseline | QA defect log va rework |
| Tang traceability | % transaction trace den source document | [VERIFY] | >=99% trong period-due | Document completeness report |
| Tang on time tax | % tax tasks hoan thanh truoc due date | [VERIFY] | >=98% sau 3 chu ky; muc 100% neu deadline phap ly cho phep | Tax calendar and approval log |
| Tang confident close | % tenancy close dung deadline, khong reopening bat thuong | [VERIFY] | >=95% trong 3 chu ky dau | Close checklist |

### 1.3 Gia dinh tinh roi va cost assumptions

- ROI phai tinh tren du lieu pilot: baseline cost moi tenancy, so nhan vien, thoi gian xu ly, rework, audit finding va cost incident.
- Assumption rui ro rop: giam [VERIFY]% hour-per-close; moi nhan vien quan ly 10 tenancy; go-live 01/01/2028.
- Benefit year-1 = productivity benefit + quality benefit + compliance benefit; no benefit number duoc coi la cam ket neu chua co baseline.
- Payback period = implementation and operating cost / recurring net benefit thang.
- [VERIFY]: NPV, discount rate, headcount cost, support cost, license cost va internal change cost.

### 1.4 Requirements

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-FND-001 | rFin MUST cung cap executive dashboard theo tenant, workload, close, tax va exception. | Chu chi so lon la owner va chief accountant can quyet dinh. | P1 BR-LG-007, BR-LG-023, BR-LG-024 | P0 | Given 10 active tenancy; When owner mo dashboard; Then each tenancy and cross-firm KPI hiển thị dung scope va khong leak data. | BR-FND-004 |
| BR-FND-002 | rFin SHOULD ghi baselines va targets cho moi success metric va cho phep xac nhan sau pilot. | ROI can du lieu thuc te, khong su dung con so de bi hardcode. | P0 business case | P1 | Given pilot baseline; When KPI owner approve; Then target snapshot duoc luu theo version va effective date. | BR-FND-001 |
| BR-FND-003 | rFin MUST tach accounting view, tax view va management view trong moi report lien quan. | Tranh bien accounting base thanh tax base. | P1 conflict CON-002 | P0 | Given a CIT or VAT adjustment; When report generated; Then accounting amount, tax amount va temporary/permanent difference duoc hien rieng. | P1 BR-LG-009/010 |
| BR-FND-004 | rFin MUST enforce least-privilege va tenant isolation cho moi dashboard va export. | Du lieu mot client khong duoc truy cap de vong. | P1 BR-LG-020/021 | P0 | Given user assigned to Tenant A; When query/export Tenant B; Then access denied and security log has user/tenant/time. | P2 stakeholders and RACI |

## 2. Scope

### 2.1 In scope

- Don gian hoa da-tenancy cho cong ty trading/services.
- Accounting master data, source document, journal, subledgers va general ledger.
- AP/AR/GL/payroll/asset/FX/tax workflows va management reporting can theo module roadmap.
- Period close, reopening, versioned configuration, audit trail va evidential documents.
- VAT, CIT, PIT, insurance, foreign contractor tax va special sales tax neu phap ly duoc attach va approved.
- Tax forms/deadlines, e-invoice/e-document/e-signature/e-transaction theo baseline.
- Role, segregation of duties, maker-checker, client onboarding va staff workpaper.
- Related-party, personal data, security, archiving va audit evidence.
- Benchmarks MISA AMIS, MISA SME, Fast Accounting, Fast Business Online, Bravo ERP va san pham khac neu can.

### 2.2 Out of scope

- Che do micro va ho kinh doanh.
- Banking, insurance va securities.
- Permanent public exposure; on-premise deployment chi duoc remote support theo policy approved.
- Thanh toan/lending/ngan hang tich hop neu chua co baseline va scope approval.
- Custom tax/accounting article khong duoc tren P1.
- TAM/marketing, HR/talent management va CRM non-accounting broad workflow.

### 2.3 Later

- Mobile app, cloud SaaS va multi-region public hosting.
- AI document extraction/analytics neu khong co governance va validation.
- API cho third-party only sau khi security model va license de xuat duoc duyệt.
- Advanced consolidation va multi-currency management neu khong nam trong trading/services MVP.
- Biometrics, unattended payroll ingestion va robotics process automation.

### 2.4 Phased roadmap

| Phase | Content | Exit criteria |
|---|---|---|
| P0 Foundation | Context, ownership, baseline inventory, deployment boundaries. | P0 approved; all project variables final; gap list owned. |
| P1 Legal | 24-rule compliance matrix, change calendar and conflicts. | [VERIFY] rank 1-5 closed by approved source; P1 approved. |
| P2 Foundation | Chapters 1-6; scope; personas; RACI; to-be swimlanes; risks. | Stakeholder signoff; no unresolved P0/P1 blocker for target MVP. |
| P3 Modules | M01-M13, accounting and tax workflows. | Module acceptance passes; UAT evidence complete; no P0/P1 critical open item. |
| P4 Migration | Opening balance, master data, master mapping, historical books. | 100% opening balance tie-out; sample/parallel run accepted. |
| P5 Verification | V1-V5 security, compliance, UAT, performance, cutover. | Exit gates pass and residual risk accepted. |
| P6 Go-live | Cutover at 01/01/2028. | Legal config frozen; backup/restore test pass; hypercare staffed. |

### 2.5 Requirements

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-FND-005 | rFin MUST not activate any out-of-scope feature without scope amendment. | Tranh scope creep va sai regime. | P0 Scope | P0 | Given later-scope feature request; When feature gate reviewed; Then it remains blocked until scope owner approves. | BR-FND-001 |
| BR-FND-006 | rFin SHOULD deliver by phased gate, and MUST not waive exit criteria for Critical items. | Giam rui ro go-live va legal exposure. | P1 ranked backlog | P0 | Given P1 Critical item open; When phase exit proposed; Then phase status is blocked, except written risk acceptance by owner. | P1 [VERIFY] |

## 3. Stakeholders va personas

| Persona | Primary needs | Decisions | Main risks | Key duties |
|---|---|---|---|---|
| Firm owner | Capacity, margin, SLA, compliance, risk | Approve strategy, risk acceptance, pricing and scope | Wrong client handling; capacity overload | Strategy, investment, residual risk |
| Chief accountant | Close, policy, review, tax and accounting reconciliation | Approve accounting/tax policy and reopen | Misclassification; override abuse | Policy owner, review, signoff |
| Client-facing accountant | Complete client work, follow deadline, explain exceptions | Prepare filing, clear workpapers, escalate | Missed deadline; weak evidence | Client liaison, work preparation |
| Junior data entry | Fast accurate capture and clear validation | Enter data; request correction | Duplicate, wrong tenant, incomplete evidence | Voucher entry; no final posting approval |
| Client director | Visibility, approvals, management reports | Approve significant transactions and reports | Unauthorized transaction; misunderstood tax view | Director approval, management view |
| Auditor | Evidence, audit trail, source data and opening balances | Give audit conclusion or finding | Incomplete or altered evidence | Read-only data, workpaper, findings |
| Tax officer (consumer) | Valid submission, declared basis and supporting evidence | Accept, reject or request clarification externally | File format/incorrect data | Receive tax outputs; no direct system control unless authorized |
| System admin | Availability, access, backup and patching | Configure platform and break-glass access | Excess privilege; untested restore | Infrastructure and operational controls |

### 3.1 Requirements

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-FND-007 | rFin MUST support persona-specific workspaces and actions. | Moi user has nhu cau va rui ro khac nhau. | P1 BR-LG-018/020/021 | P0 | Given 8 personas; When access rFin; Then menu, approval va export conform with assigned role. | RACI section |
| BR-FND-008 | rFin SHOULD present Tax officer output as a controlled export/submission package. | Tax officer is consumer; no editor role unless authority approved. | P1 BR-LG-007/008 | P0 | Given approved filing; When export package created; Then it includes filing, receipt/evidence va audit log. | P1 BR-LG-007/008 |

## 4. As-is va to-be process

### 4.1 Nguyen tac to-be

- Moi tenancy co profile rieng va work-in-progress period/rule effective date.
- Moi source document phai lien ket den transaction va manual entry.
- Accounting va tax treatment duoc luu rieng va reconcile.
- Maker/checker va period close duoc enforce theo RACI.
- E-invoice/e-document status va tax authority receipt snapshot duoc luu neu baseline cho phep.
- Audit trail phai giu thay doi sau go-live va moi reopen.

### 4.2 As-is generic

```mermaid
flowchart LR
  C[Chung tu/file tu client] --> E[Excel/email/parts of software]
  E --> J[Nhap thu cong/leak theo tenancy]
  J --> R[Recheck qua email/chat]
  R --> L[Ledger/report]
  L --> T[Tax filing using duplicate data]
  T --> A[Archive local/varied format]
```

### 4.3 Record-to-report

```mermaid
sequenceDiagram
  actor Entry as Junior data entry
  actor CA as Client-facing accountant
  actor CPA as Chief accountant
  participant rFin
  participant Doc as Source document
  participant GL as GL/report

  Entry->>rFin: Create voucher in correct tenancy
  Entry->>rFin: Attach source document
  rFin->>rFin: Validate mandatory field and date-effective rule
  alt Validation passes
    rFin->>CA: Pending review
    CA->>rFin: Review/match/adjust
    rFin->>CPA: Post or escalation
    CPA->>rFin: Approve final posting
    rFin->>GL: Post journal and update subledger
  else Validation fails
    rFin-->>Entry: Return missing/invalid item
  end
  GL-->>rFin: Produce trial balance and reconciliation
```

### 4.4 Procure-to-pay

```mermaid
sequenceDiagram
  actor Requester
  actor CA as Client-facing accountant
  actor CPA as Chief accountant
  participant rFin
  participant Vendor

  Requester->>rFin: PR/contract/document
  CA->>rFin: 3-way check PO/GRN/invoice
  rFin->>rFin: Date, VAT and due-date check
  alt Exception
    rFin-->>CA: Block until source or approval
  else Ready
    CA->>rFin: Prepare payment voucher
    CPA->>rFin: Approve accounting/tax
    rFin->>Vendor: Payment instruction external
    Vendor-->>rFin: Payment evidence
  end
```

### 4.5 Order-to-cash

```mermaid
sequenceDiagram
  actor Sales
  actor CA as Client-facing accountant
  actor Director as Client director
  participant rFin
  participant Customer

  Sales->>rFin: Order/contract
  rFin->>rFin: Customer, item, price and tax validation
  rFin->>Customer: Issue approved e-invoice if regime permits
  Customer-->>rFin: Payment status
  rFin->>rFin: Allocate receipt and VAT status
  CA->>rFin: Reconcile AR and bank
  Director->>rFin: Approve significant credit/discount
```

### 4.6 Tax cycle

```mermaid
flowchart LR
  subgraph rFin["rFin tenancy"]
    A[Ledger close] --> B[VAT/CIT/PIT/insurance schedule]
    B --> C[Tax-account reconciliation]
    C --> D[Draft filing]
    D --> E[CA prepare]
    E --> F[Chief accountant review]
  end
  F --> G[Director approval if policy]
  G --> H[Submit via approved channel]
  H --> I[Authority receipt/status]
  I --> J[Archive filing, payment and audit trail]
```

### 4.7 Month-end close

```mermaid
sequenceDiagram
  actor CA as Client-facing accountant
  actor CPA as Chief accountant
  participant rFin
  participant Closing as Close checklist

  CA->>rFin: Complete bank, AR/AP, asset and payroll reconciliation
  rFin->>Closing: Update task status and exception
  CA->>rFin: Resolve or escalate exceptions
  CPA->>rFin: Review reconciliations and adjustments
  CPA->>rFin: Approve close
  rFin->>rFin: Lock period and snapshot reports
  alt Amendment needed
    CPA->>rFin: Approve reopen
    rFin->>rFin: Preserve amendment history
  end
```

### 4.8 Year-end close

```mermaid
sequenceDiagram
  actor CA
  actor CPA
  actor Auditor
  actor Director
  participant rFin

  CA->>rFin: Year-end accounts and schedules
  CPA->>rFin: CIT adjustments and accounting/tax reconciliation
  CPA->>rFin: Draft financial statements
  Auditor->>rFin: Read-only evidence and workpaper
  Auditor-->>CA: Audit findings
  CA->>rFin: Resolve findings
  CPA->>rFin: Reconcile and approve
  Director->>rFin: Approve final view
  rFin->>rFin: Lock year and archive approved package
```

### 4.9 Requirements

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-FND-009 | rFin MUST support as-is migration without overwriting source evidence. | Bao toan lich su va audit trail. | P1 BR-LG-022/024 | P0 | Given migrated transaction; When auditor opens history; Then original document, opening balance, mapping va migration approval are available. | M13 |
| BR-FND-010 | rFin MUST keep accounting, tax and management views separate but reconciled. | Ngăn hanh toan khong dung base. | P1 CON-002/003 | P0 | Given temporary and permanent differences; When monthly close runs; Then both schedules reconcile to GL and management view. | M09/M10 |
| BR-FND-011 | rFin SHOULD create close and tax task checklist by effective period. | Giam miss date va missed evidence. | P1 BR-LG-007/024 | P0 | Given active period; When close starts; Then required tasks and owners are displayed without out-of-period hard-coded forms. | M11 |

## 5. RACI va segregation of duties

### 5.1 RACI

R = Responsible, A = Accountable, C = Consulted, I = Informed.

| Activity | Firm owner | Chief accountant | Client-facing accountant | Junior data entry | Client director | Auditor | Tax officer consumer | System admin |
|---|---|---|---|---|---|---|---|---|
| Governance policy | A | R | C | I | C | C | I | C |
| Client setup | A | R | C | I | C | I | I | R |
| Voucher entry | I | C | A/R | R | I | I | I | I |
| Posting/GL approval | I | A/R | C | I | I | I | I | I |
| Manual journal | I | A | R | I | C | I | I | I |
| Bank/payment approval | I | C | R | I | A | I | I | I |
| Tax preparation | I | A | R | C | C | C | I | I |
| Tax submission | I | A | R | I | C | I | C | I |
| Period close | I | A | R | C | C | C | I | I |
| Reopen period | C | A/R | C | I | I | C | I | I |
| Audit evidence | I | A | R | C | C | R | I | C |
| User/role administration | A | C | I | I | I | I | I | R |
| Backup/restore test | A | C | I | I | I | C | I | R |

### 5.2 SoD matrix

| Control | Maker | Checker/approver | Hard block | Evidence |
|---|---|---|---|---|
| Voucher entry vs posting | Junior or client-facing | Chief accountant or delegated reviewer | Junior khong co final approval | Draft + approval log |
| Master data vs transaction | User with approved master-data role | Chief accountant/admin | Khong cho truy cap internal mapping | Change log |
| Payment instruction vs bank confirmation | Preparer | Client director/chief accountant per policy | Preparer khong xac nhan payment | Payment voucher and receipt |
| Tax draft vs submission | Client-facing accountant | Chief accountant/director | Drafter cannot submit unless expressly delegated and logged | Filing and receipt |
| Close vs reopen | Accountant | Chief accountant; client director informed | Reopen blocked without reason/approval | Reopen reason and snapshot |
| User admin vs content approval | System admin | System owner/accounting owner | System admin cannot approve accounting by default | Role change log |
| Audit evidence vs alteration | Accountant | Auditor read-only | Auditor cannot alter source/GL | Read-only session and export |

### 5.3 Requirements

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-FND-012 | rFin MUST enforce SoD for posting, submission, close reopen, payment and user administration. | Giam conflict va unauthorized override. | P1 BR-LG-018/021/024 | P0 | Given maker also assigned approver role; When conflict rule applies; Then transaction is blocked and exception requires named risk approval. | RACI |
| BR-FND-013 | rFin SHOULD support break-glass access for incident or disaster. | On-premise availability can require emergency access. | P1 BR-LG-021 | P1 | Given approved break-glass; When used; Then MFA, reason, owner approval and post-incident review are logged. | M12 |
| BR-FND-014 | rFin MUST not allow auditor role to alter tenant transactions or evidence. | Bao ve independence va audit trail. | P1 BR-LG-022/023 | P0 | Given auditor role; When edit/delete attempted; Then denied and log created. | M12 |

## 6. Constraints, assumptions, risks va glossary

### 6.1 Constraints

- On-premise, limited internet, no permanent public exposure.
- Go-live target 01/01/2028.
- One firm staff handles around 10 tenancy.
- Trading/services only; micro/household/banking/insurance/securities excluded.
- TT99/2025 va TT133/2016 are candidates; each must be confirmed and assigned by company/fiscal year.
- Local storage, backup, network, remote access va tax authority connectivity depend on client infrastructure.
- Legal values cannot be hard-coded; effective-date packages required.

### 6.2 Assumptions

| ID | Assumption | Validation | Status |
|---|---|---|---|
| ASM-FND-001 | 10 tenancy/user la target capacity, khong la formal limit cho moi workload. | Pilot pilot 10 tenancy with time tracking. | [VERIFY] |
| ASM-FND-002 | Moi client is one tenancy and has controlled onboarding. | Confirm client master and billing model. | [VERIFY] |
| ASM-FND-003 | Internet outage is managed by queued/export/reconcile workflow; no permanent public exposure. | Confirm network architecture and tax submission channel. | [VERIFY] |
| ASM-FND-004 | Trading/services scope is fully characterized by client list. | CFO and sales signoff. | OPEN |
| ASM-FND-005 | CFO/legal/IT owners will approve versioned compliance updates. | Name owner and SLA. | [VERIFY] |
| ASM-FND-006 | Legal baseline documents will be supplied before legal configuration freeze. | P1 document register. | OPEN |

### 6.3 Risk register

| Risk ID | Risk | Likelihood | Impact | Owner | Mitigation / residual action |
|---|---|---|---|---|---|
| RSK-FND-001 | Legal baseline or effective date wrong | High | Critical | Chief accountant + legal | Freeze only approved text; effective-date package; change approval; emergency reconfiguration. |
| RSK-FND-002 | Cross-tenant access leak | Low/Medium | Critical | System admin + security owner | Least privilege, tenant isolation test, access log, export restriction, incident playbook. |
| RSK-FND-003 | Opening balance migration error | Medium | High | Chief accountant | Parallel run, trial balance tie-out, adjustment chain, signoff. |
| RSK-FND-004 | Staff overload or role proliferation | Medium | High | Firm owner | Capacity dashboard, service tiers, role templates, workload rebalancing. |
| RSK-FND-005 | Tax filing misses deadline | Medium | High | Chief accountant | Configured task calendar, escalation, maker-checker and submission evidence. |
| RSK-FND-006 | E-invoice/e-document mismatch | Medium | High | Client-facing accountant | [VERIFY] format validation, status snapshot, exception queue and authority receipt. |
| RSK-FND-007 | Personal data overcollection or overexport | Medium | High | Data protection owner | Data inventory, purpose/consent, masking, export approval and deletion/hold workflow. |
| RSK-FND-008 | Backup restore fails | Low/Medium | Critical | System admin | Periodic restore test, checksum, recovery drills, offsite policy [VERIFY]. |
| RSK-FND-009 | Close reopening loses evidence chain | Medium | High | Chief accountant | Immutable reopen log, reason, snapshot and differential report. |
| RSK-FND-010 | Too many manual journals | Medium | High | Chief accountant | Journal policy, source requirement, threshold review and exception reports. |
| RSK-FND-011 | AML/KYC scope misunderstood | Medium | High | Firm owner + legal/compliance | Confirm instrument applicability; controlled onboarding and escalation. |
| RSK-FND-012 | Legacy repealed rules used | Medium | Critical | Chief accountant + legal | Legal register excludes repealed text as current; archive historical only; no silent mapping. |

### 6.4 Glossary VN/EN

| Vietnamese | English term | Meaning in rFin |
|---|---|---|
| Môi trường multi-tenancy | Tenant / tenancy | Mot cong ty khach hang la mot boundary du lieu va phan quyen rieng. |
| Bai bang ke toan | General ledger / GL | Tong hop but toan sau posting vao tai khoan va ky ke toan. |
| But toan | Journal entry | Debit/credit event with amount basis and source document. |
| Chung tu nguon | Source document | Evidence linking business event to accounting/tax/management treatment. |
| Sổ phụ | Subledger | Chi tiet AP, AR, asset, inventory or other transaction grouping. |
| Ngan hang ky | Period close | Lock period after reconciliations and approvals; reopen is exceptional and logged. |
| Mo lai ky | Period reopen | Revert a locked period with reason and approval, preserving original and amended records. |
| Chu kỳ ghi nhan den bao cao | Record-to-report | Source to GL to close to financial report. |
| Mua den thanh toan | Procure-to-pay | Requisition through payment and reconciliation. |
| Don hang den thu tien | Order-to-cash | Order through invoice, receipt and AR reconciliation. |
| Chua dinh ky | Temporary difference | Accounting/tax timing difference that reverses later. |
| Chua dinh ky thuong xuyen | Permanent difference | Difference that does not reverse under approved tax treatment. |
| Xac lap loai che do | Regime configuration | TT99/TT133 candidate selection per tenant and fiscal year/effective date. |
| Lam sat ngay hieu luc | Effective date | First date a rule/package or mapping applies. |
| But toan | Maker | User prepares the transaction. |
| Nguoi kiem tra | Checker / approver | Independent role approves before final effect. |
| Nguoi xet nghiem | Auditor | Read-only evidence consumer and finding issuer. |
| Canh bao ngoai le | Exception | Transaction not passing validation or needing policy decision. |
| Audit trail | Audit trail | Immutable history of who, what, when and why. |
| Luu tru so sach | Archiving | Retention of signed, readable and verifiable accounting/tax evidence. |
| Hieu luc chu ky so | E-signature / e-transaction | [VERIFY] legal evidence and verification status. |
| Hóa đơn điện tử | E-invoice | [VERIFY] invoice format/status/authority interaction. |
| Chung tu dien tu | E-document | [VERIFY] electronic document, checksum, timestamp and signature requirements. |
| Lich su chung tu | Amendment chain | Original and corrected/replaced documents are preserved. |
| Chot han thong tin | Data cutoff | End state used for close or legal filing. |
| Ty gia ngoai te | FX rate | Date-effective source/amount [VERIFY]. |
| TSCĐ | Fixed asset | Acquisition/depreciation/disposal and tax reconciliation. |
| Nguoi co lien quan | Related party | Effective relationship register and disclosure. |
| AML/KYC | AML/KYC | [VERIFY] applicability to accounting service firm onboarding and escalation. |
| On-premise | On-premise | Software and data operated inside controlled local infrastructure. |
| Exposure cong khai | Public exposure | Direct permanent public reachability, excluded from baseline. |

