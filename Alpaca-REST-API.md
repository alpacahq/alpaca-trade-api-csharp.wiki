# Alpaca REST API .NET Clients

All REST endpoints described [here](https://alpaca.markets/docs/api-documentation/api-v2/) and [here](https://alpaca.markets/docs/api-documentation/api-v2/market-data/) also available as asynchronous methods of `Alpaca.Markets.AlpacaTradingClient` and `Alpaca.Markets.AlpacaDataClient` classes respectively. All these methods return read-only interfaces for related JSON objects or read-only lists/dictionaries of immutable objects deserialized from JSON and represented via read-only interfaces.

## Client Instance Creation

For creating an instance of each client class we recommend using special extension methods of the `IEnvironment` interface designed for this task.

For `Alpaca.Markets.AlpacaTradingClient` class:

```cs
var client = Environments.Paper.GetAlpacaTradingClient(new SecretKey(KEY_ID, SECRET_KEY));
```

For `Alpaca.Markets.AlpacaDataClient` class:

```cs
var client = Environments.Paper.AlpacaDataClient(new SecretKey(KEY_ID, SECRET_KEY));
```

You can read more about these extension methods on [this](./Environments-handling) Wiki page.