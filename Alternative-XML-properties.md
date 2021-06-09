## Alternatives to normal CSS names

There are some cases where Thunderbolt has defined aliases for properties normally known by other CSS names.

- align
- todo: find and list others

##### `background` vs. `backgroundSettings`

In CSS, the `background` property is an aggregate shorthand for multiple possible background settings.
However, in Nativescript, it's really just an alias for 'background-color'. Setting anything other than a recognized color to `background` will result in an error `cannot set value of null`

As a result, Thunderbolt supports the same semantics under the property `background-settings` (`backgroundSettings`).  Like `background` for CSS, this will parse and distribute the values given to the individual background properties.

