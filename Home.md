Welcome to the epub2nook wiki!

epub2nook is a bash script that optimizes all the epub files in the current directory for display on a Nook Simple Touch Reader from Barnes & Noble. It does this mostly by shrinking large images that are larger than the screen and constraining their palettes to 16 greyscale colors. The major benefit of this is that the files may take up much less of the device's limited disk space. It's a work in progress.

The name is slightly wrong, becuase the output is also an epub file. Currently it avoids overwriting the original by appending "nook" to the end before the extension, but this may change.

The tool currently requires **imagemagick**, **zip**, and **sed**.

ToDo
---
* Check each epub for duplicate files. Not sure how common this is.
* Change the html sed commands to only change filenames, not text.
* Change the syntax to take arguments, instead of blindly operating on all epub files.
* Ideally, use epubcheck to validate the result. This is slightly complicated because what I really care about is if I have added any more warnings, ignoring those that existed already.
* Currently, the script doesn't handle css, db, dfont, epub (for a preview chapter), ncx, opf, otf, plist, ttc, ttf, txt, xml, or xpgt files that are found inside an epub. However, these are all file types that I have observed.
* I have not observed svg files, but the OPS spec does allow them. If these are encountered, [scour](http://www.codedread.com/scour/) might be a good tool to use.
* I have not experimented with different compression levels for zip, or with different file formats than png. A tool like [optipng](http://optipng.sourceforge.net/) might be useful here, depending on the default settings of imagemagick.
