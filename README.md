# FYPT-Importer

This process takes the raw data from HCAD and creates SQL files ready to be imported into Cloudflare D1 (SQLite).

Files needed from https://hcad.org/pdata/pdata-property-downloads.html

- building_res.txt
- extra_features_detail1.txt
- extra_features_detail2.txt
- jur_tax_dist_exempt_value_rate.txt
- jur_value.txt
- owner.txt
- real_acct.txt
- structural_elem1.txt
- structural_elem2.txt

## Prerequisites

- Make sure you have installed the LTS version of Node (nvm install --lts / nvm use --lts)
- Install [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/) (`npm i -g wrangler`)

## ENV Variables Required (.env file)

- RECORDS_SPLIT = `<int>` (batch size for output files, default 500000)

## Step 1 — Generate SQL files

Place the HCAD source files listed above into the `./files/` directory.

If there are any existing `output-HCAD-*.sql` files in `/files`, delete them first.

```bash
node index.js
```

This generates:
- `output-HCAD-50.sql` — test file with first 50 records
- `output-HCAD-XXXXXX.sql` — batched SQL files
- `output-lastUpdated.sql` — sets the last-updated timestamp

## Step 2 — Initialize the D1 database

From the `fypt-api` directory:

```bash
# Create the D1 database (first time only)
npm run db:create

# Apply the schema
npm run db:schema
```

Update `wrangler.toml` with the `database_id` returned by `db:create`.

## Step 3 — Import data into D1

```bash
# Import each SQL file
wrangler d1 execute fypt-db --file=../fypt-import/files/output-HCAD-500000.sql
wrangler d1 execute fypt-db --file=../fypt-import/files/output-lastUpdated.sql
```

For local development, add `--local` to run against the local D1 database.
