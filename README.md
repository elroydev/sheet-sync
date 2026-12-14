# sheet-sync

Safe spreadsheet imports for TypeScript: match rows by key, parse German and English number/date formats, preview a field-level diff, and apply idempotently. Re-importing the same file changes nothing.

[![CI](https://github.com/<your-username>/sheet-sync/actions/workflows/ci.yml/badge.svg)](https://github.com/<your-username>/sheet-sync/actions/workflows/ci.yml)
![status](https://img.shields.io/badge/status-v0.1%20in%20development-orange)
![license](https://img.shields.io/badge/license-MIT-blue)

> **Status:** v0.1 is in active development. The API below is the target design and may change before the first release.

---

## The problem

A customer sends a new `.xlsx` or `.csv`. You need to update your database from it, without:

- creating duplicates because rows moved or were re-sorted
- saving `1.250,50` as `1.25` because the file used German number formatting
- reading `03/04/2026` as the wrong day and month
- overwriting fields nobody meant to change
- applying the same file twice and doubling everything

Most import scripts handle the happy path. `sheet-sync` is built for the rest.

## What it does

| Feature | v0.1 | Planned |
| :--- | :---: | :---: |
| Parse `.csv` and `.xlsx` into typed rows | ✅ | |
| Match rows by a stable key (single or composite), not by position | ✅ | |
| Locale-aware number and date parsing (`de-DE`, `en-GB`, `en-US`) | ✅ | |
| Per-row validation with clear error reports (no silent coercion) | ✅ | |
| Dry-run diff: inserts, updates (field by field), unchanged, rejected | ✅ | |
| Idempotent apply: same file twice = no changes the second time | ✅ | |
| Postgres adapter | ✅ | |
| Rollback of an import without overwriting newer edits | | v0.2 |
| Explicit rules for blank cells and missing rows | | v0.2 |
| Concurrency guard for simultaneous imports | | v0.3 |
| Other database adapters | | later |

## Install

```bash
npm install sheet-sync
```

> Not yet published to npm. Until v0.1 is released, clone the repo and run `npm install && npm run build`.

## Quick start

```ts
import { defineImport, parseFile, diff, apply } from "sheet-sync";
import { postgresAdapter } from "sheet-sync/postgres";

const products = defineImport({
  table: "products",
  key: ["sku"],                 // stable identity, survives row reordering
  locale: "de-DE",              // 1.250,50 → 1250.5 · 31.12.2026 → 2026-12-31
  columns: {
    sku:        { type: "string", required: true },
    name:       { type: "string" },
    price:      { type: "decimal", scale: 2 },
    valid_from: { type: "date" },
  },
});

const rows = await parseFile("./supplier-update.xlsx", products);

const db = postgresAdapter({ connectionString: process.env.DATABASE_URL });

// 1. Preview: nothing is written
const plan = await diff(rows, products, db);

console.log(plan.summary);
// { insert: 12, update: 5, unchanged: 230, rejected: 2 }

for (const change of plan.updates) {
  console.log(change.key, change.fields);
  // { sku: "A-1042" } { price: { from: 1199.0, to: 1250.5 } }
}

for (const error of plan.rejected) {
  console.log(error.row, error.column, error.reason);
  // 47 "valid_from" "Unparseable date '31/13/2026' for locale de-DE"
}

// 2. Apply: only the changes in the plan, in one transaction
const result = await apply(plan, db);
// Running the same file again produces { insert: 0, update: 0, ... }
```

## Design decisions

Short notes on why it works this way. The longer versions are in [`docs/decisions/`](docs/decisions/).

- **Key-based matching, not row position.** Spreadsheets get sorted, filtered and edited by hand. Position is not identity.
- **Locale is explicit.** `1.250` means one thousand two hundred fifty in Germany and one point two five in the UK. `sheet-sync` never guesses; you declare the locale per import.
- **Reject, don't coerce.** A value that doesn't parse cleanly is reported with its row and column. It is never silently turned into `null`, `0` or today's date.
- **Diff before apply.** Every import can be previewed. `apply` only executes a plan that `diff` produced, so what you reviewed is what gets written.
- **Write only changed fields.** Updates touch the fields that actually differ, which keeps audit trails clean and avoids overwriting unrelated edits.
- **Idempotent by construction.** Applying the same file twice is a no-op, so retries and accidental double uploads are safe.

## Development

```bash
git clone https://github.com/<your-username>/sheet-sync.git
cd sheet-sync
npm install
npm test          # unit tests (Vitest)
npm run test:db   # integration tests against Postgres (requires Docker)
npm run build
```

Test fixtures in `test/fixtures/` are synthetic. No real customer data is used anywhere in this repository.

## Roadmap

- **v0.1:** parsing, key matching, locale handling, validation, diff, idempotent apply, Postgres adapter
- **v0.2:** rollback that preserves newer edits; configurable blank-cell and missing-row rules
- **v0.3:** concurrency guard for simultaneous imports
- **Later:** more database adapters, streaming for very large files

## Contributing

Issues and pull requests are welcome. Please open an issue before starting larger changes so we can agree on the approach.

## License

[MIT](LICENSE) © <your-name>
