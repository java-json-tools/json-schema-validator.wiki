## 1.0.6

* Don't bother to validate children instance if the container instance is invalid: it only helps produce confusing reports, and it is a bug anyway.

## 1.0.5

* Brown paper bag bug: format attributes were manipulated correctly, but didn't make it into schema instances :/

## 1.0.4

* Fix stupid bug in syntax validation: it would not correctly detect that a JSON document was not an object, and therefore could not be a schema at all.

## 1.0.3

* Fix incorrect path reporting in object children validation: an object with members, say, <tt>a</tt> and <tt>b</tt> would generate report messages with JSON Pointer <tt>/a</tt>, <tt>/a/b</tt> etc.

## 1.0.2

* Fix incorrect array element schema calculation: a missing <tt>items</tt> keyword is equivalent to an empty schema which must be picked up for each index, but the implementation picked up the value of <tt>additionalItems</tt> instead. It now correctly returns an empty schema, as required.

## 1.0.1

* Potential security issue: <tt>JacksonUtils.emptySchema()</tt> returned a mutable, single instance of an empty <tt>ObjectNode</tt>. But that instance was mutable... Create a custom immutable one instead.

## 1.0

* Performance improvements.
* Javadoc updates.
* Ability to register format specifiers.
* Some format specifiers split into a separate package: [json-schema-formats](https://github.com/fge/json-schema-formats).
