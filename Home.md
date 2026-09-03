# FmpDotNet

A .NET 10 SDK for the [Financial Modeling Prep](https://site.financialmodelingprep.com/developer/docs) `stable` API.

```csharp
services.AddFmp(configuration);                       // binds the "Fmp" section

var fmp     = provider.GetRequiredService<FmpClient>();
var profile = await fmp.Company.GetProfileAsync("AAPL");
var income  = await fmp.Statements.GetIncomeStatementAsync("AAPL", FiscalPeriod.Annual, limit: 5);
```

That is the whole shape of it. Twenty-five endpoint groups hang off `FmpClient`; every one of them speaks
NodaTime, throws on every failure, and paces itself against a throttle shared by every registration on the same
API key.

## What this wiki is, and is not

The **[README](https://github.com/jerbersoft/fmpdotnet/blob/master/README.md)** is the reference. It carries the
generated endpoint table, the measured record of how the upstream API actually behaves, and the reasoning behind
the design. It is long because the measurements are the valuable part, and it is kept honest by tests.

This wiki carries what a reference document is bad at: **sequenced guides, failure-first troubleshooting, and
process**. It links into the README rather than restating it, so there is never a second copy of a measured number
to drift out of date.

## Start here

| If you want to… | Go to |
|---|---|
| Install the packages and make a first call | **[[Getting Started]]** |
| Know what every option does, and what it defaults to | **[[Configuration]]** |
| Find out whether the endpoint you need is modelled | **[[Endpoint Coverage]]** |
| Copy a working solution to a real task | **[[Recipes]]** |
| Handle failures — 402, 403, 429, timeouts | **[[Error Handling]]** |
| Download whole-universe data without getting your key restricted | **[[Rate Limits and Bulk Data]]** |
| Work out why something is behaving oddly | **[[Troubleshooting]]** |
| Understand why it is built the way it is | **[[FAQ]]** · **[[Architecture]]** |
| Contribute a change | **[[Contributing]]** · **[[Development]]** |
| Run or re-record the live API sweep | **[[Live Smoke Suite]]** |
| See what changed, or cut a release | **[[Changelog]]** · **[[Releases and Versioning]]** |

## The three things worth knowing up front

**Everything throws.** There is no `Try`-prefixed method and no method that signals a failure by returning. A
`null` return always means an answer FMP genuinely gave — "no such symbol", "an ETF has no scores" — never a
refusal. See **[[Error Handling]]**.

**Bulk is a different animal.** The `*-bulk` endpoints are CSV rather than JSON, stream rather than list, run on
their own far tighter throttle, and can return errors under HTTP 200. They have their own transport, their own
timeout and their own reservoir. See **[[Rate Limits and Bulk Data]]**.

**Time is NodaTime, all the way through.** No `DateTime`, `DateOnly`, `DateTimeOffset` or `TimeSpan` appears in
any public signature. FMP sends two different timezone conventions under one identical wire format, which is
exactly the class of bug NodaTime exists to make unrepresentable. See
[Dates and times](https://github.com/jerbersoft/fmpdotnet/blob/master/README.md#dates-and-times-are-nodatime).

## Status

Coverage is tracked by a table **generated from the code** — see
[endpoint coverage](https://github.com/jerbersoft/fmpdotnet/blob/master/README.md#endpoint-coverage) for the
current count and the per-group breakdown. Adding an endpoint without a table entry fails the build, so that page
cannot quietly go stale.

No stable release has been cut yet. Every push to `master` publishes a prerelease to this repository's GitHub
Packages feed. See **[[Releases and Versioning]]**.
