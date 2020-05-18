# Polygon Streaming API .NET Client

All web socket streaming messages described [here](https://polygon.io/sockets) are available for you via events of `Alpaca.Markets.PolygonStreamingClient` class. All these events provide you read-only interfaces for related JSON objects.


## Client Instance Creation

For creating an instance of `Alpaca.Markets.PolygonStreamingClient` class we recommend using special extension methods of the IEnvironment interface designed for this task.

```cs
var client = Environments.Paper.GetPolygonStreamingClient(KEY_ID);
```

You can read more about these extension methods on [this](./Environments-handling) Wiki page.

## General Usage Pattern

You have to call the `ConnectAsync` method for connecting the stream and the `DisconnectAsync` method for disconnecting. It also would be very helpful to free resources used by the instance of `Alpaca.Markets.PolygonStreamingClient` object using standard .NET `IDisposable` pattern. Another helpful method is `ConnectAndAuthenticateAsync` - you can use it if you do not want to track _connected_ and _authenticated_ states separately.