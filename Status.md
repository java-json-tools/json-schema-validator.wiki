## What is supported

All section 5 of the draft is supported, apart from the limitations mentioned below. This includes:

* union types (in <tt>type</tt> _as well as_ in <tt>disallow</tt>),
* full dependencies,
* "multiple extends" (ie, an array of schemas),
* tuple/non-tuple validation for arrays,
* $ref (but limited, see below) with loop detection,
* formats (but limited, see below),
* enums,
* etc etc.

All in all, quite a complete implementation.

## Limitations

### Currently no support at all for...

**ALL** of section 6 is for now unsupported. Mainly because I don't understand much about it... I prefer to leave it untouched rather than implementing crap :p

Also, section 5 has three missing keywords:

* <tt>default</tt>,
* <tt>$schema</tt>,
* <tt>id</tt>.

The <tt>default</tt> keyword is likely never to be supported since this API is about validation only (unless, that is, I decide on doing JSON Patch along with JSON Schema). As to the two other ones, they are important schema metadata which are in the plans. Just not yet, though.

### <tt>$ref</tt> limitations

The draft says $ref can be specified by any types of URIs. The support is limited to HTTP-only URLs (yes, this means no HTTPS) and JSON paths, or a combination of both. For instance:

* <tt>#/some/path</tt> (a JSON Path of the currently active schema -- however see below);
* <tt>http://some.location/path/to/schema</tt> (a schema accessible on the Internet);
* <tt>http://some.location/path/to/schema#/path/into/schema</tt> (same as above, but specifying a path within the schema).

It will also work correctly for references within downloaded schemas (the refs will then be relative to that schema, not the schema you registered initially).

Also note that while the draft says any URI is supported in theory, this implementation will likely never accept _all_ URIs. HTTP was a must. HTTPS will certainly get in. But other types of URIs is uncertain -- mostly because I don't see why someone would use, for instance, <tt>irc://</tt> as a URI!

### <tt>color</tt> and <tt>style</tt> format specifications

These format specifications aim to validate respectively a CSS 2.1 color and style. Unfortunately, the best candidate I have found for parsing CSS, [jStyleParser](http://cssbox.sourceforge.net/jstyleparser/), is not available on maven...

So, it is right now a mix of regexes and whatever information I could gather on CSS -- not much.

### Limits on <tt>m{in,ax}Length</tt> and <tt>m{in,ax}Items</tt>

In a schema, these enforce resp. the minimum/maximum length of a string instance, and the minimum/maximum number of items of an array instance. The implementation won't accept any values for these which are greater than <tt>Integer.MAX_VALUE</tt>, that is... 2^31 - 1. You don't have JSON documents _that_ big, do you?

Numeric instances (integers and numbers) are another story, see below.

### URI support

For keywords such as <tt>id</tt>, <tt>$ref</tt> or <tt>$schema</tt>, the draft only says that values should be URIs. But this is pretty vague. <tt>irc://irc.freenode.net</tt> is a perfectly valid URI, for instance, and it will never point to any valid content.

So, right now, what is supported is JSON paths and HTTP URLs (yes, not HTTPS yet), or a combination of both.  Chances are high that other schemes will be supported, but I will be _highly_ reluctant to ever supporting relative URIs with a non-empty scheme specific part (<tt>a/b/c#/d/e</tt> -- relative to what?).

## What the draft doesn't say explicitly, but which is implicit, and is implemented

(for some definition of "implicit")

### <tt>properties</tt> and <tt>patternProperties</tt>

If a property of an object instance being validated matches exactly a field defined in <tt>properties</tt>, then this property will be validated against the corresponding schema, so far so good.

However, nothing says that this property should match only _this_ schema. In fact, in this case, the implementation also goes through <tt>patternProperties</tt> to see if the property happens to match a regex in there too (and see below about regexes). If <b>and only if</b> the property matches neither of them is <tt>additionalProperties</tt> considered (provided that it is not <tt>false</tt>, of course).

As an example, consider this schema:

```json
{
    "type": "object",
    "properties": {
        "p1": { "type": "string" }
    },
    "patternProperties": {
        "p": { "minLength": 10 },
        "1": { "format": "host-name" }
    }
}
```

Now, if the instance to validate contains a property named <tt>p1</tt>:

* it will of course have to match the schema defined by the corresponding entry in <tt>properties</tt>;
* but it also matches regexes <tt>p</tt> and <tt>1</tt> (again, see below), so it will have in fact to match _all three schemas_: the one defined in <tt>properties</tt> and the two schemas in <tt>patternProperties</tt>.

### <tt>divisibleBy</tt>, <tt>exclusiveM{in,ax}imum</tt> and <tt>m{in,ax}imum</tt>

Curiously, the draft doesn't say that, for instance, if <tt>exclusiveMinimum</tt> is present, then <tt>minimum</tt> MUST also be present. Neither does it say that the number in <tt>divisibleBy</tt> must not be 0. However, if you have a look at [the schema](http://json-schema.org/draft-03/schema) , you see this:

```json
// divisibleBy definition:
"divisibleBy" : {
	"type" : "number",
	"minimum" : 0,
	"exclusiveMinimum" : true,
	"default" : 1
},
// dependencies:
"dependencies" : {
	"exclusiveMinimum" : "minimum",
	"exclusiveMaximum" : "maximum"
},
```

Which means what it means. Those are therefore enforced at the syntax checking level.

## Discussions about some fine points of the draft

### Numeric instance validation

This applies to integer and number JSON nodes, and therefore to the <tt>minimum</tt>, <tt>maximum</tt> and <tt>divisibleBy</tt> keywords. And especially to the latter.

What happens here is that the JSON spec itself doesn't specify a range limit for numeric instances, and neither does the JSON Schema draft. These three keywords therefore theoretically apply to arbitrarily large numbers and/or numbers with an arbitrarily large precision. This is why all three validators above use Java's BigDecimal for validation.

On the TODO list is a way to make the validation process faster at least for numbers falling within Java's long primitive type (this is likely to represent a good number of use cases, so it is worth it). For decimal validation however, rounding has to be taken into account... And rounding precision means rounding errors, which means inaccuracies, which means wreaking havoc to the <tt>divisibleBy</tt> check in particular. I don't like inaccuracy, so, for decimal numbers, BigDecimal it is and it will likely remain so for the foreseeable future.

### Regex support: ECMA 262, and the real definition of "matching"

The draft is quite clear that regexes should conform to ECMA 262. This rules out <tt>java.util.regex</tt> entirely (for instance, possessive quantifiers, like in <tt>a++</tt>, are legal in Java, but are not supported by ECMA 262). The only Java library (that I know of) in existence which is able to process ECMA 262 regexes is Rhino and its Javascript engine. This project uses it for that reason.

Also, even though the draft only _implies_ it (and as the Javadoc points out in several places), please note that **the definition of matching is the real one, not the "Java one"**: a regex can match _anywhere_ in the input! So, remember this when writing your schemas -- if you want your regex to match the whole input, you **must** anchor it. This is valid for the <tt>pattern</tt> keyword, but also for keys in <tt>patternProperties</tt>. A JSON Schema implementation which doesn't act this way simply does not obey the draft!

### Hostname and email validation

These are two of the format specifications defined by the draft (resp. <tt>host-name</tt> and <tt>email</tt>). The fine points:

* nothing in the RFCs defining hostnames says they should be fully qualified;
* nothing in the RFCs defining mail addresses says they should have a domain component.

This implementation strictly obeys the RFCs. The draft doesn't force hostnames or emails to be fully qualified/have a domain part. Therefore, as far as all relevant RFCs are concerned, <tt>foobar</tt> is a perfectly valid hostname -- and email address.

As a workaround, you can use a combination of the appropriate <tt>format</tt> with a minimalist <tt>pattern</tt> specification. For instance:

```json
// Host names: at least one dot in it
{
    "format": "host-name",
    "pattern": "\\\\."
}
// Email address: at least a @, followed by everything but a point one or more times, followed by a dot
{
    "format": "email",
    "pattern": "@[^.]+\\\\."
}
```

This is enough, since Java's <tt>InetAddress</tt> (for hostnames) and <tt>InternetAddress</tt> (for emails) validation will ensure that the inputs are well formed.

### <tt>utc-millisec</tt> validation

This format specification is said to be the number of milliseconds since epoch (that is, Jan 1st 1970 at 00:00 GMT). This is, in essence, a signed 32-bit integer times 1000. The implementation makes the choice to consider a numeric instance bound to this format specification invalid if:

* it is negative, or
* its result divided by 1000 is greater than 2^31 - 1.

This may, or may not be, a problem for you, YMMV. But if you actually plan to _use_ such a formatted value in one of your programs, I think it is useful to enforce these.
