# Polygon REST API .NET Client
All REST endpoints described [here](https://polygon.io/docs) also available as asynchronous methods of `Alpaca.Markets.PolygonDataClient` class. All these methods return read-only interfaces for related JSON objects.

## Client Instance Creation
For creating an instance of `Alpaca.Markets.PolygonDataClient` object you have to specify API ID, secret key and API endpoint URL using `Alpaca.Markets.PolygonDataClientConfiguration` object properties:
```cs
var client = new Alpaca.Markets.PolygonDataClient(
    new Alpaca.Markets.PolygonDataClientConfiguration
    {
        KeyId = KEY_ID,
        ApiEndpoint = new Uri(API_URL)
    });
```

For simplifying your code you can use `Environments` class provided by SDK. You can read more about this class and related interfaces and extension methods on [this](https://github.com/alpacahq/alpaca-trade-api-csharp/wiki/Environments-handling). Wiki page.
