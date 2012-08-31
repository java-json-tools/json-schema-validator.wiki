## In 1.0

### Ability to register format specifiers

This would allow to separate the package cleanly. Formats defined by the draft but which nobody would use anyway could be ousted to a separate project entirely.

## In 0.6

### Better error messages

Right now, they are poor, to say the least.

Make a structured (JSON based?) validation message class containing all the necessary information.

<b>DONE</b>

### Strict RFC compliance mode for <tt>host-name</tt> and <tt>email</tt> format specifiers

Current versions choose to adopt the users' point of view: emails and hostnames should have a domain part. However, there is no requirement at all in the relevant RFCs that either have one. Introduce the ability to restore RFC compliance.

<b>DONE</b>

## And for the future...

### Android support

Android is a platform with many potential uses for such a library. Check compatibility, and see the cost to make the library fully compatible.

### Accepting input from other JSON libraries

Jackson is <b>the</b> library to use for anyone wanting to do JSON in Java, but there are plenty others. Design an interface of some sort so that people can transform their existing JSON data to <tt>JsonNode</tt>.

Probably required for the first item...

### Make some errors fatal

Example: in <tt>disallow</tt>, an unreachable <tt>$ref</tt> is encountered. This is normally an error, but the semantics of <tt>disallow</tt>, and the current implementation for that matter, may let this pass silently.

Try and make that a (controllable?) fatal error.

### Untangle the <tt>type</tt>/<tt>disallow</tt>/<tt>extends</tt>/<tt>dependencies</tt> mess

These 4 keywords can potentially spawn other validators from within themselves. The draft is written like this... Try and find a more generic way to spawn validators: array and object validation in general also spawn validators.

This potentially requires a complete change of the internals. Also, there is the difficuly that we want to keep the "keyword validators built by reflection" feature, which is _the_ accelerating feature of this library.
