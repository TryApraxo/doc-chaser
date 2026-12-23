# Doc Chaser for Legal and Benefits by Apraxo

Source-backed client document request lists for immigration, bankruptcy, employment and benefits work: what the client gathers, item by item, with the official source for each.

> **Important:** This plugin helps with firm operations. It does not provide tax, legal, lending or compliance advice. Every output is a draft for a qualified professional to review, edit and send. Nothing is sent to a client and nothing is filed on anyone's behalf.

## What it does

| Skill | Use it when you say | What you get |
|---|---|---|
| `building-legal-request-lists` | "What does the client need for the I-751?" | A request list tailored to the client's situation, every item citing USCIS, U.S. Courts, EEOC, SSA, VA, HealthCare.gov, Federal Student Aid or FEMA, as Markdown or CSV |

## Template library

19 request-list templates. Templates with the same purpose come as variants for different conditions; the skill picks the variant that fits the client.

| Purpose | Variants |
|---|---|
| Immigration | I-130 for a spouse; I-130 for a parent, child or sibling; I-485 family-based; N-400 naturalization |
| Immigration, more forms | I-751 removal of conditions; I-864 affidavit of support; I-765 work permit |
| Bankruptcy | Chapter 7; chapter 13 |
| Social Security disability | Adult; child |
| Employment discrimination | EEOC charge preparation |
| Benefits and aid | HealthCare.gov data-matching documents; FAFSA verification (2026–27); VA disability compensation; VA pension; VA survivors (DIC, survivors pension, accrued) |
| Disaster and flood | FEMA Individual Assistance; NFIP flood claim |

The full index, with a "use when" line for each file, is in [template-index.md](skills/building-legal-request-lists/references/template-index.md).

## Example prompts

- "Client is filing chapter 13. What documents do I need from them before the meeting of creditors?"
- "Veteran is filing a disability claim for tinnitus and a knee injury. What evidence should he gather?"
- "Her conditional green card expires in March and she is still married. What do we need for the I-751?"
- "FEMA declared a disaster in their county. What should the family gather before applying?"

## Install

In Claude Code:

```bash
claude plugin marketplace add TryApraxo/doc-chaser
```

```bash
claude plugin install doc-chaser-legal@apraxo-plugins
```

The other Doc Chaser plugins (`doc-chaser`, `doc-chaser-tax`, `doc-chaser-mortgage`, `doc-chaser-legal`) install the same way and work alongside this one. To try it from a local copy without installing, run `claude --plugin-dir .` in this folder.

## Requirements

None. The plugin is instructions, reference files and data only: no scripts, no programs and nothing to install.

## What the plugin runs, sends and stores

- **Runs:** nothing. The plugin contains no scripts, hooks or programs. Where a calculation is needed, the skill gives Claude the formula or counting method and check cases.
- **Sends:** nothing. The plugin has no MCP servers, no hooks and no network calls.
- **Stores:** nothing. If you ask for a file, such as a request list as CSV, Claude writes it where you ask.
- **Collects:** no personal data, no analytics, no credentials. The skills tell Claude not to ask for passwords, account numbers or Social Security numbers.

Your conversation with Claude is handled under the terms of the Claude product you use; this plugin adds no data handling of its own.

## Where the content comes from

| Content | Source |
|---|---|
| Immigration | USCIS Form I-130 and I-485 instructions, the I-485 initial evidence checklist, and Form M-477 |
| 0.6.0 immigration and EEOC | USCIS I-751, I-864 (edition 08/24/26) and I-765 instructions and initial-evidence checklists; EEOC charge-filing pages, Public Portal guide and Compliance Manual Section 602 |
| Bankruptcy | 11 U.S.C. 521 and 1308; Bankruptcy Rule 4002; U.S. Courts Bankruptcy Basics; U.S. Trustee Program |
| Social Security disability | SSA Adult and Child Disability Starter Kits; SSA online application checklist |
| 0.6.0 benefits and disaster | HealthCare.gov data-matching pages; FSA Handbook 2026–27 Application and Verification Guide ch. 4; VA.gov evidence pages; DisasterAssistance.gov checklist; FEMA occupancy and ownership page; NFIP Claims Checklist for Policyholders; 44 CFR Part 61 App. A(1) |

Sources were read on 2026-11-11 and 2026-11-26. Each template file names the exact document, edition and URL for its items. Rules and guides change: check the linked source before relying on a specific requirement. The adaptation of government material is not endorsed by any agency.

## Limits

- US federal sources only. No state or Canadian rules.
- Request lists collect documents. They do not decide eligibility, immigration status or legal strategy; the responsible lawyer or advocate does.
- No USDA, SSA retirement or SSI lists yet: the official pages could not be read for this release.

## Checks and evals

```bash
claude plugin validate --profile directory --strict .
```

```bash
claude plugin eval .
```

The `evals/` folder holds two end-to-end cases, each run with and without the plugin.

## Support

Open an issue at https://github.com/TryApraxo/doc-chaser/issues

## About Apraxo

Apraxo builds client-portal software for professional-services firms: document requests, reminders, e-signature and payments in one place. Each plugin works on its own and needs no Apraxo account.

## License

MIT. See [LICENSE](LICENSE). The Apraxo name and logo are trademarks of Apraxo and are not covered by the MIT licence. Material adapted from US government publications is in the public domain in the United States.
