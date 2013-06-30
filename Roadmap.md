## Introduction

This page documents various features for future versions (2.2.x and beyond)

## For 2.2.x

### More tests

The main API is not fully tested. It is simple enough but needs testing nonetheless.

### Reorganize exception messages, make them nicer to use (DONE)

Now using [msg-simple](https://github.com/fge/msg-simple).

### Fix `datetime` format attribute and milliseconds (DONE)

Milliseconds _are_ legal. Right now the format attribute fails at validating that.

### Reinject all of [json-schema-formats](https://github.com/fge/json-schema-formats) into this package (DONE)

This project seriously lags behind :(

### Use dependency injection (IN PROGRESS)

Rely on -core for that. Guice?

## Beyond...

### Make JSON Schema POJOs?

Can it have uses? How would it be done?

### Include line numbers in reports? (note: in -core)

See (issue #59)[https://github.com/fge/json-schema-validator/issues/59].

This one is tough, since it will require extending `JsonParser`...
