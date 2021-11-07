# Main SDK Package

The [Alpaca.Markets](https://www.nuget.org/packages/Alpaca.Markets) NuGet package contains the .NET SDK that provides unified access for different API endpoints:

* Alpaca [Trading API](https://alpaca.markets/docs/api-documentation/api-v2/) - via the [Alpaca.Markets.IAlpacaTradingClient](./Alpaca-REST-API) interface (see mappings [here](./REST-API-mappings)).
* Alpaca [Market Data API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-data-api-v2/historical/) - via the [Alpaca.Markets.IAlpacaDataClient](./Alpaca-REST-API) interface (see mappings [here](./REST-API-mappings)).
* Alpaca [Crypto Market Data API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-crypto-data/historical/) - via the [Alpaca.Markets.IAlpacaCryptoDataClient](./Alpaca-REST-API) interface (see mappings [here](./REST-API-mappings)).
* Alpaca [Market Data Streaming API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-data-api-v2/real-time/) - via the [Alpaca.Markets.IAlpacaDataStreamingClient](./Alpaca-Streaming-API) interface.
* Alpaca [Crypto Market Data Streaming API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-crypto-data/real-time/) - via the [Alpaca.Markets.IAlpacaCryptoDataStreamingClient](./Alpaca-Streaming-API) interface.
* Alpaca [Trading Data Streaming API](https://alpaca.markets/docs/api-documentation/api-v2/streaming/) - via the [Alpaca.Markets.IAlpacaStreamingClient](./Alpaca-Streaming-API) interface.


# Extensions Package

The [Alpaca.Markets.Extensions](https://www.nuget.org/packages/Alpaca.Markets.Extensions) NuGet package contains the set of helper extension methods and interfaces for implementing some application- or scenario-specific tasks:

* The [System.Collections.Generic.IAsyncEnumerable<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1) and [System.IAsyncDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncdisposable) interfaces support for the [Alpaca.Markets.IAlpacaDataSubscription<TApi>](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataSubscription-1.html) class [this](./Alpaca-Streaming-API#the-iasyncenumerablet-support) page.
* The [System.Collections.Generic.IAsyncEnumerable<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1) interface support for the Alpaca Data API v2 pagination discussed on [this](./Alpaca-REST-API#pagination-support) page.
* The new [System.Net.Http.IHttpClientFactory](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataSubscription-1.html) interface and strongly-typed clients usage in modern apps discussed on [this](./Extensions-Package#ihttpclient-support) page.
* The streaming client auto-reconnection support discussed on [this](./Extensions-Package#auto-reconnection-support) page.
* The [Alpaca Proxy Agent](https://github.com/shlomikushchi/alpaca-proxy-agent) support discussed on [this](./Extensions-Package#proxy-agent-support) page.

# Additional Topics

* Two authentication options available for Alpaca API connectors discussed on [this](./Authentication-Types) page.
* How to handle [Paper](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Environments.html#Alpaca_Markets_Environments_Paper) and [Live](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Environments.html#Alpaca_Markets_Environments_Live) environments easily with the help of [extension methods](./Environments-handling) provided by SDK.
* Two main options for configuring new order placement requests: low-level and high-level described on [this](./Order-Placement) page.
* Time intervals handling for REST API requests discussed on [this](./Time-Intervals) page.
* Fractional shares trading support discussed on [this](./Order-Placement#fractional-shares) page