# Requesting Historical Data

Many request methods provided by the Alpaca and Polygon REST API client classes allow us to filter data by time. There are two possible time interval types supported by the SDK:

* Inclusive - the start (`a`) and end (`b`) time points are part of the interval. This time interval represented in the SDK via the `IInclusiveTimeInterval` interface. Formally speaking it denotes as `[a … b]` interval and means ![\forall x : a \leqslant x \leqslant b](https://render.githubusercontent.com/render/math?math=%5Cforall%20x%20%3A%20a%20%5Cleqslant%20x%20%5Cleqslant%20b)
* Exclusive - the start (`a`) and end (`b`) time points are not part of the interval. This time interval represented in the SDK via the `IExclusiveTimeInterval` interface. Formally speaking it denotes as `(a … b)` interval and means ![\forall x : a < x < b](https://render.githubusercontent.com/render/math?math=%5Cforall%20x%20%3A%20a%20%3C%20x%20%3C%20b)

The SDK contains the helper class `TimeInterval` that provides a set of factory and extension methods for handling different time intervals in the requests.

## The Open and Empty Intervals

If you specify only a one-time point for the interval you create the **open** time interval. If you do not specify any time interval at all in the request you formally use the **empty** time interval. From the SDK perspective, the **empty** time interval is not the same as the interval with two open sides.

## Using Time Intervals

You are unable to create the ordinal (not open) time interval directly. Instead, you have to use fluent extension methods `SetInclusiveTimeInterval` and `SetExclusiveTimeInterval` that defined for all requests that supports time interval-based filtering. These methods get two `DateTime` values, construct the appropriate time interval object, and apply it to the target request.
If you want to specify open time interval you can use one of these extension methods defined for the `DateTime` structure: `GetInclusiveIntervalFromThat`, `GetInclusiveIntervalTillThat`, `GetExclusiveIntervalFromThat`, and `GetExclusiveIntervalTillThat`. These methods construct the appropriate time interval object and you can apply the constructed object to the request using the fluent extension method `SetTimeInterval` defined for both types of intervals for all appropriate requests.

### Examples

Requesting a list of all orders for the specified (exclusive) time interval. Please, note that you have to specify the `OrderStatusFilter` value explicitly in this case for receiving valid data from the server.

```cs
var orders = await _alpacaTradingClient
    .ListOrdersAsync(new ListOrdersRequest
    {
        RollUpNestedOrders = true,
        OrderStatusFilter = OrderStatusFilter.All,
        OrderListSorting = SortDirection.Ascending
    }.SetExclusiveTimeInterval(
        new DateTime(2020, 10, 1),
        new DateTime(2020, 10, 20)));
```