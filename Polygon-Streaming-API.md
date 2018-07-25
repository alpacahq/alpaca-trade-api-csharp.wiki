# PolygonStreaming API .NET Client
All NATS-based streaming messages described [here](https://polygon.io/docs) are available for you via events of `Alpaca.Markets.NatsClient` class. All these events provides you read-only interfaces for related JSON objects.

For creating instance of `Alpaca.Markets.NatsClient` object you have to specify API ID.  You have to call `Open` method for connecting stream and `Close` method for disconnecting. It also would be very helpful to dispose instance of `Alpaca.Markets.SockClient` object using standard .NET `IDisposable` pattern. You should explicitly subscribe/unsubscribe streaming events using appropriate `SubscribeXXX` and `UnsubscribeXXX` methods.

See usage examples for each event type in unit test [NatsClientTest.cs](https://github.com/alpacahq/alpaca-trade-api-csharp/blob/master/Alpaca.Markets.Tests/NatsClientGeneralTest.cs).