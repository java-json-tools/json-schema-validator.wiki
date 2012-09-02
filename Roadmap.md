## In 1.1

Not decided yet...

## Candidate features

Not necessarily in order!

### Nicer user API

Right now, the user API is rather messy, with plenty of methods named <tt>*Schema()</tt>, not all of which actually return a <tt>JsonSchema</tt> instance.

Find better names.

### Android support

Android is a platform with many potential uses for such a library. Check compatibility, and see the cost to make the library fully compatible.

### Accepting input from other JSON libraries

Jackson is <b>the</b> library to use for anyone wanting to do JSON in Java, but there are plenty others. Design an interface of some sort so that people can transform their existing JSON data to <tt>JsonNode</tt>.

Probably required for Android support...

### Make some errors fatal

Example: in <tt>disallow</tt>, an unreachable <tt>$ref</tt> is encountered. This is normally an error, but the semantics of <tt>disallow</tt>, and the current implementation for that matter, may let this pass silently.

Try and make that a (controllable?) fatal error.

### Untangle the <tt>type</tt>/<tt>disallow</tt>/<tt>extends</tt>/<tt>dependencies</tt> mess

These 4 keywords can potentially spawn other validators from within themselves. The draft is written like this... Try and find a more generic way to spawn validators: array and object validation in general also spawn validators.

This potentially requires a complete change of the internals. Also, there is the difficuly that we want to keep the "keyword validators built by reflection" feature, which is _the_ accelerating feature of this library.

### Improving performance of <tt>SchemaNode</tt>

Try and find a way to uniquely identify a node spawned from a schema using two strings: the locator of the container schema, and the path of that node into said schema. The difficulty comes from the fact that schema nodes spawned by object and array validation may not actually be proper paths into the schema.

When that info is available, it could be added into the validation message information as well.
