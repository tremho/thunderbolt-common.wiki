
#### Model data 
Data in the app may be contained within the app "Model".  The app model object may be accessed with `appCore.model`.  
It has the functions `setAtPath(path, value)` and `getAtPath(path)` where _path_ is a notation describing an entry in the model.  For example,
'SomeSection.name' defines a value assigned to 'name' within 'SomeSection'.  A section may be created with `model.addSection(sectionName, dataObject)` where _dataObject_ is a object with all the properties and values for that section.  Additional properties can be added to a section with `setAtPath(path, value, true)`, with the last boolean argument being used to force a new entry (or if the type of the property changes).  Without this `force` parameter, an exception is thrown for an unknown or mismatched property set.

#### Binding declarations
A component declaration in page markup defines a binding for its scope with the `bind` property, as in `bind="SomeSection.name"`.  This will bind the value from this location in the model to a locally bound value with the same name _(`name` in this example)_. Locally bound properties are contained within the component's `this.bound` object (the `bindingContext` for {N} components).  To bind under a different
name, use `bind="SomeSection.name as another"` which would make the value locally accessible as `bound.another` (or in markup syntax "$another").  

A bound value is updated whenever the model value is changed (via `setAtPath`).

####### Accessing bound data from the component
The component will be updated on an event triggered by a relevant model change.  It may then access it's locally bound property value
with `this.bound.property`, or `this.b('object.property')`. The `b` function is handy if the bound value is an object and you want to access a property of that object (or through recursively nested objects), as it will avoid throwing an error if the intermediate object(s) is undefined.
Of course, a component may also read from the model directly, with `this.com.getApp().model.getAtPath('some.path')` 

#### Page Data
Page data is set for the page and there is a page reset and then and update so all the children get updated too.
The children check for their page and if it was reset, they set text from their props, otherwise, from local bindings.

Page data is set with `appCore.setPageData(pageId, dataObject)`.  This will create initial data and/or update existing data and trigger a page  reset and update event.

Page data is bound to the `bound` object (bindingContext) as `data`.  To access a page property value, then, is via bound.data.<propertyName>.

Markup shorthand for this is via the $$ prefix, as in text="$$propertyName".  The "$$" prefix is separate from the "$" prefix which binds to the `bound` object properties directly, as in text="$label" 


Updates are handled in StdComp For all controls:

```
            onBeforeUpdate(props, state) {
              const page = cm.getPageComponent()
              const isReset = page && page.isReset()
              this.bound.text = isReset ? props.text : this.bound.text || props.text
              // console.log(this.root.tagName, 'onBeforeUpdate', props, state, this.bound)
            },
```

