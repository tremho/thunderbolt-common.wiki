
### StackLayout

A StackLayout can have elements aligned within itself.

In Nativescript, the StackLayout can have alignments
For a Vertical stack, the alignments left, center, and right apply. `horizontal-alignment1
For a Horizontal stack, its top, middle, bottom. `vertical-alignment`

We can do this in HTML by using flexbox layout instead of simple div and using the align-self property
Some futzing around is necessary to determine if we are a client within a flex container or not, and if so, apply alignment.
Also, stretch for a column in a horizontal stack w/vertical alignments requires setting line-height to the height of the container.

##### For NativeScript
Since we are modeling after {N} behavior, all we need to do is read the align properties and apply them as {N} alignment equivalents in the right places.

#### Behaviors of StackLayout

- Horizontal stacks require an explicit height or they will not appear (in mobile). (Possible TODO: apply a default height:0 to riot implementation to mimic this limitation and avoid cross-platform confusion?)

- A horizontal stack element will act as align=stretch by default in {N} and align=top in riot. (Possible TODO: apply a default verticalAlignment: top to {N} implementation)

----------------

### Flexbox




