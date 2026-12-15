<p align="center"><img src=".claude-plugin/icon.png" alt="Apraxo logo" width="120"></p>

# Doc Chaser for Tax by Apraxo

Source-backed document request lists for tax and accounting work, plus the two compliance chores small tax shops put off: the Written Information Security Plan and the FTC Safeguards Rule.

> **Important:** This plugin helps with firm operations. It does not provide tax, legal, lending or compliance advice. Every output is a draft for a qualified professional to review, edit and send. Nothing is sent to a client and nothing is filed on anyone's behalf.

## What it does

| Skill | Use it when you say | What you get |
|---|---|---|
| `building-tax-request-lists` | "What documents do I need from this client for their 1040?" | A request list tailored to the client's situation, every item citing its IRS or other official source, as Markdown or CSV |
| `drafting-wisp` | "I need a WISP for my tax practice." | A Written Information Security Plan draft in the IRS Publication 5708 structure (full or sole-practitioner version), plus a data-theft response checklist and a basic-safeguards checklist |
| `assessing-safeguards-readiness` | "Where do we stand on the FTC Safeguards Rule?" | A gap report: every requirement with its status and citation, and what to fix first |

## Template library

26 request-list templates and 4 security plan and checklist templates. Templates with the same purpose come as variants for different conditions; the skill picks the variant that fits the client.

| Purpose | Variants |
|---|---|
| Individual tax return | General 1040; simple wage earner (IRS free-prep list); self-employed (Schedule C); rental property (Schedule E) |
| ITIN application | Form W-7 supporting documents, with tags for dependents and renewals |
| Proof for credits and filing status | EITC qualifying child; dependents and head of household; education credit (IRS Form 886-H series) |
| Business records | Short list by category; itemized list with employment tax records (IRS Publication 583); bookkeeping onboarding |
| Payroll onboarding | New employee (Form W-4 and Form I-9 Lists A, B, C); new contractor (Form W-9); new employer client (Form 8655, EIN, EFTPS) |
| Estate, gift and foreign reporting | Estate tax return (Form 706); FBAR and Form 8938; FIRPTA withholding certificate (Form 8288-B) |
| Information returns and credits | 1099-NEC/MISC filing season ($2,000 threshold from 2026); research credit (Form 6765) |
| IRS collection and relief | Form 433-A; Form 433-B; Form 433-F; offer in compromise (Forms 656 and 656-L); innocent spouse relief (Form 8857) |
| Nonprofit and retirement plans | 501(c)(3) application (Form 1023); Voluntary Correction Program submission (Form 8950) |
| Security plan | Full WISP; sole-practitioner WISP; data-theft response checklist; basic-safeguards checklist |

The full index, with a "use when" line for each file, is in [template-index.md](skills/building-tax-request-lists/references/template-index.md).

## Example prompts

- "New client has a W-2 job, a rental condo and sold some crypto. Build the document request list for their 1040 and give me a CSV."
- "New hire starts Monday. What do I collect for payroll and the I-9?"
- "Client owes the IRS $48,000 and wants to settle. What do we need for the offer in compromise?"
- "Draft our WISP. Three people, Drake on two desktops, clients email us documents, no MFA yet."
- "Two-person tax shop, 400 clients, MFA on the tax software but not on email. Where do we stand on the Safeguards Rule?"

## Install

In Claude Code:

```bash
claude plugin marketplace add TryApraxo/doc-chaser
```

```bash
claude plugin install doc-chaser-tax@apraxo-plugins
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
| Individual tax return list | IRS, [Gather your documents](https://www.irs.gov/filing/gather-your-documents) |
| Tax variants, ITIN, credit proof, business records | IRS: free tax preparation checklist, Form 13614-C, Publications 583, 527, 587 and 463, Form W-7 instructions, Forms 886-H-EIC, 886-H-DEP, 886-H-HOH and 886-H-AOC |
| Payroll onboarding | New employee (Form W-4 and Form I-9 Lists A, B, C); new contractor (Form W-9); new employer client (Form 8655, EIN, EFTPS) |
| 0.6.0 tax, IRS collection, nonprofit and retirement plan lists | IRS Instructions for Forms 706 (Rev. July 2026), 1099-MISC/NEC (Rev. December 2026), 6765, 8288-B, 8288, 8938, 8857, 1023, 8950; Publication 1099 (2026); Forms 433-A and 433-B (Rev. 6-2026), 433-F, 656-B booklet (Rev. 4-2026), 656-L; Publications 971 and 1854; Rev. Proc. 2021-30; FinCEN FBAR filing instructions |
| WISP template | IRS [Publication 5708](https://www.irs.gov/pub/irs-pdf/p5708.pdf) (Rev. 8-2024), a US government work, adapted |
| Safeguards Rule questions and summary | FTC, [Safeguards Rule: What Your Business Needs to Know](https://www.ftc.gov/business-guidance/resources/ftc-safeguards-rule-what-your-business-needs-know); [16 CFR 314.4](https://www.law.cornell.edu/cfr/text/16/314.4) and [314.6](https://www.law.cornell.edu/cfr/text/16/314.6) |
| Breach response and basic safeguards | IRS data-theft page and Publication 4557; FTC Data Breach Response guide; 16 CFR 314.4(j) |
| Retention reference | IRS, [How long should I keep records?](https://www.irs.gov/businesses/small-businesses-self-employed/how-long-should-i-keep-records) |

Sources were read on 2026-11-11 and 2026-11-26. Each template file names the exact document, edition and URL for its items. Rules and guides change: check the linked source before relying on a specific requirement. The adaptation of government material is not endorsed by any agency.

## Limits

- US federal sources only. No state or Canadian rules.
- A WISP draft does not make a firm compliant. It must describe what the firm really does and be reviewed and signed by the firm.
- The Safeguards check is a self-assessment from your own answers. It is not an audit and never concludes that a firm complies.
- Templates built from an agency form follow the edition named in the file. Check the agency's current edition before filing.

## Checks and evals

```bash
claude plugin validate --profile directory --strict .
```

```bash
claude plugin eval .
```

The `evals/` folder holds six end-to-end cases, each run with and without the plugin.

## Support

Open an issue at https://github.com/TryApraxo/doc-chaser/issues

## About Apraxo

Apraxo builds client-portal software for professional-services firms: document requests, reminders, e-signature and payments in one place. Each plugin works on its own and needs no Apraxo account.

## License

MIT. See [LICENSE](LICENSE). The Apraxo name and logo are trademarks of Apraxo and are not covered by the MIT licence. Material adapted from US government publications is in the public domain in the United States.
