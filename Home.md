# Home

The [Alpaca.Markets](https://www.nuget.org/packages/Alpaca.Markets) NuGet package contains the .NET SDK that provides unified access for different API endpoints:

## Alpaca Markets API endpoints

These endpoints available for both paper and brokerage accounts:

* Alpaca [Trading API](https://alpaca.markets/docs/api-documentation/api-v2/) - via the [AlpacaTradingClient](/Alpaca-REST-API) class.
* Alpaca [Market Data API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/) - via the [AlpacaDataClient](/Alpaca-REST-API) class.
* Alpaca [Trading Data Streaming API](https://alpaca.markets/docs/api-documentation/api-v2/streaming/) - via the [AlpacaStreamingClient](/Alpaca-Streaming-API) class.
* Alpaca [Market Data Streaming API](https://alpaca.markets/docs/api-documentation/api-v2/market-data/streaming/) - via the [AlpacaDataStreamingClient](/Alpaca-Streaming-API) class.

# Polygon.io API endpoints

These endpoints available only for users with brokerage accounts:

* Polygon [Market Data API](https://polygon.io/docs) - via the [PolygonDataClient](https://github.com/alpacahq/alpaca-trade-api-csharp/wiki/Polygon-REST-API) class.
* Polygon [Market Data Streaming API](https://polygon.io/sockets) - via the [PolygonStreamingClient](https://github.com/alpacahq/alpaca-trade-api-csharp/wiki/Polygon-Streaming-API) class.

# Additional topics

* You can read how to handle `Paper` and `Live` environments easily with the help of [extension methods](/Environments-handling) provided by SDK.