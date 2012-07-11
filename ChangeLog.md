## Version 0.5.0beta3

* A bucketload of API changes, Javadoc's overview.html updated accordingly; API not stabilized yet.
* A lot more syntax/validation tests.
* The <tt>utc-millisec</tt> format specifier didn't validate decimal numeric instances even though it should: fixed.
* Remove support for <tt>color</tt> and <tt>style</tt> format specifiers, pom.xml dependency pruning (and update).
* Some more Javadoc, still incomplete.
* Syntax validation for <tt>type</tt> and <tt>disallow</tt> keywords missed the fact that array elements (if the value is an array) had to be unique: fixed.
* In schemas, an <tt>id</tt> with a non normalized URI is considered illegal.
* Fix issue #7: the validation context now carries information about the current schema's URI (even if empty), allowing <tt>$ref</tt> resolution to also work in such a case.

## Version 0.5.0beta2

* Fix an embarrassing bug with numeric instance validation: Jackson's <tt>.canConvertToLong()</tt> will also return true for decimal values which integral part fits into a long, but we always want a BigDecimal for decimal values. That'll teach me not to read the Javadoc completely...
* Improve testing.
* Dependencies update, except for TestNG (my IDE doesn't handle TestNG 6.4+...)

## Version 0.5.0beta1

This is the first iteration of a complete rewrite.

* <b>Validators are now thread-safe</b>, at least to the best of my knowledge.
* Validation is more than twice faster than with 0.4.x.
* <tt>$ref</tt> support is now complete, including <tt>id</tt> lookup.
* JSON Pointer now obeys the newer draft.
* Known bug: <tt>id</tt> lookup can wrongly return wannabe schemas in <tt>enum</tt>, for instance -- such object instances should not be considered. In the same vein, a schema with two identical <tt>id</tt> fields is... Well... Awkward to begin with, but the current implementation will grab the first one it finds, and you cannot reliably tell which.

## Version 0.4.1

* Fix subschema validation issue: addressing a subschema would behave as a ref lookup, and as such you could not validate twice since the second validation would wrongly detect a ref loop error (issue #4).
* Fix a discrepancy in <tt>JsonPointer</tt> between <tt>.equals()</tt> and <tt>.hashCode()</tt>: while elements used in both functions were related to each other in any case, they were not the same. This has the added, though invisible, benefit, of a faster <tt>.hashCode()</tt>.

## Version 0.4

* More performance tweaks, but that's not the most important...
* Instance-only validation mode: you can now skip schema syntax check and make the validation process assume all your schemas are valid. Use it at your own risk!
* Experimental draft v4 support: support for the new definition of the <tt>required</tt> keyword, and also <tt>minProperties</tt> and <tt>maxProperties</tt>.
* Account for <tt>$schema</tt>: if this property is found in a schema, then the implementation automatically switches schemas -- the URI for draft v4 is assumed to be <tt>http://json-schema.org/draft-04/schema#</tt>.
* Ability to change the default schema version: it is draft v3 by default, but it is possible to change it to draft v4 instead.
* Ability to register keywords to override a specific schema version.

## Version 0.3

* <b>A 25 times performance improvement</b> thanks to validator caching and other improvements -- see [here](https://github.com/fge/json-schema-validator/wiki/Performance%20comparison) for an example.
* Ability to operate a fail-fast validation, that is a validation which will fail on the first failed item validation.

## Version 0.2.1

* Fix a bug with <tt>uniqueItems</tt> validation: when the keyword was seen, its value was always assumed to be true. 

## Version 0.2

* Ability to register your own validators for new keywords or existing ones -- see [here](https://github.com/fge/json-schema-validator/wiki/Keyword%20registration%20example) for an example.
* Ability to register handlers for arbitrary URI schemes (the only builtin scheme is still <tt>http</tt>).
* "Subschema" validation: with a JSON document containing several schemas, you can now start validating from one JSON Pointer location in that document (example: <tt>validator.validate("#/schema1", instance)</tt>).
* Very robust [JSON Pointer](http://tools.ietf.org/html/draft-pbryan-zyp-json-pointer-02) addressing: you can now lookup such exotic paths as <tt>#/%2f//a b</tt> in your schemas.
* Shortcut validation of numeric instances if they fit into Java's <tt>long</tt> type.
* Validated number instances can now be of arbitrary length/precision.
* Uses Google's [libphonenumber](http://code.google.com/p/libphonenumber/) for phone number validation.

### Limitations

Still no support for URIs which are relative but are not JSON Pointers...

## Version 0.1.1

* Fix a nasty bug with <tt>$ref</tt>: on a JSON Pointer with mutiple path elements (ie, <tt>#/e1/e2</tt>), it would try each path from the root instead of in depth

## Version 0.1

* Complete JSON Schema validation (section 5 of the draft), with schema syntax validation
* JSON Schema v3 [validates itself](http://json-schema.org/draft-03/schema) -- which means you can validate schemas, too.
* Looking up JSON documents (schemas or instance to validate) from the file system, from a resource, from URLs.
* <tt>$ref</tt> lookup (JSON Pointer, HTTP and a combination of both only for now), with loop detection.

### Limitations

* Numeric types are limited to <tt>long</tt> or <tt>double</tt> at a maximum: this is due to using Jackson's ObjectMapper with the default deserialization configuration.

