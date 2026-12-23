# Template index

Every file in `assets/checklists/`, grouped by purpose. Templates in one group are variants: same job, different client condition. Pick by the "use when" line. "Sourced" means every item cites an official source named in the file; "Mixed" means some items are common practice and are labelled so.

## Contents

- Mortgage needs lists
- Mortgage hardship
- SBA loans and business banking
- Condo project review and closing
- Combining variants

## Mortgage needs lists

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `mortgage-conventional-rental-income.json` | Pick this, alongside the borrower's main income variant, for a conventional loan to be sold to Fannie Mae when rental income from the subject property or another property is used to qualify. | 17 | Sourced |
| `mortgage-conventional-salaried.json` | Pick this for a conventional loan to be sold to Fannie Mae when the borrower qualifies on W-2 employment income, instead of the self-employed, rental-income or other-income variants. | 26 | Sourced |
| `mortgage-conventional-self-employed.json` | Pick this for a conventional loan to be sold to Fannie Mae when the borrower owns 25% or more of a business and qualifies on that income, or receives Schedule K-1 income from a smaller ownership share. | 12 | Sourced |
| `mortgage-fha-203k.json` | Use when an FHA loan will also pay for repairs or renovation under Section 203(k); add this list to mortgage-fha, which still covers the borrower's identity, income and assets. | 29 | Sourced |
| `mortgage-fha.json` | Pick this for an FHA-insured forward mortgage instead of the conventional variants. | 34 | Sourced |
| `mortgage-other-income-sources.json` | Pick this, alongside the borrower's main income variant, for a conventional loan to be sold to Fannie Mae when income such as support payments, Social Security, retirement, disability, trust or investment income is used to qualify. | 31 | Sourced |
| `mortgage-purchase.json` | Home purchase when the loan program is not yet known; the consumer-level core from the CFPB. | 16 | Mixed |
| `mortgage-refinance.json` | Refinance when the loan program is not yet known. | 15 | Mixed |
| `mortgage-va-purchase.json` | Pick this for a VA-backed purchase loan to collect what the borrower needs for the Certificate of Eligibility, alongside a general purchase list for income and assets. | 14 | Sourced |

## Mortgage hardship

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `mortgage-hardship-assistance.json` | Pick this when a borrower with payment difficulties is applying to the servicer for mortgage assistance (loss mitigation) on a loan owned by Fannie Mae or Freddie Mac. | 17 | Sourced |

## SBA loans and business banking

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `business-bank-account-opening.json` | Use when a client is opening a business bank account and needs to gather the documents banks commonly ask for. | 4 | Sourced |
| `sba-7a-loan-application.json` | Use when a business is applying for an SBA 7(a) loan through a participating lender; use the disaster loan lists for SBA disaster loans. | 16 | Sourced |
| `sba-disaster-loan-business.json` | Use when a business or private nonprofit is applying for an SBA disaster loan (physical damage, economic injury or Military Reservist EIDL) on SBA Form 5; use the home list for homeowners and renters. | 17 | Sourced |
| `sba-disaster-loan-home.json` | Use when a homeowner or renter is applying for an SBA disaster loan for a home or personal property on SBA Form 5C; use the business list for businesses and nonprofits. | 13 | Sourced |

## Condo project review and closing

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `mortgage-condo-project.json` | Use when a conventional loan is secured by a unit in a condominium project and the project needs review: these items are collected from the HOA or its management company, alongside the borrower's own needs list (for example mortgage-conventional-salaried). | 28 | Sourced |
| `mortgage-closing-buyer.json` | Use when a homebuyer with an approved mortgage is getting ready for the closing table; use the program needs list (for example mortgage-fha or mortgage-conventional-salaried) for the documents the lender underwrites with. | 21 | Sourced |

## Combining variants

- A client can need two variants at once (self-employed and a landlord; a salaried borrower with rental income). Build from both and merge items that ask for the same document.
- The `mortgage-other-income-sources` file is an add-on to a salaried or self-employed mortgage list, not a list on its own.
- Add-on lists: `mortgage-fha-203k` adds to `mortgage-fha`; `mortgage-condo-project` is collected from the HOA alongside the borrower's needs list; `mortgage-closing-buyer` follows the needs list.
