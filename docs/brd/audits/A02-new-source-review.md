# A02 - Review of Newly Supplied Official Texts

**Status:** Draft
**Date:** 2026-12-04
**Scope:** Newly added files in `docs/official_text` after Audit A01. This supplements, but does not replace, A01's Circular 99/2025 review.

## 1. New source inventory

| Supplied file(s) | Identification and coverage | Auditability |
|---|---|---|
| `133_2016_TT-BTC(15577).pdf` through `(15589).pdf` | Circular 133/2016/TT-BTC; five Gazette part-pairs run continuously from Công báo 1099+1100 through 1107+1108. Continuation markers join the first four parts; the last part ends without another continuation marker. | Text extractable; original Circular content and annexes are present. No amending instrument was supplied with these parts. |
| `2026_172_41_VBHN-VPQH.docx` | Document identifies itself as Consolidated Document 41/VBHN-VPQH dated 16 March 2026, consolidating Accounting Law 88/2015/QH13 and amendments including Laws 56/2024/QH15 and 108/2025/QH15. It states the latter took effect 01 July 2026. | Text extractable. This report relies on the document's own consolidation statement; separate amending laws were not attached. |
| `254-ndcp.signed.pdf` | Filename indicates Decree 254; PDF has 55 pages, but its extractable text is only the signer block. | Body, title, articles, effective date and transition provisions are not text-searchable; no citation is accepted from it. |
| `91-btc.signed.pdf` | Filename indicates a Ministry of Finance instrument numbered 91; PDF has 97 pages, but its extractable text is only the signer block. | Instrument title, subject, articles and effective date cannot be located from the supplied text layer; no citation is accepted from it. |

The two signed PDFs are present as files, but are not usable as text for the requested article-by-article verification. The local OCR recognizer available in this environment is English-only; I have not treated OCR guesses as legal evidence.

## 2. Citation audit for newly readable texts

| Requirement ID | Cited source | Verdict | Correct text located in supplied source | Severity |
|---|---|---|---|---|
| BR-LG-002; BR-GL-001 | Circular 133/2016, article/effective date not stated in the matrix | supported | Articles 1-2 limit this regime to qualifying SMEs (including micro-enterprises) and exclude specified entities, including State-owned enterprises, enterprises with State ownership above 50%, public companies and cooperatives; special regimes may also apply. Article 93(1) applies it to fiscal years beginning on/after 01/01/2017 and replaces the SME-related provisions of Decision 48/2006 and Circular 138/2011. The supplied text is the original instrument; later amendment/current-status evidence is still required. | Critical |
| BR-LG-002; BR-MIG-010 | Circular 133 Article 3 and Circular 99 Article 31(3) | supported | Circular 133 Article 3 describes SME regime choice and notification under its original text. Read with Circular 99 Article 31(1), its old Circular 200 option must not be offered as a current regime; Circular 99 Article 31(3) separately permits specified units to choose Circular 99, with minimum one-year consistency and comparative restatement/disclosure. | Critical |
| BR-MIG-005/007/009/013 | Circular 133 Article 91 | supported | Article 91 gives specific opening-balance conversions, including 1113/1123, 121, 142, 1388/244, 159/229, 311/315/3411/3412, 3414 and qualifying 335 balances. These are not a general 133-to-99 chart conversion. | Critical |
| BR-LG-003 | Accounting Law 88/2015/QH13, as consolidated in 41/VBHN-VPQH | supported | The consolidated text supplies the current accounting-law source stated in its preamble. Relevant provisions include Articles 16-20 (documents and signing), 27 (book corrections), 41 (retention), and 56-68 (outsourced accounting and accounting-service business). The legal matrix should cite the applicable article/clause rather than the Law generically. | High |
| BR-LG-006; BR-NFR-010 | Accounting Law Article 19(4) | supported | Electronic accounting documents require an electronic signature or another electronic confirmation under electronic-transactions law. This does not establish signature validity, certificate rules, timestamp, evidentiary effect or verification procedure; those source texts remain necessary. | High |
| BR-LG-018; BR-PRACTICE-002/011 | Accounting Law Articles 56, 59-61, 67-68 | supported | Outsourced accounting requires a written contract (Art. 56); service businesses must meet organisational/licensing conditions (Arts. 59-61); service providers have responsibilities including professional conduct, continuing knowledge and professional-liability insurance as prescribed (Art. 67); specified conflicts or inability to perform prohibit providing the service (Art. 68). | Critical |
| BR-LG-022; BR-PRACTICE-015/018; BR-NFR-013/014 | Accounting Law Article 41 | supported | Accounting records must be safeguarded; be transferred to archive within 12 months after year-end or completion of accounting work; be retained at least 5 years for management records not directly used to post/prepare financial statements, at least 10 years for direct accounting records, books and annual financial statements, and permanently for records of historical or important economic/security/defence significance. The legal representative is responsible for arranging retention. Governmental detail on record classes, periods, start dates, storage and destruction is delegated and not supplied. | Critical |
| BR-LG-023; BR-GL-018/019 | Accounting Law Articles 16-20 and 27 | supported | Articles 16-20 govern voucher content, creation, signing and electronic confirmation. Article 27 prohibits erasing the trace of an error; specifies correction methods; requires correction in the year discovered and disclosure when the annual financial statements have already been submitted; electronic-book corrections use an adjustment voucher. Existing correction/reversal requirements do not yet encode all these distinctions. | High |
| BR-LG-019; BR-PRACTICE-019/020/021 | AML law/instruments | not found | The newly supplied Accounting Law and Circular 133 texts do not establish the AML scope, customer/beneficial-owner due diligence, reporting triggers or AML retention duties of accounting service firms. | Critical |
| BR-AR-004; BR-LG-004 | Decree 254/2026, as named in the BRD and filename | not found | The supplied PDF's body is not extractable; no article, issue date, effective date or invoice obligation was located. Treat the item as unverified, not confirmed by the filename or signature block. | Critical |
| No mapped BRD requirement yet | `91-btc.signed.pdf` | not found | The supplied scan does not reveal the instrument's title, subject, article or effective date. Identify the instrument from a searchable official copy before mapping it to a BR-LG rule. | High |

## 3. Obligations in the new readable texts missing or incomplete in the BRD

| Source | Missing or incomplete BRD coverage | Related requirement(s) | Severity |
|---|---|---|---|
| Circular 133 Articles 1-2 | Regime eligibility needs a controlled entity-type/size gate and exclusions. Circular 133 is not a general regime for every company; it includes micro-enterprises even though the product scope excludes them. | BR-GL-001; BR-LG-002 | Critical |
| Circular 133 Article 3; Circular 99 Article 31(3) | Do not carry the original Circular 133 option to Circular 200 forward as a current option. A regime change must be effective-dated and handle one-year minimum consistency and comparative disclosure under Circular 99; exact cross-regime procedure still needs the applicable amendments and transition baseline. | BR-MIG-010/011; BR-CLOSE-016 | Critical |
| Circular 133 Article 91 | Support its specific opening-balance conversions where applicable: 1113/1123 precious metals to inventory accounts or 2288 by classification; qualifying 121 debt instruments to 1288; 142 to 242; qualifying 1388/244 deposits to 1386; provisions 159/229 to account 229 detail; 311/315/3411/3412 to 341; 3414 to 3386; and qualifying 335 repair/environmental-restoration accruals to 3524. Do not treat this list as a universal Circular 133-to-99 map. | BR-MIG-005/007/009/013 | Critical |
| Circular 133 Article 92(2) | Comparative reporting and explanation when transitioning from the superseded Decision 48 regime are specified. Preserve this as historical-transition logic only; use Circular 99 Article 31(3) for its own regime-change requirements. | BR-MIG-010/012; BR-CLOSE-016 | High |
| Accounting Law Article 27 | Add the legal correction-method decision, correction timing before/after annual financial statements are filed, disclosure requirement and adjustment-voucher path for electronic books. | BR-GL-018/019/021 | High |
| Accounting Law Article 41 | Implement retention classes, minimum periods, archive-transfer timing, accountable legal representative, retrievability/security for electronic records and delegated destruction rules. The 5/10/permanent periods are not a single universal retention value. | BR-NFR-013/014; BR-PRACTICE-015/018 | Critical |
| Accounting Law Articles 56, 59-61 | Onboarding must capture a written engagement contract and verify the provider's lawful business form/licence and required practicing-accountant qualifications before activating regulated accounting-service work. | BR-PRACTICE-002/003/011/019 | Critical |
| Accounting Law Article 56(3)-(5), Article 67 | Record client duties to provide complete, timely and truthful information and pay agreed fees; allocate provider/accountant responsibility for supplied work; track continuing professional education, quality oversight and professional-liability insurance where applicable. | BR-PRACTICE-002/004/011 | High |
| Accounting Law Article 68 | Add a conflict/independence and competence screen before accepting or continuing an engagement; block the statutory prohibited cases. | BR-PRACTICE-002/019 | Critical |
| Accounting Law Article 19(4) | Keep electronic accounting-document signature/confirmation linked to the separate e-transactions legal validation; do not state a signature is legally valid from certificate presence alone. | BR-NFR-010; BR-CLOSE-020 | High |

## 4. Updated list of remaining source texts

The prior ranked source-gap list in [A01](./A01-tt99-source-audit.md) remains the complete checklist, with these updates:

1. **Circular 133/2016 original text:** supplied and checked. Still supply any amending/replacement instruments and authoritative current-status/effective-date evidence through the relevant periods; supply the current SME classification instrument for eligibility.
2. **Accounting Law:** a consolidated text is supplied. For delegated duties, supply the implementing instruments for retention/destruction, accounting-service licensing/conditions, professional-liability insurance and electronic records/signatures; provide the amending instruments if the consolidated text is not the agreed legal baseline.
3. **Decree 254 and Circular 91:** files are present but their bodies cannot be read from the signed scans. Supply text-searchable PDFs, official DOCX/HTML, or an official OCR text copy that preserves page/article references.
4. **Still absent:** AML instruments; VAT/CIT/PIT and tax-administration texts; social/health/unemployment insurance; foreign-contractor and special-consumption tax; related-party/interest-limit rules; fixed-asset depreciation; FX/tax rate rules; e-transactions/signature validity; personal-data, cybersecurity and archive implementation rules; official penalties; and accepted return/form schemas.

## 5. Audit status

This review covers only the newly supplied readable texts and the text extractable from the signed PDFs. It does not complete the original all-citation audit. Requirements that depend on the unreadable scans or other missing texts remain unverified.

**Audit result:** 5 sections; 11 citation findings; 0 new BRD requirements created.
