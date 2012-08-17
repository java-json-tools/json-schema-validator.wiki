## In 0.5

### <tt>$ref</tt> support rewrite

<tt>$ref</tt> only works for a few cases, try and generalize it more. Also handle correctly <tt>$ref</tt> in the presence of other keywords.

<b>DONE</b>, albeit with a few (common sense) limitations.

### Thread-safe validators

Enough said...

<b>DONE</b>

### Re-introduce missing features from 0.4.x, but not all

To be reintroduced:

* keyword registration,
* schema switching,
* fail-fast validation.

Draft v4 support is a next step but not just yet: there is still a lot of strife going on about what must really go in. I'll probably take the plunge and submit a draft for discussion.

### Stabilize user API

This is a given, but I am not there yet...

## And one or more from below

### SMILE/BSON support

To be considered... SMILE is a "binary JSON" format, BSON is MongoDB's own JSON representation.