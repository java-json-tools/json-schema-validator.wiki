## No dependencies on...

This library does <b>not</b> depend on a log framework nor any Web framework. Which means you can use it anywhere. It is even used on Android!

## Full draft v3 and draft v4 validation support

And in addition, it can <b>validate numeric data of arbitrary scale and/or precision</b>. It is still, as far as I know, the only library able to do that.

It also has complete `format` support, except for `color` and `style`.

It also <b>uses ECMA 262 regexes</b>, like the standard dictates, and <b>detects `$schema`</b>, which means it switches automatically between drafts v3 and v4.

### Warning: deliberate break of section 5.1 of draft v3

This section says that custom primitive types (ie, strings) are possible. However, nobody uses that. This implementation therefore purposefully breaks this and bundles with a metaschema which disallows this.

If you want "custom types", the solution is simple enough anyway: use `$ref`. And remember that this library _does_ support this kind of construct:

```json
{ "type": [ { "$ref": "#/mytype" }, "string", { "$ref": "#/myothertype" } ] }
```
 
## Thread-safe, concurrent-friendly validation

This library makes good use of Guava's [LoadingCache](http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/cache/LoadingCache.html) to provide validation which is not only thread-safe, but also concurrent-friendly and _very_ fast.

This means you can use one `JsonSchema` instance in all your threads without a second thought.

## Extensive schema loading customization; complete `$ref` support as a consequence

This library allows you to:

* preload schemas, at a given URI;
* redirect URI namespaces;
* register a downloader for <b>any</b> URI scheme of your choice (or unregistering schemes which you don't want).

It has builtin support for HTTP, FTP, `file`, and loading resources from your classpath using a custom URI scheme named `resource`:

```java
final JsonSchema schema = factory.fromURI("resource:/path/to/resource");
```

It also <b>support jar URLs</b> (even relative refs work!) and <b>detects reference loops</b>.

## Extensive validation customization

You can register (_or_ unregister) any of the following:

* syntax validators;
* keyword validators;
* format attributes.

You can even register complete metaschemas of your own with your own `$schema`, _and they will be used_.