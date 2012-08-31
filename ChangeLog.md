## Version 0.5.5

* Relative <tt>$ref</tt> resolving sometimes picked the wrong context: it was due to the schema context being pushed where it shouldn't have been. Cure by only pushing/popping it in the one place where it needs to be.

## Version 0.5.4

* Syntax validation stress testing for 0.6.x showed that <tt>RhinoHelper</tt> was not thread safe... Fix that.

## Version 0.5.3

* Fix <tt>divisibleBy</tt> syntax checking: it was only tested that its value was not 0, however the schema requires that it be strictly greater than 0. Add test.

## Version 0.5.2

* A 40%+ performance improvement thanks to a rewritten internal validation process.

## Version 0.5.1

* JsonSchema was not really thread safe, fix.
* Remove one unneeded class.
* Add parallel validation testing.

## Version 0.5.0

* Ability to override existing keywords; in this case, all previous existing
  syntax checkers/keyword validators will be overriden.
* Ability to unregister existing keywords.
* Natively supported URI schemes now include <tt>file</tt>, <tt>ftp</tt> and <tt>jar</tt> along with
  <tt>http</tt>.
* Ability to unregister downloaders for existing schemes.
* Ability to add a default URI namespace for JSON Reference resolution: if a
  JSON Reference is relative, and the current schema does not have an absolute
  id, references will resolve against the defined namespace.
* Ability to set URI redirections: this allows to silently redirect potentially
  unreachable Internet resources to locally available mirrors.
* JSON Pointer now complies to draft v3 (was draft v1).
* Lots of JavaDoc improvements.

## Version 0.5.0beta5

aka "brown paper bag release" :/ This release fixes two embarrassing bugs.
    
* Malformed <tt>id</tt> fields would never make it out of SchemaContainer constructors, now they do: they can be caught by syntax validation.
* <tt>$ref</tt> loop detection was broken: restored.
* Javadoc fixes (missing links etc).
* Be more informative when failing to downloading from an URI: put the culprit URI in error messages (issue #15).
* Make the project license more visible: full text was in but not referenced, add reference to it in <tt>README.markdown</tt> (issue #17).

## Version 0.5.0beta4

* User API is now stable: javadoc explains it all. Features:
    * can register one's own schemas;
    * can register/unregister keywords;
    * can register downloaders for arbitraty URI schemes (still only http natively).
* Full Javadoc (even for private members).
* Fix potential bug with character comparison arithmetics by using Guava's <tt>CharMatcher</tt>.
* New custom format specifier, <tt>date-time-ms</tt>: this is an ISO 8601 date augmented with millisecond precision (by Corey Sciuto).
* URIs (in <tt>$ref</tt> or <tt>id</tt>) are now normalized behind the scene: prior to that, a non normalized URI threw an exception (issue #14).
* Attempting to register a schema with a non absolute id triggered an Exception: the schema container returned is now anonymous.
* <b>FUNCTIONAL CHANGE</b>: <tt>email</tt> and <tt>host-name</tt> format validators now require that both have a domain part (this breaks draft conformance, but is more in line with user expectations).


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