# SublimateRawBuilder

Sublimate utility object wrapping a SQLKit `SQLRawBuilder` object.

``` swift
public final class SublimateRawBuilder
```

## Properties

### `kernel`

``` swift
let kernel:​ SQLRawBuilder
```

## Methods

### `first(decoding:​)`

``` swift
@inlinable public func first<T:​ Decodable>(decoding:​ T.Type) throws -> T?
```

### `first()`

Collects the first raw output and returns it.

``` swift
@inlinable public func first() throws -> SQLRow?
```

### `all(decoding:​)`

``` swift
@inlinable public func all<T:​ Decodable>(decoding:​ T.Type) throws -> [T]
```

### `all()`

Collects all raw output into an array and returns it.

``` swift
@inlinable public func all() throws -> [SQLRow]
```

### `run()`

``` swift
@inlinable public func run() throws
```
