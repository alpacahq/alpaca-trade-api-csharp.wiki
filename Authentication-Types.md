# Client Authentication Types

## Alpaca Client Authentication

Both Alpaca APIs (REST and streaming) supports two types of authentication:

* Using the id/secret pair - use the `SecretKey` class instance in the appropriate places.
* Using the OAuth token - use the `OAuthKey` class instance in the appropriate places.

## Polygon Client Authentication

The Polygon.io requires only Alpaca's key ID for authentication, you can pass it as a plain string.