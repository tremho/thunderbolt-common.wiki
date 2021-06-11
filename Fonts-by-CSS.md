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


----
### TBFT Files

Let's combine one or more font info declarations into a single info file.  We'll give it the extension .tbft or .tbf

This file has the following format.  One or more blocks of this form:

FontName: <assigned name>
Family: <family name>
Appearance: <combination of these keywords: bold | italic | oblique | oblique <angle> | (semi-| ultra-)condensed | (semi-| ultra-)expanded)


The 'Family' is the font-face name, and can refer to a system font or a loaded font.

Each block is used to create an f-<fontName> class.
When enumerating, a map is used to track associations of families to names.  

If a loaded font is not mapped to a name, it is flagged as a warning/error.

If a font name references an unknown family, a warning is issued.

If a font name does not list at least family known to each target, a warning is issued.




