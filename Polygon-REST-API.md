# Polygon REST API .NET Client

All REST endpoints described [here](https://polygon.io/docs) also available as asynchronous methods of `Alpaca.Markets.PolygonDataClient` class. All these methods return read-only interfaces for related JSON objects or read-only lists/dictionaries of immutable objects deserialized from JSON and represented via read-only interfaces.

## Client Instance Creation

For creating an instance of `Alpaca.Markets.PolygonDataClient` class we recommend using special extension methods of the IEnvironment interface designed for this task.

```cs
var client = Environments.Paper.GetPolygonDataClient(KEY_ID, SECRET_KEY);
```

You can read more about these extension methods on [this](./Environments-handling) Wiki page.