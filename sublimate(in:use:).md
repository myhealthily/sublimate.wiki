# sublimate(in:​use:​)

Creates a sublimate routable for a route that returns `Vapor.Response`

``` swift
@_disfavoredOverload public func sublimate(in options:​ CO₂DB.RouteOptions? = nil, use closure:​ @escaping (CO₂) throws -> Response) -> (Request) throws -> EventLoopFuture<Response>
```

``` 
let route = sublimate { rq in
    Vapor.Response(status:​ .ok)
}

app.routes.get(use:​ route)
```

## Parameters

  - in:​ - in:​ Provide `.transaction` to have this route contained in a database transaction.

# sublimate(in:​use:​)

Creates a sublimate routable for a route that returns `NIOHTTP1.HTTPResponseStatus`

``` swift
public func sublimate(in options:​ CO₂DB.RouteOptions? = nil, use closure:​ @escaping (CO₂) throws -> Void) -> (Request) throws -> EventLoopFuture<HTTPResponseStatus>
```

``` 
let route = sublimate { rq in
    NIOHTTP1.HTTPResponseStatus.ok
}

app.routes.get(use:​ route)
```

## Parameters

  - in:​ - in:​ Provide `.transaction` to have this route contained in a database transaction.

# sublimate(in:​use:​)

Creates an authenticated sublimate routable for a route that returns `Vapor.Response`

``` swift
@_disfavoredOverload public func sublimate<User:​ Authenticatable>(in options:​ CO₂DB.RouteOptions? = nil, use closure:​ @escaping (CO₂, User) throws -> Response) -> (Request) throws -> EventLoopFuture<Response>
```

> 

## Parameters

  - in:​ - in:​ Provide `.transaction` to have this route contained in a database transaction.

# sublimate(in:​use:​)

Creates a sublimate routable for a route that returns `ResponseEncodable`

``` swift
@_disfavoredOverload public func sublimate<E:​ ResponseEncodable>(in options:​ CO₂DB.RouteOptions? = nil, use closure:​ @escaping (CO₂) throws -> E) -> (Request) throws -> EventLoopFuture<Response>
```

> 

## Parameters

  - in:​ - in:​ Provide `.transaction` to have this route contained in a database transaction.

# sublimate(in:​use:​)

Creates an authenticated sublimate routable for a route that returns `ResponseEncodable`

``` swift
@_disfavoredOverload public func sublimate<E:​ ResponseEncodable, User:​ Authenticatable>(in options:​ CO₂DB.RouteOptions? = nil, use closure:​ @escaping (CO₂, User) throws -> E) -> (Request) throws -> EventLoopFuture<Response>
```

> 

> 

## Parameters

  - in:​ - in:​ Provide `.transaction` to have this route contained in a database transaction.

# sublimate(in:​use:​)

Creates an authenticated sublimate routable for a route that returns `Void`

``` swift
public func sublimate<User:​ Authenticatable>(in options:​ CO₂DB.RouteOptions? = nil, use closure:​ @escaping (CO₂, User) throws -> Void) -> (Request) throws -> EventLoopFuture<HTTPResponseStatus>
```

> 

> 

## Parameters

  - in:​ - in:​ Provide `.transaction` to have this route contained in a database transaction.
