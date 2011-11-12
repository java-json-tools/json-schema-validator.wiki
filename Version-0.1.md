## Features

* Complete JSON Schema validation (section 5 of the draft).
* Schema syntax and instance validation.
* JSON Schema v3 [validates itself](http://json-schema.org/draft-03/schema) -- which means you can validate schemas, too.
* Looking up JSON documents (schemas or instance to validate) from the file system, from a resource, from URLs.
* <tt>$ref</tt> lookup (JSON Paths, HTTP and a combination of both only for now), with loop detection.

## Limitations

* Numeric types are limited to <tt>long</tt> or <tt>double</tt> at a maximum: this is due to using Jackson's ObjectMapper with the default deserialization configuration.

## Revisions

### 0.1.1

Fixes a nasty bug with refs. Use it and not 0.1 if you use <tt>$ref</tt> at all.