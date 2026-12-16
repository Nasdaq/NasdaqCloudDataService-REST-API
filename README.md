# Nasdaq Data Link - REST API for real-time or delayed data

Nasdaq Data Link provides a modern and efficient method of delivery for realtime exchange data and other financial information. Data is made available through a suite of APIs, allowing for effortless integration of data from disparate sources, and a dramatic reduction in time to market for customer-designed applications. The API is highly scalable, and robust enough to support the delivery of real-time exchange data. Read our latest case study: <a href="https://www.nasdaq.com/docs/2022/10/09/2107-Q22_NDL_Unhedged-Case-Study.pdf">Nasdaq Data Link Provides Real-Time Data with Efficiency and Scale to Fintech Newcomer Unhedged</a> 

## Table of Contents

- [Products Currently Available](#products-currently-available)
- [Getting Started](#getting-started)
- [Authentication](#authentication)
- [API Resources](#api-resources)
- [Versioning](#versioning)
- [HTTP Response Codes](#http-response-codes)
- [Tutorial](#tutorial)
- [License](#license)

## Products Currently Available

### Equities

#### The Nasdaq Stock Market

- [Nasdaq Basic](https://assets.ctfassets.net/mx0rke14e5yt/1BMqS6qxiLo3nrdRWvoPYR/85ee6d7502d8929d31b0acfaff5d92f2/NasdaqBBO_Cloud-2025.pdf)
- [Nasdaq Basic Plus](https://assets.ctfassets.net/mx0rke14e5yt/2XI7fPoJYVVbyWZXq6ojqG/3cdeee43c3636a042b2b8d1c21ed1696/NasdaqBBOPlus1.0_Cloud.pdf)
- [Nasdaq Last Sale Plus 4.0](https://assets.ctfassets.net/mx0rke14e5yt/3QdPbjB96Z0Atz61FlQ4b4/63d4dd264bfc3c8a7653adef1b83e4c2/2-13_NewLastSale_Cloud-2025-1.pdf)
- [Nasdaq Last Sale Plus 5.0](https://assets.ctfassets.net/mx0rke14e5yt/7tv6OZ5CWIcdlv3AReR5Xy/e51b1cc037b919106776220e9fefd1ec/NLSPlus5.0_Cloud-2026.pdf)

#### Nasdaq Texas

- [Texas BBO](https://assets.ctfassets.net/mx0rke14e5yt/1BMqS6qxiLo3nrdRWvoPYR/85ee6d7502d8929d31b0acfaff5d92f2/NasdaqBBO_Cloud-2025.pdf)
- [Texas Last Sale](https://assets.ctfassets.net/mx0rke14e5yt/3QdPbjB96Z0Atz61FlQ4b4/63d4dd264bfc3c8a7653adef1b83e4c2/2-13_NewLastSale_Cloud-2025-1.pdf)

#### Nasdaq PSX

- [PSX BBO](https://assets.ctfassets.net/mx0rke14e5yt/1BMqS6qxiLo3nrdRWvoPYR/85ee6d7502d8929d31b0acfaff5d92f2/NasdaqBBO_Cloud-2025.pdf)
- [PSX Last Sale](https://assets.ctfassets.net/mx0rke14e5yt/3QdPbjB96Z0Atz61FlQ4b4/63d4dd264bfc3c8a7653adef1b83e4c2/2-13_NewLastSale_Cloud-2025-1.pdf)

#### All U.S. Equity Markets
- [Nasdaq Consolidated Quotes and Trades](https://assets.ctfassets.net/mx0rke14e5yt/19Ud7WoFVS17VcIk4efxNd/aa7a3bd8888cce5e85850da88cc4a352/2-13CQT-cloud.pdf)

### Indexes & Exchange Traded Products (ETPs)

- [Global Index Data Service](https://assets.ctfassets.net/mx0rke14e5yt/55C2eR3NrBLC7nMmpJwEJB/34f70ee1648d721a40da33c0d3f50501/GIDS_Cloud.pdf)

### Options

- [Nasdaq Smart Options](https://assets.ctfassets.net/mx0rke14e5yt/3gppm9eBrAWblpOZlJaRYT/42fbf4e0e3b81a2b44de3be55e29b897/GTH_-_NCDS_Smart_Options_Specifications.pdf)
- [Nasdaq Options Greeks and Implied Volatility](http://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/GreeksandVols_Specification.pdf)
- [Nasdaq Options Greeks and Implied Volatility Powered by Nasdaq Basic](https://assets.ctfassets.net/mx0rke14e5yt/5TJxpG0Cjk1tNUIRP4rZ86/5d77161ead15d746872d2ff17ba6ac06/Greeks_and_Vols_Powered_by_Basic_Streaming_Specs.pdf)

### News

- [Financial News - MT Newswires](https://nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/MTNewswires-cloud.pdf)

## Getting Started

The client success team will provide you with the API URL (`<base_url>`), username (`client_id`), and password (`client_secret`). Substitute for these placeholders with actual values in your code.

## Authentication

Access to the API is granted by providing your client_id and client_secret using OAuth 2.0 authentication. 

## API Resources

### General

- [`POST` Authenticate](restapi/authenticate.md)

### Equities

- [`GET` Last Sale](restapi/lastsale.md)
- [`GET` Last Sale Plus](restapi/lastsale-plus.md)
- [`GET` Last Trade](restapi/lasttrade.md)
- [`GET` Last Trade Plus](restapi/lasttrade-plus.md)
- [`GET` Last Quote](restapi/lastquote.md)
- [`GET` Last Quote Plus](restapi/lastquote-plus.md)
- [`GET` Snapshot](restapi/snapshot.md)
- [`GET` Snapshot Plus](restapi/snapshot-plus.md)
- [`GET` Trends](restapi/trends.md)
- [`GET` Trends Plus](restapi/trends-plus.md)
- [`GET` Bars (Texas and PSX)](restapi/bars.md)
- [`GET` Bars (Nasdaq, CQT, and OTCBB)](restapi/bars-all.md)
- [`GET` Bars Plus (Nasdaq)](restapi/bars-plus.md)

### Indexes

- [`GET` Value](restapi/indexvalue.md)
- [`GET` Snapshot](restapi/indexsnapshot.md)

### Exchange Traded Products (ETPs)

- [`GET` Value](restapi/etpvalue.md)
- [`GET` Snapshot](restapi/etpsnapshot.md)

### Options

- [`GET` Chain](restapi/chain.md)
- [`GET` Prices](restapi/prices.md)
- [`GET` Nasdaq Options Greeks and Implied Volatility](restapi/greeksandvols.md)
- [`GET` Nasdaq Options Greeks and Implied Volatility Powered by Nasdaq Basic](restapi/greeksandvolsbasic.md)

### News

- [`GET` News](restapi/news.md)

### Reference

- [`GET` All Symbols](restapi/symbols.md)
- [`GET` Symbol Details](restapi/symbol.md)
- [`GET` All Indexes](restapi/indexes.md)
- [`GET` Index Details](restapi/index.md)
- [`GET` Index Participants](restapi/indexparticipants.md)
- [`GET` All ETPs](restapi/etps.md)
- [`GET` ETP Details](restapi/etp.md)
- [`GET` Option Contracts](restapi/contracts.md)

## Versioning

The first part of the URI path specifies the API version, in the format v{version_number}. For example, version 1 of the API (most current) is accessible via: For example, version 1 of the API (most current) is accessible via:  `https://<base_url>/v1/`

## HTTP Response Codes

`200` `OK` The request was successful.

`400` `Bad Request` Your request is invalid.

`401` `Unauthorized` Your not entitled for requested data.

`404` `Not Found` The specified API endpoint could not be found.

`500` `Internal Server Error` We had a problem with our server. Try again later.

`503` `Service Unavailable` We're temporarily offline for maintenance. Try again later.

## Tutorial

We provide a [Postman](https://www.getpostman.com/) collection with a set of requests for the API. You will need an Nasdaq Cloud Data Service account with API access to run this tutorial. The Postman collection and environment files are available [here](restapi/postman).

## License

Code and documentation released under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)
