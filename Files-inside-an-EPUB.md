An EPUB file is just a zipped container with (essentially) webpages inside. This is a list of file types that can be found inside an EPUB, and what the script does, or could do with each of them.

A technical note: I am referring to files here by their extension, not necessarily by mimetype. I considered, for example, changing all the jpeg images to pngs, but leaving the extension intact and only modifying the mimetype in the OPS/OEBPS file. This would technically be correct, and would avoid having to change the HTML files at all, but could quickly get confusing, and I'm not sure if the nook would support such a scheme.

## .html, .xhtml, .htm
## .css
## .db
## .dfont
## .epub
for a preview chapter
## .ncx
## .opf
## .otf
## .plist
## .ttc
## .ttf
## .txt
## .xml
## .xpgt
## OPS, OEBPS

# Image Types
## .gif
## .jpg, .jpeg
## .bmp
## .svg
If these are encountered, [scour](http://www.codedread.com/scour/) might be a good tool to use.
## .png
A tool like [optipng](http://optipng.sourceforge.net/) might be useful here, depending on the default settings of imagemagick.
