## Introduction

This page lists all new features and other miscellaneous information compared to versions 2.0.x.

## License change

The project is now dual licensed under LGPL 3.0 (or later) and ASL 2.0. Prior versions were LGPL 3.0 (or later) only.

## Dependencies and build

### gradle is now used as a build system

2.0 and older used maven; this project now uses gradle (1.11).

The [gradle wrapper](http://java.dzone.com/articles/use-gradle-wrapper-and-stop) is included, therefore all you have to do is have a JRE (at least 1.5) installed and run `./gradlew tasks` (`gradlew.bat tasks` under Windows) to list available tasks.

### Jackson 2.2.3, Guava 16.0.1, Joda Time 2.3...

Those are but three dependencies which have been updated.

## Schema handling: parsing, resolution

### "Illegal" JSON now accepted

Using the available [parsing features of Jackson](http://fasterxml.github.io/jackson-core/javadoc/2.2.0/com/fasterxml/jackson/core/JsonParser.Feature.html), you can now configure the schema loading process to be able to parse such schema sources as:

```
/*
 * Schema for my product
 * 
 * Reminder: comments are not legal in JSON
 */
{
    "title": "My product",
    "type": "object"
// etc
```

### Trailing data in input sources raises errors

In 2.0.x and older, this would have parsed successfully:

```
[ 1, 2, 3 ] true
```

And so would have this:

```
[ 1 ]]
```

This is because by default, Jackson will only parse one valid entry and stop there.

Not anymore: such inputs will now be marked as illegal.

### URI "path redirection" support

In 2.0.x, you could set a default URI "namespace" and add redirections for schemas.

With 2.2.x you can now redirect full paths; that is, you can tell that all schemas under `http://my.company.com/my/schemas/` will instead be loaded from `resource:/com/mycompany/schemas/`.

## Validation and reporting

### Full ISO 8601 support

This package now correctly analyzes that `2013-10-10T12:00:00.0+03:00` is a valid ISO 8601 date time; prior to this, only three digits were allowed in milliseconds.

### "Lenient" validation of instance container children

When validating instances, if an array or object was deemed invalid, the process would not attempt to validate its children; you now have the option to validate children nevertheless.

Note however that this can lead to bizarre results since, in this case, there is no guarantee that the schema selected for this or that child (array element or object member) is the one you expected! The implementation will make a best effort at choosing, but that is only it, a best effort...

### Messages: internationalization and parameterized messages

Thanks to its (new) dependency on [msg-simple](https://github.com/fge/msg-simple), this package now has i18n support for validation messages.

This release also brings parameterized message support, which means you can, for instance, generate messages such as:

```
"message": "array has 8 elements, but only 5 are allowed"
```

This affects all processing messages but also exception messages. Note that parameters will _also_ appear as members of the JSON Object.
