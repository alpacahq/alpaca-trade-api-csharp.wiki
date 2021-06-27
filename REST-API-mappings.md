# Alpaca REST API Endpoints

## Account

| Operation | URL Path | SDK Method | 
| --------- | -------- | ---------- |
| [Get the account](https://alpaca.markets/docs/api-documentation/api-v2/account/#get-the-account) | **[GET]** `/v2/account` | [Task&lt;IAccount&gt; GetAccountAsync(CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_GetAccountAsync_System_Threading_CancellationToken_) |
| [Get the account configurations](https://alpaca.markets/docs/api-documentation/api-v2/account-configuration/#get-the-account-configurations) | **[GET]** `/v2/account/configurations` | [Task&lt;IAccountConfiguration&gt; GetAccountConfigurationAsync(CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_GetAccountConfigurationAsync_System_Threading_CancellationToken_) |
| [Update the account configurations](https://alpaca.markets/docs/api-documentation/api-v2/account-configuration/#update-the-account-configurations) | **[PATCH]** `/v2/account/configurations` | [Task&lt;IAccountConfiguration&gt; PatchAccountConfigurationAsync(IAccountConfiguration, CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_PatchAccountConfigurationAsync_Alpaca_Markets_IAccountConfiguration_System_Threading_CancellationToken_) |
| [Get account activities of one type](https://alpaca.markets/docs/api-documentation/api-v2/account-activities/#get-account-activities-of-one-type) | **[GET]** `/v2/account/activities/{activity_type}` | [Task&lt;IReadOnlyList&lt;IAccountActivity&gt;&gt; ListAccountActivitiesAsync(AccountActivitiesRequest, CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_ListAccountActivitiesAsync_Alpaca_Markets_AccountActivitiesRequest_System_Threading_CancellationToken_) |
| [Get account activities of multiple types](https://alpaca.markets/docs/api-documentation/api-v2/account-activities/#) | **[GET]** `/v2/account/activities` | [Task&lt;IReadOnlyList&lt;IAccountActivity&gt;&gt; ListAccountActivitiesAsync(AccountActivitiesRequest, CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_ListAccountActivitiesAsync_Alpaca_Markets_AccountActivitiesRequest_System_Threading_CancellationToken_) |
| [Get the account portfolio history](https://alpaca.markets/docs/api-documentation/api-v2/account/portfolio/history/#account/portfolio/history) | **[GET]** `/v2/account/portfolio/history`| [Task&lt;IPortfolioHistory&gt; GetPortfolioHistoryAsync(PortfolioHistoryRequest, CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_GetPortfolioHistoryAsync_Alpaca_Markets_PortfolioHistoryRequest_System_Threading_CancellationToken_) |

## Orders

| Operation | URL Path | SDK Method | 
| --------- | -------- | ---------- |
| [Get a list of orders](https://alpaca.markets/docs/api-documentation/api-v2/orders/#get-a-list-of-orders) | **[GET]** `/v2/orders` | [Task&lt;IReadOnlyList&lt;IOrder&gt;&gt; ListOrdersAsync(ListOrdersRequest, CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_ListOrdersAsync_Alpaca_Markets_ListOrdersRequest_System_Threading_CancellationToken_) |
| TBD | TBD | TBD |

## Positions

| Operation | URL Path | SDK Method | 
| --------- | -------- | ---------- |
| [Get open positions](https://alpaca.markets/docs/api-documentation/api-v2/positions/#get-open-positions) | **[GET]** `/v2/positions`| [Task&lt;IReadOnlyList&lt;IPosition&gt;&gt; ListPositionsAsync(CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_ListPositionsAsync_System_Threading_CancellationToken_) |
| [Get an open position](https://alpaca.markets/docs/api-documentation/api-v2/positions/#get-an-open-position) | **[GET]** `/v2/positions/{symbol}`| [Task&lt;IPosition&gt; GetPositionAsync(String, CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_GetPositionAsync_System_String_System_Threading_CancellationToken_) |
| [Close all positions](https://alpaca.markets/docs/api-documentation/api-v2/positions/#close-all-positions) | **[DELETE]** `/v2/positions`| [Task&lt;IReadOnlyList&lt;IPositionActionStatus&gt;&gt; DeleteAllPositionsAsync(DeleteAllPositionsRequest, CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_DeleteAllPositionsAsync_Alpaca_Markets_DeleteAllPositionsRequest_System_Threading_CancellationToken_) |
| [Close a position](https://alpaca.markets/docs/api-documentation/api-v2/positions/#close-a-position) | **[DELETE]** `/v2/positions/{symbol}`| [Task&lt;IOrder&gt; DeletePositionAsync(DeletePositionRequest, CancellationToken)](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IAlpacaTradingClient.html#Alpaca_Markets_IAlpacaTradingClient_DeletePositionAsync_Alpaca_Markets_DeletePositionRequest_System_Threading_CancellationToken_) |

TBD