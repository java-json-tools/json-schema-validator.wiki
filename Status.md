## What is supported

All section 5 of the draft is supported, apart from the limitations mentioned below. This includes:

* union types (in <tt>type</tt> _as well as_ in <tt>disallow</tt>),
* full dependencies,
* "multiple extends" (ie, an array of schemas),
* tuple/non-tuple validation for arrays,
* <tt>$ref</tt> (however, see below) <b>with loop detection</b>,
* formats (but limited, see below),
* enums,
* etc etc.

All in all, quite a complete implementation.

## Limitations

### Currently no support at all for...

The <tt>default</tt> keyword is likely never to be supported since this API is about validation only. Similarly, <tt>description</tt> will be happily ignored.

<b>However</b>, you <i>can</i> validate against schemas containing these keywords -- and even arbitrary keywords not part of the JSON Schema spec. They will be ignored, however. (this is not the case with 0.4.x, where unknown keywords raise a schema validation error -- this is a limitation of this version).

### URI support and <tt>$ref</tt>

The draft says <tt>$ref</tt> can be any URI. You can register URI handlers for <b>any</b> scheme. The only URI scheme supported natively is <tt>http</tt>. These are supported natively:

* <tt>#/some/path</tt> (a JSON Pointer applying to the currently active schema);
* <tt>http://some.location/path/to/schema</tt> (a schema accessible on the Internet);
* <tt>http://some.location/path/to/schema#/path/into/schema</tt> (same as above, but specifying a pointer within the downloaded schema).

JSON Pointer-only references will also work correctly for downloaded schemas (the refs will then be relative to that schema, not the schema you registered initially). But not all relative URIs (ie, URIs without a scheme) are supported, see below.

### <tt>color</tt> and <tt>style</tt> format specifications

These format specifications aim to validate respectively a CSS 2.1 color and style. In O.4.x, they are a mix of regexes and whatever information I could gather on CSS -- not much. On master (and in 0.5.x), the situation is already much better, but at the expense of a _lot_ more dependencies, hence the current plan to split <tt>format</tt> support into its own package.

### Limits on <tt>m{in,ax}Length</tt> and <tt>m{in,ax}Items</tt>

In a schema, these enforce resp. the minimum/maximum length of a string instance, and the minimum/maximum number of items of an array instance. The implementation won't accept any values for these which are greater than <tt>Integer.MAX_VALUE</tt>, that is... 2^31 - 1. You don't have JSON documents <i>that</i> big, do you? Well, OK, some modern NoSQL databases may have JSON data as large, if not even larger. <i>(note: this will also turn out to be an "issue" with <tt>m{in,ax}Properties</tt> when draft v4 is out there -- but draft v4 has other problems, see below)</i>

Numeric instances (integers and numbers) are another story, see below.

## What the draft doesn't say explicitly, but which is implicit, and is implemented

(for some definition of "implicit")

### Unknown keywords in schemas

Unknown keywords in schemas raised an error with versions 0.4.x and below. However, they are now ignored -- but logged anyway at the warning level.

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

What happens here is that the JSON spec itself doesn't specify a range limit for numeric instances, and neither does the JSON Schema draft. These three keywords therefore theoretically apply to arbitrarily large numbers and/or numbers with an arbitrarily large precision. Although Javascript limits itself to 64-bit IEEE 754 floating point numbers, and although JSON has Javascript in its acronym (recall: JSON means <i>JavaScript Object Notation</i>), it doesn't mean JSON is used only with JavaScript. Consider [MongoDB](http://www.mongodb.org/), for example.

Therefore, the implementation chooses to use Java's BigDecimal for numeric instance validation, and falls back to <tt>long</tt> if both the schema keyword value <i>and</i> the instance value fit into this type. For decimal validation however, rounding has to be taken into account... And rounding means rounding errors, which means inaccuracies, which means wreaking havoc to the <tt>divisibleBy</tt> check in particular. I don't like inaccuracy, so, for decimal numbers, BigDecimal it is and it will likely remain so for the foreseeable future.

### Regex support: ECMA 262, and the real definition of "matching"

The draft is quite clear that regexes should conform to ECMA 262. <b>This rules out <tt>java.util.regex</tt> entirely</b> (for instance, possessive quantifiers, like in <tt>a++</tt>, are legal in Java, but are not supported by ECMA 262). The only Java library (that I know of) in existence which is able to process ECMA 262 regexes is Rhino and its Javascript engine. This project uses it for that very reason (and, again, I don't like inaccuracy).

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
// Email address: at least a @, followed by everything but a dot one or more times, followed by a dot
{
    "format": "email",
    "pattern": "@[^.]+\\\\."
}
```

This is enough, since the format validators themselves will ensure that the inputs are well formed.

### <tt>utc-millisec</tt> validation

This format specification is said to be the number of milliseconds since epoch (that is, Jan 1st 1970 at 00:00 GMT). This is, in essence, a signed 32-bit integer times 1000. The implementation makes the choice to consider a numeric instance bound to this format specification invalid if:

* it is negative, or
* its result divided by 1000 is greater than 2^31 - 1.

This may, or may not be, a problem for you, YMMV. But if you actually plan to _use_ such a formatted value in one of your programs, I think it is useful to enforce these.

### [JSON Pointer](http://tools.ietf.org/html/draft-ietf-appsawg-json-pointer-01)

JSON Pointer aims at describing a unique way to address specific "paths" (for lack of a better word) within a JSON document. 0.4.x supports an old version of the draft (in which the / was "URI-escaped"), but the master branch has switched to the latest draft, which only requires that ^ and / be escaped (by ^) _within reference tokens_. This makes JSON Pointers unambiguous, and this is a _huge_ win for the specification.

### Relative URIs

This is a severe limitations with the current stable version (0.4.x) and master as well: relative URIs, such as <tt>a/b/c#/d/e</tt>, are currently not supported. This is being actively worked on.

## draftv4: disappearance of <tt>integer</tt>

As the draftv4 proposal currently stands (it is available on github: see [here](https://github.com/kriszyp/json-schema.git)), the <tt>integer</tt> "type" disappears, and it is replaced with:

<pre>
"type": "number",
"divisibleBy": 1
</pre>

<b>This is a personal opinion</b>, but here goes: this change makes <b>no sense at all</b>. Why:

* integer data is more common in JSON today than decimal data;
* recognizing a numeric instance is now slower, since you have to do _two tests_ to see if it is an integer;
* unless your language has an API which supports decimal numbers with arbitrary precision (_and the JSON API you use supports this as well_), you can wrongly validate invalid data.

This is why I currently make the choice not to support this aspect of draft v4 at all, and hope that its writers see the light and revert that misguided change.