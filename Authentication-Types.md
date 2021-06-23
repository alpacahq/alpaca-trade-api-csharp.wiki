# Client Authentication Types

## Alpaca Client Authentication

Both Alpaca APIs (REST and streaming) supports two types of authentication:

* Using the id/secret pair - use the [Alpaca.Markets.SecretKey](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.SecretKey.html) class instance in the appropriate places.
* Using the OAuth token - use the [Alpaca.Markets.OAuthKey](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.OAuthKey.html) class instance in the appropriate places.

Both classes are inherited from the [Alpaca.Markets.SecrityKey](https://olegra.github.io/Alpaca.Markets/api/Alpaca.Markets.SecurityKey.html) abstract class and if a method has this type in the signature it means that both concrete classes can be used as authentication tokens.