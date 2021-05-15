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
  - √ is is possible to reposition all these files into .gen in the first place?
    - uh, yeah. we would need to change PageWriterNS to output to .gen/pages instead of pages. 
    - then register components from .gen/pages instead of pages is all
    - and index.html would need to change the stylesheet href to ./.gen/app.css and 
    - the build would need to change compileCSS so it creates it there.

##### 5/14
So nothing metioned above got started. Actually, that's not true.  I did reposition all the generated files to .gen, so that's cool and much cleaner. No need for a 'clean'.

I ran into Nativescript hell when I accidentally nuked my environment variables trying to set up an unrelated path.
Then I realized I needed to. update the Android SDK anyway because I was getting warnings about it being outdated, but when I went to do 
that I learned that the upstream open source project Homebrew links to is discontinued, so no update anyway.  The SDK manager wasn't working
at all.  So I nuked the whole thing and installed Android Studio and set that up with the proper environment vars, etc. and was set to be
good to go.  

But then I ran into another really weird problem with  js_parser.js failing in Generate Static Bindings, so android wouldn't run.  iOS would.  I found the problem was a failure to parse catch { statements and hacked my way around it in despair and horror, and got it sort of working again (but at such a heavy burden).

But then I found that things weren't coming across from the tens-template properly for some reason.  I finally realized that my CLI scripts for ExportNS are calling 'tns' instead of 'ns' and that was the cause... of all of it!!!

So late at night, I am finally ready to look at the responsive refactor for the menu bar.  Dusted off the resize event message stuff we had originally, but it won't suffice.  See the notes in the new cards.

