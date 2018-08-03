# PolygonStreaming API .NET Client
All NATS-based streaming messages described [here](https://polygon.io/docs) are available for you via events of `Alpaca.Markets.NatsClient` class. All these events provides you read-only interfaces for related JSON objects.

## Client instance creation
For creating instance of `Alpaca.Markets.NatsClient` object you have to specify API ID and optionally NATS servers/ports list. You have two main options - provide these values as parameters in constructor (last parameter is optional and can be omitted):
```cs
var client = new Alpaca.Markets.NatsClient(
    KEY_ID, natsServers: new [] { SERVER_PORT });
```
or use [IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration) interface for providing data from configuration providers. In 2nd case API ID and should be provided as configuration value `keyId` and NATS servers list can be optionally provided as `natsServers` array configuration value.

## General usage pattern
You have to call `Open` method for connecting stream and `Close` method for disconnecting. It also would be very helpful to dispose instance of `Alpaca.Markets.SockClient` object using standard .NET `IDisposable` pattern. You should explicitly subscribe/unsubscribe streaming events using appropriate `SubscribeXXX` and `UnsubscribeXXX` methods.

## Examples
See usage examples for each event type in unit test [NatsClientTest.cs](https://github.com/alpacahq/alpaca-trade-api-csharp/blob/master/Alpaca.Markets.Tests/NatsClientGeneralTest.cs).