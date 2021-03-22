# Home

The [Alpaca.Markets](https://www.nuget.org/packages/Alpaca.Markets) NuGet package contains the .NET SDK that provides unified access for different API endpoints:

## Alpaca Markets API Endpoints

These endpoints available for both paper and brokerage accounts:

* Alpaca [Trading API](https://alpaca.markets/docs/api-documentation/api-v2/) - via the [AlpacaTradingClient](./Alpaca-REST-API) class.
* Alpaca [Market Data API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/) - via the [AlpacaDataClient](./Alpaca-REST-API) class.
* Alpaca [Trading Data Streaming API](https://alpaca.markets/docs/api-documentation/api-v2/streaming/) - via the [AlpacaStreamingClient](./Alpaca-Streaming-API) class.
* Alpaca [Market Data Streaming API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/streaming/) - via the [AlpacaDataStreamingClient](./Alpaca-Streaming-API) class.

## Additional Topics

* Two authentication options available for Alpaca API connectors discussed on [this](./Authentication-Types) page.
* How to handle `Paper` and `Live` environments easily with the help of [extension methods](./Environments-handling) provided by SDK.
* Two main options for configuring new order placement requests: low-level and high-level described on [this](./Order-Placement) page.
* Time intervals handling for REST API requests discussed on [this](./Time-Intervals) page.

## Extensions Package

* The new `IHttpClient` interface and strongly-typed clients usage in the ASP.NET Core and Blazor apps discussed on [this](https://github.com/alpacahq/alpaca-trade-api-csharp/wiki/Extensions-Package#ihttpclient-support) page.
* The streaming client auto-reconnection support discussed on [this](https://github.com/alpacahq/alpaca-trade-api-csharp/wiki/Extensions-Package#auto-reconnection-support) page.
* The [Alpaca Proxy Agent](https://github.com/shlomikushchi/alpaca-proxy-agent) support discussed on [this](https://github.com/alpacahq/alpaca-trade-api-csharp/wiki/Extensions-Package#proxy-agent-support) page.