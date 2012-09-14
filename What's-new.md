## 1.2.x

### User API

* Two new keywords have been added, "backported" from draft v4: `minProperties` and `maxProperties`. These enforce respectively the minimum and maximum number of members in an object instance.

* You can now use a JAR URL (always `/`-terminated, of course) as a URI namespace (this didn't work with 1.0.x).

* `$ref` resolution failures are now always fatal -- even in `disallow` (prior to that, `disallow` hid that fact). Also, processing stops immediately in such an event, and the only message you have in the report is the ref resolution failure message (along with the URI which triggered it, of course!).

* `JsonSchemaFactory` is now easier to use. First, you can now build a factory with default settings with:

```java
final JsonSchemaFactory factory = JsonSchemaFactory.defaultFactory();
```

Second, instead of creating a `SchemaContainer` and only then a `JsonSchema`, you can now create a `JsonSchema` directly. Ie, instead of doing:

```java
final SchemaContainer container = factory.registerSchema(node);
final JsonSchema schema = factory.createSchema(container);
```

you now do:

```java
final JsonSchema schema = factory.fromSchema(node);
```

Some other methods have been created for convenience as well. See the Javadoc for more details.

* `JsonLoader` has gained the ability to load JSON data from a `String`.

* `ValidationReport` has gained a new method to retrieve messages as a JSON array (in 1.0.x, only a JSON object representation was available). Before:

```java
// Retrieve the list of messages as a JSON object
final JsonNode object = report.asJsonNode();
```

Now:

```java
// As object
final JsonNode object = report.asJsonObject();
// As array
final JsonNode array = report.asJsonArray();
```

* More speed improvements, but you will really only see them if you validate a LOT of data (which I do).

### Developer API

There is quite a lot to say here...

* Three classes have been renamed:
    * `ValidationMessage` -> `Message`;
    * `ValidationDomain` -> `Domain`;
    * `FormatSpecifier` -> `FormatAttribute`.

* To create a validation message, you now have to use `Domain`'s `.newMessage()` method.

Before:

```java
final ValidationMessage.Builder builder
    = new ValidationMessage.Builder(ValidationDomain.SYNTAX).etc().etc();
```

Now:

```java
final Message.Builder builder = Domain.SYNTAX.newMessage().etc().etc();
```

* The way to create a new schema keyword (provided you already have the relevant `SyntaxChecker` and `KeywordValidator`, of course) has changed.

Before:

```java
final Keyword keyword = Keyword.Builder.forKeyword("foo").etc().etc().build();
```

Now:

```java
final Keyword keyword = Keyword.withName("foo").etc().etc().build();
```
