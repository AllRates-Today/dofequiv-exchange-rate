# Diario Oficial de la Federación (tax equivalence table) Exchange Rates API — dofequiv-exchange-rate

[![npm version](https://img.shields.io/npm/v/dofequiv-exchange-rate.svg)](https://www.npmjs.com/package/dofequiv-exchange-rate)
[![license](https://img.shields.io/npm/l/dofequiv-exchange-rate.svg)](https://github.com/AllRates-Today/dofequiv-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/dofequiv-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![EUR/USD today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fdofequiv%3Fsource%3DEUR%26target%3DUSD&query=%24.rate&label=EUR%2FUSD%20official%2C%20Diario%20Oficial%20de%20la%20Federaci%C3%B3n%20(tax%20equivalence%20table)&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/tax-authority-rates-api/dofequiv/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fdofequiv%3Fsource%3DEUR%26target%3DUSD&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/tax-authority-rates-api/dofequiv/)

**Official Diario Oficial de la Federación (tax equivalence table) (Mexico) monthly exchange rates for Node.js and TypeScript. The published tax authority rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Diario Oficial de la Federación (tax equivalence table) itself prints, every month.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Diario Oficial de la Federación (tax equivalence table)'s own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2018** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Diario Oficial de la Federación (tax equivalence table) itself published, fixed once printed and carrying the tax authority's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest Diario Oficial de la Federación (tax equivalence table) table](https://allratestoday.com/api/open/central-bank/dofequiv/table.svg)](https://allratestoday.com/tax-authority-rates-api/dofequiv/)

The image is rendered live from the keyless endpoint, so it follows the tax authority's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the tax authority publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-11-01 by Diario Oficial de la Federación (tax equivalence table) — 65 rates, first 60 shown. Updated 2026-12-04.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | USD | monthly | 0.2723 |
| ARS | USD | monthly | 0.0006 |
| AUD | USD | monthly | 0.66152 |
| BBD | USD | monthly | 0.5 |
| BMD | USD | monthly | 1 |
| BOB | USD | monthly | 0.084 |
| BRL | USD | monthly | 0.1803 |
| BSD | USD | monthly | 1 |
| BZD | USD | monthly | 0.5 |
| CAD | USD | monthly | 0.701 |
| CHF | USD | monthly | 1.188 |
| CLP | USD | monthly | 0.00097 |
| CNY | USD | monthly | 0.1503 |
| COP | USD | monthly | 0.00028595 |
| CRC | USD | monthly | 0.00227 |
| CUP | USD | monthly | 0.0417 |
| CZK | USD | monthly | 0.04464 |
| DKK | USD | monthly | 0.14557 |
| DOP | USD | monthly | 0.01639 |
| DZD | USD | monthly | 0.0073 |
| EGP | USD | monthly | 0.0184 |
| EUR | USD | monthly | 1.08792 |
| FJD | USD | monthly | 0.4351 |
| GBP | USD | monthly | 1.30291 |
| GTQ | USD | monthly | 0.1308 |
| GYD | USD | monthly | 0.00478 |
| HKD | USD | monthly | 0.1277 |
| HNL | USD | monthly | 0.0371 |
| HUF | USD | monthly | 0.00294 |
| IDR | USD | monthly | 0.00005436 |
| ILS | USD | monthly | 0.30439 |
| INR | USD | monthly | 0.01083 |
| IQD | USD | monthly | 0.00066 |
| JMD | USD | monthly | 0.00634 |
| JPY | USD | monthly | 0.00626 |
| KES | USD | monthly | 0.0077 |
| KRW | USD | monthly | 0.0007536 |
| KWD | USD | monthly | 3.1955 |
| MAD | USD | monthly | 0.0992 |
| MYR | USD | monthly | 0.2424 |
| NGN | USD | monthly | 0.00072 |
| NIO | USD | monthly | 0.0271 |
| NOK | USD | monthly | 0.1017 |
| NZD | USD | monthly | 0.54332 |
| PAB | USD | monthly | 1 |
| PEN | USD | monthly | 0.28783 |
| PHP | USD | monthly | 0.0157 |
| PLN | USD | monthly | 0.2438 |
| PYG | USD | monthly | 0.0001572 |
| RON | USD | monthly | 0.2037 |
| RUB | USD | monthly | 0.01211 |
| SAR | USD | monthly | 0.2665 |
| SEK | USD | monthly | 0.09708 |
| SGD | USD | monthly | 0.7745 |
| SVC | USD | monthly | 0.1143 |
| THB | USD | monthly | 0.02951 |
| TRY | USD | monthly | 0.01968 |
| TTD | USD | monthly | 0.1486 |
| TWD | USD | monthly | 0.03037 |
| UAH | USD | monthly | 0.0222 |

</details>

[Full table on the Diario Oficial de la Federación (tax equivalence table) rates page](https://allratestoday.com/tax-authority-rates-api/dofequiv/) · Source: [Official rates published by DOFEQUIV, served by AllRatesToday](https://allratestoday.com/tax-authority-rates-api/dofequiv/). Rates are as printed by the tax authority; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install dofequiv-exchange-rate
```

```bash
yarn add dofequiv-exchange-rate
```

```bash
pnpm add dofequiv-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/dofequiv-exchange-rate`](https://www.npmjs.com/package/@allratestoday/dofequiv-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'dofequiv-exchange-rate';

const pair = await getRate('EUR', 'USD', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Diario Oficial de la Federación (tax equivalence table) rate, on the tax authority's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the tax authority printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the tax authority does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('EUR', 'USD', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'dofequiv',
  name: 'Diario Oficial de la Federación (tax equivalence table)',
  rate_date: '2026-10-01',   // Diario Oficial de la Federación (tax equivalence table)'s own publication date
  source: 'EUR',
  target: 'USD',
  rate: 1.11553,
  rate_type: 'monthly',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'dofequiv-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'dofequiv',
  name: 'Diario Oficial de la Federación (tax equivalence table)',
  rate_date: '2026-10-01',
  rates: [
    { "base": "EUR", "quote": "USD", "type": "monthly", "value": 1.11553 },
    // … the rest of the official table (66 currencies vs MXN)
  ],
  disclaimer: '…'
}
```

### Table for a date

Medium plan and up. The official table for any date since 2018 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'dofequiv-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'EUR', target: 'USD' });
```

**Response:**

```javascript
{
  bank: 'dofequiv',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Medium plan and up. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'dofequiv-exchange-rate';

const series = await getHistory(
  { source: 'EUR', target: 'USD', from: '2026-01-01', to: '2026-10-01' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'dofequiv',
  source: 'EUR',
  target: 'USD',
  from: '2026-01-01',
  to: '2026-10-01',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-10-01', rate: 1.11553, rate_type: 'monthly', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'EUR' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Diario Oficial de la Federación (tax equivalence table) currently publishes rates covering **66 currencies** against the MXN (as of the latest table):

🇦🇪 `AED` · 🇦🇷 `ARS` · 🇦🇺 `AUD` · 🇧🇧 `BBD` · 🇧🇲 `BMD` · 🇧🇴 `BOB` · 🇧🇷 `BRL` · 🇧🇸 `BSD` · 🇧🇿 `BZD` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇱 `CLP` · 🇨🇳 `CNY` · 🇨🇴 `COP` · 🇨🇷 `CRC` · 🇨🇺 `CUP` · 🇨🇿 `CZK` · 🇩🇰 `DKK` · 🇩🇴 `DOP` · 🇩🇿 `DZD` · 🇪🇬 `EGP` · 🇪🇺 `EUR` · 🇫🇯 `FJD` · 🇬🇧 `GBP` · 🇬🇹 `GTQ` · 🇬🇾 `GYD` · 🇭🇰 `HKD` · 🇭🇳 `HNL` · 🇭🇺 `HUF` · 🇮🇩 `IDR` · 🇮🇱 `ILS` · 🇮🇳 `INR` · 🇮🇶 `IQD` · 🇯🇲 `JMD` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇰🇷 `KRW` · 🇰🇼 `KWD` · 🇲🇦 `MAD` · 🇲🇾 `MYR` · 🇳🇬 `NGN` · 🇳🇮 `NIO` · 🇳🇴 `NOK` · 🇳🇿 `NZD` · 🇵🇦 `PAB` · 🇵🇪 `PEN` · 🇵🇭 `PHP` · 🇵🇱 `PLN` · 🇵🇾 `PYG` · 🇷🇴 `RON` · 🇷🇺 `RUB` · 🇸🇦 `SAR` · 🇸🇪 `SEK` · 🇸🇬 `SGD` · 🇸🇻 `SVC` · 🇹🇭 `THB` · 🇹🇷 `TRY` · 🇹🇹 `TTD` · 🇹🇼 `TWD` · 🇺🇦 `UAH` · 🇺🇸 `USD` · 🇺🇾 `UYU` · 🇻🇪 `VES` · 🇻🇳 `VND` · `XDR` · 🇿🇦 `ZAR`

## 🏛️ Source

A monthly table that Banco de México, the central bank, issues in the Diario Oficial de la Federación for tax purposes under article 20 of the Código Fiscal de la Federación, giving the month-end value of about 65 foreign currencies in US dollars. Taxpayers use it to convert amounts in other currencies to dollars, and then to pesos, for Mexican tax.

- Publisher's own page: [Monthly equivalence of foreign currencies for tax (DOF)](https://sidof.segob.gob.mx/) · [www.dof.gob.mx](https://www.dof.gob.mx/)
- Publication: every month; the exact schedule, freshness status and any current delay are on the [Diario Oficial de la Federación (tax equivalence table) rates page](https://allratestoday.com/tax-authority-rates-api/dofequiv/)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- The DOF table prints **US dollars per 1 unit of each foreign currency** (`base: "EUR", quote: "USD"`): Banco de México’s monthly equivalence table that Mexican tax rules use to convert other currencies to dollars, and from dollars to pesos at the FIX rate.
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the tax authority's series a row belongs to (`monthly` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Diario Oficial de la Federación (tax equivalence table) rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/dofequiv/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('dofequiv')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate dofequiv ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need the [Medium plan or higher](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Diario Oficial de la Federación (tax equivalence table) does not print a pair directly, the API resolves it from the tax authority's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The tax authority printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via MXN from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('EUR', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs the [Medium plan or higher](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by Diario Oficial de la Federación (tax equivalence table) |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'dofequiv-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('dofequiv-exchange-rate');

getRate('EUR', 'USD', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once a month — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The tax authority's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Medium and up | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Medium and up | Daily series since 2018 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/dofequiv.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/dofequiv/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Diario Oficial de la Federación (tax equivalence table) rates page](https://allratestoday.com/tax-authority-rates-api/dofequiv/) — live table, publication cadence, FAQ
- [All tax authority sources](https://allratestoday.com/tax-authority-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/dofequiv-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/dofequiv-exchange-rate)

## 📜 License

MIT
