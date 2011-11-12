## Version 0.1.1

* Fix a nasty bug with <tt>$ref</tt>: on a JSON Pointer with mutiple path elements (ie, <tt>#/e1/e2</tt>), it would try each path from the root instead of in depth

## Version 0.1

* Complete JSON Schema validation (section 5 of the draft), with schema syntax validation
* JSON Schema v3 [validates itself](http://json-schema.org/draft-03/schema) -- which means you can validate schemas, too.
* Looking up JSON documents (schemas or instance to validate) from the file system, from a resource, from URLs.
* <tt>$ref</tt> lookup (JSON Pointer, HTTP and a combination of both only for now), with loop detection.

### Limitations

* Numeric types are limited to <tt>long</tt> or <tt>double</tt> at a maximum: this is due to using Jackson's ObjectMapper with the default deserialization configuration.

