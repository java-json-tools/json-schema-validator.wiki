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

There is a JSON Pointer implementation which <b>fully</b> obeys the draft. It handles each and every possible path: slashes in property names, empty property names, hashes in property names, etc etc. You name it, it has it.

## Planned, but not done yet

### Better URI handling

Right now only HTTP is supported, and the code is fragile. Change this completely by offering a mechanism to register mechanisms for URI retrieval, according to the scheme etc.

<b>Update</b>: the mechanism now exists to register new handlers for any scheme of your choice! The mechanics are tested already, now some more tests with real validation needs to be done.

### Logging

Work has just started... _One_ class has logging. One.

### "Fail fast" validation

Right now, validation will go as deeply as it can -- for instance it will check all items of an array even if the first one fails validation. Propose a mode which will make the validation fail at the first failing item.

### Faster numeric instance validation for <tt>long</tt>

Right now, <tt>divisibleBy</tt>, <tt>minimum</tt> and <tt>maximum</tt> always use Java's <tt>BigDecimal</tt> for accuracy reasons (see also the status page). However this can be shortened to a check with <tt>long</tt> if both the instance and the value of the keywords fit within this type.
