### 1.99.14

* Depend on -core 1.0.1
* More Javadoc
* More tests
* Rationalize some method names
* Add JSON Schema Test Suite
* Finish `JsonSchemaFactory`

### 1.99.13

* Remove unneeded classes.
* Use -core 0.99.6: change logging handling in tests.
* Use `CachingProcessor` instead of `ProcessingCache`.
* Improve some random code.

### 1.99.12

* Brown paper bag release: fix false "invalid schema" reporting.

### 1.99.11

* All the core infrastructure is now migrated to -core.
* Simplify ins/outs of ref resolver and syntax validator processors.
* Class renaming.
* Some code simplifications.

### 1.99.10

* Depend on <a href="https://github.com/fge/json-schema-core">json-schema-core</a>; nearly all core pieces now gone from this package.
* Simplify JSON Reference handling.
* Simplify schema tree handling.
* Some internal code rework for further migration to -core.

### 1.99.9

* Rework caching: cache at the `ValidationProcessor` level and not the indidivual processors.
* Fix an NPE due to syntax validation wrongly considering a schema as valid, hence triggering the digester to build a digest for inappropriate contents.
* Make inline dereferencing not resolve "subpointers" anymore (ie, it will not try and resolve `/b` when seeing ref `foo#/a/b` with an id reading `foo#/a`).


### 1.99.8

* Fix incorrect pointer reporting in subschemas for keywords `disallow`, `type` (draft v3), `allOf`, `anyOf`, `oneOf`.
* `host-name` format attribute in v3 is `hostname` in v4: fix
* When encountering a JSON Reference, the array/object subschema calculation should be done on the resolved reference, not the reference itself.
* Some minor code cleanups.

### 1.99.7

* Fix two bugs with `InlineSchemaTree` where it wouldn't find refs which it should have found.
* Create, test all configuration classes.
* Create a set of unchecked exceptions for configuration errors.
* Create the first main user class: `JsonValidator`.
* Some code cleanup.

### 1.99.6

* Package reorganization.
* Some Javadoc completed for already frozen parts.
* Allow easy processing exception customization; use it in existing processors.
* More tests and strenghtening of the core API.
* Create a new schema loading related configuration; use it in one core component.

### 1.99.5

* Complete draft v3/draft v4 validation, with `format`.
* Implement a first, crude version of a complete validator.
* New class `ProcessorSelector`: select a processor according to a `Predicate`, with an optional default.
* Replace tree implementations with thread safe versions.
* Add methods to `ProcessingReport` interface to get/set log/exception thresholds.
* Remove all traces of the old API.

### 1.5.5

One-liner: add HTTPS support by default to the implementation. Requested by issue #37.

### 1.99.4

* Write JSON Schemas for SMD, JSON-RPC 2.0, JSON Patch.
* Complete validation chain: ref resolving, syntax validation, digesting, keyword building, keyword validation. Test program.
* Implement all draft v4 keywords, except format.

### 1.99.3

* Fix error in syntax validation where subschema errors were incorrectly computed.

### 1.99.2

* More tests
* Complete draft v4 syntax validation, tested
* Some changes to the core processing architecture
* Dedicated dictionary classes for storage (of syntax validators for now)

### 1.99.1

* Brain fart release, or how to use queues properly...

### 1.99.0

* Add syntax checking for the "definitions" keyword.
* Bump JSON Pointer support to version 9.
* Start complete refactoring: stateful JSON trees and schema trees, processing context, processors, reports, exceptions; start with ref resolving.

### 1.5.4

*  Fix fatal error reporting with `type` (draft v3), `oneOf` (draft v4), `not` (draft v4): they were swallowed silently.

### 1.5.3

* Fix bug with duplicate ids when using inline schema addressing (`IllegalArgumentException`).
* Update JSON Pointer to support draft version 8.
* Namespace change.
* Remove obsolete code.

### 1.5.2

* Recursive schema syntax validation.
* No more Message.Builder argument to SyntaxChecker instances (use `AbstractSyntaxChecker#newMsg()` instead).
* Make `JsonNodeEquivalence` robust.
* Fix `JsonValidatorCache` bug where it would consider all value nodes, and empty arrays, as valid schemas. Add test.
* Some code factorization.
* Dependencies updates.

### 1.5.1

* Drop custom NumberNode/ArrayNode/ObjectNode implementations, use Guava's Equivalence instead; this makes the code much more robust.

### 1.5.0

* API updates to submit new keywords/format attributes; mark old API as deprecated, convert all tests/examples to use the new API.
* Add `properties` syntax checking for draft v4 :/
* Add official test suite to the tests.
* Update JSON Pointer draft.
* Update `jackson-databind` dependency update.