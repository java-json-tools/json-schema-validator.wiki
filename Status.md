## Note

This page mentions the status of the latest version -- ie, master.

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

### Numeric value equivalence/coercion

The current implementation has a particularity with regards to JSON number equality, which is a consequence of JSON Schema numeric value equality definition. Namely, `1.0` and `1` are equal, despite the fact that strictly speaking the first is not an integer but a number.

This correctly handles the case that this enum should be invalid:

```json
{
    "enum": [ 1, 1.0 ]
}
```

since JSON Schema says so.

However, the same coercion rules apply to JSON instances read via the current API as well. That is, given this (draft v4) schema:

```json
{
    "type": "integer"
}
```

then JSON instance `1.0` is considered valid. Strictly speaking, this is wrong.

### Unsupported keywords

First, a recall: this library is about validation <b>only</b>. As such, all keywords not related to validation per se are not supported. These include:

* <tt>default</tt>,
* <tt>links</tt>,
* <tt>description</tt>,
* <tt>title</tt>.

### Strict JSON input required

Even though Jackson has the ability to parse many malformed JSON documents, this project asks Jackson to obey the specification to the letter (which is the default behavior anyway):

* no comments are allowed;
* strings must be surrounded by double quotes, not single quotes;
* there is no type inference: <tt>"true"</tt> is a JSON String, not JSON boolean <tt>true</tt>; <tt>"42"</tt> is a string, but <tt>42</tt> is an integer; <tt>"null"</tt> is... You get the picture.

There is one element differing from the default Jackson behavior: it is asked to use <tt>BigDecimal</tt> to store decimal numbers instead of <tt>double</tt>. This is on purpose, see below.

### URI dereferencing

The only natively supported schemes are <tt>resource<tt>, <tt>http</tt>, <tt>file</tt>, <tt>ftp</tt> and <tt>jar</tt> (save for `resource`, these are all the schemes natively sypported by Java's <tt>URL</tt> class; support for <tt>https</tt> has deliberately been omitted). The API makes it easy to extend this, though.

There are other important points to consider:

* If you register a schema which has an <tt>id</tt> field, then this id will be considered as this schema's URI <b>if and only if you use inline schema addressing</b>. In addition, this URI <b>must</b> be absolute, and have no fragment or an empty fragment</b>. Any <tt>id</tt> field found which does not obey these requirements will be <b>discarded</b> and the schema will be considered to be "rootless", or anonymous (that is, its id is <tt>#</tt>).
* Any attempt to dereference a relative URI, if it cannot be resolved to an absolute URI, will fail (note however that this does not apply to "fragment only" URIs, since these will be resolved against the current schema, even if it is anonymous). You can, however, add a root namespace (for instance, you have a set of schemas on the filesystem which reference one another).
* Fetching of external resources can of course fail, but (with resources available over the network in particular) <b>it can also hang</b>. The implementation can do nothing against that. Be sure to only support the schemes you know will actually work -- or register all your schemas in advance.
* URI schema resources are cached at runtime and <b>never</b> discarded until your application shuts down. This may, or may not, be a problem to you. But this means that, for instance, you will not be able to rely on external, dynamically generated validators.

### <tt>format</tt>

This package contains all format attributes defined by draft v3 except for <tt>color</tt> and <tt>style</tt>, and all format attributes defined by draft v4.

There are a few extra format attributes which are not in either specification, in a separate project:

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
