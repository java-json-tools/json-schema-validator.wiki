## Already done

### Registering validators, and unregistering existing ones

As the JSON Schema specification is just a draft, it will be a useful feature to have. It will allow for instance to test planned changes in draft v4 (where, for instance, <tt>required</tt> is no more an attribute of a schema attached to <tt>properties</tt> but a first-level keyword).

Version 0.2 has the API in place to unregister and register validators for existing and/or non existing keywords. See [here](https://github.com/fge/json-schema-validator/wiki/Keyword%20registration%20example) for an example.

### "Subschema" validation

Ability to handle JSON Schemas presented as:

```json
{
    "schema1": { ... },
    "schema2": { ... }
}
```

and say we want to validate an instance against <tt>#/schema1</tt>.

### Robust [JSON Pointer](http://tools.ietf.org/html/draft-pbryan-zyp-json-pointer-02) addressing

The existing implementation handles each and every possible pointer: slashes in property names, empty property names, hashes in property names, spaces, etc etc.

### URI handling for all schemes

Right now only HTTP is builtin, but the API now allows to register URI handlers for any scheme you can think of.

Note, however, that relative URIs for which the relative part is <b>not</b> a JSON Pointer are considered illegal by this implementation (there's no way to tell _what_ they are relative to). See also the discussion page.

## Planned, but not done yet

### Logging

Work has just started... _One_ class has logging. One.

### "Fail fast" validation

Right now, validation will go as deeply as it can -- for instance it will check all items of an array even if the first one fails validation. Propose a mode which will make the validation fail at the first failing item.

### Faster numeric instance validation for <tt>long</tt>

Right now, <tt>divisibleBy</tt>, <tt>minimum</tt> and <tt>maximum</tt> always use Java's <tt>BigDecimal</tt> for accuracy reasons (see also the status page). However this can be shortened to a check with <tt>long</tt> if both the instance and the value of the keywords fit within this type.
