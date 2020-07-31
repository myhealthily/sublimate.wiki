# SublimateSchemaBuilder

``` swift
public final class SublimateSchemaBuilder
```

## Properties

### `sb`

``` swift
let sb:​ SchemaBuilder
```

## Methods

### `id()`

``` swift
@inlinable public func id() -> Self
```

### `field(_:​_:​_:​)`

``` swift
@inlinable public func field(_ key:​ FieldKey, _ dataType:​ DatabaseSchema.DataType, _ constraints:​ DatabaseSchema.FieldConstraint) -> Self
```

### `field(_:​)`

``` swift
@inlinable public func field(_ field:​ DatabaseSchema.FieldDefinition) -> Self
```

### `unique(on:​name:​)`

``` swift
@inlinable public func unique(on fields:​ FieldKey, name:​ String? = nil) -> Self
```

### `constraint(_:​)`

``` swift
@inlinable public func constraint(_ constraint:​ DatabaseSchema.Constraint) -> Self
```

### `deleteUnique(on:​)`

``` swift
@inlinable public func deleteUnique(on fields:​ FieldKey) -> Self
```

### `deleteConstraint(name:​)`

``` swift
@inlinable public func deleteConstraint(name:​ String) -> Self
```

### `foreignKey(_:​references:​_:​onDelete:​onUpdate:​name:​)`

``` swift
@inlinable public func foreignKey(_ field:​ FieldKey, references foreignSchema:​ String, _ foreignField:​ FieldKey, onDelete:​ DatabaseSchema.ForeignKeyAction = .noAction, onUpdate:​ DatabaseSchema.ForeignKeyAction = .noAction, name:​ String? = nil) -> Self
```

### `updateField(_:​_:​)`

``` swift
@inlinable public func updateField(_ key:​ FieldKey, _ dataType:​ DatabaseSchema.DataType) -> Self
```

### `updateField(_:​)`

``` swift
@inlinable public func updateField(_ field:​ DatabaseSchema.FieldUpdate) -> Self
```

### `deleteField(_:​)`

``` swift
@inlinable public func deleteField(_ name:​ FieldKey) -> Self
```

### `deleteField(_:​)`

``` swift
@inlinable public func deleteField(_ name:​ DatabaseSchema.FieldName) -> Self
```

### `ignoreExisting()`

``` swift
@inlinable public func ignoreExisting() -> Self
```

### `create()`

``` swift
@inlinable public func create() throws
```

### `update()`

``` swift
@inlinable public func update() throws
```

### `delete()`

``` swift
@inlinable public func delete() throws
```
