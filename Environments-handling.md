# .NET Client Instances Creation

Starting from version 3.5.0 of this SDK we replace clients' class initialization using arguments list with _configuration object_ pattern. Now each client class has a related configuration class that contains all required and optional initialization parameters in the form of public properties. By default, each configuration object initialized for work on the live Alpaca environment available for brokerage accounts.

If you want to use another environment (for paper-only accounts for example) you have to specify proper URLs and security Id/key values. Starting from version 3.5.0 SDK provides built-in information about proper URLs for both live and paper-only environments. This information available for users through `Environments` static class, `IEnvironment` interface, and a set of helper extension methods.

## Environments

This static `Environments` class provides two public properties: `Live` and `Paper` that expose information about respective Alpaca environments. Each property implements the same interface `IEnvironment` that contains a set of proper URLs for this environment which can be used for initializing client instances.

For example, you can initialize `Alpaca.Markets.AlpacaTradingClient` instance for paper-only environment using next code snippet (pay attention on `ApiEndpoint` property initialization):
```cs
var client = new Alpaca.Markets.AlpacaTradingClient(
    new Alpaca.Markets.AlpacaTradingClientConfiguration
    {
        SecurityId = new SecretKey(KEY_ID, SECRET_KEY),
        ApiEndpoint = Environments.Paper.AlpacaTradingApi
    });
```

## Extension Methods

Version 3.5.0 of SDK also provides a set of helper extension methods for even simplifying code above. For example, you can use a next code snippet for achieving same result:
```cs
var client = new Alpaca.Markets.AlpacaTradingClient(
    Environments.Paper.GetAlpacaTradingClientConfiguration(
        new SecretKey(KEY_ID, SECRET_KEY)));
```
or even better:
```cs
var client = Environments.Paper.GetAlpacaTradingClient(
    new SecretKey(KEY_ID, SECRET_KEY)));
```
