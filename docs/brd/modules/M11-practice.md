# M11 - Accounting Practice Operations

## 1. Objective, scope, out of scope

### 1.1 Objective

rFin MUST operate an accounting practice across many client companies. The module MUST
manage onboarding/handover, engagement scope/fees, document collection, per-client deadlines,
work queue, maker-checker review, client approval, strict isolation, staff offboarding,
full client exit export and AML checks/recordkeeping for service providers.

### 1.2 Scope

- Client onboarding and handover.
- Engagement scope, exclusions, fee, renewal and acceptance.
- Document collection from email/chat files and controlled upload.
- Per-client deadline calendar across all clients.
- Work queue and staff workload allocation.
- Maker-checker review and client approval.
- Strict one-client/one-tenancy data isolation.
- Staff offboarding, access revocation and reassignment.
- Exit export of one client's full books.
- AML/customer due diligence, beneficial owner, risk and recordkeeping [VERIFY applicability].

### 1.3 Out of scope

- General CRM marketing/lead lifecycle beyond engagement/client master.
- Outsourced payroll tax filing detailed calculation; M07/M08.
- Public client portal/permanent public exposure.
- Legal AML reporting obligations beyond [VERIFY] official instrument.
- Automated AML conclusion or automated suspicious transaction report.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve practice, engagement risk and residual risk | Cannot approve own work except explicitly delegated |
| Practice manager | Allocate work, monitor deadlines and capacity | Cannot close unreviewed client work |
| Chief accountant | Approve accounting/tax scope and maker-checker | Cannot approve own work in strict mode |
| Client-facing accountant | Manage documents, workpapers, client follow-up and review | Cannot final approve high-risk own work |
| Junior data entry | Collect/enter documents and draft work | Cannot approve/post/exit-export |
| Client director | Approve workpapers, reports and engagement decisions | Cannot view another tenancy |
| AML/compliance officer | Review due diligence/UBO/risk/records | Cannot alter accounting records |
| Staff departing/offboarding | Read only pending approved handover before revocation | No export/deletion after exit unless approved |
| Auditor | Read-only approved workpapers/evidence | Cannot edit, approve or change client scope |
| System admin | Platform role and infrastructure | Cannot approve client accounting/AML |

### 2.1 Segregation of duties

| Action | Maker | Checker/approver | Hard block |
|---|---|---|---|
| Client onboarding | Client-facing/junior | Practice manager/compliance | No work before engagement/AML profile |
| Engagement scope/fee | Account manager | Firm owner/chief accountant | Price/scope change requires approved amendment |
| Document intake | Junior/accountant | Accountant/practice manager | Untrusted email/chat attachment must be scanned/classified |
| Work review | Maker | Independent checker | Maker cannot final approve own work |
| Client approval | Accountant | Client director/authorized approver | Unknown approver blocks approval |
| Staff offboarding | HR/practice manager | System admin/owner | Revocation before reassignment |
| Exit export | Client owner/authorized officer | Firm owner/chief accountant/compliance | Full export only approved/immutable/hash |
| AML risk/UBO | Compliance | AML/compliance approver | No unknown beneficial owner close |

## 3. Process flow

### 3.1 Client onboarding and handover

```mermaid
flowchart TD
  A[New client request] --> B[Create isolated client tenancy]
  B --> C[Collect legal entity and beneficial-owner data]
  C --> D{Engagement and AML profiles complete?}
  D -->|No| X[Exception/onboarding hold]
  D -->|Yes| E[Sign/approve engagement scope and fee]
  E --> F[Handover prior books/documents/contacts]
  F --> G[Validate opening balance and pending deadlines]
  G --> H[Assign staff and maker-checker roles]
  H --> I[Activate client work queue]
```

### 3.2 Engagement scope and fee

```mermaid
sequenceDiagram
  actor FirmOwner
  actor PracticeMgr
  actor Client
  participant rFin

  PracticeMgr->>rFin: Draft service scope, period and fee
  rFin->>rFin: Validate service list/exclusions/dependencies
  FirmOwner->>rFin: Approve firm terms and fee
  rFin->>Client: Request approved engagement acceptance
  Client-->>rFin: Authorized acceptance/signature
  rFin->>rFin: Activate scope and recurring deadline calendar
```

### 3.3 Document collection

```mermaid
flowchart LR
  E[Email/chat attachment] --> S[Scan/quarantine]
  S --> V{Malware and file type valid?}
  V -->|No| X[Reject/quarantine]
  V -->|Yes| D[Duplicate/hash/checksum]
  D --> C{Duplicate?}
  C -->|Yes| I[Link existing document]
  C -->|No| T[Tenant-classify/metadata]
  T --> R[Request missing required document]
  T --> W[Add workpaper and work queue]
```

### 3.4 Per-client deadline and work queue

```mermaid
flowchart TD
  A[Engagement scope] --> B[Generate statutory/client deadline calendar]
  B --> C[Create work items and dependencies]
  C --> D[Assign staff by skill/client capacity]
  D --> E[Maker prepares work]
  E --> F[Checker reviews]
  F --> G{Approved?}
  G -->|No| E
  G -->|Yes| H[Client approval]
  H --> I{Client approved?}
  I -->|No| E
  I -->|Yes| J[Complete/submit/archive]
```

### 3.5 Staff offboarding and reassignment

```mermaid
sequenceDiagram
  actor HR
  actor PracticeMgr
  actor SystemAdmin
  participant rFin

  HR->>PracticeMgr: Staff exit request
  PracticeMgr->>rFin: Handover open client work
  rFin->>rFin: Validate no unapproved work ownership conflict
  PracticeMgr->>rFin: Reassign or create blocked exception
  SystemAdmin->>rFin: Revoke active sessions and tenant roles
  rFin->>rFin: Archive access/approval log
```

### 3.6 Client exit and full export

```mermaid
flowchart TD
  A[Exit request] --> B[Verify authority and engagement close]
  B --> C{Outstanding work/tax/legal hold?}
  C -->|Yes| X[Block export/hold]
  C -->|No| D[Generate full client export]
  D --> E[Include master, vouchers, ledgers, reports, files, formulas, audit and approvals]
  E --> F[Checksum and independent verification]
  F --> G[Encrypt/package and authorized transfer]
  G --> H[Retain export approval and revoke practice access]
```

### 3.7 AML due diligence

```mermaid
flowchart LR
  A[Client/beneficial owner profile] --> B[Identity and relationship evidence]
  B --> C[Risk assessment]
  C --> D{Risk/flags acceptable?}
  D -->|No| E[Compliance review/escalation]
  D -->|Yes| F[Approve service/KYC period]
  E --> G{Approve/decline/exit?}
  G -->|Approve| F
  G -->|Decline/exit| H[Record decision and restriction]
  F --> I[Ongoing review and record retention]
```

## 4. Master data and field list

### 4.1 Client/company

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | One client one isolated tenancy | Yes | Immutable/unique | P0 |
| Legal name/tax code | Identity | Yes | Verified format [VERIFY] | P1 BR-LG-007 [VERIFY] |
| Entity type | Filing and 90-day rule profile [VERIFY] | Yes | Controlled/effective | M10 [VERIFY] |
| Fiscal year/regime | TT99/133 selection | Yes | Effective period | P1 BR-LG-001/002 [VERIFY] |
| Contacts/authorized approvers | Client communication authority | Yes | Identity/approval scope | P1 [VERIFY] |
| Engagement status | Active/hold/terminated | Yes | Controlled transition | P1 BR-LG-018 [VERIFY] |
| Assigned staff/workload | Responsibility | Yes | User/role/tenant scope | P2 RACI |
| AML risk profile | Due diligence risk level | Conditional | [VERIFY applicability] | P1 BR-LG-019 [VERIFY] |

### 4.2 Engagement

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Scope of services | Included/excluded work | Yes | Versioned and approved | P1 BR-LG-018 [VERIFY] |
| Service period | Start/end/renewal | Yes | End >= start | P1 [VERIFY] |
| Fee/currency/payment term | Commercial terms | Yes | Approved/contract evidence | P1 [VERIFY] |
| Responsible staff/checker | Delivery roles | Yes | SoD enforced | P2 RACI |
| Document and approval SLA | Request/response deadlines | Conditional | Effective date | P1 [VERIFY] |
| Client acceptance | Signature/date/authority | Yes | Verified approver | P1 BR-LG-006 [VERIFY] |
| Amendment | Scope/fee/change chain | Conditional | Original preserved | P1 [VERIFY] |

### 4.3 Deadline and work item

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Deadline code/type | VAT/CIT/PIT/payroll/close/annual | Yes | Effective deadline package | P1 BR-LG-007/M10 [VERIFY] |
| Due date/entity profile | Legal/client-specific date | Yes | Entity/effective period | P1 [VERIFY] |
| Work item ID | Task to complete | Yes | Unique tenant/period | P1 [VERIFY] |
| Dependency | Prior tasks | Conditional | No cycle | P1 [VERIFY] |
| Maker/checker/owner | Responsibility | Yes | Independent where high risk | P2 RACI |
| Status | Draft/prepared/review/client approved/submitted/closed | Yes | Controlled transition | P1 [VERIFY] |
| Escalation | Overdue/blocked/client pending | Conditional | Named escalation | P1 [VERIFY] |

### 4.4 Document collection

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Source | Email/chat/portal/upload/scanner | Yes | Controlled source | P1 BR-LG-022/023 |
| Tenant | Target client | Yes | Sender/list cannot cross tenant | P0/P1 |
| File hash/checksum | Integrity | Yes | Recalculate | P1 BR-LG-022 |
| MIME/type/size | File validation | Yes | Approved scanner/type/size | P1 BR-LG-021 |
| Period/document type | Workpaper/transaction/evidence | Conditional | Taxable period/date | P1 [VERIFY] |
| PII classification | Personal/sensitive/public | Yes | Encryption/access | P1 BR-LG-020/021 |
| Duplicate key | Source/thread/file hash | Yes | Duplicate link/review | P1 [VERIFY] |

### 4.5 AML/beneficial owner

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Client/UBO | Beneficial owner identity | [VERIFY applicability] | Identity/evidence/effective relationship | P1 BR-LG-019 [VERIFY] |
| Risk rating | Low/medium/high/[VERIFY] | Conditional | Approved risk model | P1 BR-LG-019 [VERIFY] |
| KYC due-diligence evidence | Identity/source/ownership | Conditional | Verified evidence/expiry | P1 BR-LG-019 [VERIFY] |
| PEP/sanctions/adverse check | Screening status | Conditional | Provider/evidence date | P1 [VERIFY] |
| Approval/escalation | Compliance decision | Conditional | Named approver/reason | P1 [VERIFY] |
| Review date | Next risk refresh | Conditional | Effective schedule | P1 [VERIFY] |
| Record-retention period | Legal hold/retention | Conditional | Date-effective | P1 BR-LG-019/022 [VERIFY] |

## 5. Business rules and worked examples

### 5.1 Core rules

1. rFin MUST enforce one-client/one-tenancy isolation.
2. rFin MUST not activate client work before engagement scope and authorization are approved [AML if applicable].
3. rFin MUST route email/chat attachments to the exact tenant and block ambiguous routing.
4. rFin MUST generate per-client deadlines for VAT/CIT/PIT/payroll/close/annual where approved.
5. rFin MUST use maker-checker for posting, tax filing, client approval and exit export.
6. rFin MUST preserve document hash and duplicate chain.
7. rFin MUST reassign open work when staff offboard.
8. rFin MUST revoke active sessions/roles on offboarding approval.
9. rFin MUST export complete client books only after authority/compliance review.
10. rFin MUST retain AML due-diligence and UBO evidence without inventing reporting duty.

### 5.2 Isolation example

User assigned to Client A and Client C:

- Search/list only A/C.
- User cannot view Client B.
- Cross-tenant API/query/export is denied.
- Any attempted access is logged.

Boundary test:

- User has valid role but wrong client assignment.
- rFin rejects and no partial list/export is created.

### 5.3 10-client workload example

Staff can handle an approved capacity of 10 clients [P0 target]:

- 10 clients have 5/3/2 task weight.
- If 40 open tasks per week and current load 35, new assignment to 36th is allowed only if SLA remains.
- Overdue/critical task cannot be assigned by capacity alone.
- Practice manager sees capacity and deadline risk.

No formal capacity limit is fixed; pilot/management must confirm.

### 5.4 Deadline calendar example

Client A:

- VAT filing, date package [VERIFY].
- PIT, date package [VERIFY].
- Monthly close, internal due date [VERIFY].
- Annual filing, entity 90-day package [VERIFY].

Client B:

- Same types but different fiscal year/regime/branch.
- rFin does not copy Client A deadline to Client B unless confirmed.

### 5.5 Full client exit export

One client export MUST include:

- Company and engagement profile.
- Chart of accounts/regime/fiscal-year mappings.
- Opening balances and all vouchers/journals.
- AP/AR/cash/inventory/asset/payroll/tax ledgers.
- Reports, close snapshots and formulas.
- Source documents, XML/PDF/images and chat/email source references.
- User/approval/audit history.
- AML/KYC/UBO records if legally part of approved export [VERIFY].
- Checksum and verification report.

### 5.6 AML example

Client beneficial owner evidence missing:

- Status = Pending, risk = [VERIFY].
- No AML-approved activation for high-risk/required scope.
- Compliance officer creates escalation and records decision.
- rFin does not generate a suspicious transaction report unless approved legal/baseline process.

No threshold, report code or reporting duty is stated until official instrument is supplied.

## 6. Journal entry matrix

Practice operations normally do not create accounting entries. If fee/receivable/expense activity
is posted, it follows M04/M03/M02.

| Event | Debit | Credit | Amount basis | VAT/CIT effect | Source document |
|---|---|---|---|---|---|
| Service fee invoiced | AR/client [VERIFY] | Service revenue/output VAT [VERIFY] | Engagement fee | VAT/CIT per M04/M08 | Engagement, invoice |
| Fee received | Cash/bank [VERIFY] | AR [VERIFY] | Paid amount | No duplicate revenue/VAT [VERIFY] | Receipt/bank evidence |
| Exit export cost | Expense/AR [VERIFY] | Cash/AP [VERIFY] | Approved fee | VAT/CIT [VERIFY] | Engagement amendment |

No practice-only account mapping is fixed.

## 7. Tax and legal impact mapping

| Area | Practice behavior | Evidence/return |
|---|---|---|
| Accounting service conditions | Verify engagement and practitioner scope | P1 BR-LG-018 [VERIFY] |
| AML/KYC | Due diligence/UBO/risk/recordkeeping | P1 BR-LG-019 [VERIFY] |
| Personal data | Minimise, mask and restrict documents | P1 BR-LG-020 |
| Cybersecurity | Scan, encrypt, log and revoke | P1 BR-LG-021 |
| Archiving | Retain full audit/workpaper/export | P1 BR-LG-022 |
| Accounting/tax deadlines | Generate client-specific calendar | P1 BR-LG-007/024 |
| Client approval/signature | Store authorized approver/signature | P1 BR-LG-006 [VERIFY] |

## 8. Vouchers, ledgers, reports and printed forms

### 8.1 Documents

- Client onboarding and handover checklist.
- Engagement scope/fee and amendment.
- Document collection register.
- Work queue/workpaper/review sign-off.
- Client approval.
- Staff offboarding and reassignment record.
- Exit export manifest/checksum/transfer record.
- AML/KYC/UBO risk/decision record.

### 8.2 Reports

- Multi-client deadline calendar.
- Work queue aging and capacity.
- Unresolved document requests.
- Maker-checker exception.
- Client approval status.
- Staff access/hand-over/offboarding.
- Exit export completeness/checksum.
- Cross-tenant access violation.
- AML review/review-date exception.

Official forms/layout [VERIFY].

## 9. Integrations and import/export

| Interface | Direction | Required control |
|---|---|---|
| Email/chat | Import into document intake | Exact tenant, malware scan, thread/hash and permission |
| Scanner/file share | Import | Tenant, checksum, duplicate and PII class |
| M01-M10 | Internal | Client scope/workflow/deadline and approval |
| KYC/AML provider | Optional import/export | [VERIFY interface/legal basis] |
| Client approval/e-signature | External controlled | Identity, signature, timestamp and expiry |
| Exit export package | Export | Full manifest, encryption, checksum, independent approval |

### 9.1 Integration rules

- Email attachment cannot be assigned to a guessed tenancy.
- Ambiguous sender/client mapping is held for manual verified assignment.
- Chat/email source and original message metadata are retained.
- Integration credentials are tenant-role restricted.
- Exit export is approved and encrypted, with no public exposure.

## 10. Controls, audit trail and period-lock behaviour

### 10.1 Controls

- Strict tenant isolation and explicit tenant assignment.
- Engagement/fee/AML prerequisites.
- Document scan/hash/duplicate.
- Deadline/dependency/work queue.
- Maker-checker/client approval.
- Staff offboarding revocation/reassignment.
- Exit export completeness/checksum/approval.
- AML record review and legal hold.

### 10.2 Audit trail

Retain tenant, client engagement, staff/role, action, timestamp, document source/hash,
scope/fee, deadline, work state, review/approval, access attempt, offboarding/reassignment,
AML decision/record, exit package/recipient/checksum and revoke evidence.

### 10.3 Period lock

Practice work may be completed after accounting period lock only with approved accounting
reopen and linked work item. Client approval or staff offboarding does not reopen the
accounting period. Exit export cannot delete or alter closed books.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-PRACTICE-001 | rFin MUST use one isolated tenancy for one client. | Core multi-client privacy. | P0/P1 BR-LG-020/021 | P0 | Given Client A; When user queries B; Then deny and log no partial data. | M12 |
| BR-PRACTICE-002 | rFin MUST block work before engagement scope and client authority are approved. | Contract/internal control. | P1 BR-LG-018 [VERIFY] | P0 | Given unsigned engagement; When task started; Then blocked. | Engagement master |
| BR-PRACTICE-003 | rFin MUST support onboarding and handover checklist. | Complete migration. | P1 BR-LG-022/023 [VERIFY] | P0 | Given 10 opening/handover items; When 1 open; Then onboarding status not Complete. | M13 |
| BR-PRACTICE-004 | rFin MUST version engagement scope and fee. | Change control. | P1 [VERIFY] | P0 | Given fee/scope changed; When approved; Then old/new scope and amendment visible. | BR-PRACTICE-002 |
| BR-PRACTICE-005 | rFin MUST import email/chat attachments only into verified client tenancy. | Prevent document leakage. | P1 BR-LG-020/021/023 | P0 | Given ambiguous sender; When attachment uploaded; Then hold and no guessed assignment. | Document intake |
| BR-PRACTICE-006 | rFin MUST scan and checksum collected documents. | Evidence integrity. | P1 BR-LG-021/022 | P0 | Given malware or mismatch; When upload; Then quarantine and no workpaper link. | BR-PRACTICE-005 |
| BR-PRACTICE-007 | rFin MUST detect duplicate document hash. | Avoid duplicate work. | P1 [VERIFY] | P1 | Given same file in same tenant; When uploaded; Then duplicate linked to original. | BR-PRACTICE-006 |
| BR-PRACTICE-008 | rFin MUST generate one deadline calendar per client. | Cross-client deadline control. | P1 BR-LG-007/024 [VERIFY] | P0 | Given 10 clients; When dashboard opened; Then each tenant/deadline/owner visible only to scope. | M08/M10 |
| BR-PRACTICE-009 | rFin MUST create work item dependencies. | Close/order control. | P1 [VERIFY] | P0 | Given VAT task depends on bank/AR/AP; When dependency open; Then VAT work blocked or exception. | M02/M03/M04 |
| BR-PRACTICE-010 | rFin MUST maintain capacity/work queue. | Staff workload. | P2 operating target | P1 | Given staff capacity exceeded; When work assigned; Then warning/escalation and reassignment option. | Work queue |
| BR-PRACTICE-011 | rFin MUST enforce maker-checker by work item. | Quality/control. | P1 BR-LG-018/023 | P0 | Given maker is checker; When approve; Then denied. | RACI |
| BR-PRACTICE-012 | rFin MUST require client approval for report/file when configured. | Authority evidence. | P1 BR-LG-006 [VERIFY] | P0 | Given unknown approver; When approval request; Then deny pending identity. | e-signature |
| BR-PRACTICE-013 | rFin MUST revoke/offboard staff after exit approval. | Access control. | P1 BR-LG-021 | P0 | Given staff exits; When approved; Then active sessions/roles revoked within [VERIFY SLA]. | HR/system |
| BR-PRACTICE-014 | rFin MUST reassign or block open work on offboarding. | Work continuity. | P1 [VERIFY] | P0 | Given 5 open work items; When staff leaves; Then 5 reassigned/blocked before revocation. | BR-PRACTICE-013 |
| BR-PRACTICE-015 | rFin MUST support full client exit export. | Client data port. | P1 BR-LG-022 [VERIFY] | P0 | Given approved exit; When export; Then masters, books, vouchers, reports, files and audit manifest complete. | M01-M13 |
| BR-PRACTICE-016 | rFin MUST checksum and independently verify exit export. | Export integrity. | P1 BR-LG-022 | P0 | Given 10GB export; When package generated; Then manifest/checksum verification pass. | BR-PRACTICE-015 |
| BR-PRACTICE-017 | rFin MUST encrypt exit export and restrict recipient. | Data protection. | P1 BR-LG-020/021 | P0 | Given unapproved recipient; When transfer; Then deny. | BR-PRACTICE-016 |
| BR-PRACTICE-018 | rFin MUST retain no extra client copy after exit where lawful policy requires deletion. | Retention/minimisation. | P1 BR-LG-020/022 [VERIFY] | P1 | Given approved deletion; When legal hold absent; Then practice copy deleted and deletion log retained. | Exit export |
| BR-PRACTICE-019 | rFin MUST support AML/KYC/UBO risk status only where applicable. | Regulatory compliance. | P1 BR-LG-019 [VERIFY] | P0 | Given unknown UBO/effective service; When activate; Then HOLD pending compliance decision. | P1 |
| BR-PRACTICE-020 | rFin MUST not invent AML/suspicious-report duties. | Legal accuracy. | P1 BR-LG-019 [VERIFY] | P0 | Given no approved baseline; When AML record exists; Then no false reporting statement; process remains VERIFY. | BR-PRACTICE-019 |
| BR-PRACTICE-021 | rFin MUST support AML record review dates and legal hold. | Ongoing compliance. | P1 BR-LG-019/022 [VERIFY] | P1 | Given review due 2028-01-31; When due; Then compliance queue/notice. | BR-PRACTICE-019 |
| BR-PRACTICE-022 | rFin MUST log every cross-tenant access attempt. | Security/audit. | P1 BR-LG-021/023 | P0 | Given wrong-tenant API request; When denied; Then user/tenant/time/action recorded. | M12 |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M11-001 | Accounting service conditions and engagement scope requirements | P1 BR-LG-018 official text | Critical |
| VFY-M11-002 | AML scope, UBO, screening, reporting and recordkeeping for service providers | P1 BR-LG-019 official text | Critical |
| VFY-M11-003 | Client approver/e-signature validity and recordkeeping | P1 BR-LG-006 official text | High |
| VFY-M11-004 | Email/chat intake PII and document retention requirements | P1 BR-LG-020/022 text | High |
| VFY-M11-005 | Per-client statutory deadline source and entity-type calendar | P1 BR-LG-007/024 official text | Critical |
| VFY-M11-006 | Staff offboarding revoke SLA and work reassignment authority | Company security/HR policy | High |
| VFY-M11-007 | Full client exit export manifest and retention/deletion rule | Contract/accounting/tax/personal-data text | Critical |
| VFY-M11-008 | AML provider integration and record format | Legal/compliance and provider technical baseline | High |
| VFY-M11-009 | Client 10-user capacity and workload thresholds | Pilot data and CFO approval | Medium |
| VFY-M11-010 | Engagement fee VAT and accounting mapping | M08 and M04 official baseline | High |
