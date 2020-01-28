# Alpaca REST API .NET Clients
All REST endpoints described [here](https://docs.alpaca.markets/api-documentation/api-v2/) also available as asynchronous methods of `Alpaca.Markets.AlpacaTradingClient` and `Alpaca.Markets.AlpacaDataClient` classes. All these methods return read-only interfaces for related JSON objects.

## Client Instance Creation
For creating an instance of `Alpaca.Markets.AlpacaTradingClient` object you have to specify API ID, secret key and API endpoint URL using `Alpaca.Markets.AlpacaTradingClientConfiguration` object properties:
```cs
var client = new Alpaca.Markets.AlpacaTradingClient(
    new Alpaca.Markets.AlpacaTradingClientConfiguration
    {
        KeyId = KEY_ID,
        SecurityId = new SecretKey(SECRET_KEY),
        ApiEndpoint = new Uri(API_URL)
    });
```

For creating an instance of `Alpaca.Markets.AlpacaDataClient` object you have to specify API ID, secret key and API endpoint URL using `Alpaca.Markets.AlpacaDataClientConfiguration` object properties:
```cs
var client = new Alpaca.Markets.AlpacaDataClient(
    new Alpaca.Markets.AlpacaDataClientConfiguration
    {
        KeyId = KEY_ID,
        ApiEndpoint = new Uri(API_URL)
    });
```

For simplifying your code you can use `Environments` class provided by SDK. You can read more about this class and related interfaces and extension methods on [this](https://github.com/alpacahq/alpaca-trade-api-csharp/wiki/Environments-handling). Wiki page.