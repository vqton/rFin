# M12 - Non-functional and System Requirements

## 1. Objective, scope, out of scope

### 1.1 Objective

rFin MUST operate as a compliant, on-premise, multi-client accounting system with
least-privilege access, immutable evidence, tested recovery, encrypted data, offline legal
updates, measurable performance, Vietnamese usability and controlled licensing/support.

### 1.2 Scope

- Circular 99 Article 28 conformity [VERIFY exact article text and effective date].
- Legal conformity, accuracy and no duplication.
- Chronological change trail.
- Tamper warning or blocking.
- Timely data output.
- Connectivity and interoperability.
- Upgradability and offline update packages.
- Roles and least privilege.
- Immutable audit log.
- E-signature.
- Backup and tested restore with RPO/RTO.
- Retention and legal destruction.
- Personal-data duties.
- Encryption.
- Performance volumes and concurrency.
- Usability and Vietnamese Unicode.
- Number/date formats and VND rounding.
- Licensing and support.

### 1.3 Out of scope

- Public SaaS/PaaS hosting and permanent public exposure.
- A single hard-coded RPO/RTO until owner and legal/compliance approve [VERIFY].
- Third-party security certification not attached as baseline.
- Mobile/native applications unless later approved.

## 2. Actors, permissions and segregation of duties

| Actor | Permissions | Restrictions |
|---|---|---|
| Firm owner | Approve security, backup, licensing and risk | Cannot bypass audit or tenant isolation |
| System admin | Platform, backup, account and tenant infrastructure | Cannot approve accounting/tax posting or read hidden PII |
| Security admin | Security policy, keys and monitoring | Cannot alter accounting data |
| Database admin | Backup/restore and database operations | Cannot bypass application audit or tenant boundaries |
| Compliance officer | Audit, retention, legal hold and data destruction | Cannot alter posted accounting data |
| Auditor | Read-only audit and evidence | Cannot export unrestricted PII |
| Chief accountant | Accounting policy and close approval | Cannot grant own unrestricted system role |
| User | Tenant/client work according to least privilege | No cross-tenant or break-glass default |

### 2.1 Segregation of duties

| Action | Maker | Independent checker | Hard block |
|---|---|---|---|
| Role grant | System admin/manager | Firm owner/security/compliance | Privileged role requires independent approval |
| Backup restore | DBA/system admin | Security/compliance/accounting owner | Restore cannot erase audit/legal hold |
| Legal update package | Release operator | Compliance/chief accountant | No unsigned/unverified update |
| Key/config change | Security admin | Independent security owner | Audit key or crypto config needs approval |
| Destruction | Data owner/compliance | Independent approver | Legal hold or active accounting period blocked |
| Break-glass | Named administrator | Firm owner/security + post-review | MFA/reason/time-limited access |

## 3. Legal and process flows

### 3.1 Circular 99 Article 28 control flow

```mermaid
flowchart TD
  A[Transaction entered] --> B{Legal conformity check?}
  B -->|No| X[Block/exception]
  B -->|Yes| C{Accuracy and duplicate check?}
  C -->|No| X
  C -->|Yes| D[Chronological immutable posting]
  D --> E[Append audit trail]
  E --> F{Tamper detected?}
  F -->|Yes| G[Warning/block and incident review]
  F -->|No| H[Timely report/export/output]
  H --> I[Online/offline connectivity check]
  I --> J[Upgrade availability and rollback record]
```

[VERIFY]: Circular 99 Article 28 exact paragraph text, number, date and amendment must be
attached before this control flow becomes a confirmed legal requirement.

### 3.2 Offline legal update flow

```mermaid
flowchart TD
  A[Release operator receives signed package] --> B[Verify manifest/signature/checksum]
  B --> C{Package valid and effective date?}
  C -->|No| X[Quarantine package]
  C -->|Yes| D[Import in staging copy]
  D --> E[Compliance and accounting UAT]
  E --> F{Approved and backward compatible?}
  F -->|No| X
  F -->|Yes| G[Schedule tenant-effective activation]
  G --> H[Backup and snapshot]
  H --> I[Activate package/record version]
  I --> J[Rollback package if exception]
```

### 3.3 Backup/restore flow

```mermaid
sequenceDiagram
  actor Backup as Backup operator
  actor Restore as Restore operator
  actor Security
  actor Compliance
  actor Accounting as Chief accountant
  participant rFin

  Backup->>rFin: Run encrypted backup snapshot
  rFin-->>Backup: Checksum and job status
  Security->>rFin: Verify key/access and immutability
  Compliance->>rFin: Verify legal hold/retention
  Accounting->>rFin: Approve restore test
  Restore->>rFin: Restore in isolated test environment
  rFin-->>Accounting: RPO/RTO evidence and reconciliation
```

### 3.4 Tamper and incident flow

```mermaid
flowchart LR
  A[Audit/transaction checksum mismatch] --> B[Tamper warning]
  B --> C{Severity/critical control?}
  C -->|High| D[Block affected operation]
  C -->|Medium| E[Limit operation and escalation]
  D --> F[Create incident record]
  E --> F
  F --> G[Security/compliance investigation]
  G --> H[Restore/repair only approved snapshot]
```

## 4. Master data and field list

### 4.1 Role and privilege

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant ID | Role scope | Yes | Exact tenant, no global default | P0 |
| Role code | Least-privilege role | Yes | Approved role template | P1 BR-LG-018/021 [VERIFY] |
| Permission | Action/resource scope | Yes | Deny by default | P1 BR-LG-021 [VERIFY] |
| Effective period | Role start/end | Yes | No overlap ambiguity | P1 [VERIFY] |
| Approver | Privilege approver | Yes | Independent from requester | P2 RACI |
| MFA status | Strong authentication | Conditional | Required for high risk [VERIFY] | P1 BR-LG-021 [VERIFY] |

### 4.2 Audit log

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Tenant/user/role | Who and scope | Yes | Authenticated identity | P1 BR-LG-022/023 |
| Action/object | Create/edit/delete/export/post/lock | Yes | Controlled action code | P1 [VERIFY] |
| Timestamp | Chronological event time | Yes | Server time/source | P1 BR-LG-022/023 [VERIFY] |
| Before/after | Change evidence | Conditional | Encrypted if PII | P1 BR-LG-020/022 |
| Correlation ID | Transaction chain | Yes | Unique and linked | P1 [VERIFY] |
| Hash/checksum | Tamper evidence | Yes | Recalculate; append only | P1 BR-LG-022 [VERIFY] |
| Event reason/approval | Change authority | Conditional | Required for sensitive action | P1 [VERIFY] |

### 4.3 Update package

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Package ID/version | Unique release | Yes | Signed and immutable | P1 [VERIFY] |
| Instrument/effective date | Legal change source | Yes | [VERIFY] source attached | P1 legal matrix |
| Tenant scope | Applicable tenant/regime | Conditional | Effective and approved | P0/P1 |
| Manifest/checksum/signature | Package integrity | Yes | No unsigned activation | P1 BR-LG-021/022 |
| Compatibility | Required system version | Yes | Staging test pass | P1 [VERIFY] |
| Rollback package | Previous state | Yes | Tested | P1 [VERIFY] |

### 4.4 Retention and destruction

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| Record class | Accounting/tax/audit/PII/operational | Yes | Approved policy | P1 BR-LG-022/20 [VERIFY] |
| Retention period | Date-effective period | Yes | No unverified hard-code | P1 [VERIFY] |
| Legal hold | Suspends destruction | Conditional | Named approver | P1 BR-LG-022 [VERIFY] |
| Destruction method | Secure delete/key destruction/archive | Yes | Approved and logged | P1 [VERIFY] |
| Certificate/approval | Destruction evidence | Yes | Independent approver | P1 [VERIFY] |

### 4.5 Licensing and support

| Field | Meaning | Mandatory | Validation | Legal source |
|---|---|---|---|---|
| License/customer ID | Tenant entitlement | Yes | Valid effective license | Contract [VERIFY] |
| Module/seat limit | Purchased scope | Yes | No overuse | Contract [VERIFY] |
| Support tier/SLA | Response/restoration terms | Conditional | Effective contract | P2 [VERIFY] |
| Offline activation | Limited-internet license | Conditional | Secure signed entitlement | P1 BR-LG-021 [VERIFY] |

## 5. Business rules, worked examples and targets

### 5.1 Legal conformity

1. rFin MUST validate transactions against the effective regime, period and approved mapping.
2. rFin MUST reject or hold transactions that lack mandatory source/evidence.
3. rFin MUST prevent duplicate posting by controlled document/line key.
4. rFin MUST retain chronological before/after change history.
5. rFin MUST block or warn on tamper and checksum mismatch.
6. rFin MUST output reports promptly and preserve exact source snapshot.
7. rFin MUST support controlled online/offline updates and interoperability.
8. rFin MUST remain upgradable without loss of audit/accounting history.

### 5.2 Circular 99 Article 28 legal source

Legal source for NFR:

- Circular 99/2025 — Article 28 [VERIFY exact title/clause/effective date].
- The exact requirements and amendatory text must be supplied before acceptance.
- P1 is the only compliance-matrix source until article text is attached.

No penalty amount or specific retention period is assumed.

### 5.3 RPO/RTO targets

The NFR baseline requires owner-approved targets [VERIFY]:

| Scenario | Proposed watch target | Status |
|---|---|---|
| Routine database backup | [VERIFY 15/30/60 min RPO] | Draft/watch only |
| Disaster/tenant restore | [VERIFY 4/8-hour RTO] | Draft/watch only |
| Legal update rollback | [VERIFY 30/60-min rollback window] | Draft/watch only |
| Major facility outage | [VERIFY] | Draft/watch only |

Acceptance may not claim a value is regulatory or contractual until approved.

### 5.4 Performance volume example

Baseline assumptions [VERIFY]:

- 10 clients per staff and 100 company tenants [pilot target].
- 10,000 general ledger lines per month per tenant.
- 100 concurrent users [watch target].
- 1,000,000 lines in 5-year tenant history [watch target].
- Peak 500 journal submissions in 10 minutes [watch target].

No target is final until benchmark pilot approves it.

### 5.5 VND and date/number formats

- Locale: vi-VN.
- Dates: approved display DD/MM/YYYY [VERIFY print/export convention].
- Numbers: decimal separator comma, thousand separator dot in Vietnam UI [VERIFY].
- VND: no decimal in UI unless approved; rounding 1 VND [VERIFY for specific calculations].
- Other currency precision follows approved currency configuration.
- Unicode: Vietnamese diacritics and normal Unicode sorting/export must be preserved.

### 5.6 Concurrency and uniqueness

Example:

- Two users create invoice number V1 at the same tenant/type/symbol.
- System assigns exactly one; second receives duplicate/conflict.
- Import and posting use optimistic locking and idempotency.
- No lost update or partial posting.

### 5.7 Usability

- Critical actions have clear reason/next step and no ambiguous success.
- Errors identify field, rule and remedy.
- Keyboard/accessibility [VERIFY requirement].
- Mobile is not in scope for MVP.
- Cross-tenant switching requires explicit client selection and reauthorization.

## 6. Controls and technical requirements

### 6.1 Security

- Deny-by-default RBAC and tenant scope.
- MFA/strong auth for privileged and remote users [VERIFY].
- Password or secret policy [VERIFY].
- Encryption at rest and in transport [approved algorithms/keys [VERIFY]].
- Key rotation and restricted key access.
- Data masking and PII export approval.
- Session timeout/revocation.
- Antivirus/malware scan for uploaded documents.
- Security patch and vulnerability remediation SLA [VERIFY].

### 6.2 Connectivity

- Core accounting works in limited/offline network.
- Sync/update operations are queued and idempotent.
- Export/import formats and API versions are controlled.
- No permanent public exposure.
- Network disconnection does not bypass posting/evidence controls.

### 6.3 E-signature

- Signer identity/role/certificate.
- Document hash and timestamp.
- Signature status valid/invalid/unknown.
- Verification failure blocks final approval or requires approved exception.
- [VERIFY] legal instrument/article/validity/retention.

### 6.4 Audit and tamper

- Append-only audit log.
- Hash-chain or equivalent approved tamper evidence.
- Protected backup copies.
- Alert and block on mismatch.
- No system administrator ability to silently amend audit data.

### 6.5 Legal destruction

- Destruction follows approved record class and retention period.
- Legal hold overrides destruction.
- Independent approval and destruction certificate.
- Personal-data deletion log may be retained if no PII [VERIFY].

## 7. Integrations and versioning

| Interface | Direction | Requirement |
|---|---|---|
| Email/chat/document | Import | Tenant, hash, malware, PII and duplicate |
| Tax provider/authority | Export/import | Period-effective schema and idempotency |
| Third-party e-invoice provider | Import/export | Approved on-premise file/on-demand interface; signature/status/XML/hash; selected-vendor schema and acknowledgements [VERIFY] |
| Bank | Import/export | Format, checksum, tenant and reconciliation |
| Backup storage | Local/offsite [VERIFY] | Encryption/checksum/RPO/RTO test |
| Update package | Offline import | Signed manifest/checksum/rollback |
| API/CSV/XML | Import/export | Schema version and control totals |

## 8. Availability and recovery

- Recovery uses isolated test environment.
- Restore validation includes tenant counts, trial balance, audit checksum and latest close snapshot.
- Backup metadata and encryption key recovery are separately protected.
- Legal hold and client access are restored or remain restricted.
- Tested restore frequency [VERIFY].
- Backup success/failure alert and trend report.

## 9. Acceptance measurements

| Metric | Watch target | Verification |
|---|---|---|
| API/page response | [VERIFY] p95 ms | Benchmark pilot |
| 100 concurrent users | No cross-tenant loss or lost update | Load test |
| 10,000 GL lines/tenant/month | Complete import/post within [VERIFY] | Volume test |
| Restore RPO/RTO | Approved target [VERIFY] | Restore drill |
| Audit chain | 100% event checksum valid | Integrity test |
| Offline update | 100% signed package validation | Staging test |
| Vietnamese Unicode | 100% sample round-trip | UTF-8/import/export test |
| VND rounding | 0 unexpected 1-VND residual | Boundary test |

## 10. Vouchers, ledgers, reports and evidence

### 10.1 Output evidence

- System conformance/architecture record.
- Role/privilege matrix.
- Audit log export.
- Backup/restore test report.
- Encryption/key policy.
- Update package manifest and UAT.
- Performance/load report.
- RPO/RTO approval.
- Licensing/support record.

### 10.2 Reports

- Audit integrity report.
- Privilege and cross-tenant access report.
- Backup status/restore test.
- Update package status.
- Failed/blocked operation.
- Retention/destruction report.
- License/seat usage.
- Support incident/SLA.

## 11. Requirements with acceptance criteria

| ID | Statement | Rationale | Legal source | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|---|---|
| BR-NFR-001 | rFin MUST comply with Circular 99 Article 28 once attached text is confirmed. | Legal conformity. | Circular 99/2025 Art.28 [VERIFY] | P0 | Given article text available; When transaction/output audited; Then each confirmed clause is covered and traceable. | P1 |
| BR-NFR-002 | rFin MUST reject/hold inaccurate or duplicate transaction data. | Accuracy/no duplication. | Circular 99 Art.28 [VERIFY] | P0 | Given duplicate source key; When submit; Then rejected or existing record linked. | M01-M11 |
| BR-NFR-003 | rFin MUST maintain chronological before/after audit trail. | Chronological change trace. | P1 BR-LG-022/023 [VERIFY] | P0 | Given edit; When audit opens; Then original/new/time/user/role visible ordered. | Audit log |
| BR-NFR-004 | rFin MUST warn/block on tamper or checksum mismatch. | Integrity. | Circular 99 Art.28 [VERIFY] | P0 | Given mismatch; When operation runs; Then warning/block and incident created. | NFR audit |
| BR-NFR-005 | rFin MUST deliver reports/exports in a timely, complete and reproducible manner. | Timely output. | Circular 99 Art.28 [VERIFY] | P0 | Given approved report; When run; Then control total and snapshot complete within [VERIFY] target. | M10 |
| BR-NFR-006 | rFin MUST support limited/offline connectivity and controlled synchronization. | On-premise deployment. | P0 deployment [VERIFY] | P0 | Given network unavailable; When core workflow used; Then local controls remain and queue is idempotent. | Architecture |
| BR-NFR-007 | rFin MUST support offline signed legal update packages. | Legal upgradability. | P1/Circular 99 [VERIFY] | P0 | Given valid signed package; When staged; Then compliance UAT/backup/activation/rollback pass. | Release process |
| BR-NFR-008 | rFin MUST use deny-by-default tenant and role least privilege. | Data isolation/security. | P1 BR-LG-018/020/021 | P0 | Given no permission; When cross-tenant operation; Then denied and logged. | M11 |
| BR-NFR-009 | rFin MUST keep audit log append-only and immutable. | Evidence integrity. | P1 BR-LG-022/023 | P0 | Given admin attempts delete log; When submit; Then denied and incident created. | Audit log |
| BR-NFR-010 | rFin MUST support approved e-signature verification. | Legal approval. | P1 BR-LG-006 [VERIFY] | P0 | Given invalid/unknown signature; When final sign; Then block unless approved exception. | M10/M11 |
| BR-NFR-011 | rFin MUST provide encrypted backup and restore test. | Continuity/recovery. | P1 BR-LG-021/022 [VERIFY] | P0 | Given approved RPO/RTO; When restore drill; Then evidence meets target. | Backup |
| BR-NFR-012 | rFin MUST use owner-approved RPO and RTO values. | Recovery target. | P1/contract [VERIFY] | P0 | Given target missing; When acceptance claimed; Then status HOLD/VERIFY. | BR-NFR-011 |
| BR-NFR-013 | rFin MUST apply record retention and legal hold. | Recordkeeping. | P1 BR-LG-022 [VERIFY] | P0 | Given legal hold; When retention expires; Then destruction blocked. | Compliance |
| BR-NFR-014 | rFin MUST execute legal destruction with approval/certificate. | Secure disposal. | P1 [VERIFY] | P1 | Given approved destruction; When run; Then certificate and audit retained. | BR-NFR-013 |
| BR-NFR-015 | rFin MUST minimise personal data and mask/export it by role. | Personal-data duties. | P1 BR-LG-020 [VERIFY] | P0 | Given ordinary role; When PII query/export; Then only approved fields, logged. | M11 |
| BR-NFR-016 | rFin MUST encrypt sensitive data at rest and in transit. | Security. | P1 BR-LG-021 [VERIFY] | P0 | Given payroll/bank export; When tested; Then approved encryption and key control pass. | M07/M02 |
| BR-NFR-017 | rFin MUST support ownership/restore key procedures. | Recovery/key safety. | P1 [VERIFY] | P0 | Given key unavailable; When restore; Then dual control/key escrow process. | BR-NFR-011 |
| BR-NFR-018 | rFin MUST meet approved performance volumes. | Usability/capacity. | P2 baseline [VERIFY] | P1 | Given pilot volume; When benchmark; Then p95/throughput meet approved target. | Architecture |
| BR-NFR-019 | rFin MUST support approved concurrent users without lost updates. | Concurrency. | P2 [VERIFY] | P0 | Given 100 concurrent and duplicate voucher; When submit; Then exactly one record. | Core |
| BR-NFR-020 | rFin MUST support Vietnamese Unicode and locale formats. | User localization. | P0 Vietnamese [VERIFY] | P0 | Given Vietnamese text; When round-trip UI/XML/export; Then unchanged. | i18n |
| BR-NFR-021 | rFin MUST apply date/number/VND rounding consistently. | Financial accuracy. | P1 [VERIFY] | P0 | Given 1 VND residual; When allocation/export; Then approved residual or block. | M01-M10 |
| BR-NFR-022 | rFin MUST enforce licensed modules/seats and offline activation. | Licensing. | Contract [VERIFY] | P0 | Given expired/over-seat license; When core or module used; Then controlled warning/block. | License |
| BR-NFR-023 | rFin MUST provide support SLA and incident evidence. | Support continuity. | Contract [VERIFY] | P1 | Given Severity 1 incident; When raised; Then response/escalation within approved SLA. | Support |

## 12. Open questions and [VERIFY] items

| ID | Open item | Required evidence | Risk |
|---|---|---|---|
| VFY-M12-001 | Circular 99 Article 28 exact text/article clause/effective date | Official Circular 99/2025 text | Critical |
| VFY-M12-002 | RPO/RTO and restore-test frequency | CFO/security/operation policy | Critical |
| VFY-M12-003 | Encryption algorithms, key management and MFA requirements | P1/approved security standard | Critical |
| VFY-M12-004 | PII/retention/destruction periods and legal hold | P1 personal-data/archiving text | Critical |
| VFY-M12-005 | E-signature validity and audit requirements | P1 BR-LG-006 official text | Critical |
| VFY-M12-006 | Performance/concurrency benchmark volumes | Pilot/SLA/architecture approval | High |
| VFY-M12-007 | Vietnamese date/number/Unicode display and export convention | Company/UI specification | High |
| VFY-M12-008 | VND rounding rule by module | Accounting/tax policy | Critical |
| VFY-M12-009 | Offline update signing and rollback authority | Release/security/compliance policy | Critical |
| VFY-M12-010 | Licensing/seats/activation/offline support terms | Contract/vendor baseline | High |
| VFY-M12-011 | Support incident severity and SLA | Contract/support policy | High |
| VFY-M12-012 | Patch/vulnerability and backup retention schedule | Security/operations policy | High |
