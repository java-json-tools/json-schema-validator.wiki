## 1.4.9

* Fix issue #35: overzealous caching meant that ref-only nodes were cached, and the equality on schema containers was only done on the loading JSON reference.

## 1.4.8

*  Fix fatal error reporting with `type` (draft v3), `oneOf` (draft v4), `not` (draft v4): they were swallowed silently.

## 1.4.7

* Fix bug when using inline addressing: schemas with duplicate `id`s would trigger an `IllegalArgumentException`. Use a regular `Map` instead of an `ImmutableMap.Builder`.

## 1.4.6

* Critical bug: all value nodes passed as schemas would be considered as empty schemas. Fix.

## 1.4.5

* Fix numeric equivalence in JsonNodeEquivalence: it would fail for large integers with decimal values.

## 1.4.4

* Drop custom NumberNode/ArrayNode/ObjectNode implementations, use Guava's Equivalence instead; this makes the code much more robust (backport from 1.5.x).


## 1.4.3

* Backport "complete" fix for `ObjectNode`/`ArrayNode` from the master branch.

## 1.4.2

* Do not add `.asMap()` method to custom (package-equal) `ObjectNode` implementation: if another implementation is loaded before ours, this will lead to class loader errors (issue #30)

## 1.4.1

* Brown paper bag release: there was no syntax checking done for `properties` when using draft v4... Fixed.

## 1.4.0

* New version, see <a href="https://github.com/fge/json-schema-validator/wiki/What's-new">here</a> for more details.