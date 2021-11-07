All REST endpoints described [here](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-crypto-data/historical/) also available as asynchronous methods of [Alpaca.Markets.IAlpacaCryptoDataClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaCryptoDataClient.html) interfaces respectively. All these methods return read-only interfaces for related JSON objects or read-only lists/dictionaries of immutable objects deserialized from JSON and represented via read-only interfaces.

For creating an instance of client interface we recommend using special extension methods of the [IEnvironment](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IEnvironment.html) interface designed for this task.

For [Alpaca.Markets.IAlpacaCryptoDataClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaCryptoDataClient.html) interface:

```cs
var client = Environments.Paper.AlpacaCryptoDataClient(new SecretKey(KEY_ID, SECRET_KEY));
```

You can read more about these extension methods on [this](./Environments-handling) Wiki page.

# Pagination Support

The Alpaca Crypto API returns historical data sets by pages like the Alpaca Data API v2. You can read more about default page size and next page token concept in the [documentation](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-data-api-v2/historical/). By default SDK returns full information received from the server-side so you can implement pagination manually on your side. See more information about pagination support implemented in the Extensions package on [this](./Alpaca-REST-API#pagination-support) Wiki page.