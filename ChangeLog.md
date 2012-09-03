# Current stable version

## 1.0.1

* Potential security issue: <tt>JacksonUtils.emptySchema()</tt> returned a mutable, single instance of an empty <tt>ObjectNode</tt>. But that instance was mutable... Create a custom immutable one instead.

## 1.0

* Performance improvements.
* Javadoc updates.
* Ability to register format specifiers.
* Some format specifiers split into a separate package: [json-schema-formats](https://github.com/fge/json-schema-formats).

# Old version, still supported

## 0.6.1

* Fix relative URI resolutions when within a <tt>jar</tt> URI. Jar URIs are sick to begin with.

## 0.6.0

* New messaging API: see [here](https://github.com/fge/json-schema-validator/wiki/Validation-messages) for details.
* Support for the <tt>resource</tt> scheme has been added (a Java resource, for instance: <tt>resource:/my/schema.json</tt>.
* New validation feature for strict RFC conformance: this allows the <tt>host-name</tt> and <tt>email</tt> format specifiers to validate strictly against RFCs, which do not mandate a domain part.
