<p align="center"><img src="plugins/doc-chaser/.claude-plugin/icon.png" alt="Apraxo logo" width="120"></p>

# Doc Chaser by Apraxo

Claude Code plugins for the paperwork side of a professional-services firm: asking clients for the right documents, chasing what is missing, and the compliance chores small tax and mortgage shops put off.

> **Important:** These plugins help with firm operations. They do not provide tax, legal, lending or compliance advice. Every output is a draft for a qualified professional to review, edit and send. Nothing is sent to a client and nothing is filed on anyone's behalf.

## The plugins

Doc Chaser comes as four plugins in one marketplace. Install the core plugin and the ones for your field.

| Plugin | What it does | Templates |
|---|---|---|
| [`doc-chaser`](plugins/doc-chaser) | Core: general intake request lists, checking what a client sent, reminder sequences, the cost of chasing | 2 request lists |
| [`doc-chaser-tax`](plugins/doc-chaser-tax) | Tax and accounting request lists (1040 variants, ITIN, credit proof, estate tax, 1099s, R&D credit, FBAR, FIRPTA, IRS collection, offers in compromise, payroll, bookkeeping, 501(c)(3), VCP), a WISP draft and an FTC Safeguards Rule gap check | 26 request lists, 4 plans and checklists |
| [`doc-chaser-mortgage`](plugins/doc-chaser-mortgage) | Mortgage and SBA needs lists (conventional, FHA, 203(k), VA, condo, closing, hardship, SBA), gift letters, Regulation B incompleteness notices and TRID dates | 16 request lists, 7 letters and notices |
| [`doc-chaser-legal`](plugins/doc-chaser-legal) | Immigration, bankruptcy, EEOC, Social Security disability, VA, HealthCare.gov, FAFSA, FEMA and NFIP request lists | 19 request lists |

Each request-list template cites the official source for every item (IRS, Fannie Mae, HUD, VA, CFPB, SBA, USCIS, U.S. Courts, EEOC, SSA, FEMA and others), with the edition and the date it was read. Each plugin's README lists its templates and sources.

## Install

In Claude Code:

```bash
claude plugin marketplace add TryApraxo/doc-chaser
```

```bash
claude plugin install doc-chaser@apraxo-plugins
```

Then add the plugins for your field:

```bash
claude plugin install doc-chaser-tax@apraxo-plugins
```

```bash
claude plugin install doc-chaser-mortgage@apraxo-plugins
```

```bash
claude plugin install doc-chaser-legal@apraxo-plugins
```

If you installed version 0.6.0 or earlier, which was a single plugin, the core `doc-chaser` plugin now holds only the shared skills. Install the field plugins to keep your request lists, WISP, gift letters and TRID dates.

To try a plugin from a local copy without installing it, name its folder:

```bash
claude --plugin-dir plugins/doc-chaser-tax
```

## Requirements

None. The plugins are instructions, reference files and data only: no scripts, no programs and nothing to install.

## What the plugins run, send and store

- **Runs:** nothing. The plugins contain no scripts, hooks or programs. Where a calculation is needed, the skill gives Claude the formula or counting method and check cases.
- **Sends:** nothing. The plugins have no MCP servers, no hooks and no network calls.
- **Stores:** nothing. If you ask for a file, such as a request list as CSV, Claude writes it where you ask.
- **Collects:** no personal data, no analytics, no credentials. The skills tell Claude not to ask for passwords, account numbers or Social Security numbers.

Your conversation with Claude is handled under the terms of the Claude product you use; these plugins add no data handling of its own.

## Repository layout

| Path | What it is |
|---|---|
| `.claude-plugin/marketplace.json` | The `apraxo-plugins` marketplace, listing the four plugins |
| `plugins/<name>/` | One plugin each: manifest, skills, evals, README, licence |
| `docs/template-backlog.md` | Proposed templates graded by source strength, and the build order |
| `CHANGELOG.md` | Release notes for all four plugins |

## Checks and evals

Run from a plugin's folder, for example `plugins/doc-chaser-tax`:

```bash
claude plugin validate --profile directory --strict .
```

```bash
claude plugin eval .
```

Each plugin's `evals/` folder holds its end-to-end cases, each run with and without the plugin.

## Support

Open an issue at https://github.com/TryApraxo/doc-chaser/issues

## About Apraxo

Apraxo builds client-portal software for professional-services firms: document requests, reminders, e-signature and payments in one place. The plugins work on their own and need no Apraxo account.

## License

MIT. See [LICENSE](LICENSE). The Apraxo name and logo are trademarks of Apraxo and are not covered by the MIT licence. Material adapted from US government publications is in the public domain in the United States.
