All WebSocket-based streaming messages described [here](https://alpaca.markets/docs/api-documentation/api-v2/streaming/), [here](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-data-api-v2/real-time/), and [here](https://alpaca.markets/docs/api-documentation/api-v2/market-data/alpaca-crypto-data/real-time/) is available for you via events of [Alpaca.Markets.IAlpacaStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaStreamingClient.html), [Alpaca.Markets.IAlpacaDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html), and [Alpaca.Markets.IAlpacaCryptoDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaCryptoDataStreamingClient.html) interfaces respectively. All these events provide you read-only interfaces for related JSON objects.

For creating an instance of each client interface we recommend using special extension methods of the [IEnvironment](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IEnvironment.html) interface designed for this task.

For [Alpaca.Markets.IAlpacaStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaStreamingClient.html) interface:

```cs
var client = Environments.Paper.GetAlpacaStreamingClient(new SecretKey(KEY_ID, SECRET_KEY));
```

For [Alpaca.Markets.IAlpacaDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html) interface:

```cs
var client = Environments.Paper.AlpacaDataStreamingClient(new SecretKey(KEY_ID, SECRET_KEY));
```

For [Alpaca.Markets.IAlpacaCryptoDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html) interface:

```cs
var client = Environments.Paper.AlpacaCryptoDataStreamingClient(new SecretKey(KEY_ID, SECRET_KEY));
```

You can read more about these extension methods on [this](./Environments-handling) Wiki page.

# General Usage Patterns

You have to call the [ConnectAsync](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IStreamingClient.html#Alpaca_Markets_IStreamingClient_ConnectAsync_System_Threading_CancellationToken_) method for connecting the stream and the [DisconnectAsync](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IStreamingClient.html#Alpaca_Markets_IStreamingClient_DisconnectAsync_System_Threading_CancellationToken_) method for disconnecting. It also would be very helpful to free resources used by the instance of [Alpaca.Markets.IAlpacaStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaStreamingClient.html) or [Alpaca.Markets.IAlpacaDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html) objects using standard .NET [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable) pattern. Another helpful method is [ConnectAndAuthenticateAsync](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IStreamingClient.html#Alpaca_Markets_IStreamingClient_ConnectAndAuthenticateAsync_System_Threading_CancellationToken_) - you can use it if you do not want to track _connected_ and _authenticated_ states separately.

## Handling Trading Events

The [Alpaca.Markets.IAlpacaStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaStreamingClient.html) interface provides single [OnTradeUpdate](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaStreamingClient.html#Alpaca_Markets_IAlpacaStreamingClient_OnTradeUpdate) event occurred when a new trade (order) update received from the stream.

As soon as a client will connect and successfully authenticate you will receive these events. You do not need to call any special methods for enabling/disabling these events - just subscribe to them as usual .NET events.

## Subscribing Realtime Data

The [Alpaca.Markets.IAlpacaDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html) interface uses another approach for active subscription management. Each active subscription represented as an instance of the [Alpaca.Markets.IAlpacaDataSubscription<TApi>](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataSubscription-1.html) generic interface, instantiated with a specific update type.

* You have to obtain such a subscription object using the [GetTradeSubscription](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html#Alpaca_Markets_IAlpacaDataStreamingClient_GetTradeSubscription_System_String_), [GetQuoteSubscription](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html#Alpaca_Markets_IAlpacaDataStreamingClient_GetQuoteSubscription_System_String_), [GetMinuteBarSubscription](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html#Alpaca_Markets_IAlpacaDataStreamingClient_GetMinuteBarSubscription_System_String_) or [GetDailyBarSubscription](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html#Alpaca_Markets_IAlpacaDataStreamingClient_GetDailyBarSubscription_System_String_) method.
* Each subscription object exposes the [Received](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataSubscription-1.html#Alpaca_Markets_IAlpacaDataSubscription_1_Received) event with a specific update type ([ITrade](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.ITrade.html) for trade subscription, [IQuote](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IQuote.html) for quote subscription, [IBar](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IBar.html) for a minute/daily bars subscription) - you should subscribe to this .NET event for receiving notifications from the streaming client.
* All subscription objects for newly created [Alpaca.Markets.IAlpacaDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html) class is in the _unsubscribed_ state regardless of .NET event invocations list size.
* You can change the state of a single subscription object or a list of different subscriptions using the [Subscribe](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IStreamingDataClient.html#Alpaca_Markets_IStreamingDataClient_Subscribe_Alpaca_Markets_IAlpacaDataSubscription_) and [Unsubscribe](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IStreamingDataClient.html#Alpaca_Markets_IStreamingDataClient_Unsubscribe_Alpaca_Markets_IAlpacaDataSubscription_) methods of the [Alpaca.Markets.IAlpacaDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataStreamingClient.html) class respectively.

The next code snippet demonstrates this process in detail - create client, create subscriptions, subscribe events, wait for events, close connection:

```cs
using var client = Environments.Live
    .GetAlpacaDataStreamingClient(new SecretKey(KEY_ID, SECRET_KEY));

await client.ConnectAndAuthenticateAsync();

var waitObjects = new []
{
    new System.Threading.AutoResetEvent(false),
    new System.Threading.AutoResetEvent(false)
};

var tradeSubscription = client.GetTradeSubscription("AAPL");
tradeSubscription.Received += (trade) =>
{
    Console.WriteLine($"Trade received for the {trade.Symbol} contract");
    waitObjects[0].Set();
};

var quoteSubscription = client.GetQuoteSubscription("AAPL");
quoteSubscription.Received += (quote) =>
{
    Console.WriteLine($"Quote received for the {quote.Symbol} contract");
    waitObjects[1].Set();
};

await client.SubscribeAsync(tradeSubscription);
await client.SubscribeAsync(quoteSubscription);

System.Threading.WaitHandle.WaitAll(waitObjects, TimeSpan.FromSeconds(10));

await client.UnsubscribeAsync(tradeSubscription);
await client.UnsubscribeAsync(quoteSubscription);

await client.DisconnectAsync();
```

# The [IAsyncEnumerable<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1) Support

The [Alpaca.Markets.Extensions](https://www.nuget.org/packages/Alpaca.Markets.Extensions) package contains helper interfaces (and related implementations) and methods for more simple real-time data events consuming in the asynchronous code:

- The [AsAsyncEnumerable](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Extensions.AlpacaDataSubscriptionExtensions.html#Alpaca_Markets_Extensions_AlpacaDataSubscriptionExtensions_AsAsyncEnumerable__1_IAlpacaDataSubscription___0__) extension method of the [IAlpacaDataSubscription<TApi>](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataSubscription-1.html) interface converts the instance of this interface into the instance of [IAsyncEnumerable<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1) interface for consuming it with C# `await foreach` statement.
- The [IDisposableAlpacaDataSubscription<TItem>](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Extensions.IDisposableAlpacaDataSubscription-1.html) interface and internal implementation that combines [IAlpacaDataSubscription<TApi>](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaDataSubscription-1.html), [System.IAsyncDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncdisposable), and [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable) interfaces and allows you to consume subscription events in the scope of C# `using` or `await using` statements.

The next code snippet demonstrates both features in action:

```cs
using var client = Environments.Live
    .GetAlpacaDataStreamingClient(new SecretKey(KEY_ID, SECRET_KEY));

await client.ConnectAndAuthenticateAsync();

var cancellationTokenSource = new CancellationTokenSource();
cancellationTokenSource.CancelAfter(TimeSpan.FromSeconds(15));

await using var subscription = await client.SubscribeTradeAsync(Symbol);

await foreach (var trade in subscription
    .AsAsyncEnumerable(cancellationTokenSource.Token)
    .ConfigureAwait(false))
{
    Console.WriteLine($"Trade received for the {trade.Symbol} contract");
}

await client.DisconnectAsync();
```

If the C# compiler tells you that the `SubscribeTradeAsync` method doesn't exist it means that you've just forgotten to add the next line into your C# file `using` section:

```cs
using Alpaca.Markets.Extensions;
```

You shouldn't call [Subscribe](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IStreamingDataClient.html#Alpaca_Markets_IStreamingDataClient_Subscribe_Alpaca_Markets_IAlpacaDataSubscription_) and [Unsubscribe](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IStreamingDataClient.html#Alpaca_Markets_IStreamingDataClient_Unsubscribe_Alpaca_Markets_IAlpacaDataSubscription_) methods manually - they will be called for you (in the implementation class constructor and inside the [DisposeAsync()](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncdisposable.disposeasync) method) automatically. And keep in mind that C# `await foreach` statement will not execute any code behind the loop body until enumerable completion - in this example, it will happen after 15 seconds, but you can use the cancellation token received from the outer code.