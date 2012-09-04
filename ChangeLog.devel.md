## 1.1.1

* Add a JSON array representation to ValidationReport.
* Re-introduce 1.0.x methods to JsonSchemaFactory and ValidationReport, but mark them as deprecated.
* Some code cleanup.
* Fix incorrect array index schema calculation when "items" is missing (backported to 1.0.x).

## 1.1.0

* User API changes: <tt>JsonSchemaFactory</tt> now loads <tt>JsonSchema</tt> instances directly, no need to go through a <tt>SchemaContainer</tt>.
* All <tt>$ref</tt> resolution failures (ref loops, non existing resource, malformed resource, unresolvable URI) are now fatal errors and stop validation immediately.