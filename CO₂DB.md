# CO₂DB

Sublimate utility object wrapping a Fluent `Database` object.

``` swift
public class CO₂DB
```

## Properties

### `db`

``` swift
let db:​ Database
```

#### Returns

The underlying Fluent `Database` object.

### `eventLoop`

``` swift
var eventLoop:​ EventLoop
```

#### Returns

The underlying NIO `EventLoop` object.

## Methods

### `schema(_:​)`

``` swift
func schema(_ schema:​ String) -> SublimateSchemaBuilder
```

### `raw(sql:​file:​line:​)`

``` swift
func raw(sql:​ SQLQueryString, file:​ String = #file, line:​ UInt = #line) throws -> SublimateRawBuilder
```

### `run(sql:​)`

``` swift
@inlinable func run(sql:​ SQLQueryString) throws
```
