
Page data is set for the page and there is a page reset and then and update so all the children get updated too

the children check for their page and if it was reset, they set text from their props, otherwise, from local bindings.

The problem with the scroll-view was that the children were looking to their immediate parent as the page, which of course, it might not be.

I swear this was working with a edit directly to simple-label

The solution was thus (in simple-label, and TODO: For all controls)

```
            onBeforeUpdate(props, state) {
              const page = cm.getPageComponent()
              const isReset = page && page.isReset()
              this.bound.text = isReset ? props.text : this.bound.text || props.text
              // console.log(this.root.tagName, 'onBeforeUpdate', props, state, this.bound)
            },
```

But, as the TODO: note above suggests, the next step was to make this more generic, and now it doesn't work anymore.

__This is your mission__
