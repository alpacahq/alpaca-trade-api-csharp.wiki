# Polygon Streaming API .NET Client
All web socket streaming messages described [here](https://polygon.io/sockets) are available for you via events of `Alpaca.Markets.PolygonStreamingClient` class. All these events provide you read-only interfaces for related JSON objects.


## Client Instance Creation
For creating an instance of `Alpaca.Markets.PolygonStreamingClient` object you have to specify API ID, secret key and API endpoint URL using `Alpaca.Markets.PolygonStreamingClientConfiguration` object properties:
```cs
var client = new Alpaca.Markets.PolygonStreamingClient(
    new Alpaca.Markets.PolygonStreamingClientConfiguration
    {
        KeyId = KEY_ID,
        ApiEndpoint = new Uri(API_URL)
    }
```

For simplifying your code you can use `Environments` class provided by SDK. You can read more about this class and related interfaces and extension methods on [this](https://github.com/alpacahq/alpaca-trade-api-csharp/wiki/Environments-handling). Wiki page.

## General Usage Pattern
You have to call `ConnectAsync` method for connecting stream and `DisconnectAsync` for disconnecting. It also would be very helpful to free resources used by the instance of `Alpaca.Markets.PolygonStreamingClient` object using standard .NET `IDisposable` pattern. Another helpful method is `ConnectAndAuthenticateAsync` - you can use it if you do not want to track _connected_ and _authenticated_ states separately.
