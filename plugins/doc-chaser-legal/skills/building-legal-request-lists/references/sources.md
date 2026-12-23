# Where the checklist items come from

Each item in `assets/checklists/*.json` has a `basis` field. This file says what each basis means and how far to trust it. Read it when a user asks where an item comes from or whether a list is complete.

| Basis | Source | Used in | What it covers |
|---|---|---|---|

## Sources by template (added in 0.5.0)

Every item in these templates cites one of the sources listed in its own file, each with the date it was read. The table gives the publisher; open the file for the exact documents and URLs.

| Template | Publisher and documents |
|---|---|
| `legal-bankruptcy-chapter13` | 11 U.S.C. 1308, Filing of prepetition tax returns (Cornell Legal Information Institute); 11 U.S.C. 521, Debtor's duties (Cornell Legal Information Institute); Federal Rules of Bankruptcy Procedure, Rule 4002, Debtor's Duties, as amended effective Dec. 1, 2024 (Cornell Legal Information Institute); U.S. Department of Justice, U.S. Trustee Program, Section 341 Meeting of Creditors; U.S. Trustee Program, Acceptable Photo Identification and Social Security Number Documents, 08/25/2023; United States Courts, Bankruptcy Basics: Chapter 13 |
| `legal-bankruptcy-chapter7` | 11 U.S.C. 521, Debtor's duties (Cornell Legal Information Institute); Federal Rules of Bankruptcy Procedure, Rule 4002, Debtor's Duties, as amended effective Dec. 1, 2024 (Cornell Legal Information Institute); U.S. Department of Justice, U.S. Trustee Program, Section 341 Meeting of Creditors; U.S. Trustee Program, Acceptable Photo Identification and Social Security Number Documents, 08/25/2023; United States Courts, Bankruptcy Basics: Chapter 7 |
| `legal-immigration-i130-parent-child` | USCIS, Instructions for Form I-130, Petition for Alien Relative, and Form I-130A, edition 04/01/24 |
| `legal-immigration-i130-spouse` | USCIS, Instructions for Form I-130, Petition for Alien Relative, and Form I-130A, edition 04/01/24 |
| `legal-immigration-i485-family` | USCIS, Checklist of Required Initial Evidence for Form I-485 (for informational purposes only), immediate relatives and family-based preference section, last reviewed/updated 07/08/2025; USCIS, Instructions for Form I-485, Application to Register Permanent Residence or Adjust Status, edition 09/18/26 |
| `legal-immigration-n400-naturalization` | USCIS, Form M-477, Document Checklist (for Form N-400), Rev. 11/21/2016 |
| `legal-ssa-disability-adult` | Social Security Administration, Adult Disability Starter Kit, Publication No. 64-110, June 2024; Social Security Administration, Checklist for Online Adult Disability Application, Publication No. 05-10519, July 2026 |
| `legal-ssa-disability-child` | Social Security Administration, Child Disability Starter Kit, Publication No. 64-112 (formerly SSA-1171), August 2024 |

## Sources by template (added in 0.6.0)

Same rule as 0.5.0: every item cites a source listed in its own file, read on 2026-11-26.

| Template | Publisher and documents |
|---|---|
| `benefits-aca-marketplace-verification` | HealthCare.gov, How do I resolve a data matching issue? (web page; no review date shown); HealthCare.gov, How do I upload a document? (web page; no review date shown); HealthCare.gov, Required documents & deadlines (web page; no review date shown) |
| `benefits-fafsa-verification` | U.S. Department of Education, 2026–2027 Federal Student Aid Handbook, Application and Verification Guide, Chapter 4: Verification, Updates, and Corrections (web page; no review date shown) |
| `benefits-va-disability-compensation` | U.S. Department of Veterans Affairs, Evidence needed for your disability claim (Last updated: November 24, 2026); U.S. Department of Veterans Affairs, How to file a VA disability claim (Last updated: November 24, 2026); U.S. Department of Veterans Affairs, VA Form 21-526EZ page (Form revision date: January 2026; Last updated: November 2, 2026) |
| `benefits-va-pension` | U.S. Department of Veterans Affairs, Evidence to support VA pension, DIC, or accrued benefits claims (Last updated: September 22, 2026); U.S. Department of Veterans Affairs, How to apply for a VA pension as a Veteran (Last updated: November 9, 2026) |
| `benefits-va-survivors-dic` | U.S. Department of Veterans Affairs, About VA DIC for spouses, dependents, and parents (Last updated: September 25, 2026); U.S. Department of Veterans Affairs, Evidence to support VA pension, DIC, or accrued benefits claims (Last updated: September 22, 2026); U.S. Department of Veterans Affairs, Survivors Pension (Last updated: September 23, 2026) |
| `disaster-fema-individual-assistance` | DisasterAssistance.gov, Disaster Survivor Application Checklist (Last Updated: 04/20/2026); FEMA, Verifying Home Ownership or Occupancy (page last updated June 26, 2026) |
| `insurance-nfip-flood-claim` | FEMA FloodSmart, How to start a flood insurance claim (web page; no review date shown); FEMA, NFIP Claims Checklist for Policyholders (January 2026; resource page dated May 06, 2026); eCFR, 44 CFR Part 61 Appendix A(1), Standard Flood Insurance Policy, Dwelling Form (as amended through 86 FR 48511, Aug. 31, 2021; eCFR version of 2026-11-20) |
| `legal-eeoc-charge` | EEOC, Compliance Manual Section 602, Evidence (Issue Date 02-01-1988); EEOC, EEOC Public Portal User's Guide, Vol 2 - Submit an Online Inquiry to the EEOC (February 27, 2019); EEOC, Filing A Charge of Discrimination (web page; no review date shown); EEOC, How to File a Charge of Employment Discrimination (web page; no review date shown); EEOC, Time Limits For Filing A Charge (web page; no review date shown); EEOC, What You Can Expect After You File a Charge (web page; no review date shown) |
| `legal-immigration-i751-remove-conditions` | USCIS, I-751, Petition to Remove Conditions on Residence, form page with Checklist of Required Initial Evidence (for informational purposes only), Last Reviewed/Updated 06/16/2026; USCIS, Instructions for Petition to Remove Conditions on Residence, Form I-751, edition 04/01/24 (OMB No. 1615-0038, expires 03/31/2027) |
| `legal-immigration-i765-work-permit` | USCIS, I-765, Application for Employment Authorization, form page, Last Reviewed/Updated 11/24/2026; USCIS, Instructions for Application for Employment Authorization, Form I-765, edition 08/21/25 (expires 08/31/2027) |
| `legal-immigration-i864-affidavit-support` | USCIS, I-864, Affidavit of Support Under Section 213A of the INA, form page with Checklist of Required Initial Evidence (for informational purposes only), Last Reviewed/Updated 09/04/2026; USCIS, Instructions for Affidavit of Support Under Section 213A of the INA, Form I-864, edition 08/24/26 (expires 10/31/2027) |

## Limits

- **Official sources are written for consumers.** They list what a typical filer or borrower gathers. A professional's engagement often needs more.
- **`practice` items are a starting point.** No regulator publishes them. The firm should edit them to match its own process.
- **Sources change.** Agency pages are updated without notice. Before relying on a specific requirement, open the source link and check it.
- **Agency forms go out of date.** Several templates follow a named edition of a form or guide (for example USCIS M-477 Rev. 11/21/2016, the IRS Form 886-H series, SBA Forms 5 and 5C). The edition is in each file's `note`. Check the agency's current edition before filing.
- **0.6.0 caveats.** The EEOC list draws job-history and witness items from Compliance Manual Section 602 (1988), an investigator manual. The ACA list has no incarceration item, because HealthCare.gov gives no document list for it. The VA pension and survivors lists cite VA.gov pages, not Forms 21P-527EZ and 21P-534EZ themselves. The I-765 list follows the 08/21/25 edition, which USCIS still accepts after a November 16, 2026 court order paused the 09/15/26 edition; re-check before filing.
- **No state or provincial items.** State tax returns, state bar rules and Canadian requirements are not covered.

## Template file format

Add a template by placing a JSON file in `assets/checklists/`:

```json
{
  "id": "file-name-without-extension",
  "title": "Heading shown on the list",
  "industry": "tax | mortgage | legal | agency | bookkeeping | payroll | lending | benefits | insurance | nonprofit",
  "variant_of": "group id shared by sibling variants",
  "use_when": "When to pick this variant instead of its siblings",
  "jurisdiction": "US federal",
  "note": "One or two sentences printed under the list.",
  "sources": {"key": {"name": "Agency, document, edition", "url": "https://...", "retrieved": "YYYY-MM-DD"}},
  "situations": {"tag": "Plain-language question the tag answers"},
  "sections": [
    {"name": "Section heading", "items": [
      {"id": "unique-id", "label": "What to ask for", "detail": "Optional clarification",
       "when": ["tag"], "basis": "practice"}
    ]}
  ]
}
```

After adding a file, add its row to `references/template-index.md`.

An item with an empty `when` list is always included. An item with several tags is included when any one of them applies.
