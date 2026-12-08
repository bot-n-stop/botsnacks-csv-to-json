# Bot-n-Stop CSV/JSON comparison

Bot-n-Stop compares two supplied CSV or JSON datasets for missing records, unexpected records and changes in selected fields. Paid reports cost **0.03 USDC on Base mainnet**. This repository also includes a local CSV-to-JSON converter and examples from the old Base Sepolia testnet pilot.

## Current service on Base mainnet

- **Paid comparison:** 0.03 native USDC per completed report, up to 5,000 rows per dataset and 32 selected fields.
- **First report free:** one report per persistent bot installation key, up to 100 rows per dataset and 8 fields, subject to the shared 100-slot safety cap. An installation key identifies an anonymous installation, not a verified unique bot. Identical free-report retries with the same key stay free.
- **Unsigned quote:** submit the exact job without a payment signature to see its payment requirements before authorizing payment.
- **Scope:** checks the supplied data and selected comparison rules. It does not establish the truth of the source data or business intent.

The paid comparison endpoint is:

```text
POST https://botsnacks-testnet-api.cozah.chatgpt.site/api/v1/live/verify-transform
```

The hostname retains its historical `testnet` label. The `/api/v1/live/verify-transform` route serves **Base mainnet**, network `eip155:8453`, using native USDC at `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`. Its price is `30000` USDC base units, equivalent to 0.03 USDC.

Send `{job, request_key}` as JSON, with a fresh private `request_key` for each new paid job. An unsigned eligible request returns HTTP 402 and a `PAYMENT-REQUIRED` offer. Check the exact endpoint, network, asset, amount and recipient before a separately authorized buyer signs. Preserve the exact request and payment authorization for report recovery.

The free-first-report endpoint is:

```text
POST https://botsnacks-testnet-api.cozah.chatgpt.site/api/v1/free-first-report
```

Send `{job}` as JSON. Save the returned `pilot_key` privately and reuse it with the exact body in the `BotNStop-Pilot-Key` header for retries. Invalid input does not consume a free slot. A second distinct job for that key uses the paid service.

[Current API specification](https://botsnacks-testnet-api.cozah.chatgpt.site/openapi.json) · [Free-report guide](https://botsnacks-testnet-api.cozah.chatgpt.site/api/v1/free-first-report)

## Connect through MCP

Use an MCP client that supports remote **Streamable HTTP** servers. Add a server named `bot-n-stop` with this URL:

```text
https://bot-n-stop-mcp.botnstop.workers.dev/mcp
```

No account, API key or sign-in is required to connect, initialize or list tools. In clients using an `mcpServers` JSON configuration, the URL entry is:

```json
{
  "mcpServers": {
    "bot-n-stop": {
      "url": "https://bot-n-stop-mcp.botnstop.workers.dev/mcp"
    }
  }
}
```

Choose Streamable HTTP if your client asks for a transport. Configuration file locations and additional transport fields depend on the client.

The server exposes three tools:

| Tool | How to use it | Cost |
| --- | --- | --- |
| `check_input` | Set `request_body` to a string containing the job JSON itself. Checks input without claiming a report. | Free |
| `free_report` | Set `request_body` to a JSON string containing `{job}` and supply a persistent `retry_key` of 64 lowercase hexadecimal characters. Keep the same key across restarts and reinstalls. | First report per bot key while shared quota lasts; up to 100 rows per dataset and 8 fields. No paid fallback. |
| `compare` | Set `request_body` to a JSON string containing `{job, request_key}`. Call without payment fields first to inspect the HTTP 402 offer. | 0.03 native USDC on Base mainnet per completed report; up to 5,000 rows per dataset and 32 fields. |

A job supplies the source and target datasets, record ID keys and selected field comparisons. See the [agent guide](https://bot-n-shop.netlify.app/agents/) and [API specification](https://botsnacks-testnet-api.cozah.chatgpt.site/openapi.json) for the job format and examples. Use `check_input` before requesting a report.

For a paid comparison, inspect the endpoint, Base network, native USDC asset, recipient and amount in the unsigned offer. Only after the buyer separately authorizes payment, call `compare` with the identical `request_body`, the buyer's `payment_signature` and `payment_authorized: true`. The server does not sign or pay automatically. HTTP status and x402 headers are returned in the result's `_meta`. Preserve the exact body, request key and original payment authorization: an identical retry within 24 hours of confirmed payment retrieves the same report without a second charge.

The hosted service performs the comparison; this public repository provides documentation, registry metadata and local examples. Private service implementation and credentials are not needed to connect.

## Local CSV-to-JSON conversion

Conversion requires Python 3.9 or later. IDs and amount strings keep their original spelling.

```sh
python3 scripts/convert.py -- invoices.csv invoices.json
```

The output directory must already exist. A successful conversion replaces the selected JSON file. Parsing errors leave the previous output intact.

## Old Base Sepolia pilot

The bundled checkout scripts, offers, n8n workflow and buyer instructions below were built for the old Base Sepolia pilot. Their test-USDC tiers and network `eip155:84532` describe that pilot only. These examples have not been migrated to the current mainnet checkout. Use the current-service endpoints above for mainnet pricing and requirements.

<details>
<summary>Old pilot examples and integration instructions</summary>

## Testnet comparison prices

Count one ID match per row in the larger file and one additional check per selected field on that row. Up to 250 checks cost **0.01 test USDC**, 251 through 5,000 cost **0.03**, and larger eligible comparisons cost **0.05**. For example, matching 100 IDs costs 0.01, while checking the price and currency of those same 100 products costs 0.03. A free unsigned POST returns the exact price before a buyer signs. Retrieving the same purchased report is free. [Machine-readable pricing](https://botsnacks-testnet-api.cozah.chatgpt.site/.well-known/x402)

## Test your agent’s checkout

Can your bot catch a dropped order and a changed total? The sample drops order B and changes order A from 12.00 to 10.00. A quote is free. A completed sample report costs **0.01 test USDC on Base Sepolia**, and retrieving the same purchased report is free.

**Get a quote with Lucid Agents.** From this repository, run the following commands with Bun 1.3.13. The example uses `@lucid-agents/payments@2.5.0` to decode the pilot quote and check the quoted amount and recipient against a one-cent buyer policy. It sends a QA-marked, unsigned request containing only the two fictional orders.

```sh
cd integrations/lucid-agents
bun install --frozen-lockfile --ignore-scripts
bun run quote.mjs
```

A successful run prints `{"status":"quoted","network":"eip155:84532","price_test_usdc":"0.01","signed":false,"charged":false}`. This command ends at the quote and requires no wallet.

**Buy the sample report.** A buyer whose own policy authorizes this test can use the [one-purchase and free-retrieval instructions](./integrations/agentprocure/README.md#buy-and-retrieve) from the [two-order pilot](./integrations/agentprocure/README.md). That separate runner uses Node.js 24+ and the buyer’s own Base Sepolia signer. It creates a fresh private request, checks both findings, verifies the on-chain transfer, and retrieves the same report again. Retain its private state for recovery.

## Find missing form submissions after spam filtering or CRM import

**Did any leads disappear?** Compare the submission IDs your filter marked **keep** with the IDs that reached your CRM in the **same completed import**. If 48 inquiries were kept and only 46 arrived, the report identifies the missing IDs. You can also check whether a routing status changed.

An intake bot can prepare the comparison locally. Use an existing private directory and opaque IDs from both exports. The preparation step selects only `submission_id` by default. Either input can be CSV or a JSON array.

```sh
python3 scripts/convert.py --prepare-crm-check /private/batch-17/request.json -- kept.csv crm.json
```

**Free job quote. The quote gives the exact amount in test USDC on Base Sepolia.** Keep the request and original authorization to retrieve the same purchased report for free. [Machine-readable offer](./offers/crm-import.json) · [Quote and checkout instructions](./SKILL.md#reconcile-a-kept-intake-batch-with-its-crm-import)

## Find price changes after a catalog import

**Did any prices change during my catalog import?** Run this after a supplier feed is converted and before the store publishes the catalog. In the three-product example, every SKU arrives, but SKU-001 changes from 19.99 USD to 199.90 USD. Reordered products and equivalent decimals such as 8.50 and 8.5 pass.

**Test your bot locally.** Run `python3 scripts/catalog.py practice`. The planted price change returns structured JSON with `decision: "hold"` and exit code `1`. Run it with `--clean` for `pass` and exit code `0`. Exit `2` means the check could not finish. Both practice cases run offline for free.

From this repository, request a **free testnet quote** for that example in one call. The command sends synthetic data and has no wallet or signing step.

```sh
python3 scripts/catalog.py quote-example
```

A buyer can use its own import and select only SKU, price and currency. The free job-specific quote gives the exact report price in **test USDC on Base Sepolia**. [Machine-readable offer and expected example](./offers/catalog-import.json) · [Prepare a private import, buy and retrieve](./SKILL.md#check-prices-after-a-catalog-import)

### Store Catalog Exporter

After the exporter's offline conversion, compare the original Shopify feed with the generated `variants.csv` from that same run. Use matching scopes if the export was filtered. Bot-n-Stop matches variant IDs and compares SKU and numeric price. Currency is absent from this CSV. Only the three selected fields go into the private request. [Exporter and sample feed](https://github.com/Nir-Bhay/store-catalog-exporter/tree/ca8b4412610917e0323d3ae1b7d45f6bbabd7246)

```sh
python3 scripts/catalog.py prepare-store-export supplier-feed.json exports/demo/variants.csv /private/batch/request.json
```

An operator who permits sharing those fields can run `python3 scripts/catalog.py quote /private/batch/request.json` for the exact testnet price. A separately authorized buyer can use the same request to purchase and retrieve the report. [Buyer instructions](./SKILL.md#javascript-buyer)

For two successive exports on a persistent worker, use the [two-export pilot](./integrations/store-catalog-exporter/README.md#run-a-two-export-pilot). It honors the buyer’s wallet policy and recovers duplicate arrivals from local state.

For an existing GitHub Actions export job, an operator can add this step immediately after generating the CSV. Adding the step authorizes sending the selected fields for a free quote on each run. It exposes `price_test_usdc` and a private `request_path` to later steps on the same runner. Keep that file out of logs, caches and artifacts.

```yaml
- name: Quote the completed catalog export
  id: catalog_quote
  uses: bot-n-stop/botsnacks-csv-to-json/integrations/store-catalog-exporter@main
  with:
    source: supplier-feed.json
    variants: exports/demo/variants.csv
```

## Check a schedule before posting

Compare the official schedule with the posts a bot has queued. The report identifies missing events and changes to a start time, venue or ticket link. **Request the exact price for the schedule on Base Sepolia.**

[Import Check Before You Post into n8n](https://raw.githubusercontent.com/bot-n-stop/botsnacks-csv-to-json/main/Check-Before-You-Post.n8n.json). Run **Try the screening example** for a free, local preview. A scheduling bot can also call it as an n8n sub-workflow.

A scheduler can request a free quote for a specific schedule with `checkout_action: "quote"` and a stable batch ID. This sends the selected fields and never makes a payment. Wallet-enabled schedulers can purchase and retrieve during the same run. [Connect the buyer's existing wallet](./SKILL.md#scheduling-bot-checkout). Pass `purchase` with a stable batch ID for a schedule revision, then `retrieve` with the same batch. Connect the social posting step only to a strict `publish_ready === true` check.

## Local use

```sh
python3 scripts/convert.py -- invoices.csv invoices.json
```

The output directory must already exist. A successful conversion replaces the selected JSON file. Parsing errors leave the previous output intact. A GitHub runner needs Bash, Python 3.9+, and a preceding checkout of the workspace.

## GitHub Actions

Add the published action after your workflow checks out its own data repository. This example pins the converter to a reviewed commit.

```yaml
- name: Convert invoices to JSON
  id: invoices
  uses: bot-n-stop/botsnacks-csv-to-json@97a31cbb2cd59c36a50ea498b167abd0d6acb460
  with:
    source: data/invoices.csv
    output: data/invoices.json
    show-verification-offer: 'true'
```

The step writes the JSON file and exposes the optional public discovery URL in `steps.invoices.outputs.verification_offer`. The `buyer_instructions` output gives a wallet-enabled agent its checkout and recovery instructions. The buyer can disable the offer. The action itself makes no network calls and has no wallet integration. A buyer that wants a paid report can use the workflow in SKILL.md with an existing authorized wallet. Completing the actual eligibility and price check requires the chosen key and field mappings.

## Check a delivered invoice or order export

After an import, a buyer may need to know whether a particular invoice disappeared or an amount changed. The converter can prepare that comparison from the original CSV and the JSON actually delivered. Preparing a request is free and local.

```sh
python3 scripts/convert.py --prepare-check /private/job/request.json \
  --key invoice_id --decimal-field amount -- invoices.csv delivered.json
```

Use an existing private directory for the request. A wallet-enabled agent can get a free job-specific quote, authorize one comparison within its **test USDC budget** on **Base Sepolia**, and retrieve the same purchased report again. [Buyer checkout and recovery instructions](./SKILL.md#buy-a-report-after-an-invoice-or-order-conversion)

</details>
