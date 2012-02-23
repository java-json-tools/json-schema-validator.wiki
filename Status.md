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

<b>However</b>:

* you <i>can</i> validate against schemas containing these keywords -- by default, they will be acknowledged for but ignored;
* if you disable schema validation altogether (do it at your own risks!), you can even insert arbitrary keywords into the mix. But you do so at your own risk!

### URI support and <tt>$ref</tt>

The draft says <tt>$ref</tt> can be any URI. You can register URI handlers for <b>any</b> scheme. The only URI scheme supported natively is <tt>http</tt>. These are supported natively:

* <tt>#/some/path</tt> (a JSON Pointer applying to the currently active schema);
* <tt>http://some.location/path/to/schema</tt> (a schema accessible on the Internet);
* <tt>http://some.location/path/to/schema#/path/into/schema</tt> (same as above, but specifying a pointer within the downloaded schema).

JSON Pointer-only references will also work correctly for downloaded schemas (the refs will then be relative to that schema, not the schema you registered initially). But not all relative URIs (ie, URIs without a scheme) are supported, see below.

### <tt>color</tt> and <tt>style</tt> format specifications

These format specifications aim to validate respectively a CSS 2.1 color and style. Unfortunately, the best candidate I have found for parsing CSS, [jStyleParser](http://cssbox.sourceforge.net/jstyleparser/), is not available on maven...

So, it is right now a mix of regexes and whatever information I could gather on CSS -- not much.

<b>UPDATE</b>: on master, CSS color validation is now complete. Style, not yet. An issue is that the <tt>format</tt> keyword is scheduled for removal (reappearance?), which means it may have to be split from the core.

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

### <tt>$ref</tt> syntax checking

The draft doesn't say it, and in fact, the schema itself doesn't enforce it, but it is obvious that <tt>$ref</tt> doesn't make any sense in combination with other keywords. This implementation makes the choice of considering schemas with <tt>$ref</tt> and at least another keyword in it as invalid, with one exception for draft v3 schemas. Consider this:

```json
    "properties": {
        "p": {
            "$ref": "something",
            "required": true
        }
    }
```

This is the only exception to the rule.

<b>UPDATE:</b> this is no longer true in <tt>master</tt> (it is true, however, for 0.4.x); after a discussion, it appears that the above reasoning is misled. When <tt>$ref</tt> is present, it should be considered by itself alone and other keywords ignored. However, one point remains to be cleared. Consider the following schema:

```json
    {
        "$ref": "something",
        "required": "no, sir"
    }
```

The value of the <tt>required</tt> keyword is clearly illegal. However, should the _schema_ be considered illegal?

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
// Email address: at least a @, followed by everything but a point one or more times, followed by a dot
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

### [JSON Pointer](http://tools.ietf.org/html/draft-pbryan-zyp-json-pointer-02)

JSON Pointer aims at describing a unique way to address specific paths within a JSON document. It has been very carefully written to use fragments in a smart way. The next JSON Schema draft will require JSON Pointer support. For instance, this URI:

<pre>
http://json-schema.org/draft-03/schema#
</pre>

is to be separated in two parts: the non fragment part (<tt>http://json-schema.org/draft-03/schema</tt>) and the fragment part (<tt>#</tt>). And <tt>#</tt> is the JSON Pointer pointing to the root of the document. If the URI is:

<pre>
http://some.other.host/xxxx/theschema#/schema1
</pre>

then it means that the JSON schema to use is the JSON document at path <tt>#/schema1</tt> starting from the JSON document located at <tt>http://some.other.host/xxxx/theschema</tt>.

The best part: it can actually address _all_ of a JSON document. For instance, the following property names are perfectly valid in a JSON document, and the JSON Pointer spec allows to address all of them:

* an empty property name (yes, it _is_ valid, and it also means that <tt>#</tt> and <tt>#/</tt> are <b>NOT</b> the same path);
* <tt>/</tt>, <tt>%</tt> and <tt>#</tt>;
* <tt>.</tt> and <tt>..</tt> (this is why JSON Pointers are never relative);
* a space alone, or several spaces.

The implementation has very solid support for JSON Pointer, and you can use it to address all possible paths in any JSON document. (although it is really only used to address pointers into schemas currently, the implementation is also used to display pointers in validation reports)

### Relative URIs

But you first have to be able to find the corresponding document... And this is why the implementation today considers a URI such as <tt>a/b/c#/d/e</tt> as <b>invalid</b>: it just does not allow to locate a schema <b>at all</b>. _Where_ is <tt>a/b/c</tt>?

Maybe this limitation will be lifted one day. But right now I just don't see the use for such URIs for schema identification! They just cannot identify anything if you don't know the context...

In short: support is there for all absolute URIs as long as you write a <tt>URIHandler</tt> for it, and JSON Pointer. Relative URIs which are <b>not</b> JSON Pointers are <b>not</b> supported.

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