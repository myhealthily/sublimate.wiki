# CO₂

Sublimate utility object wrapping a Vapor `Request` object and a Fluent `Database` object.

``` swift
public final class CO₂:​ CO₂DB
```

## Inheritance

[`CO₂DB`](./CO%E2%82%82DB)

## Properties

### `rq`

``` swift
let rq:​ Request
```

#### Returns

The underlying Vapor `Request` object.

### `client`

``` swift
var client:​ Client
```

#### Returns

Creates a Vapor `Client` object.

### `content`

``` swift
var content:​ ContentContainer
```

#### Returns

Returns the Vapor `Request`’s `ContentContainer`.

### `auth`

``` swift
var auth:​ Request.Authentication
```

#### Returns

Returns the Vapor `Request`’s `Authentication`.

### `parameters`

``` swift
var parameters:​ Parameters
```

#### Returns

Returns the Vapor `Request`’s `Parameters`.

### `headers`

``` swift
var headers:​ HTTPHeaders
```

#### Returns

Returns the Vapor `Request`’s `HTTPHeaders`.

### `query`

``` swift
var query:​ URLQueryContainer
```

#### Returns

Returns the Vapor `Request`’s `URLQueryContainer`.

### `logger`

``` swift
var logger:​ Logger
```

#### Returns

Returns the Vapor `Request`’s `Logger`.

### `application`

``` swift
var application:​ Application
```

#### Returns

Returns the Vapor `Application`.
