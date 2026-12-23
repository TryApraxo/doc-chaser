# Where the checklist items come from

Each item in `assets/checklists/*.json` has a `basis` field. This file says what each basis means and how far to trust it. Read it when a user asks where an item comes from or whether a list is complete.

| Basis | Source | Used in | What it covers |
|---|---|---|---|
| `cfpb` | CFPB, "Create a loan application packet" (https://www.consumerfinance.gov/owning-a-home/prepare/create-a-loan-application-packet/) | `mortgage-purchase`, `mortgage-refinance` | Pay stubs (30 days), W-2s and signed federal returns (two years), two most recent bank statements, down payment source with two months' history, ID, Social Security number, name change documents, VA certificate of eligibility, counseling certificate |
| `fnma` | Fannie Mae Selling Guide B3-4.3-04, Personal Gifts (https://selling-guide.fanniemae.com/sel/b3-4.3-04/personal-gifts) | `mortgage-purchase` | Gift letter contents and acceptable evidence that the gift funds were transferred |
| `practice` | Common practice among small firms | All templates | Items with no single official source, such as engagement letters, software access and conflict-check details |

## Sources by template (added in 0.5.0)

Every item in these templates cites one of the sources listed in its own file, each with the date it was read. The table gives the publisher; open the file for the exact documents and URLs.

| Template | Publisher and documents |
|---|---|
| `business-bank-account-opening` | SBA, Launch your business: Open a business bank account (web page; no review date shown) |
| `mortgage-conventional-rental-income` | Fannie Mae Selling Guide B3-3.8-01, General Rental Income Information (09/02/2026); Fannie Mae Selling Guide B3-3.8-02, Rental Income from the Subject Property (09/02/2026); Fannie Mae Selling Guide B3-3.8-03, Rental Income from the Subject Property: Short-Term Rental (09/02/2026); Fannie Mae Selling Guide B3-3.8-04, Rental Income from Non-Subject Property (09/02/2026); Fannie Mae Selling Guide B3-3.8-05, Rental Income from Non-Subject Property: Departing Residence (09/02/2026) |
| `mortgage-conventional-salaried` | Fannie Mae Selling Guide B1-1-03, Allowable Age of Credit Documents and Federal Income Tax Returns (04/02/2025); Fannie Mae Selling Guide B3-3.1-02, Tax Return and Transcript Documentation Requirements (06/03/2026); Fannie Mae Selling Guide B3-3.2-01, Standards for Employment and Income Documentation (03/04/2026); Fannie Mae Selling Guide B3-3.2-02, Standards for Employment-Related Income (03/04/2026); Fannie Mae Selling Guide B3-3.3-01, Base Income (03/04/2026); Fannie Mae Selling Guide B3-3.3-02, Bonus, Commission, Overtime, and Tip Income (03/04/2026); Fannie Mae Selling Guide B3-3.3-03, Employment Offers or Contracts (10/07/2026); Fannie Mae Selling Guide B3-3.3-05, Military Income (03/04/2026); Fannie Mae Selling Guide B3-3.3-08, Seasonal Income (03/04/2026); Fannie Mae Selling Guide B3-3.3-09, Temporary Leave Income (03/04/2026); Fannie Mae Selling Guide B3-3.4-17, Unemployment Benefits Income (03/04/2026); Fannie Mae Selling Guide B3-4.2-01, Verification of Deposits and Assets (05/04/2022); Fannie Mae Selling Guide B3-4.2-02, Depository Accounts (12/14/2022); Fannie Mae Selling Guide B3-4.3-09, Earnest Money Deposit (05/04/2022) |
| `mortgage-conventional-self-employed` | Fannie Mae Selling Guide B1-1-03, Allowable Age of Credit Documents and Federal Income Tax Returns (04/02/2025); Fannie Mae Selling Guide B3-3.1-02, Tax Return and Transcript Documentation Requirements (06/03/2026); Fannie Mae Selling Guide B3-3.4-19, Schedule K-1 Income <25% Ownership (10/07/2026); Fannie Mae Selling Guide B3-3.5-01, Underwriting Factors and Documentation for a Self-Employed Borrower (12/13/2023); Fannie Mae Selling Guide B3-3.7-04, Analyzing Profit and Loss Statements (04/01/2009); Fannie Mae Selling Guide B3-4.2-02, Depository Accounts (12/14/2022) |
| `mortgage-fha` | HUD, FHA Single Family Housing Policy Handbook 4000.1, issued August 12, 2026 (sections II.A.1 Origination/Processing and II.A.4 Underwriting the Borrower Using the TOTAL Mortgage Scorecard) |
| `mortgage-hardship-assistance` | Fannie Mae Servicing Guide D2-2-05, Receiving a Borrower Response Package (06/09/2021); Fannie Mae/Freddie Mac Form 710, Mortgage Assistance Application (effective 12.11.24), copy published with the Freddie Mac Single-Family Seller/Servicer Guide |
| `mortgage-other-income-sources` | Fannie Mae Selling Guide B3-3.1-01, General Income Information (10/07/2026); Fannie Mae Selling Guide B3-3.4-02, Alimony, Child Support, Equalization Payments, or Separate Maintenance (10/07/2026); Fannie Mae Selling Guide B3-3.4-03, Annuity, Pension, or Retirement Income (10/07/2026); Fannie Mae Selling Guide B3-3.4-04, Boarder Income (03/04/2026); Fannie Mae Selling Guide B3-3.4-05, Capital Gains Income (03/04/2026); Fannie Mae Selling Guide B3-3.4-07, Foster-Care Income (03/04/2026); Fannie Mae Selling Guide B3-3.4-08, Interest and Dividend Income (03/04/2026); Fannie Mae Selling Guide B3-3.4-09, Long-term Disability Income (03/04/2026); Fannie Mae Selling Guide B3-3.4-11, Notes Receivable Income (10/07/2026); Fannie Mae Selling Guide B3-3.4-12, Public Assistance Income (10/07/2026); Fannie Mae Selling Guide B3-3.4-13, Royalty Payment Income (10/07/2026); Fannie Mae Selling Guide B3-3.4-15, Social Security Income (10/07/2026); Fannie Mae Selling Guide B3-3.4-16, Trust Income (10/07/2026); Fannie Mae Selling Guide B3-3.4-17, Unemployment Benefits Income (03/04/2026); Fannie Mae Selling Guide B3-3.4-18, VA Benefits Income (10/07/2026) |
| `mortgage-va-purchase` | U.S. Department of Veterans Affairs, Home loans for surviving spouses (last updated September 22, 2026); U.S. Department of Veterans Affairs, How to request a VA home loan Certificate of Eligibility (COE) (last updated September 22, 2026) |
| `sba-7a-loan-application` | 13 CFR 120.191, The contents of a business loan application (Cornell LII; same text confirmed on ecfr.gov); SBA Form 1919, SBA 7(a) Borrower Information Form (02/2025; OMB expiration date 6/30/2027); SBA Form 413, Personal Financial Statement (05-24; OMB expiration date 08/31/2027) |
| `sba-disaster-loan-business` | SBA Form 5, Disaster Business Loan Application (05/23; OMB expiration date shown 07/31/26) |
| `sba-disaster-loan-home` | SBA Form 5C, Disaster Home Loan Application (05/23; OMB expiration date shown 07/31/26) |

## Sources by template (added in 0.6.0)

Same rule as 0.5.0: every item cites a source listed in its own file, read on 2026-11-26.

| Template | Publisher and documents |
|---|---|
| `mortgage-closing-buyer` | CFPB blog, Mortgage Closing Scams: How to protect yourself and your closing funds (JUN 03, 2019); CFPB, Ask CFPB: What should I do before, during, and after the mortgage closing process? (last reviewed: JUN 27, 2024); CFPB, Buying a house: Close the deal (page last modified Aug. 21, 2025); CFPB, Buying a house: Review documents before closing (page last modified Aug. 21, 2025); CFPB, Buying a house: Shop for homeowner's insurance (page last modified Dec. 12, 2024); CFPB, Buying a house: Submit documents and answer requests from the lender (page last modified Dec. 12, 2024); CFPB, Closing disclosure explainer (page last modified Oct. 10, 2023); CFPB, Your mortgage closing checklist (PDF; no edition date shown) |
| `mortgage-condo-project` | Fannie Mae Selling Guide, B4-2.1-01, General Information on Project Standards (08/05/2026); Fannie Mae Selling Guide, B4-2.1-03, Ineligible Projects (11/04/2026); Fannie Mae Selling Guide, B4-2.2-01, Full Review Process (08/05/2026); Fannie Mae Selling Guide, B4-2.2-02, Full Review: Additional Eligibility Requirements for Units in New and Newly Converted Condo Projects (08/05/2026); Fannie Mae Selling Guide, B7-3-07, Evidence of Property Insurance (08/05/2026); Fannie Mae Selling Guide, B7-4-01, General Liability Insurance Requirements for Project Developments (08/05/2026); Fannie Mae Selling Guide, B7-4-02, Fidelity/Crime Insurance Requirements for Project Developments (08/05/2026); Freddie Mac, Condominium Unit Mortgage FAQ (web page; no review date shown) |
| `mortgage-fha-203k` | HUD, 203(k) Rehabilitation Mortgage Insurance Program Types (web page; no review date shown); HUD, FHA Single Family Housing Policy Handbook 4000.1, issued August 12, 2026 (section II.A.8.a 203(k) Rehabilitation Mortgage Insurance Program, headed 11/10/2026; pages marked Last Revised 8/12/2026) |

## Limits

- **Official sources are written for consumers.** They list what a typical filer or borrower gathers. A professional's engagement often needs more.
- **`practice` items are a starting point.** No regulator publishes them. The firm should edit them to match its own process.
- **Sources change.** The IRS and CFPB pages are updated without notice, and Fannie Mae revises the Selling Guide several times a year. Before relying on a specific requirement, open the source link and check it.
- **Fannie Mae rules apply to loans sold to Fannie Mae.** FHA, VA, USDA, Freddie Mac and portfolio loans have their own gift and documentation rules.
- **Agency forms go out of date.** Several templates follow a named edition of a form or guide (for example USCIS M-477 Rev. 11/21/2016, the IRS Form 886-H series, SBA Forms 5 and 5C). The edition is in each file's `note`. Check the agency's current edition before filing.
- **Program lists cover what the source lists.** The VA template covers Certificate of Eligibility evidence only; the FHA template covers the TOTAL Scorecard sections read, not manual underwriting; the SBA 7(a) template is the regulation's minimum, and lenders ask for more.
- **0.6.0 caveats.** The condo list treats the Fannie Mae Form 1076 / Freddie Mac Form 476 questionnaire as one item, because the form itself could not be loaded.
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
