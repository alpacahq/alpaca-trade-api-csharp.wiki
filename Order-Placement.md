For placing new orders on the Alpaca you can use the method [PostOrderAsync](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_PostOrderAsync_Alpaca_Markets_NewOrderRequest_System_Threading_CancellationToken_) of the [Alpaca.Markets.IAlpacaTradingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html) interface. This method has two overloads:

* With the [Alpaca.Markets.NewOrderRequest](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.NewOrderRequest.html) argument - low-level old-style method. You can use this approach if you already have code for the order placement and/or you want to have full control over the resulting JSON message that will be sent to the server. In this case, you have to properly fill all properties of the [Alpaca.Markets.NewOrderRequest](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.NewOrderRequest.html) object, and SDK will not validate the correctness of the final object.
* With the [Alpaca.Markets.OrderBase](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderBase.html) argument - high-level new-style approach. The SDK provides a set of helper factory methods for constructing the properly configured order placement objects. See the sections below for more details and examples.

# Base Order Types

The SDK provides a set of strongly-typed classes that represent different order types: [Alpaca.Markets.MarketOrder](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.MarketOrder.html), [Alpaca.Markets.LimitOrder](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.LimitOrder.html), [Alpaca.Markets.StopOrder](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.StopOrder.html), [Alpaca.Markets.StopLimitOrder](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.StopLimitOrder.html), and [Alpaca.Markets.TrailingStopOrder](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.TrailingStopOrder.html). You unable to create instances of these types directly but each class provides two factory methods [Buy](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.MarketOrder.html#Alpaca_Markets_MarketOrder_Buy_System_String_Alpaca_Markets_OrderQuantity_) and [Sell](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.MarketOrder.html#Alpaca_Markets_MarketOrder_Sell_System_String_Alpaca_Markets_OrderQuantity_) (with an appropriate number of price arguments) for creating buy and sell orders respectively.

Additionally, you can use the extension methods of the [Alpaca.Markets.OrderSide](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderSide.html) enum provided by SDK: [Market](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderSideExtensions.html#Alpaca_Markets_OrderSideExtensions_Market_Alpaca_Markets_OrderSide_System_String_System_Int64_), [Limit](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderSideExtensions.html#Alpaca_Markets_OrderSideExtensions_Limit_Alpaca_Markets_OrderSide_System_String_System_Int64_System_Decimal_), [Stop](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderSideExtensions.html#Alpaca_Markets_OrderSideExtensions_Stop_Alpaca_Markets_OrderSide_System_String_System_Int64_System_Decimal_), [StopLimit](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderSideExtensions.html#Alpaca_Markets_OrderSideExtensions_StopLimit_Alpaca_Markets_OrderSide_System_String_System_Int64_System_Decimal_System_Decimal_), and [TrailingStop](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderSideExtensions.html#Alpaca_Markets_OrderSideExtensions_TrailingStop_Alpaca_Markets_OrderSide_System_String_System_Int64_Alpaca_Markets_TrailOffset_). All these methods call appropriate factory methods of related classes and can be used in cases when you have the order side calculated as a value of [Alpaca.Markets.OrderSide](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderSide.html) enum.

In both cases (factory or extension methods) the [Duration](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderBase.html#Alpaca_Markets_OrderBase_Duration) property value will be equal to [Alpaca.Markets.TimeInForce.Day](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.TimeInForce.html) and if you need another order duration you can change this property using a setter or a fluent helper method (see below).

```cs
var client = Environments.Live
    .GetAlpacaTradingClient(new SecretKey(KEY_ID, SECRET_KEY));

// The market orders - using the factory method and the extension method
await client.PostOrderAsync(MarketOrder.Buy("AAPL", 10));
await client.PostOrderAsync(OrderSide.Sell.Market("AAPL", 10));

// The limit orders - using the factory method and the extension method
await client.PostOrderAsync(LimitOrder.Sell("AAPL", 10, 1000M));
await client.PostOrderAsync(OrderSide.Buy.Limit("AAPL", 10, 1000M));

// The stop orders - using the factory method and the extension method
await client.PostOrderAsync(StopOrder.Buy("AAPL", 10, 1000M));
await client.PostOrderAsync(OrderSide.Sell.Stop("AAPL", 10, 1000M));

// The stop limit orders - using the factory method and the extension method
// The first price is the stop price and the second price is the limit price
await client.PostOrderAsync(StopLimitOrder.Sell("AAPL", 10, 1000M, 990M));
await client.PostOrderAsync(OrderSide.Buy.StopLimit("AAPL", 10, 1000M, 1010M));

// The trailing stop orders - using the factory method and the extension method
// The fist case is the dollar offset and the second case is the percent offset
await client.PostOrderAsync(TrailingStopOrder.Sell("AAPL", 10, TrailOffset.InDollars(10M)));
await client.PostOrderAsync(OrderSide.Buy.TrailingStop("AAPL", 10, TrailOffset.InPercent(0.90M)));
```

## Fractional Shares

The SDK allows you to place market orders with non-integer quantity values specified as a dollar value or share numbers. The new helper type [Alpaca.Markets.OrderQuantity](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderQuantity.html) added into the SDK - this type can represent both notional (in dollars) and fractional (in shares) values. You can construct instances of this type using the [Notional](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderQuantity.html#Alpaca_Markets_OrderQuantity_Notional_System_Decimal_) and [Fractinal](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderQuantity.html#Alpaca_Markets_OrderQuantity_Fractional_System_Decimal_) static methods respectively. Any [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64) value can be easily converted into this type using the static method [FromInt64](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderQuantity.html#Alpaca_Markets_OrderQuantity_FromInt64_System_Int64_) or implicit cast (this cast allows you to use your existing code that operates with integer quantities without any changes). You can use this new type in the both [Alpaca.Markets.NewOrderRequest](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.NewOrderRequest.html) and [Alpaca.Markets.MarketOrder](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.MarketOrder.html) classes constructors. You can also get the value of this type from the [Alpaca.Market.IOrder](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IOrder.html) interface instance using the [GetOrderQuantity](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderExtensions.html#Alpaca_Markets_OrderExtensions_GetOrderQuantity_Alpaca_Markets_IOrder_) extensions method.

# Advanced Oder Types

The advanced order types (stop-loss orders, OCO orders, brackets) can be constructed only from simple order types. So, you have to create a base order using one of the methods described in the previous section and call a static factory method for converting this simple order into the advanced one:

* The [OneCancelsOther](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.LimitOrder.html#Alpaca_Markets_LimitOrder_OneCancelsOther_System_Decimal_) method converts [Alpaca.Markets.LimitOrder](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.LimitOrder.html) into the OCO order.
* The [StopLoss](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.SimpleOrderBase.html#Alpaca_Markets_SimpleOrderBase_StopLoss_System_Decimal_) method converts any simple order into the stop-loss OTO order.
* The [TakeProfit](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.SimpleOrderBase.html#Alpaca_Markets_SimpleOrderBase_TakeProfit_System_Decimal_) method converts any simple order into the take-profit OTO order.
* The [Bracket](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.SimpleOrderBase.html#Alpaca_Markets_SimpleOrderBase_Bracket_System_Decimal_System_Decimal_) method converts any simple order into the bracket order.

All three advanced orders' examples demonstrate how to place orders described on this [Help](https://alpaca.markets/docs/trading-on-alpaca/orders/) page.

```cs
var client = Environments.Live
    .GetAlpacaTradingClient(new SecretKey(KEY_ID, SECRET_KEY));

// The OCO order with the stop limit leg order
await client.PostOrderAsync(LimitOrder.Sell("SPY", 100, 301M).OneCancelsOther(299M, 298.5M));

// The stop loss order with the stop limit leg order
await client.PostOrderAsync(OrderSide.Buy.Market("SPY", 100).StopLoss(299M, 298.5M));

// The take profit order with the limit leg order
await client.PostOrderAsync(OrderSide.Buy.Market("SPY", 100).TakeProfit(299M));

// The bracket order with the two leg's orders - limit and stop limit
await client.PostOrderAsync(OrderSide.Buy.Market("SPY", 100).Bracket(301M, 299M, 298.5M));
```

# Fluent Interface Methods

The [Alpaca.Markets.OrderBase](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderBase.html) class has some properties that initialized with default values. You can use property setters for changing these default values or extension methods provided by SDK. These extension methods are implemented as fluent interface methods and it allows you to pass fully configured order request into the [PostOrderAsync](PostOrderAsync](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_PostOrderAsync_Alpaca_Markets_OrderBase_System_Threading_CancellationToken_)) method without creating the temporary object: 

* The [WithDuration](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderBaseExtensions.html#Alpaca_Markets_OrderBaseExtensions_WithDuration__1___0_Alpaca_Markets_TimeInForce_) method sets the [Duration](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderBase.html#Alpaca_Markets_OrderBase_Duration) property value.
* The [WithClientOrderId](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderBaseExtensions.html#Alpaca_Markets_OrderBaseExtensions_WithClientOrderId__1___0_System_String_) method sets the [ClientOrderId](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderBase.html#Alpaca_Markets_OrderBase_ClientOrderId) property value.
* The [WithExtendedHours](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderBaseExtensions.html#Alpaca_Markets_OrderBaseExtensions_WithExtendedHours__1___0_System_Boolean_) method sets the [ExtendedHours](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OrderBase.html#Alpaca_Markets_OrderBase_ExtendedHours) property value.