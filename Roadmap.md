## In 0.5

### <tt>$ref</tt> support rewrite

<tt>$ref</tt> only works for a few cases, try and generalize it more. Also handle correctly <tt>$ref</tt> in the presence of other keywords.

<b>DONE</b>

### Thread-safe validators

Enough said...

<b>DONE</b>

### Re-introduce missing features from 0.4.x, but not all

To be reintroduced:

* keyword registration,
* schema switching,
* fail-fast validation.

Draft v4 support is a next step but not just yet: there is still a lot of strife going on about what must really go in. I'll probably take the plunge and submit a draft for discussion.

<b>IN PROGRESS</b>: keyword registration is now possible.

### Stabilize user API

<b>DONE</b>, at last.

## And one or more from below

### SMILE/BSON support

To be considered... SMILE is a "binary JSON" format, BSON is MongoDB's own JSON representation.

### Untangle the <tt>type</tt>/<tt>disallow</tt>/<tt>extends</tt>/<tt>dependencies</tt> mess

These 4 keywords can potentially spawn other validators from within themselves. The draft is written like this... Try and find a more generic way to spawn validators: array and object validation in general also spawn validators.
