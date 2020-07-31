# SublimateModelMiddleware

``` swift
public protocol SublimateModelMiddleware
```

## Requirements

## create(model:​on:​next:​)

``` swift
func create(model:​ Model, on db:​ CO₂DB, next:​ AnyModelResponder) throws
```

## update(model:​on:​next:​)

``` swift
func update(model:​ Model, on db:​ CO₂DB, next:​ AnyModelResponder) throws
```

## delete(model:​force:​on:​next:​)

``` swift
func delete(model:​ Model, force:​ Bool, on db:​ CO₂DB, next:​ AnyModelResponder) throws
```

## softDelete(model:​on:​next:​)

``` swift
func softDelete(model:​ Model, on db:​ CO₂DB, next:​ AnyModelResponder) throws
```

## restore(model:​on:​next:​)

``` swift
func restore(model:​ Model, on db:​ CO₂DB, next:​ AnyModelResponder) throws
```
