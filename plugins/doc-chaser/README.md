<p align="center"><img src=".claude-plugin/icon.png" alt="Apraxo logo" width="120"></p>

# Doc Chaser by Apraxo

The core of Doc Chaser: ask clients for the right documents, check what came back, chase what is missing and see what chasing costs. Field-specific request lists come in three companion plugins: `doc-chaser-tax`, `doc-chaser-mortgage` and `doc-chaser-legal`.

> **Important:** This plugin helps with firm operations. It does not provide tax, legal, lending or compliance advice. Every output is a draft for a qualified professional to review, edit and send. Nothing is sent to a client and nothing is filed on anyone's behalf.

## What it does

| Skill | Use it when you say | What you get |
|---|---|---|
| `building-document-request-lists` | "What do I need from this new client?" | A general intake request list (new legal matter, agency client), as Markdown or CSV; points to the field plugin for tax, mortgage and legal lists |
| `reviewing-received-documents` | "Check what the client sent. What's still missing?" | Each item marked received, rejected or outstanding, with the exact resend instruction |
| `drafting-client-reminders` | "The client still hasn't sent their W-2. Write a reminder." | A first request, reminders and a final notice, for email or text |
| `estimating-chasing-cost` | "How much does chasing clients cost us?" | Hours and cost per year from your own numbers, with what-if scenarios |

## Template library

2 general intake templates. The source-backed tax, mortgage and legal or benefits lists are in the companion plugins.

| Purpose | Variants |
|---|---|
| General intake | New legal matter (identity, conflict check, engagement); marketing, design or web agency client |

The full index, with a "use when" line for each file, is in [template-index.md](skills/building-document-request-lists/references/template-index.md).

## Example prompts

- "Priya still owes us her brokerage 1099. Cut-off is April 3. Draft the next two reminders."
- "We have 320 clients and my admin spends about 50 minutes on each chasing documents, at $40 an hour. What does that cost a year?"
- "She uploaded a January pay stub and half a bank statement. What do I still need, and what do I tell her?"

## Install

In Claude Code:

```bash
claude plugin marketplace add TryApraxo/doc-chaser
```

```bash
claude plugin install doc-chaser@apraxo-plugins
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
| General intake lists, reminder cadence, document completeness checks | Common practice. No official source; labelled in each file; edit them to fit your firm |

Sources were read on 2026-11-11 and 2026-11-26. Each template file names the exact document, edition and URL for its items. Rules and guides change: check the linked source before relying on a specific requirement. The adaptation of government material is not endorsed by any agency.

## Limits

- US federal sources only. No state or Canadian rules.
- The document review checks completeness. It does not judge whether a document is genuine.
- The chasing-cost calculator uses your numbers only. It contains no industry benchmarks.

## Checks and evals

```bash
claude plugin validate --profile directory --strict .
```

```bash
claude plugin eval .
```

The `evals/` folder holds three end-to-end cases, each run with and without the plugin.

## Support

Open an issue at https://github.com/TryApraxo/doc-chaser/issues

## About Apraxo

Apraxo builds client-portal software for professional-services firms: document requests, reminders, e-signature and payments in one place. Each plugin works on its own and needs no Apraxo account.

## License

MIT. See [LICENSE](LICENSE). The Apraxo name and logo are trademarks of Apraxo and are not covered by the MIT licence. Material adapted from US government publications is in the public domain in the United States.
