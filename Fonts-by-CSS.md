I'm checking for verification from others on the {N} Slack channel, but it appears that Nativescript will only allow the fontFamily property to be changed via CSS (and possibly fontStyle as well)

If this remains true, then we should change our font loading scheme to be an info file + the .ttf (or whatever) font file.

The info file will translate directly into a class definition like this

CondensedItalic.info

family: Helvetica, Arial
style: italic
variant: condensed
src: fontfile.ttf


.font-CondensedItalic {
   font-family: "Helvetica, Arial"
   font-style: italic
   font-variant: condensed
}

We'll define a pseudo-property "font-name" so we can set it without confusion with font-family.
Then when we specify font-name (fontName) = "CondensedItalic" and this will add this to the class list after removing any previous font class name.
