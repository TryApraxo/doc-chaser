# Template index

Every file in `assets/checklists/`, grouped by purpose. Templates in one group are variants: same job, different client condition. Pick by the "use when" line. "Sourced" means every item cites an official source named in the file; "Mixed" means some items are common practice and are labelled so.

## Contents

- Immigration
- Bankruptcy
- Social Security disability
- Employment discrimination
- Health coverage, student aid and VA benefits
- Disaster and flood claims
- Combining variants

## Immigration

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `legal-immigration-i130-parent-child.json` | The client is petitioning on Form I-130 for a child, parent, brother or sister rather than a spouse. | 23 | Sourced |
| `legal-immigration-i130-spouse.json` | The client is a U.S. citizen or lawful permanent resident petitioning for a husband or wife on Form I-130. | 16 | Sourced |
| `legal-immigration-i485-family.json` | The client is in the United States applying to adjust status on Form I-485 as an immediate relative or family preference immigrant. | 20 | Sourced |
| `legal-immigration-i751-remove-conditions.json` | Use when a conditional permanent resident who got status through marriage is filing Form I-751, jointly or with a waiver of the joint filing requirement; use the I-485 family list for the original green card application. | 22 | Sourced |
| `legal-immigration-i765-work-permit.json` | Use when the client is applying for an initial, renewal or replacement Employment Authorization Document on Form I-765 under (c)(9), (c)(8), (a)(12)/(c)(19), (c)(33), (c)(3) or (c)(26); use the I-485 family list for the green card application itself. | 25 | Sourced |
| `legal-immigration-i864-affidavit-support.json` | Use when a petitioning, joint or substitute sponsor must complete Form I-864 for a family-based (or certain employment-based) immigrant; use the I-485 family or I-130 lists for the immigrant's own application. | 27 | Sourced |
| `legal-immigration-n400-naturalization.json` | The client is a lawful permanent resident applying for U.S. citizenship on Form N-400. | 23 | Sourced |

## Bankruptcy

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `legal-bankruptcy-chapter13.json` | The client is an individual with regular income filing a chapter 13 (repayment plan) case. | 19 | Sourced |
| `legal-bankruptcy-chapter7.json` | The client is an individual filing a chapter 7 (liquidation) case. | 17 | Sourced |

## Social Security disability

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `legal-ssa-disability-adult.json` | The client is an adult applying for Social Security disability benefits. | 22 | Sourced |
| `legal-ssa-disability-child.json` | The client is a parent or guardian applying for Supplemental Security Income (SSI) disability payments for a child under age 18. | 14 | Sourced |

## Employment discrimination

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `legal-eeoc-charge.json` | Use when a private-sector, state or local government, union or staffing-agency worker or applicant is preparing an EEOC inquiry, intake interview and charge of employment discrimination; federal employees and applicants follow a different complaint process. | 21 | Sourced |

## Health coverage, student aid and VA benefits

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `benefits-aca-marketplace-verification.json` | Use when a client's HealthCare.gov Marketplace notice asks for documents to resolve a data matching issue (inconsistency) on their application. | 19 | Sourced |
| `benefits-fafsa-verification.json` | Use when a student's 2026–27 FAFSA form has been selected for verification (group V1, V4 or V5) and the family needs to gather what the school's financial aid office asks for. | 16 | Sourced |
| `benefits-va-disability-compensation.json` | Use when a Veteran or service member is filing a VA disability compensation claim (new, increased, secondary, supplemental or presumptive); use benefits-va-pension for needs-based pension and benefits-va-survivors-dic for survivors. | 25 | Sourced |
| `benefits-va-pension.json` | Use when a wartime Veteran is applying for the needs-based VA Veterans Pension (with or without Aid and Attendance or Housebound); use benefits-va-disability-compensation for service-connected compensation and benefits-va-survivors-dic for survivors. | 18 | Sourced |
| `benefits-va-survivors-dic.json` | Use when a surviving spouse, child, or parent of a Veteran or service member is claiming Dependency and Indemnity Compensation, Survivors Pension, or accrued benefits; use benefits-va-pension or benefits-va-disability-compensation for a living Veteran's own claim. | 16 | Sourced |

## Disaster and flood claims

| Template file | Use when | Items | Basis |
|---|---|---|---|
| `disaster-fema-individual-assistance.json` | Use when a household is applying to FEMA for Individual Assistance after a declared disaster, or must prove occupancy or ownership afterward; for SBA disaster home loans also use sba-disaster-loan-home, and for an NFIP flood claim use insurance-nfip-flood-claim. | 10 | Sourced |
| `insurance-nfip-flood-claim.json` | Use when a client with a National Flood Insurance Program (NFIP) policy is filing a flood claim; for FEMA disaster grants use disaster-fema-individual-assistance, and for SBA disaster home loans use sba-disaster-loan-home. | 17 | Sourced |

## Combining variants

- A client can need two variants at once (self-employed and a landlord; a salaried borrower with rental income). Build from both and merge items that ask for the same document.
