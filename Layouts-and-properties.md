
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

#### Properties of StackLayout

- `orientation` -- _horizontal_ or _vertical_
----------------

### FlexLayout

The FlexLayout is based on the Flexbox CSS concept, and the Nativescript FlexboxLayout container.
Please see documentation for [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) and [FlexboxLayout](https://blog.nativescript.org/a-quick-introduction-to-flexbox-in-nativescript/)


#### Properties of FlexLayout

- `flexDirection` -- _row_ or _column_.  A horizontal flex layout uses _row_, a vertical layout uses _column_
- `flexWrap` -- _nowrap_(default), _wrap_, _wrap-reverse_
- `justifyContent` -- _flex-start_, _flex-end_, _center_, _space-around_, _space-between_
Note that "space-evenly" is also supported for desktop only but will throw an error under Nativescript.
- `alignItems` -- _flex-start_, _flex-end_, _center_, _baseline_, _stretch_
- `alignContent` -- _flex-start_, _flex-end_, _center_, _space-around_, _space-between_, stretch

#### Properties of FlexLayout children
- `order` - ordinal number of position in group
- `flexGrow' - relative amount this child is allowed to grow to fill space compared to siblings
- `flexShrink` - relative amount this child is allowed to shrink to allow group to fit space compared to siblings
- `alignSelf` - exception to the container's 'alignContent' setting (if any) for this child, forcing this child to align its own way.

----------------



