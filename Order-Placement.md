# Place New Order

## General Information

For placing new orders on the Alpaca you can use the method `PostOrderAsync` of the `Alpaca.Markets.AlpacaTradingClient` class. This method has two overloads:

* With the `NewOrderRequest` argument - low-level old-style method. You can use this approach if you already have code for the order placement and/or you want to have full control over the resulting JSON message that will be sent to the server. In this case, you have to properly fill all properties of the `NewOrderRequest` object, and SDK will not validate the correctness of the final object.
* With the `OrderBase` argument - high-level new-style approach. The SDK provides a set of helper factory methods for constructing the properly configured order placement objects. See the sections below for more details and examples.

## Base Order Types

The SDK provides a set of strongly-typed classes that represent different order types: `MarketOrder`, `LimitOrder`, `StopOrder`, and `StopLimitOrder`. You unable to create instances of these types directly but each class provides two factory methods `Buy` and `Sell` (with appropriate number of price arguments) for creating buy and sell orders respectively.

Additionally, you can use the extension methods of the `OrderSide` enum provided by SDK: `Market`, `Limit`, 'Stop`, and `StopLimit`. All these methods call appropriate factory methods of related classes and can be used in cases when you have order side calculated as a value of `OrderSide` enum.

In both cases (factory or extension methods) the `Duration` property value will be equal to `TimeInForce.Day` and if you need another order duration you can change this property using setter or a fluent helper method (see below).

## Advanced Oder Types

The advanced order types (stop-loss orders, OCO orders, brackets) can be constructed only from simple order types. So, you have to create base order using one of the methods described in the previous section and call a static factory method for converting this simple order into the advanced one:

* The `OneCancelsOther` method converts `LimitOrder` into the OCO order.
* The `StopLoss` method converts any simple order into the stop-loss order.
* The `Bracket` method converts any simple order into the bracket order.

## Fluent Interface Methods

The `OrderBase` class has some properties that initialized with default values. You can use property setters for changing these default values or extension methods provided by SDK. These extension methods are implemented as a fluent interface methods and it allows you to pass fully configured order request into the `PostOrderAsync` method without creating the temporary object: 

* The `WithDuration` method sets the `Duration` property value.
* The `WithClientOrderId' method sets the `ClientOrderId` property value.
* The `WithExtendedHours' method sets the `ExtendedHours` property value.