# ABSAFIN Project — Working Legal Evidence Notes

**Last updated:** 19 August 2026

## Purpose
Working evidence index and legal-analysis notebook for ABSA Bank Limited v Taswell Theo Solomons, including the historical vehicle enforcement/recovery process, post-sale shortfall, LGR collection correspondence and Magistrates' Court case 8089/2026.

## Review-status rule
A document is marked **REVIEWED** only when its substantive contents have actually been accessed/read. A filename or repository listing is not substantive review.

## Repository status
The GitHub repository contains the original PDFs and newly supplied `.docx` email exports. The DOCX files are binary Office Open XML documents. The GitHub connector can retrieve them as base64, but the current environment cannot directly hand that binary blob to a local DOCX parser. A GitHub Actions workflow (`.github/workflows/extract-docx.yml`) has therefore been added to automatically extract all DOCX paragraphs/tables into `extracted_text/*.txt` and commit the readable text back to the repository. The workflow has been committed; its generated output is not yet visible, so the DOCX correspondence must not yet be marked substantively reviewed on that basis alone.

## Documents substantively reviewed

### Notice of Intention to Defend
Case 8089/2026, Wynberg Magistrates' Court. Defendant gives notice of intention to defend and elects the stated address/email for service. The document is dated August 2026.

### LGR email — 13 August 2026
Senzo Msibi acknowledges receipt of the Notice of Intention to Defend dated 13 August 2026, says LGR does not intend to litigate by correspondence, proposes an amicable solution/payment arrangement to avoid further costs, and expressly reserves ABSA's rights. This is settlement posture, not an admission of defect.

### March 2026 correspondence supplied in chat
Taswell expressly disputed liability and requested mandate, original credit agreement, signed agreement, complete itemised statement, statutory notices including s129, cession/assignment information, repossession/legal-proceeding/judgment documents, POPIA records and credit-bureau information. Amanda Puso said on 9 March 2026 that the request had been forwarded to attorney Sizwe to assist with the requested documents and confirmation of legal action.

### Summons / Particulars of Claim
Scanned/image-based. OCR review confirms case 8089/2026, a claim of approximately R62,045.77, interest at 7.75% per annum capitalised monthly from 8 June 2024, and reliance on a section 127 process/shortfall and section 129 communication dated 7 June 2024. Exact paragraph wording should be checked against the original pages before pleading.

## Critical historical issue — 2023 repossession
User reports that the vehicle was taken by the sheriff around December 2023 after Starus Daly Attorneys became involved, and that the user did not receive a meaningful opportunity to represent/defend himself in the process leading to repossession. User further reports that he was not told where the vehicle was taken/stored, what happened to it, when it would be sold, the sale price or the deductions/proceeds.

This is **not yet characterised as unlawful**. The actual court application/order, service, warrant, sheriff's return and sale documents must be established first.

The user specifically identified historical correspondence headed/relating to `ABS17_2788 ABSA BANK LIMITED V SOLOMONS TASWELL THEO 92030216`. The repository contains the corresponding DOCX export. It is a priority document for review once readable text is generated.

## Required enforcement chronology
1. Default/termination.
2. Starus Daly legal process.
3. Court application/order/judgment.
4. Service on defendant.
5. Warrant/sheriff authority.
6. December 2023 seizure.
7. Vehicle location/storage.
8. Valuation.
9. Notice of intended sale.
10. Sale/auction date and price.
11. Notice of sale outcome.
12. Deductions and net proceeds.
13. Section 127 notices and account reconciliation.
14. Subsequent demands and settlement offers.
15. Current summons and Certificate of Balance.

## Quantum issue
A historical record in the user's File Library states that ABSA repossessed the vehicle on 4 December 2023 and that an ABSA section 127(5) notice dated 16 February 2024 recorded sale at R62,100 against a settlement balance of R103,904.26, producing a R41,804.26 shortfall. This is a separate source and must be reconciled against the present R62,045.77 claim; it must not be assumed that the figures are inconsistent until dates/accounting are established.

The present claim is understood to be R62,045.77, with interest at 7.75% per annum capitalised monthly from 8 June 2024. Build a dated amount ledger from every ABSA/LGR communication once the correspondence is readable.

## March 2026 significance
The March dispute is important because ABSA/LGR had documented notice before the current summons that the account was disputed and that the defendant specifically requested the legal/accounting record. Amanda Puso's response indicates the request was sent to an attorney for assistance. This is relevant to litigation history and evidentiary gaps, but does not itself extinguish the claim.

## Evidence hierarchy
- Original court orders, warrants, sheriff returns and notices take priority over summaries.
- Contemporaneous ABSA/LGR correspondence takes priority over later recollections.
- A certificate of balance is evidence of the stated balance, not necessarily a substitute for underlying reconciliation where quantum is disputed.
- Separate proved fact, party allegation, user account, inference and legal conclusion.
- Do not assert illegality merely because information was not received; first identify the applicable statutory/order requirement and the documents proving compliance/non-compliance.

## Current work status
**Not yet complete.** Repository inventory is complete and the current litigation documents have been reviewed to the extent technically accessible. The DOCX exports have been identified and an automated extraction workflow has been added to the repository, but its generated text output is not yet available through the GitHub connector. Therefore the historical DOCX emails cannot responsibly be marked reviewed until their actual text is accessible.

## Immediate priority once extraction output appears
Review every `extracted_text/*.txt` file, beginning with `ABS17_2788`, then the summons notices, vehicle demand, settlement/discount offers, POPI notice, and all other Gmail exports. For each file record: date, sender/recipient, exact amounts, factual assertions, legal-process references, notices, admissions/contradictions, missing attachments/documents, and relevance to the defence. Update this file after each document and maintain a master chronology and amount ledger.
