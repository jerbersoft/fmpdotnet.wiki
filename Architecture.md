# Architecture

How the pieces fit, and which arrangements are load-bearing rather than incidental.

## The shape

```
FmpClient
  ├── Company · Statements · Quote · Chart · Directory
  ├── Search · Calendar · Analyst · Economics            → FmpTransport      (client "fmp")
  └── Bulk                                               → FmpBulkTransport  (client "fmp-bulk")

FmpTransport                       FmpBulkTransport : FmpTransport
  GetListAsync<T>()                  (same surface, bound to the bulk HttpClient)
  GetObjectAsync<T>()
  GetBytesAsync()
  StreamCsvAsync<T>()
```

Endpoint classes are thin. They build an `FmpRequest`, choose a transport method, and map the result. Everything
that could go wrong on the wire is the transport's problem, which is why there is exactly one place that classifies
an FMP error.

`FmpBulkTransport` is a **subclass bound to a different `HttpClient`**, not a reimplementation. It inherits the
whole surface; what differs is the handler stack behind its client.

## Two clients, two handler stacks

`AddFmp` registers two typed clients. The order handlers are added in is the order they run, outermost first.

```
"fmp"        →  FmpRateLimitHandler  →  FmpTimeoutHandler  →  network

"fmp-bulk"   →  FmpDeveloperBulkCacheHandler
                 →  FmpBulkRateLimitHandler  →  FmpBulkTimeoutHandler  →  network
```

Three placements matter.

**The timeout sits inside the rate limiter.** Time spent waiting on the token bucket does not consume
`RequestTimeout`. That separation is load-bearing: a 429 can hold the bucket for up to `MaxRetryAfter`, and a
timeout that counted throttle waits would convert the SDK's own back-pressure into a wave of abandoned requests at
exactly the moment the upstream is already refusing traffic.

**The developer cache is outermost.** A replay must not consume a bulk token or start a timeout, so a cache hit
never reaches the rate limiter at all.

**`HttpClient.Timeout` is infinite.** The handler owns the deadline, and raises `TimeoutException` rather than the
`TaskCanceledException` callers routinely misread as a shutdown signal.

## The reservoirs

`FmpBuckets` is a **single singleton holding both** `TokenBucket`s — `Standard` and `Bulk` — rather than two
separately registered singletons. One object makes "exactly one reservoir per traffic class" a structural
invariant instead of a registration convention.

It is registered with `TryAddSingleton`, so calling `AddFmp` more than once cannot produce a second pair.

The buckets are **process-wide**. Every client, transport and concurrent caller draws from the same reservoir,
which is the only thing that makes a per-minute cap mean anything. The corollary is that **two processes sharing
one API key emit at twice the measured-safe rate** — the SDK cannot pace what it cannot see.

`TokenBucket` takes its time from `IClock`, so `NodaTime.Testing.FakeClock` drives throttle behaviour in tests
without a real clock.

## Error classification lives in one place

The transport is the only thing that decides what an FMP failure *is*, because the decision needs the status, the
body and the content type together — and on this API those three disagree with each other routinely.

| What arrives | What it means | Raised as |
|---|---|---|
| 200 + `{"Error Message": …}` on a CSV endpoint | bulk throttling | `FmpApiException`, `StatusCode` **null** |
| 400 + plain text under `content-type: application/json` | bad parameter | `FmpApiException` carrying the text |
| 404 + body `[]` | the path does not exist | `FmpApiException` reporting the **status**, ignoring the array body |
| 402 / 403 | entitlement / credential | `FmpPlanRestrictedException` |
| 429 | rate limited | `FmpRateLimitedException`, after draining and holding the bucket |

The 404-with-`[]` case is the reason the body is not trusted as an explanation: `[]` is what this API returns when
a request **works**. An earlier version read the body first and reported `FmpApiException: []`, naming neither the
status nor the path.

Details and the measurements behind each row are in **[[Error Handling]]**.

## The API key never appears in a string

`FmpRequest` builds the URL and appends the key itself, so no caller constructs one by hand. `UriRedaction`
removes it from any rendering, and `FmpRequest.ToString()` uses that — which is what exception messages and the
developer cache's keys are built from.

That is why cache entries survive a key rotation, and why an `FmpApiException` message can be logged without
scrubbing.

## Serialization: two pipelines, no reflection

### JSON

`FmpJsonContext` is a source-generated `JsonSerializerContext`. Nothing reflects over a model, which is what lets
the library declare `IsAotCompatible` — turning `IL2026` and `IL3050` into build **errors**, so reflection-based
serialization cannot creep back in without failing CI.

`NodaConverters` handles the time surface, including the fact that FMP sends two different zones under one
identical `"yyyy-MM-dd HH:mm:ss"` shape. `AllowReadingFromString` is on, because FMP sends some numerics quoted
(`"fiscalYear":"2026"`) and the first quoted number would otherwise abort the whole response rather than one field.

### CSV

`CsvStreamReader` maps a row at a time from the response stream. `CsvRow` gives a mapper typed accessors by column
name, so a `FromCsv` mapper reads like the JSON models do.

Nothing buffers. `etf-holder-bulk`'s single 298 MB part streams 2,571,137 rows at **0.2 MB of peak live memory**.

**`PrefixedStream` is what makes error detection possible without buying the buffering.** The transport must read
the first bytes of a bulk response to find out whether it is CSV or a JSON error object — but having read them, a
plain stream cannot un-read them. `PrefixedStream` replays that consumed prefix and then continues with the rest,
so the CSV reader sees a complete stream and the 69 MB payload is still never held in memory.

## Two enums where one would have been ambiguous

`FiscalPeriod` has six members (`Annual`, `Quarter`, `Q1`–`Q4`). `BulkFiscalPeriod` has five — no `Quarter` —
because the bulk endpoints genuinely do not accept the rolling quarterly value.

Two types make the invalid combination unrepresentable. One type plus a runtime check would push the failure to a
call that returns HTTP 200 with no rows.

The same reasoning produces `ChartInterval`: six intraday paths behind one method, with the path segment derived
from an enum member so it cannot be misspelled.

## Options bound by name

`ConfigurationBinder.Bind` is neither trim- nor AOT-safe, so the `Fmp` section is read property by property. Eight
explicit reads cost less than a source generator or an SDK that breaks on a consumer's trimmed publish.

Validation runs at startup with `ValidateOnStart`, so a bad `BaseUrl` or a zero cap fails while you are looking at
the console rather than on a request hours later. The API key is deliberately excluded — an SDK cannot know
whether its caller intends to make a request.

The `Duration` parse tries the bare-seconds form **before** the clock form, because `TimeSpan.TryParse("45")`
yields forty-five *days*. See **[[Configuration]]**.

## How the coverage table stays true

`EndpointCoverageTests` drives every public endpoint method against a stub and records the path it **actually
requests**, then regenerates the table between the markers in the README. Adding, renaming or deleting a method
without regenerating fails the build.

This is why the coverage page can be trusted in a way a hand-maintained one cannot: it is derived from behaviour,
not from intent. See **[[Development]]**.

## What the tests cannot see, and what covers it

The unit suite runs entirely on stubs, and **a stub keeps saying what it always said**. It cannot notice FMP
renaming a field — and a rename does not even fail, because almost every property is nullable and not `required`,
so the rows keep arriving looking correct.

That blind spot is covered by a second suite that calls the real API weekly and records **which fields carried a
value**, not merely that a call succeeded. See **[[Live Smoke Suite]]**.

## Reference

* [Two pipelines, kept apart](https://github.com/jerbersoft/fmpdotnet/blob/master/README.md#two-pipelines-kept-apart)
* [Dates and times are NodaTime](https://github.com/jerbersoft/fmpdotnet/blob/master/README.md#dates-and-times-are-nodatime)
