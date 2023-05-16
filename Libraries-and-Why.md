## Router
- [go-chi](https://github.com/go-chi/chi)
  - lightweight
  - uses standard Golang API
  - does not implement its own context, http server, easier to interoperate with other libraries (especially for testing)
  - well documented and supported by community

## DB
- [golang-migrate](https://github.com/golang-migrate/migrate)
  - most popular tool for writing migrations
  - uses raw SQL
- [jet](https://github.com/go-jet/jet)
  - DB first approach, reads an exiting DB and generates models from it
  - No need to write boilerplate for typing
  - Almost like writing raw SQL and mapping to a struct
  - Good at handling transactions, aliases

## Logger
- [zap](https://github.com/uber-go/zap)
  - built and maintained by Uber
  - other alternatives are Zerolog and slog (no particular preference)

## Validation
- [gookit/validate](https://github.com/gookit/validate#built-in-validators)
  - can choose not to use struct tags
  - can validate all fields instead of stopping on first
  - easy to add custom validation with custom messages
  - easy formatting of errors
  - original maintainer is chinese so non-ascii validation is handled well

## Unit Testing
- [go-txdb](https://github.com/DATA-DOG/go-txdb)
  - maintained by Datadog
  - wraps each test in a transaction
