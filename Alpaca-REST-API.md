# Alpaca REST API .NET Client
All REST endpoints described [here](https://docs.alpaca.markets/) also available as asynchronous methods of `Alpaca.Markets.RestClient` class. All these methods return read-only interfaces for related JSON objects.

For creating instance of `Alpaca.Markets.RestClient` object you have to specify API ID, secret key and API endpoint URL. See usage examples for each method in appropriate unit tests [RestClientGeneralTest.cs](https://github.com/alpacahq/alpaca-trade-api-csharp/blob/master/Alpaca.Markets.Tests/RestClientGeneralTest.cs) and [RestClientMarketDataTest.cs](https://github.com/alpacahq/alpaca-trade-api-csharp/blob/master/Alpaca.Markets.Tests/RestClientMarketDataTest.cs).
