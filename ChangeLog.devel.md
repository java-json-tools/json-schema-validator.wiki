## 1.1.2

* Developer class renaming:
    * <tt>ValidationMessage</tt> -> <tt>Message</tt>,
    * <tt>ValidationDomain</tt> -> <tt>Domain</tt>.
* <tt>JsonLoader</tt> gains the ability to create a <tt>JsonNode</tt> from a <tt>String</tt>.
* <tt>JsonValidator</tt>'s <tt>.validate()</tt> method now returns <tt>void</tt>, its previous boolean return value was unused.
* <tt>new Keyword.Builder.forKeyword()</tt> has been replaced with <tt>Keyword.withName()</tt>.
* <tt>id</tt> fields within schemas which start with a <tt>#</tt> are now no more found by <tt>IdFragment</tt> (<b>USER VISIBLE CHANGE</b>).

## 1.1.1

* Add a JSON array representation to ValidationReport.
* Re-introduce 1.0.x methods to JsonSchemaFactory and ValidationReport, but mark them as deprecated.
* Some code cleanup.
* Fix incorrect array index schema calculation when "items" is missing (backported to 1.0.x).

## 1.1.0

* User API changes: <tt>JsonSchemaFactory</tt> now loads <tt>JsonSchema</tt> instances directly, no need to go through a <tt>SchemaContainer</tt>.
* All <tt>$ref</tt> resolution failures (ref loops, non existing resource, malformed resource, unresolvable URI) are now fatal errors and stop validation immediately.