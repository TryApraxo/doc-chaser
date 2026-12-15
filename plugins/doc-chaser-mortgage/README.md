<p align="center"><img src=".claude-plugin/icon.png" alt="Apraxo logo" width="120"></p>

# Doc Chaser for Mortgage by Apraxo

Source-backed borrower needs lists for mortgage and small-business lending, plus gift letters, Regulation B notices of incomplete application and TRID disclosure dates.

> **Important:** This plugin helps with firm operations. It does not provide tax, legal, lending or compliance advice. Every output is a draft for a qualified professional to review, edit and send. Nothing is sent to a client and nothing is filed on anyone's behalf.

## What it does

| Skill | Use it when you say | What you get |
|---|---|---|
| `building-mortgage-request-lists` | "What should I ask the borrower for?" | A needs list for the loan program and the borrower's income type, every item citing Fannie Mae, HUD, VA, CFPB or SBA, as Markdown or CSV |
| `calculating-trid-deadlines` | "When must the borrower have the CD for an April 2 closing?" | Loan Estimate and Closing Disclosure dates, each with its Regulation Z citation |
| `drafting-gift-letters` | "Her parents are gifting the down payment. Draft the gift letter." | A gift letter for the loan program (Fannie Mae, Freddie Mac, FHA, VA, or a Fannie Mae gift of equity), eligibility flags and the transfer evidence to collect |
| `drafting-incompleteness-notices` | "The borrower still hasn't sent the documents and the 30 days are running." | The Regulation B notice of incomplete application in the sample-form wording, with the 30-day timing check |

## Template library

16 request-list templates and 7 letter and notice templates. Templates with the same purpose come as variants for different conditions; each skill picks the variant that fits the borrower.

| Purpose | Variants |
|---|---|
| Mortgage needs list | Program not yet known (purchase, refinance); conventional salaried; conventional self-employed; rental income; other income sources; FHA; VA eligibility evidence |
| Mortgage hardship | Mortgage assistance application (Form 710) by hardship and income type |
| Mortgage add-ons | FHA 203(k) rehabilitation; condo project documents from the HOA; buyer's closing checklist |
| SBA loans and banking | 7(a) application; disaster loan for a business; disaster loan for a home; business bank account |
| Gift letter | Fannie Mae; Freddie Mac; FHA; VA; Fannie Mae gift of equity |
| Notice of incomplete application | Written notice; written notice after an oral request (Regulation B Form C-6) |

The full index, with a "use when" line for each file, is in [template-index.md](skills/building-mortgage-request-lists/references/template-index.md).

## Example prompts

- "Borrower is self-employed and getting a gift from her parents for the down payment. What goes on the needs list?"
- "We mailed the LE on June 29. What's the earliest we can close?"
- "Borrower's mother is wiring $20,000 for the down payment on a primary residence. Draft the gift letter."
- "FHA loan, the borrower's aunt is giving $8,000. Draft the gift letter."
- "Application came in October 20 and we still have no bank statements. Draft the notice of incompleteness."

## Install

In Claude Code:

```bash
claude plugin marketplace add TryApraxo/doc-chaser
```

```bash
claude plugin install doc-chaser-mortgage@apraxo-plugins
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
| Mortgage lists | CFPB, [Create a loan application packet](https://www.consumerfinance.gov/owning-a-home/prepare/create-a-loan-application-packet/); Fannie Mae Selling Guide [B3-4.3-04, Personal Gifts](https://selling-guide.fanniemae.com/sel/b3-4.3-04/personal-gifts) |
| Mortgage variants | Fannie Mae Selling Guide income, asset and rental topics; HUD Handbook 4000.1 (issued August 12, 2026); VA.gov Certificate of Eligibility pages; Fannie Mae/Freddie Mac Form 710 |
| 0.6.0 mortgage add-ons | HUD Handbook 4000.1 section II.A.8.a (203(k)); Fannie Mae Selling Guide B4-2 and B7 project and insurance topics; Freddie Mac condo FAQ; CFPB closing checklist and Buying a House pages |
| SBA loans and banking | 7(a) application; disaster loan for a business; disaster loan for a home; business bank account |
| Gift letter rules | Fannie Mae Selling Guide [B3-4.3-04, Personal Gifts](https://selling-guide.fanniemae.com/sel/b3-4.3-04/personal-gifts) (topic dated 02/04/2026) |
| Gift letter variants | Freddie Mac Guide 5501.4; HUD Handbook 4000.1; VA Pamphlet 26-7 chapter 4; Fannie Mae B3-4.3-05 |
| TRID timing | Regulation Z, [12 CFR 1026.19](https://www.consumerfinance.gov/rules-policy/regulations/1026/19/) and [1026.2](https://www.consumerfinance.gov/rules-policy/regulations/1026/2/) |
| Notice of incomplete application | Written notice; written notice after an oral request (Regulation B Form C-6) |

Sources were read on 2026-11-11 and 2026-11-26. Each template file names the exact document, edition and URL for its items. Rules and guides change: check the linked source before relying on a specific requirement. The adaptation of government material is not endorsed by any agency.

## Limits

- US federal sources only. No state or Canadian rules.
- Mortgage lists are the common core. Lender, investor and loan-program rules add conditions.
- The TRID calculator does not model state waiting periods, rescission, timeshares or the restart of the Closing Disclosure waiting period.
- Gift letters cover Fannie Mae, Freddie Mac, FHA and VA. USDA and portfolio loans have no template.
- The VA list covers Certificate of Eligibility evidence only. The FHA list covers the automated-underwriting sections of the Handbook, not manual underwriting. The SBA 7(a) list is the regulation's minimum; lenders ask for more. No USDA list.
- The notice of incomplete application covers Regulation B only, and the creditor chooses the response date.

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
