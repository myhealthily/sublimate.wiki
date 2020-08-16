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

### `first(decoding:​)`

``` swift
@inlinable public func first<Model>(decoding model:​ Model.Type) throws -> Model? where Model:​ FluentKit.Model
```

### `first(or:​file:​line:​)`

Collects the first raw output and returns it.

``` swift
@inlinable public func first(or:​ CO₂.QueryOptions, file:​ String = #file, line:​ UInt = #line) throws -> SQLRow
```

### `first(or:​decoding:​file:​line:​)`

``` swift
@inlinable public func first<T:​ Decodable>(or:​ CO₂.QueryOptions, decoding model:​ T.Type, file:​ String = #file, line:​ UInt = #line) throws -> T
```

### `first(or:​decoding:​file:​line:​)`

``` swift
@inlinable public func first<Model>(or:​ CO₂.QueryOptions, decoding model:​ Model.Type, file:​ String = #file, line:​ UInt = #line) throws -> Model where Model:​ FluentKit.Model
```

### `all(decoding:​)`

``` swift
@inlinable public func all<Model>(decoding models:​ Model.Type) throws -> [Model] where Model:​ FluentKit.Model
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
