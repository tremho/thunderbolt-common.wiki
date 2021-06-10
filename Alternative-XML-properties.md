## Alternatives to normal CSS names

There are some cases where Thunderbolt has defined aliases for properties normally known by other CSS names.

- `align`, `alignSelf`, `hAlign`, `vAlign`, `horizontalAlignment`, `verticalAlignment` 
The `align` or `alignSelf` property may contain one or both horizontal and vertical components, separated by either comma or space.
Otherwise, `hAlign` and `vAlign` may be defined independently
`hAlign` values are one of `left`, `center`, or `right`
`vAlign` values are one of `top`, `middle`, or `bottom`
`horizontalAlignment` and `verticalAlignment` are synonymous with `hAlign` and `vAlign`, respectively.


##### `background` vs. `backgroundSettings`

In CSS, the `background` property is an aggregate shorthand for multiple possible background settings.
However, in Nativescript, it's really just an alias for 'background-color'. Setting anything other than a recognized color to `background` will result in an error `cannot set value of null`

As a result, Thunderbolt supports the same semantics under the property `background-settings` (`backgroundSettings`).  Like `background` for CSS, this will parse and distribute the values given to the individual background properties.

You can also use the individual background properties in either XML markup or in CSS:

- __background-color__ 
- __background-image__ _see [asset notes](https://github.com/tremho/thunderbolt-common/wiki/assets)_
- __background-repeat__
- __background-position__ _note that if providing values, both must be provided._
- __background-size__ _note that if providing values, both must be provided._ also: _unsized Android images will be smaller than elsewhere, but sized images are consistent with the appearance of other platforms_

