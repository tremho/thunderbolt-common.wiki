
### StackLayout

A StackLayout may be declared as either 'horizontal' or 'vertical' orientation.  default orientation is vertical.

A StackLayout can have elements aligned within itself. 

StackLayout is modeled after the StackLayout of Nativescript. Think of it like a `<div>` or a `<span>` section in classic web design.

#### Behaviors of StackLayout

- Horizontal stacks require an explicit height or they will not appear (in mobile). (Possible TODO: apply a default height:0 to riot implementation to mimic this limitation and avoid cross-platform confusion?)

- A horizontal stack element will act as align=stretch by default in {N} and align=top in riot. (Possible TODO: apply a default verticalAlignment: top to {N} implementation)

#### Properties of StackLayout

- `orientation` -- _horizontal_ or _vertical_

#### Alignment Properties of StackLayout children

- `align` or `alignment` -- _left_, _right_, _center_, _top_, _bottom_, _middle_ (use the values appropriate to the orientation)
----------------

### FlexLayout

The FlexLayout is based on the Flexbox CSS concept, and the Nativescript FlexboxLayout container.
Please see documentation for [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) and [FlexboxLayout](https://blog.nativescript.org/a-quick-introduction-to-flexbox-in-nativescript/)

#### Behaviors of FlexLayout

In Mobile, certain items may assume a 'stretch' appearance by default where they do not for desktop.  
Some features, such as the use of 'flexFlow' and 'space-evenly' will work for desktop, but fail under Nativescript.

#### Properties of FlexLayout

- `flexDirection` -- _row_ or _column_.  A horizontal flex layout uses _row_, a vertical layout uses _column_
- `flexWrap` -- _nowrap_(default), _wrap_, _wrap-reverse_
- `justifyContent` -- _flex-start_, _flex-end_, _center_, _space-around_, _space-between_
Note that "space-evenly" is also supported for desktop only but will throw an error under Nativescript.
- `alignItems` -- _flex-start_, _flex-end_, _center_, _baseline_, _stretch_
- `alignContent` -- _flex-start_, _flex-end_, _center_, _space-around_, _space-between_, stretch

Note that `flexFlow` shorthand is not supported, although it will work locally for desktop mode.

#### Properties of FlexLayout children
- `order` - ordinal number of position in group
- `flexGrow` - relative amount this child is allowed to grow to fill space compared to siblings
- `flexShrink` - relative amount this child is allowed to shrink to allow group to fit space compared to siblings
- `alignSelf` - exception to the container's 'alignContent' setting (if any) for this child, forcing this child to align its own way.

----------------

### GridLayout

Implements a grid layout with most grid-like features, albeit with some modified syntax in some cases

Note that the 'independent positioning context' test doesn't work on mobile because a) only left and top are available for {N} and they
don't apply here because they only work on an AbsoluteLayout. It's possible to achieve this type of effect in {N} but it is done quite differently and needs to be done post-migration or with a custom component.


