## Registering validators, and unregistering existing ones

As the JSON Schema specification is just a draft, it will be a useful feature to have. It will allow for instance to test planned changes in draft v4 (where, for instance, <tt>required</tt> is no more an attribute of a schema attached to <tt>properties</tt> but a first-level keyword).

<b>UPDATE:</b> Done! See [here](https://github.com/fge/json-schema-validator/wiki/Keyword%20registration%20example)

## Logging

Yes, that's right: no logging at all for now...

## "Fail fast" validation

Right now, validation will go as deeply as it can -- for instance it will check all items of an array even if the first one fails validation. Propose a mode which will make the validation fail at the first failing item.

## "Subschema" validation

Ability to handle JSON Schemas presented as:

```json
{
    "schema1": { ... },
    "schema2": { ... }
}
```

and say we want to validate an instance against <tt>#/schema1</tt>.


