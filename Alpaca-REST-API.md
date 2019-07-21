# Alpaca REST API .NET Client
All REST endpoints described [here](https://docs.alpaca.markets/api-documentation/api-v2/) also available as asynchronous methods of `Alpaca.Markets.RestClient` class. All these methods return read-only interfaces for related JSON objects.

## Client instance creation
For creating instance of `Alpaca.Markets.RestClient` object you have to specify API ID, secret key and API endpoint URL. You have two main options - provide these values as parameters in constructor (last parameter is optional and can be omitted):
```cs
var client = new Alpaca.Markets.RestClient(
    KEY_ID, SECRET_KEY, alpacaRestApi: new Uri(API_URL));
```
or use [IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration) interface for providing data from configuration providers. In 2nd case API ID and secret key should be provided as configuration values `keyId` and `secretKey` respectively and endpoint URL can be optionally provided as `alpacaRestApi` configuration value.

## Examples
See usage examples for each method in appropriate unit tests [RestClientGeneralTest.cs](https://github.com/alpacahq/alpaca-trade-api-csharp/blob/master/Alpaca.Markets.Tests/RestClientGeneralTest.cs) and [RestClientMarketDataTest.cs](https://github.com/alpacahq/alpaca-trade-api-csharp/blob/master/Alpaca.Markets.Tests/RestClientMarketDataTest.cs).
