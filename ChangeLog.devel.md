## 1.1.0

* User API changes: <tt>JsonSchemaFactory</tt> now loads <tt>JsonSchema</tt> instances directly, no need to go through a <tt>SchemaContainer</tt>.
* All <tt>$ref</tt> resolution failures (ref loops, non existing resource, malformed resource, unresolvable URI) are now fatal errors and stop validation immediately.