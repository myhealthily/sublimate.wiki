# Types

  - [CO₂DB](./CO%E2%82%82DB):​
    Sublimate utility object wrapping a Fluent `Database` object.
  - [CO₂](./CO%E2%82%82):​
    Sublimate utility object wrapping a Vapor `Request` object and a Fluent `Database` object.
  - [SublimateSchemaBuilder](./SublimateSchemaBuilder)
  - [CO₂.QueryOptions](./CO%E2%82%82_QueryOptions)
  - [SublimateQueryBuilder](./SublimateQueryBuilder)
  - [SublimateRawBuilder](./SublimateRawBuilder):​
    Sublimate utility object wrapping a SQLKit `SQLRawBuilder` object.
  - [CO₂DB.RouteOptions](./CO%E2%82%82DB_RouteOptions):​
    Provides `.transaction`

# Protocols

  - [SublimateMigration](./SublimateMigration)
  - [SublimateModelMiddleware](./SublimateModelMiddleware)

# Global Functions

  - [sublimate(in:​use:​)](./sublimate\(in:​use:​\)):​
    Creates a sublimate routable for a route that returns `Vapor.Response`
  - [sublimate(in:​use:​)](./sublimate\(in:​use:​\)):​
    Creates a sublimate routable for a route that returns `NIOHTTP1.HTTPResponseStatus`
  - [sublimate(in:​use:​)](./sublimate\(in:​use:​\)):​
    Creates an authenticated sublimate routable for a route that returns `Vapor.Response`
  - [sublimate(in:​use:​)](./sublimate\(in:​use:​\)):​
    Creates a sublimate routable for a route that returns `ResponseEncodable`
  - [sublimate(in:​use:​)](./sublimate\(in:​use:​\)):​
    Creates an authenticated sublimate routable for a route that returns `ResponseEncodable`
  - [sublimate(in:​use:​)](./sublimate\(in:​use:​\)):​
    Creates an authenticated sublimate routable for a route that returns `Void`
