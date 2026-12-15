# Where the checklist items come from

Each item in `assets/checklists/*.json` has a `basis` field. This file says what each basis means and how far to trust it. Read it when a user asks where an item comes from or whether a list is complete.

| Basis | Source | Used in | What it covers |
|---|---|---|---|
| `practice` | Common practice among small firms | All templates | Items with no single official source, such as engagement letters, software access and conflict-check details |

## Limits

- **`practice` items are a starting point.** No regulator publishes them. The firm should edit them to match its own process.
- **Sources change.** Agency pages are updated without notice. Before relying on a specific requirement, open the source link and check it.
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
