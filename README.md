<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=idealwine-scraper"><img src="images/banner.png" alt="iDealwine Scraper API by Piloterr – scrape iDealwine data as JSON" width="100%"></a>
</p>

# iDealwine Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=idealwine-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr iDealwine Scraper API** lets you extract public data from iDealwine as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **iDealwine Product API** — Get a wine lot from iDealwine by URL: price, estimate, vintage, appellation, grapes, format, stock and auction end date, to value bottles.
- **iDealwine Search API** — Search wines on sale at iDealwine and get each lot with its price, vintage, appellation, format and sale type, to track the fine wine market.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [iDealwine Product API](#idealwine-product-api) | `/v2/idealwine/product` | 100 | Get a wine lot from iDealwine by URL |
| [iDealwine Search API](#idealwine-search-api) | `/v2/idealwine/search` | 100 | Search wines on sale at iDealwine and get each lot with its price, vintage, appellation, format and sale type, to track the fine wine market. |

## Table of contents

- [How it works](#how-it-works)
- [iDealwine Product API](#idealwine-product-api)
- [iDealwine Search API](#idealwine-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=idealwine-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## iDealwine Product API

Get a wine lot from iDealwine by URL: price, estimate, vintage, appellation, grapes, format, stock and auction end date, to value bottles.

`GET | POST https://api.piloterr.com/v2/idealwine/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of a lot page on www.idealwine.com, under /buy-a-wine/. |
| `return_page_source` | boolean | — | Return the fetched HTML in a result field instead of the parsed JSON. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/idealwine/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.idealwine.com/en/buy-a-wine/2739052-1-bottle-La-Sirene-de-Giscours-2023-Red",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type IdealwineProduct = {
  id?: string;
  url?: string;
  name?: string;
  color?: string;
  grape?: string;
  image?: string;
  price?: number;
  format?: string;
  images?: string[];
  region?: string;
  alcohol?: number;
  country?: string;
  vintage?: number;
  currency?: string;
  estimate?: number;
  in_stock?: boolean;
  sale_type?: string;
  appellation?: string;
  description?: string;
  auction_ends?: unknown;
  bottle_count?: number;
  price_display?: string;
  classification?: unknown;
  estimate_display?: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.idealwine.com/en/buy-a-wine/2739052-1-bottle-La-Sirene-de-Giscours-2023-Red",
});

const response = await fetch(`https://api.piloterr.com/v2/idealwine/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as IdealwineProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/idealwine/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.idealwine.com/en/buy-a-wine/2739052-1-bottle-La-Sirene-de-Giscours-2023-Red"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "2739052",
  "url": "https://www.idealwine.com/en/buy-a-wine/2739052-1-bottle-La-Sirene-de-Giscours-2023-Red",
  "name": "La Sirène de Giscours 2023",
  "color": "Red",
  "grape": "Cabernet Sauvignon, Merlot, Cabernet Franc",
  "image": "https://www.idealwine.com/media/d4/4e/6845c47079ba8acd80c98372ec8d.jpg",
  "price": 29,
  "format": "Bouteille",
  "images": [
    "https://www.idealwine.com/media/d4/4e/6845c47079ba8acd80c98372ec8d.jpg",
    "https://www.idealwine.com/media/76/87/0feb89319c258c9eba86320535d0.jpg"
  ],
  "region": "Bordeaux",
  "alcohol": 13,
  "country": "France",
  "vintage": 2023,
  "currency": "EUR",
  "estimate": null,
  "in_stock": true,
  "sale_type": "direct",
  "appellation": "Margaux",
  "description": "The Sirène de Giscours is a very elegant Margaux. The wine is made from the young vines of the property. It has a majority of Cabernet Sa…",
  "auction_ends": null,
  "bottle_count": 1,
  "price_display": "€29",
  "classification": null,
  "estimate_display": null
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Lot code at iDealwine. |
| `url` | string | URL of the lot page. |
| `name` | string | Name of the wine lot. |
| `color` | string | Colour of the wine. |
| `grape` | string | Grape varieties, separated by commas. |
| `image` | string | Main image URL. |
| `price` | integer | Price of the lot in euros. |
| `format` | string | Bottle format as named by the site. |
| `images` | string[] | Image URLs of the lot and the wine. |
| `region` | string | Wine region. |
| `alcohol` | integer | Alcohol by volume, in percent. |
| `country` | string | Country of origin. |
| `vintage` | integer | Vintage year. |
| `currency` | string | Currency of the price. |
| `estimate` | number | Average estimate in euros, or null. |
| `in_stock` | boolean | Whether the lot is in stock. |
| `sale_type` | string | auction or direct. |
| `appellation` | string | Appellation. |
| `description` | string | Text about the wine, or null. |
| `auction_ends` | null | End date of the auction, or null for a direct sale. |
| `bottle_count` | integer | Number of bottles in the lot. |
| `price_display` | string | Price with the euro sign. |
| `classification` | null | Classification, or null. |
| `estimate_display` | null | Estimate with the euro sign, or null. |

## iDealwine Search API

Search wines on sale at iDealwine and get each lot with its price, vintage, appellation, format and sale type, to track the fine wine market.

`GET | POST https://api.piloterr.com/v2/idealwine/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, or a listing URL of www.idealwine.com. |
| `page` | number | — | Results page, starting at 1. |
| `return_page_source` | boolean | — | Return the fetched HTML in a result field instead of the parsed JSON. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/idealwine/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "margaux",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type IdealwineSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    color?: string;
    image?: string;
    price?: number;
    format?: string;
    region?: string;
    country?: string;
    vintage?: number;
    currency?: string;
    producer?: string;
    sale_type?: string;
    appellation?: string;
    bottle_count?: number;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "margaux",
});

const response = await fetch(`https://api.piloterr.com/v2/idealwine/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as IdealwineSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/idealwine/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "margaux"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "2739052",
      "url": "https://www.idealwine.com/en/buy-a-wine/2739052-1-bottle-La-Sirene-de-Giscours-2023-Red",
      "name": "La Sirène de Giscours",
      "color": "Red",
      "image": "https://www.idealwine.com/media/cache/product_variant_medium_small/d4/4e/6845c47079ba8acd80c98372ec8d.jpg",
      "price": 29,
      "format": "1 bottle",
      "region": "Bordeaux",
      "country": "France",
      "vintage": 2023,
      "currency": "EUR",
      "producer": "Château Giscours",
      "sale_type": "direct",
      "appellation": "Margaux",
      "bottle_count": 1,
      "price_display": "€29"
    },
    {
      "id": "2ccada65-bc91-48c7-a6fc-3f130df77b9f",
      "url": "https://www.idealwine.com/en/buy-a-wine/2ccada65-bc91-48c7-a6fc-3f130df77b9f-1-double-magnum-Chateau-Giscours-3eme-Grand-Cru-Classe-2019-Red",
      "name": "Château Giscours 3ème Grand Cru Classé",
      "color": "Red",
      "image": "https://www.idealwine.com/media/cache/product_variant_medium_small/00-migrated-variant-photos/B2446194_1138.jpg",
      "price": 230,
      "format": "1 double-magnum",
      "region": "Bordeaux",
      "country": "France",
      "vintage": 2019,
      "currency": "EUR",
      "producer": "Château Giscours",
      "sale_type": "auction",
      "appellation": "Margaux",
      "bottle_count": 1,
      "price_display": "€230"
    }
  ],
  "pagination": {
    "next": "https://www.idealwine.com/en/buy-wine/search-margaux-page-2",
    "page": 1,
    "per_page": 80,
    "total_pages": 6,
    "total_results": 479
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Lots of the page: id, name, url, price, price_display, currency, vintage, appellation, region, country, color, producer, bottle_count, format, image and sale_ty |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].color` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].format` | string |  |
| `results[].region` | string |  |
| `results[].country` | string |  |
| `results[].vintage` | integer |  |
| `results[].currency` | string |  |
| `results[].producer` | string |  |
| `results[].sale_type` | string |  |
| `results[].appellation` | string |  |
| `results[].bottle_count` | integer |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the next page, or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — iDealwine plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=idealwine-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape iDealwine?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/idealwine/product` **100**, `/v2/idealwine/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=idealwine-scraper) for plans.

### What data does the iDealwine API return?

Each endpoint returns structured JSON: **iDealwine Product** — `id`, `url`, `name`, `color`, `grape`, `image`; **iDealwine Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].color`, `results[].image`.

### How do I paginate iDealwine results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=idealwine-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=idealwine-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=idealwine-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=idealwine-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>iDealwine is a trademark of its respective owner. This repository is not affiliated with or endorsed by iDealwine. Examples are released under the MIT license.</sub>
