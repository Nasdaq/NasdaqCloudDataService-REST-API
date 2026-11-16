## Last Quote Plus

The latest last eligible quote, according to condition rules, for one or more symbols.

##### Endpoint

`GET` `https://<base_url>/v1/<source>/<offset>/equities/plus/lastquote/<symbols>`

#### URI Parameters

`<source>` - Data source; acceptable values: `Nasdaq`

`<offset>` - Real-time or 15 minute delayed data; acceptable values: `realtime`, `delayed`

`<symbols>` - Security identifier(s): if more than one, use comma separated list

#### Headers

`"Authorization: Bearer <token>"`

#### Request Body

none

#### Response Body

```
[
  {
    "symbol": "string",
    "timestamp": "string",
    "bidPrice": number,
    "bidSize": number,
    "bidVenue": "string",
    "askPrice": number,
    "askSize": number,
    "askVenue": "string"
  }
]
```

| Field | Name | Type | Description |
|-------|------|------|-------------|
| Date + Timestamp | timestamp  | string  | Last update on this quote (one side or two sided quotes), format: YYYY-MM-DDThh:mm:ss.s |
| Symbol| symbol     | string  ||
| Bid Price| bidPrice   | number  |The highest price a buyer will pay to buy a specified number of shares of a stock at any given time|
| Bid Size| bidSize    | number |This represents the number of round lot orders at the given bid price|
| Ask Price| askPrice   | number  |The lowest price at which a seller will sell the stock|
| Ask Size| askSize    | number |This represents the number of round lot orders at the given ask price|
| Bid Exchange| bidExchange   | number  | Exchange where quote took place (see table below)|
| Ask Exchange| askExchange   | string  | Exchange where quote took place (see table below)|

##### Exchanges

| Source | Code | Value |
|-------|-------|------|
|`Nasdaq`|1 |Nasdaq Exchange |
|`Nasdaq`|2 |Nasdaq Texas Exchange |
|`Nasdaq`|3 |Nasdaq & Nasdaq Texas Exchanges |
|`Nasdaq`|4 |Nasdaq PSX Exchange |
|`Nasdaq`|5 |Nasdaq & Nasdaq PSX Exchanges |
|`Nasdaq`|6 |Nasdaq Texas & Nasdaq PSX Exchanges |
|`Nasdaq`|7 |Nasdaq, Nasdaq Texas, & Nasdaq PSX Exchanges |

---


### Example

#### Request

```
curl --location --request GET 'https://example.com/v1/nasdaq/realtime/equities/plus/lastquote/ZVZZT' \
--header "Authorization: Bearer example_token"
```

#### Response

```
[
  {
    "symbol": "ZVZZT",
    "timestamp": "2026-11-16T12:03:00.475",
    "bidPrice": 16.28,
    "bidSize": 11,
    "askPrice": 17.14,
    "askSize": 100,
    "bidExchange": 1,
    "askExchange": 1
  }
]
```
