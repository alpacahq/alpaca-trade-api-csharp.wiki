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

## Subscribing Data Updates

The `Alpaca.Markets.PolygonStreamingClient` provides the next events:

* The `TradeReceived` event occurred when a new trade received from the stream.
* The `QuoteReceived` event occurred when a new quote received from the stream.
* The `SecondAggReceived` event occurred when a new second aggregate (bar) received from the stream.
* The `MinuteAggReceived` event occurred when a new minute aggregate (bar) received from the stream.

The .NET events subscribing is not enough for receiving data. You have to call one of the `SubscribeXXX` methods and pass the asset name into it. For canceling subscription you have to call one of the `UnsubscribeXXX` methods. See the next table for more details:

| Event             | Subscribe          | Unsubscribe          |
|-------------------|--------------------|----------------------|
| TradeReceived     | SubscribeTrade     | UnsubscribeTrade     |
| QuoteReceived     | SubscribeQuote     | UnsubscribeQuote     |
| SecondAggReceived | SubscribeSecondAgg | UnsubscribeSecondAgg |
| MinuteAggReceived | SubscribeMinuteAgg | UnubscribeMinuteAgg  |

The next code snippet demonstrates this process in detail - create client, create subscriptions, subscribe events, wait for events, close connection:

```cs
using var client = Environments.Live
    .GetPolygonStreamingClient(KEY_ID);

await client.ConnectAndAuthenticateAsync();

var waitObjects = new []
{
    new AutoResetEvent(false),
    new AutoResetEvent(false)
};

client.TradeReceived += (trade) =>
{
    Console.WriteLine($"Trade received for the {trade.Symbol} contract");
    waitObjects[0].Set();
};

client.QuoteReceived += (quote) =>
{
    Console.WriteLine($"Quote received for the {quote.Symbol} contract");
    waitObjects[1].Set();
};

client.SubscribeTrade("AAPL");
client.SubscribeQuote("AAPL");

WaitHandle.WaitAll(waitObjects, TimeSpan.FromSeconds(10));

client.UnsubscribeTrade("AAPL");
client.UnsubscribeQuote("AAPL");

await client.DisconnectAsync();
```
