#### 5/12 Migrated to this wiki

last bits from tbTest journal:

##### So, what's next
- √ tool and indicator extensions
  - type property -> createExtensionType: invokes new type from mapped name.  Right now extensionTypes only contains Example => "ExampleIndicator"
  - extension is an extension of ToolExtension. LC event calls for setToPage, stateChange, press, release. consider interface instead.
  - √ registerToolExtension(name, module)
   -- __So Cool. This works.__<br/>
    - √ but I wonder if we shouldn't send toolInfo instead of component, or both?
    - ◊ would still be nice to have an interface: Declarations!
  
---
###### Just after midnight, 5/12
I should set up a project and wiki on Github and use that instead of this for these notes.

  
- Back Extensions
  - registered in appBack with registerExtensionModule(name, module)
  - called via extApi from front by name and args (w/promise return)
- target SCSS and emSize
- `clean` (remove riot files, app.scss, and .gen)  ___OR:___
  - is is possible to reposition all these files into .gen in the first place?
    - uh, yeah. we would need to change PageWriterNS to output to .gen/pages instead of pages. 
    - then register components from .gen/pages instead of pages is all
    - and index.html would need to change the stylesheet href to ./.gen/app.css and 
    - the build would need to change compileCSS so it creates it there.
