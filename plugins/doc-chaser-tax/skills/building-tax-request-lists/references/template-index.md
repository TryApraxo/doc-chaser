# Template index

Every file in `assets/checklists/`, grouped by purpose. Templates in one group are variants: same job, different client condition. Pick by the "use when" line. "Sourced" means every item cites an official source named in the file; "Mixed" means some items are common practice and are labelled so.

## Contents

- Individual tax returns
- ITIN applications
- Proof for credits and filing status (IRS audit-letter lists)
- Business records and bookkeeping
- Payroll onboarding
- Estate, gift and foreign reporting
- Information returns and business credits
- IRS collection and relief
- Nonprofit exemption and retirement plan correction
- Combining variants

## Individual tax returns

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `tax-1040-free-prep-basic.json` | Pick this for a simple wage-earner return with no business or rental income, where the short IRS free tax preparation (VITA) list is enough. | 22 | Sourced |
| `tax-1040-rental-property.json` | Pick this when the client owns residential rental real estate reported on Schedule E; add the basic individual list for personal items. | 18 | Sourced |
| `tax-1040-self-employed.json` | Pick this when the client is a sole proprietor, freelancer or gig worker who reports business income on Schedule C; add the basic individual list for personal items. | 25 | Sourced |
| `tax-individual-1040.json` | General individual return covering most situations through tags; the default when no narrower variant fits. | 33 | Mixed |

## ITIN applications

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `tax-itin-w7.json` | Pick this when someone on the return needs a new ITIN or must renew an expired one with Form W-7. | 23 | Sourced |

## Proof for credits and filing status (IRS audit-letter lists)

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `tax-credit-proof-dependents-hoh.json` | Pick this when the client must back up a claimed dependent or head of household filing status. | 20 | Sourced |
| `tax-credit-proof-education.json` | Pick this when the client is claiming or must back up an education credit for a student. | 12 | Sourced |
| `tax-credit-proof-eitc-child.json` | Pick this when the client must show that a child claimed for the Earned Income Credit lived with them, is related to them and meets the age test. | 14 | Sourced |

## Business records and bookkeeping

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `bookkeeping-onboarding.json` | New bookkeeping client: access, accounts and prior books. Common-practice items. | 18 | Mixed |
| `bookkeeping-records-small-business.json` | Use for collecting the federal tax records of a small business, whether or not it has employees; the employee, inventory, asset, travel and corporation items are switched on by tags. | 41 | Sourced |
| `tax-business-new-client-records.json` | Pick this short list when taking on a small business and you want its books and supporting records by category; use bookkeeping-records-small-business for the itemized version with the full employment tax record list. | 13 | Sourced |

## Payroll onboarding

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `payroll-employer-setup.json` | Use when a payroll provider or reporting agent is taking on a new employer client; use the new-hire and contractor lists for individual workers. | 18 | Sourced |
| `payroll-new-contractor.json` | Use when a business starts paying a worker it has already determined is an independent contractor; use the new-hire list for employees. | 8 | Sourced |
| `payroll-new-hire-employee.json` | Use when a business is adding a new employee (paid on Form W-2) to payroll; use the contractor list for independent contractors and the employer setup list for a new employer client. | 32 | Sourced |

## Estate, gift and foreign reporting

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `tax-706-estate.json` | Use when the firm is preparing Form 706 for a decedent who died after December 31, 2025, whether the return is required or filed only to elect portability. | 23 | Sourced |
| `tax-fbar-foreign-accounts.json` | Use when a U.S. client has foreign bank, securities or other financial accounts or assets to report on FinCEN Form 114 and/or Form 8938; use tax-firpta-8288b when a foreign person is selling U.S. real estate. | 18 | Sourced |
| `tax-firpta-8288b.json` | Use when a foreign person selling a U.S. real property interest applies on Form 8288-B to reduce or eliminate FIRPTA withholding, and the sale is reported on Forms 8288 and 8288-A; use tax-fbar-foreign-accounts for a U.S. person's foreign bank and financial accounts. | 23 | Sourced |

## Information returns and business credits

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `tax-1099-filing-season.json` | Use when the firm prepares a business client's Forms 1099-NEC and 1099-MISC for payments made in 2026; use payroll-new-contractor when collecting paperwork from one new contractor at the start of an engagement. | 17 | Sourced |
| `tax-rd-credit-6765.json` | Use when the firm is claiming the credit for increasing research activities on Form 6765, on an original return or on an amended return or AAR claiming a refund. | 22 | Sourced |

## IRS collection and relief

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `tax-irs-collection-433a.json` | Use when an individual wage earner or sole proprietor who owes the IRS must complete the full Form 433-A collection information statement; use the Form 433-F list when the IRS asked for the shorter 433-F, the Form 433-B list for a corporation, partnership or LLC, and the offer in compromise list for Form 433-A (OIC). | 40 | Sourced |
| `tax-irs-collection-433b.json` | Use when a corporation, partnership or LLC that owes the IRS must complete Form 433-B; use the Form 433-A list for an individual or sole proprietor, and the offer in compromise list for Form 433-B (OIC). | 29 | Sourced |
| `tax-irs-collection-433f.json` | Use when the IRS has asked an individual wage earner or self-employed person for the shorter Form 433-F, often with an installment agreement request; use the Form 433-A list when the full 433-A is required and the Form 433-B list for a corporation, partnership or LLC. | 25 | Sourced |
| `tax-irs-offer-in-compromise.json` | Use when a client wants to settle an IRS tax debt for less than the full amount through an offer in compromise (Form 656, or Form 656-L for doubt as to liability); use the Form 433-A, 433-B or 433-F lists when the IRS only wants a collection information statement. | 26 | Sourced |
| `tax-irs-innocent-spouse-8857.json` | Use when a client wants relief from tax on a joint return (or community income) that they believe only their spouse or former spouse should owe; injured spouse refund claims use Form 8379 instead. | 26 | Sourced |

## Nonprofit exemption and retirement plan correction

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `nonprofit-1023-exemption.json` | Use when an organization is applying for recognition of 501(c)(3) tax-exempt status on the full Form 1023. | 29 | Sourced |
| `retirement-plan-vcp-submission.json` | Use when a plan sponsor is filing a Voluntary Correction Program (VCP) submission with the IRS on Form 8950 to correct a retirement plan failure. | 23 | Sourced |

## Combining variants

- A client can need two variants at once (self-employed and a landlord; a salaried borrower with rental income). Build from both and merge items that ask for the same document.
- Add-on lists: `tax-irs-offer-in-compromise` usually needs the Form 433-A or 433-B list too.
- The credit-proof files are for backing up a claim (often after an IRS letter); they add to an individual return list and do not replace it.
