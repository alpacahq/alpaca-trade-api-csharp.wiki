Starting from version 3.5.0 of this SDK, we replace clients' class initialization using arguments list with _configuration object_ pattern. Now, each client class has a related configuration class that contains all required and optional initialization parameters in the form of public properties. By default, each configuration object is initialized for work on the live Alpaca environment available for brokerage accounts.

If you want to use another environment (for paper-only accounts, for example), you must specify proper URLs and security ID/key values. Starting from version 3.5.0, SDK provides built-in information about URLs for live and paper-only environments. This information is available for users through [Alpaca.Markets.Environments](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Environments.html) static class, [Alpaca.Markets.IEnvironment](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IEnvironment.html) interface, and a set of helper extension methods.

This static [Alpaca.Markets.Environments](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Environments.html) class provides two public properties: [Live](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Environments.html#Alpaca_Markets_Environments_Live) and [Paper](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Environments.html#Alpaca_Markets_Environments_Paper) that expose information about respective Alpaca environments. Each property implements the same interface [Alpaca.Markets.IEnvironment](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.IEnvironment.html) that contains a set of proper URLs for this environment, which can be used for initializing client instances.

Alpaca provides three different subscription plans for the Data API v2 real-time streaming data: Free, Unlimited, and Business. The first one offers only IEX data and has some subscription limits. Other plans provide complete SIP data without data subscription limits. The IAlpacaDataStreamingClient interface and its implementation from SDK provide unified access for both streams.

Use the [Alpaca.Markets.Environments.Paper](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Environments.html#Alpaca_Markets_Environments_Paper) property and [GetAlpacaDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.EnvironmentExtensions.html#Alpaca_Markets_EnvironmentExtensions_GetAlpacaDataStreamingClient_Alpaca_Markets_IEnvironment_Alpaca_Markets_SecurityKey_) factory method for creating client connected to the Free IEX data stream. For the Unlimied and Business SIP data stream, use the [Alpaca.Markets.Environments.Live](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.Environments.html#Alpaca_Markets_Environments_Live) property and [GetAlpacaDataStreamingClient](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.EnvironmentExtensions.html#Alpaca_Markets_EnvironmentExtensions_GetAlpacaDataStreamingClient_Alpaca_Markets_IEnvironment_Alpaca_Markets_SecurityKey_) method in your code. So, there is a Paper environment for the free data tier and a Live one for paid subscriptions.

Version 3.5.0 of SDK also provides helper extension methods to simplify the code above. For example, you can use the next code snippet to achieve same result:
```cs
var client = new Alpaca.Markets.AlpacaTradingClient(
    Environments.Paper.GetAlpacaTradingClientConfiguration(
        new SecretKey(KEY_ID, SECRET_KEY)));
```
or even better:
```cs
var client = Environments.Paper.GetAlpacaTradingClient(
    new SecretKey(KEY_ID, SECRET_KEY));
```
