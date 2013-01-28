## Note

This page mentions the status of the latest version -- ie, master.

## Major rewrite in progress

The current stable version works fine (some bugs are still found and fixed), but the architecture itself is limitating. A rewrite is therefore in order.

In particular, `id` is a nightmare to handle, and the current stable version does not really do what is dictated by the spec here. Also, reporting is limited, and you cannot do, say, syntax validation only.

All things the current rewrite aims to change.

The writeup below is still up to date for the stable version.

## What is supported

All validation aspects of draft v3 and (yet to be adopted) draft v4 are supported, apart from the limitations mentioned below. Supported features include:

* union types (in <tt>type</tt> _as well as_ in <tt>disallow</tt>) (draft v3),
* full dependencies (ie, property dependencies as well as schema dependencies) (draft v3),
* "multiple extends" (ie, an array of schemas) (draft v3),
* tuple/non-tuple validation for arrays,
* <tt>$ref</tt> <b>with loop detection</b>,
* formats (however, see below),
* enums,
* `$schema` detection,
* draft v3 hyperschema syntax checking support,
* etc etc.

## Limitations

### Strict JSON input required

Even though Jackson has the ability to parse many malformed JSON documents, this project asks Jackson to obey the specification to the letter (which is the default behavior anyway):

* no comments are allowed;
* strings must be surrounded by double quotes, not single quotes;
* there is no type inference: <tt>"true"</tt> is a JSON String, not JSON boolean <tt>true</tt>; <tt>"42"</tt> is a string, but <tt>42</tt> is an integer; <tt>"null"</tt> is... You get the picture.

There is one element differing from the default Jackson behavior: it is asked to use <tt>BigDecimal</tt> to store decimal numbers instead of <tt>double</tt>. This is on purpose, see below.

### URI dereferencing and `id`

#### Natively supported schemes

The API supports extension to allow for any scheme to be registered. Natively, the only supported schemes are <tt>resource</tt>, <tt>http</tt>, <tt>file</tt>, <tt>ftp</tt> and <tt>jar</tt> (save for `resource`, these are all the schemes natively sypported by Java's <tt>URL</tt> class; support for <tt>https</tt> has deliberately been omitted).

You can override builtin schemes as well.

#### `id` is not trusted by default

This is for security reasons. It is perfectly possible to fetch content at, say, `http://foo.bar/baz#` and obtain in return a schema which says:

```json
{
    "id": "http://other.site/schema.json"
}
```

In this kind of situation, the implementation, by default, ignores what `id` says and takes for granted that the schema's URI is the URI the schema has been fetched from. If you want to trust `id` nevertheless, you have to tell the implementation to trust it explicitly (by using the `.addressingMode()` method of `JsonSchemaFactory.Builder`).

#### URIs are fetched only once

This can be viewed as a severe limitation, your mileage may vary. At this moment, the implementation caches a URI dereferencing result only once, and keeps the result cached permanently (unless you re-initialize a `JsonSchemaFactory`).

This limitation is being worked on.

### <tt>format</tt>

This package contains all format attributes defined by draft v3 except for <tt>color</tt> and <tt>style</tt>, and all format attributes defined by draft v4.

There are a few extra format attributes which are not in either specification, in a separate project (note: currently lacking behind):

https://github.com/fge/json-schema-formats

### Limits on <tt>m{in,ax}Length</tt>, <tt>m{in,ax}Items</tt> and `m{in,ax}Properties`

In a schema, these enforce resp. the minimum/maximum length of a string instance, the minimum/maximum number of items of an array instance, and the minimum/maximum number of members in an object instance. This project is Java, as such the implementation won't accept any values for these which are greater than <tt>Integer.MAX_VALUE</tt>, that is 2^31 - 1. You don't have JSON documents <i>that</i> big, do you? Well, OK, some modern NoSQL databases may have JSON data as large, if not even larger.

## What the draft doesn't say explicitly, but which is implicit, and is implemented

(for some definition of "implicit")

### Unknown keywords in schemas

Unknown keywords in schemas are purely and simply ignored. <b>Beware of spelling mistakes</b>!

### <tt>divisibleBy</tt>, <tt>exclusiveM{in,ax}imum</tt> <tt>m{in,ax}imum</tt>

Curiously, the draft doesn't say that, for instance, if <tt>exclusiveMinimum</tt> is present, then <tt>minimum</tt> MUST also be present. Neither does it say that the number in <tt>divisibleBy</tt> must not be 0. However, if you have a look at [the schema](http://json-schema.org/draft-03/schema) , you see this:

```json
{
    "divisibleBy": {
        "type": "number",
        "minimum": 0,
        "exclusiveMinimum": true,
        "default": 1
    },
    "dependencies": {
        "exclusiveMinimum": "minimum",
        "exclusiveMaximum": "maximum"
    },
    "etc": "etc"
}
```

Which means what it means. Those are therefore enforced at the syntax checking level.

These ambiguities are lifted in draft v4.

## Discussions about some fine points of the draft

### Ref resolution failure is a fatal error -- even in <tt>disallow</tt>

This is an implementation choice. The draft does not say anything about what should happen in the event of a JSON Reference resolution failure: in this implementation, any reference resolution failure is considered a fatal error, and validation stops immediately (and fails).

### Numeric instance validation

This applies to integer and number JSON nodes, and therefore to the <tt>minimum</tt>, <tt>maximum</tt> and <tt>divisibleBy</tt> keywords. And especially to the latter.

The first thing to know is that the JSON spec itself <b>does not specify a limit on the precision or scale of numeric instances, and neither does the JSON Schema draft</b> (regardless of the fact that JavaScript limits itself to IEEE 745 floating point numbers -- JSON is not JavaScript).

For this reason, the implementation chooses to use Java's <tt>BigDecimal</tt> for numeric instance validation, and falls back to <tt>long</tt> if <i>and only if</i> both the schema keyword value and the instance value fit into this type. For decimal validation however, rounding has to be taken into account... And rounding means rounding errors, which means inaccuracies, which means wreaking havoc to the <tt>divisibleBy</tt>/`multipleOf` keyword validations in particular. I don't like inaccuracy, so, for decimal numbers, `BigDecimal` it is and it will likely remain so for the foreseeable future.

### Regex support: ECMA 262, and the real definition of "matching"

The draft is quite clear that regexes should conform to ECMA 262. <b>This rules out <tt>java.util.regex</tt> entirely</b> (for instance, possessive quantifiers, like in <tt>a++</tt>, are legal in Java, but are not supported by ECMA 262). The only Java library (that I know of) in existence which is able to process ECMA 262 regexes is Rhino and its Javascript engine. This project uses it for that very reason (and, again, I don't like inaccuracy).

Also, even though the draft only implies it, please note that **a regex can match anywhere in the input**. Remember this when writing your schemas -- if you want your regex to match the whole input, you **must** anchor it. This is valid for the <tt>pattern</tt> keyword, but also for keys in <tt>patternProperties</tt>. A JSON Schema implementation which doesn't act this way simply does not obey the draft!

### Hostname and email validation

These are two of the format specifications defined by the draft (resp. <tt>host-name</tt> and <tt>email</tt>).

It is unclear which RFCs are authoritative in describing what is allowed/disallowed. The two RFCs chosen to embody what valid representations are allowed are:

* <tt>host-name</tt>: RFC 1034;
* <tt>email</tt>: RFC 3522.

RFC 1034 does not require that a domain part exist for a hostname, therefore <tt>foo</tt> is considered a valid hostname. RC 3522, on the other hand, specifically mentions that an email address should have a domain part after an "at sign" (ie, <tt>@</tt>). This is my interpretation, and the implementation reflects these choices.
