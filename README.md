<div align="center">

<img src="assets/irrrate-cover.png" alt="SezarNetwork IRRRate — Iran Currency Exchange Rate JSON API" width="245" />

# Sezar IRRRate

### Iran Currency Exchange Rate JSON API

**One API. Iranian-market exchange rates. Endless possibilities for developers.**

A proprietary financial data service by **SezarNetwork**, developed by **AaronSezar**.

![Service](https://img.shields.io/badge/Service-IRRRate-111827?style=flat-square)
![Market](https://img.shields.io/badge/Market-Iran-15803d?style=flat-square)
![Interface](https://img.shields.io/badge/Interface-HTTPS%20%2F%20JSON-2563eb?style=flat-square)
![Developer Access](https://img.shields.io/badge/Developer%20Access-Free-0d9488?style=flat-square)
![Published](https://img.shields.io/badge/Published-July%202022-64748b?style=flat-square)
![Source](https://img.shields.io/badge/Source-Proprietary-52525b?style=flat-square)

[Official Website](https://sezar.network) · [API Documentation](https://sezar.network/api_docs/3) · [Live Currency Converter](https://sezar.network/change) · [Support](https://t.me/SezarSupport)

</div>

---

## Overview

**Sezar IRRRate** is an Iranian-market currency exchange-rate API that helps developers and businesses integrate up-to-date fiat currency data into their own applications through a simple HTTP interface.

Originally documented by SezarNetwork on **July 28, 2022**, IRRRate provides a centralized way to retrieve the latest available currency rates and their recorded changes over the previous 24 hours. Applications can retrieve the full collection of available rates or request an individual currency with a single query.

From financial dashboards and currency calculators to Telegram bots, e-commerce platforms and custom software, IRRRate gives developers a straightforward foundation for building currency-aware applications without maintaining their own exchange-rate collection infrastructure.

## Experience IRRRate in action

<div align="center">

### Sezar Live Currency Converter

See what can be built with IRRRate. The official Sezar currency converter demonstrates the API in a real web application, translating exchange-rate data into a simple, interactive experience.

<a href="https://sezar.network/change"><img src="assets/currency-converter.png" alt="Sezar live currency converter powered by the IRRRate API, showing a sample USD to IRR conversion" width="700" /></a>

<a href="https://sezar.network/change"><img src="https://img.shields.io/badge/TRY%20THE%20LIVE%20CURRENCY%20CONVERTER-0d9488?style=for-the-badge" alt="Try the live currency converter" /></a>

[Open the exchange-rate tool →](https://sezar.network/change)

*Screenshot of the official converter. The displayed exchange rate is an archived example, not a current quotation.*

</div>

The tool allows users to select two currencies, enter an amount, view the calculated conversion and swap the source and destination currencies. It is a practical demonstration of how IRRRate can power an accessible financial utility.

## Key features

| Capability | Description |
| --- | --- |
| Iranian-market currency data | Access the latest available fiat currency rates from a single service. |
| Full currency collection | Retrieve all available currency records with one request. |
| Individual currency lookup | Retrieve a specific rate using its supported currency symbol. |
| 24-hour change | Access the recorded change relative to the previous day. |
| Simple JSON interface | Integrate with web, mobile, desktop and server-side applications. |
| Authorized access | Merchant-token authentication with optional IP restrictions. |
| Live demonstration | Explore a working currency converter powered by IRRRate. |
| Developer-friendly policy | Free access for programming purposes, subject to authorization. |

## Supporting the developer community

> Great ideas deserve access to great technology.

At SezarNetwork, we believe developers should have the opportunity to experiment, build and innovate without unnecessary barriers. As part of our commitment to supporting programmers, **IRRRate is available free of charge for programming purposes.**

Although IRRRate is a premium service and is not universally free, developers can request free access to integrate the API into their software projects. Every integration requires an authorized SezarAPI merchant token.

| Access category | Policy |
| --- | --- |
| Programming, software development and experimentation | Free for programming purposes; authorization required. |
| General-purpose API access | Premium service; applicable subscription terms apply. |
| Commercial production or data redistribution | Contact SezarSupport to confirm eligibility and terms. |

**Build with Sezar. Create without unnecessary limitations.**

## Getting access

1. Visit the [SezarNetwork website](https://sezar.network) or contact [@SezarSupport on Telegram](https://t.me/SezarSupport).
2. Request **IRRRate API access** and explain your intended use. Developers may request free programming access.
3. Obtain your authorized merchant token and confirm any applicable IP or access restrictions.
4. Start building your integration using the API reference below.

## API reference

**Base endpoint**

```text
https://api.sezar.network/IRRRate
```

**HTTP method:** `GET`

| Query parameter | Required | Description |
| --- | --- | --- |
| `merchent` | Yes | Your authorized SezarAPI merchant token. The spelling is intentional and must be preserved. |
| `cmd` | No | A supported currency symbol, such as `USD`. Omit it to retrieve the full available currency collection. |

### 1. Retrieve all available rates

**Request URL**

```text
https://api.sezar.network/IRRRate?merchent=USER_TOKEN
```

**cURL**

```bash
curl --get 'https://api.sezar.network/IRRRate' \
  --data-urlencode 'merchent=USER_TOKEN'
```

**Example response**

```json
[
    {
        "symbol": "GBP",
        "value": "38870",
        "change": "0"
    },
    {
        "symbol": "EUR",
        "value": "32440",
        "change": "0"
    },
    {
        "symbol": "USD",
        "value": "31920",
        "change": "0"
    }
]
```

These sample records are reproduced from the original Sezar API documentation dated July 28, 2022. They demonstrate the response format only; they are not current exchange rates or a complete list of supported currencies.

### 2. Retrieve an individual currency

**Request URL**

```text
https://api.sezar.network/IRRRate?merchent=USER_TOKEN&cmd=USD
```

**cURL**

```bash
curl --get 'https://api.sezar.network/IRRRate' \
  --data-urlencode 'merchent=USER_TOKEN' \
  --data-urlencode 'cmd=USD'
```

**Example response**

```json
{
    "symbol": "USD",
    "value": "31920",
    "change": "0"
}
```

A successful individual lookup returns a JSON object. A successful full-collection request returns a JSON array. The sample above uses the same archived USD record for consistency.

### Response fields

| Field | Description | Example |
| --- | --- | --- |
| `symbol` | Currency identifier. | `USD` |
| `value` | Latest available recorded exchange rate. | `"31920"` |
| `change` | Recorded change over the previous 24 hours. | `"0"` |

Numeric data may be returned as strings, as shown in the documentation. Confirm the raw rate denomination (Iranian rial or toman), the interpretation of `change`, and available symbols with SezarSupport before implementing financial calculations. The official converter displays IRR amounts, but this does not independently establish the raw API's denomination.

Successful responses contain JSON, although the endpoint currently returns a `text/plain` content type. Parse the body explicitly rather than assuming the HTTP content type is JSON.

### Errors and unsuccessful requests

| Response | Meaning |
| --- | --- |
| `err: Merchent is not valid` | The merchant token is invalid. |
| `err: Merchent have no permission to this API` | The token is not authorized for IRRRate. |
| `err: IP is not allowed to use this api` | The request originates from an unauthorized IP address. Additional IP information may follow. |
| `err: No data found` | The requested currency was not found. |

Clients should inspect the response body, handle plain-text errors and validate the expected JSON structure. Do not rely solely on an HTTP success status.

## How it works

```mermaid
flowchart LR
    A[Developer application] -->|HTTPS GET| B[Sezar IRRRate]
    B --> C{Authorized request?}
    C -->|Yes| D[Currency data]
    C -->|No| E[Error response]
    D -->|JSON| A
    E --> A
    A --> F[Converter, bot or dashboard]
```

IRRRate is language-independent. Any application that can make HTTPS requests and decode JSON can consume the API without a dedicated SDK.

## What can you build?

- Currency converters and exchange-rate calculators
- Financial dashboards and currency-monitoring tools
- Telegram bots and currency notification services
- E-commerce platforms with exchange-rate displays
- Business applications and reporting tools
- Educational projects and financial-data research
- Mobile, desktop and web applications

The [official Sezar currency converter](https://sezar.network/change) is one example of what developers can create with the service.

## Integration notes and security

- Keep your merchant token on a trusted backend. Never expose it in client-side JavaScript, mobile application bundles or public repositories.
- Use HTTPS and prevent credential-bearing URLs from being stored in logs, analytics or error reports.
- Handle unavailable records, authentication errors and network failures gracefully.
- Confirm applicable request limits and refresh intervals with SezarSupport before implementing automatic polling.
- Verify rate units, freshness and suitability before using the data for financial transactions or decisions.

This reference covers the current IRRRate endpoint's three returned fields: `symbol`, `value` and `change`. It does not document timestamp, historical-series or OHLC endpoints. For any additional market-data services mentioned in the original website documentation, contact SezarSupport for the relevant interface and access terms.

## Official resources

| Resource | Link |
| --- | --- |
| SezarNetwork | [sezar.network](https://sezar.network) |
| Original IRRRate documentation | [sezar.network/api_docs/3](https://sezar.network/api_docs/3) |
| Live exchange-rate tool | [sezar.network/change](https://sezar.network/change) |
| Technical support and access requests | [@SezarSupport](https://t.me/SezarSupport) |
| Developer | [AaronSezar on GitHub](https://github.com/AaronSezar) |
| Organization | [SezarNetwork on GitHub](https://github.com/SezarNetwork) |

## Repository scope

This public repository contains product information, usage documentation and official demonstration images only. IRRRate is a proprietary hosted service, not an open-source distribution. Its server-side implementation, internal infrastructure and operational configuration remain private.

Public documentation does not grant unrestricted access, an open-source license or permission to redistribute the service or its data. API usage is subject to Sezar's applicable access terms.

---

<div align="center">

**Developed by [AaronSezar](https://github.com/AaronSezar) · Powered by [SezarNetwork](https://github.com/SezarNetwork)**

*Supporting developers. Enabling innovation.*

Copyright © 2026 SezarNetwork / AaronSezar. All rights reserved.

</div>
