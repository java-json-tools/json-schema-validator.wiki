## In 0.5

### Looking for ideas!

Any issue opened will receive full attention: I have my uses, you have yours. Please submit issues!

### Complete ref handling rewrite

<tt>$ref</tt> only works for a few cases, try and generalize it more. Also handle correctly <tt>$ref</tt> in the presence of other keywords.

<b>IN PROGRESS</b>: <tt>$ref</tt> now has priority over all other keywords (which fixes a nasty bug with embedded <tt>$ref</tt>s in subschemas). But the vast majority of work still needs to be done.

## And one or more from below

### Format validators registration

The <tt>format</tt> keyword theoretically allows users to register their own formats. Allow that.

### Streaming validation

Right now the whole instance is read in memory before proceeding -- not a smart move if you want to validate really big stuff. Try and stream the process instead... Ouch. This means a redesign.
