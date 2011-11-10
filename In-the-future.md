## Reusable validators

This is a tough one, but it can be a HUGE time saver.

The plan is to make a validator cache accessible from whatever needs it, and this means quite a lot of classes. This probably means too that implementing this will require a refactoring.

Basically, to get it done, all validators must implement <tt>.equals()</tt> and <tt>.hashCode()</tt>, _and_ be reusable. Not an easy job.

For syntax validators, it is probably easier since the instance they must validate is passed to them as an argument. For keyword validators, not so much: some of them currently retain their state, which means this state must be taken into account.

## Section 6 of the draft

But first, understand that section and its implications...