# Home

The [Alpaca.Markets](https://www.nuget.org/packages/Alpaca.Markets) NuGet package contains the .NET SDK that provides unified access for different API endpoints:

## Alpaca Markets API Endpoints

These endpoints available for both paper and brokerage accounts:

* Alpaca [Trading API](https://alpaca.markets/docs/api-documentation/api-v2/) - via the [IAlpacaTradingClient](./Alpaca-REST-API) interface.
* Alpaca [Market Data API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-data-api-v2/historical/) - via the [IAlpacaDataClient](./Alpaca-REST-API) interface.
* Alpaca [Trading Data Streaming API](https://alpaca.markets/docs/api-documentation/api-v2/streaming/) - via the [IAlpacaStreamingClient](./Alpaca-Streaming-API) interface.
* Alpaca [Market Data Streaming API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-data-api-v2/real-time/) - via the [IAlpacaDataStreamingClient](./Alpaca-Streaming-API) interface.

## Additional Topics

* Two authentication options available for Alpaca API connectors discussed on [this](./Authentication-Types) page.
* How to handle `Paper` and `Live` environments easily with the help of [extension methods](./Environments-handling) provided by SDK.
* Two main options for configuring new order placement requests: low-level and high-level described on [this](./Order-Placement) page.
* Time intervals handling for REST API requests discussed on [this](./Time-Intervals) page.
* Fractional shares trading support discussed on [this](./Order-Placement#fractional-shares) page.

## Extensions Package

The [Alpaca.Markets.Extensions](https://www.nuget.org/packages/Alpaca.Markets.Extensions) NuGet package contains the set of helper extension methods and interfaces for implementing some application- or scenario-specific tasks:

* The `IAsyncEnumerable<T>` and `IAsyncDisposable` interfaces support for the `IAlpacaDataSubscription<T>` class [this](./Alpaca-Streaming-API#the-iasyncenumerablet-support) page.
* The `IAsyncEnumerable<T>` interface support for the Alpaca Data API v2 pagination discussed on [this](./Alpaca-REST-API#pagination-support) page.
* The new `IHttpClient` interface and strongly-typed clients usage in modern apps discussed on [this](./Extensions-Package#ihttpclient-support) page.
* The streaming client auto-reconnection support discussed on [this](./Extensions-Package#auto-reconnection-support) page.
* The [Alpaca Proxy Agent](https://github.com/shlomikushchi/alpaca-proxy-agent) support discussed on [this](./Extensions-Package#proxy-agent-support) page.