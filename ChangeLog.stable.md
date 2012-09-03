## 1.0.1

* Potential security issue: <tt>JacksonUtils.emptySchema()</tt> returned a mutable, single instance of an empty <tt>ObjectNode</tt>. But that instance was mutable... Create a custom immutable one instead.

## 1.0

* Performance improvements.
* Javadoc updates.
* Ability to register format specifiers.
* Some format specifiers split into a separate package: [json-schema-formats](https://github.com/fge/json-schema-formats).
