# SubstituteImage

The SubstituteImage class is responsible for loading images, and creating a substitute graphic if that image fails to load.  Substitute images are constructed from a title, subtitle and list of authors, and require a style sheet for customisation of its appearance.

Refer to the [Bookshelf with Substitutes Images](http://curtin-library.bitbucket.org/virtual-bookshelf/examples/bookshelf-substitutes.html) ([source](https://bitbucket.org/curtin-library/virtual-bookshelf/raw/master/examples/bookshelf-substitutes.html)) example for a css file suited to displaying 200 pixel-high images.

## new VirtualBookshelf.SubstituteImage(container, image, colorSeed, title, subtitle, authors, options)

Loads the `image` URL and places it in the container.  If the image fails to load, or appears to be a dummy image, then it will use the other parameters for creating a substitute graphic:

- `colorSeed` The background of each image is coloured according to this number.  This is usually an index or ISBN.
- `title` The title
- `subtitle` (optional) Text to display below the title.
- `authors` (optional) An array of authors, shown at the bottom of the substitute image.
- `options.titleFontSize` Size of title in pixels
- `options.subtitleFontSize` Size of subtitle in pixels
- `options.subtitleMaxHeight` Maximum height of the subtitle in pixels.  If the subtitle is taller than this, the font size will be reduced.
- `options.authorsFontSize`
- `options.authorsMaxHeight` Maximum height of the author text in pixels.  If the author text is taller than this, the font size will be reduced.
- `options.boxShadow` CSS box-shadow value.  This is not used for old versions of Internet Explorer.
- `options.background` The background image.  The transparent parts of this image will reveal the `colorSeed` colour.