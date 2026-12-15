# Where the checklist items come from

Each item in `assets/checklists/*.json` has a `basis` field. This file says what each basis means and how far to trust it. Read it when a user asks where an item comes from or whether a list is complete.

| Basis | Source | Used in | What it covers |
|---|---|---|---|
| `irs` | IRS, "Gather your documents" (https://www.irs.gov/filing/gather-your-documents) | `tax-individual-1040` | Identity details, information returns (W-2, 1099 series, SSA-1099, 1095-A), deduction and credit records, self-employment records |
| `practice` | Common practice among small firms | All templates | Items with no single official source, such as engagement letters, software access and conflict-check details |

## Sources by template (added in 0.5.0)

Every item in these templates cites one of the sources listed in its own file, each with the date it was read. The table gives the publisher; open the file for the exact documents and URLs.

| Template | Publisher and documents |
|---|---|
| `bookkeeping-records-small-business` | IRS Publication 583, Starting a Business and Keeping Records (Rev. December 2024); IRS, Employment tax recordkeeping (page last reviewed or updated 12-Jun-2026); IRS, What kind of records should I keep (page last reviewed or updated 03-Aug-2026) |
| `payroll-employer-setup` | IRS Form 8655, Reporting Agent Authorization (Rev. January 2024); IRS, Depositing and reporting employment taxes (page last reviewed or updated 29-Jun-2026); IRS, EFTPS: The Electronic Federal Tax Payment System (page last reviewed or updated 10-Nov-2026); IRS, Employment tax recordkeeping (page last reviewed or updated 12-Jun-2026); IRS, Get an employer identification number (page last reviewed or updated 16-Oct-2026) |
| `payroll-new-contractor` | IRS Form W-9, Request for Taxpayer Identification Number and Certification (Rev. March 2024); IRS Instructions for the Requester of Form W-9 (Rev. March 2024); IRS, Forms and associated taxes for independent contractors (page last reviewed or updated 11-Sep-2026); IRS, Reporting payments to independent contractors (page last reviewed or updated 22-May-2026) |
| `payroll-new-hire-employee` | IRS, Hiring employees (page last reviewed or updated 18-Feb-2026); USCIS Form I-9, Employment Eligibility Verification, including Lists of Acceptable Documents (Edition 01/20/25, expires 05/31/2027); USCIS, Form I-9 Acceptable Documents (I-9 Central web page; no review date captured) |
| `tax-1040-free-prep-basic` | IRS, Checklist for free tax return preparation (web page, last reviewed or updated 24-Oct-2026); IRS, Form 13614-C, Intake/Interview and Quality Review Sheet (Rev. 10-2026) |
| `tax-1040-rental-property` | IRS, Publication 463 (2025), Travel, Gift, and Car Expenses, chapter 5 and Table 5-1; IRS, Publication 527 (2025), Residential Rental Property; IRS, Tips on rental real estate income, deductions and recordkeeping (web page, last reviewed or updated 04-Apr-2026); IRS, Topic no. 414, Rental income and expenses (web page, last reviewed or updated 09-Nov-2026) |
| `tax-1040-self-employed` | IRS, Manage taxes for your gig work (web page, last reviewed or updated 28-Jun-2026); IRS, Publication 463 (2025), Travel, Gift, and Car Expenses, chapter 5 and Table 5-1; IRS, Publication 583, Starting a Business and Keeping Records (Revised December 2024); IRS, Publication 587 (2025), Business Use of Your Home; IRS, What kind of records should I keep (web page, last reviewed or updated 03-Aug-2026) |
| `tax-business-new-client-records` | IRS, Publication 583, Starting a Business and Keeping Records (Revised December 2024) |
| `tax-credit-proof-dependents-hoh` | IRS, Form 886-H-DEP, Supporting Documents for Dependents (Rev. 10-2022); IRS, Form 886-H-HOH, Supporting Documents to Prove Head of Household Filing Status (Rev. 10-2019) |
| `tax-credit-proof-education` | IRS, Education credits: AOTC and LLC (web page, last reviewed or updated 12-Aug-2026); IRS, Form 886-H-AOC, Supporting Documents to Prove American Opportunity Credit (Rev. 5-2017) |
| `tax-credit-proof-eitc-child` | IRS, Form 886-H-EIC, Documents You Need to Send to Claim the Earned Income Credit on the Basis of a Qualifying Child or Children (Rev. 10-2022) |
| `tax-itin-w7` | IRS, ITIN supporting documents (web page, last reviewed or updated 28-Oct-2026); IRS, Instructions for Form W-7 (Revised 12/2024) |

## Sources by template (added in 0.6.0)

Same rule as 0.5.0: every item cites a source listed in its own file, read on 2026-11-26.

| Template | Publisher and documents |
|---|---|
| `nonprofit-1023-exemption` | IRS, Form 1023: Required attachment to Form 1023 (page last reviewed or updated 09-Oct-2026); IRS, Instructions for Form 1023, Application for Recognition of Exemption Under Section 501(c)(3) (Rev. December 2024) |
| `retirement-plan-vcp-submission` | IRS, Correcting plan errors - fill in VCP submission documents (page last reviewed or updated 13-Nov-2026); IRS, Instructions for Form 8950, Application for Voluntary Correction Program (VCP) (Rev. January 2022); IRS, Rev. Proc. 2021-30, Employee Plans Compliance Resolution System (2021-31 I.R.B. 172) |
| `tax-1099-filing-season` | IRS, Instructions for Forms 1099-MISC and 1099-NEC (Rev. December 2026); IRS, Publication 1099, General Instructions for Certain Information Returns (for use in preparing 2026 returns) |
| `tax-706-estate` | IRS, Instructions for Form 706, United States Estate (and Generation-Skipping Transfer) Tax Return (Rev. July 2026), for decedents dying after December 31, 2025 |
| `tax-fbar-foreign-accounts` | FinCEN, BSA Electronic Filing Requirements for Report of Foreign Bank and Financial Accounts (FinCEN Form 114), FBAR line item filing instructions (Release date January 2017, v1.4); IRS, Instructions for Form 8938, Statement of Specified Foreign Financial Assets (Rev. November 2021); IRS, Report of Foreign Bank and Financial Accounts (FBAR) (page last reviewed or updated 30-Jul-2026) |
| `tax-firpta-8288b` | IRS, FIRPTA withholding (page last reviewed or updated 21-Jul-2026); IRS, Form 8288-B, Application for Withholding Certificate for Dispositions by Foreign Persons of U.S. Real Property Interests, with instructions (Rev. December 2025); IRS, Instructions for Form 8288, U.S. Withholding Tax Return for Certain Dispositions by Foreign Persons (Rev. January 2026) |
| `tax-irs-collection-433a` | IRS Form 433-A, Collection Information Statement for Wage Earners and Self-Employed Individuals (Rev. 6-2026); IRS Publication 1854, How to Prepare a Collection Information Statement (Form 433-A) (Rev. 6-2026) |
| `tax-irs-collection-433b` | IRS Form 433-B, Collection Information Statement for Businesses (Rev. 6-2026) |
| `tax-irs-collection-433f` | IRS Form 433-F, Collection Information Statement, with instructions (Rev. 7-2024) |
| `tax-irs-innocent-spouse-8857` | IRS Form 8857, Request for Innocent Spouse Relief (Rev. June 2021); IRS Instructions for Form 8857 (Rev. June 2021); IRS Publication 971, Innocent Spouse Relief (Rev. December 2021) |
| `tax-irs-offer-in-compromise` | IRS Form 656-B, Offer in Compromise booklet, including Form 656, Form 433-A (OIC) and Form 433-B (OIC) (Rev. 4-2026); IRS Form 656-L, Offer in Compromise (Doubt as to Liability) (Rev. 7-2026) |
| `tax-rd-credit-6765` | IRS, Instructions for Form 6765, Credit for Increasing Research Activities (Rev. December 2025); IRS, Research credit claims (Section 41) on amended returns frequently asked questions (page last reviewed or updated 01-Oct-2026) |

## Limits

- **Official sources are written for consumers.** They list what a typical filer or borrower gathers. A professional's engagement often needs more.
- **`practice` items are a starting point.** No regulator publishes them. The firm should edit them to match its own process.
- **Sources change.** The IRS and CFPB pages are updated without notice, and Fannie Mae revises the Selling Guide several times a year. Before relying on a specific requirement, open the source link and check it.
- **Agency forms go out of date.** Several templates follow a named edition of a form or guide (for example USCIS M-477 Rev. 11/21/2016, the IRS Form 886-H series, SBA Forms 5 and 5C). The edition is in each file's `note`. Check the agency's current edition before filing.
- **0.6.0 caveats.** The Form 433-A and 433-B lists are mostly records the IRS "may" ask for after review; present them as "have ready", not "attach".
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
