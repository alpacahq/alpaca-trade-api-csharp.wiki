# Extensions Package

The [Alpaca.Markets.Extensions](https://www.nuget.org/packages/Alpaca.Markets.Extensions) NuGet package contains some additional helper methods and classes that extend basic SDK features and help to implement some advanced usage scenarios.

## IHttpClient Support

The latest version of ASP.NET Core supports the abstract version of the `HttpClient` class and replace it with a pluggable `IHttpClient` interface. This interface is the recommended way for handling HTTP communication in long-running ASP.NET and ordinal .NET Core applications. Moreover, it's the only supported way for implementing proper HTTP communication in the client-side Blazor applications (running in the browser as WebAssembly components). To properly support this scenario all REST API clients in this SDK provide a way for passing a concrete instance of the `IHttpClient` interface obtained via DI container into existing client implementations.

The extensions package makes one additional step for supporting ASP.NET Core scenarios - it contains helper methods for the `IServiceCollection` interface that helps to register existing REST API clients in the DI container with minimal effort just by calling one simple method.

### Examples

TBD

## Proxy Agent Support

TBD

### Examples

TBD

## Auto-reconnection Support

### Examples

TBD
