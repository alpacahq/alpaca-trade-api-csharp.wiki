# PolygonStreaming API .NET Client
All web socket streaming messages described [here](https://polygon.io/sockets) are available for you via events of `Alpaca.Markets.PolygonSockClient` class. All these events provides you read-only interfaces for related JSON objects.

## Client instance creation
For creating instance of `Alpaca.Markets.PolygonSockClient` object you have to specify API ID and optionally custom web socket address. You have two main options - provide these values as parameters in constructor (last parameter is optional and can be omitted):
```cs
var client = new Alpaca.Markets.PolygonSockClient(
    KEY_ID, polygonWebsocketApi: new Uri(API_URL));
```
or use [IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration) interface for providing data from configuration providers. In 2nd case API ID and should be provided as configuration value `keyId` and endpoint URL can be optionally provided as `polygonWebsocketApi` array configuration value.

## General usage pattern
You have to call `Open` method for connecting stream and `Close` method for disconnecting. It also would be very helpful to dispose instance of `Alpaca.Markets.PolygonSockClient` object using standard .NET `IDisposable` pattern. You should explicitly subscribe/unsubscribe streaming events using appropriate `SubscribeXXX` and `UnsubscribeXXX` methods.