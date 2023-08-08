# Carousel

A carousel displays a series of items using a 3D-like carousel effect.  Each item may be constructed from any HTML elements, as long as they can be correctly scaled by modifying the `width` and `height` CSS values of the top element.  Some browsers like Chrome, Safari and Firefox use accelerated effects that do not have these restrictions, so be sure to test your page in older browsers like Internet Explorer 9.

If you would like to display anything more complex than an image, you will want to use a [Bookshelf][].

## new VirtualBookshelf.Carousel(element, options)

Creates a carousel-style bookshelf in `element`.  The Carousel can use all options used by the 2D [Bookshelf][], and also:

- `options.tilt` Adjusts the angle that the carousel is viewed from.  Default 0, meaning the base of all items is on the same level.
- `options.perspective` Modifies how exaggerated the carousel shape is.  Default 1.
- `options.fade` Adjusts how fast items fade out as they move toward the back.  Default 0.1.

Unlike the [Bookshelf][], you will normally need to adjust the view options to make a Carousel fit inside its containing element.

## carousel.remove()

Remove the carousel from its parent element.  All timers and other event listeners will be correctly removed.

## carousel.refresh()

You should call this whenever the parent element or an item changes size.

## carousel.step(dir)

Step this many items either right (+1) or left (-1).


[Bookshelf]: Bookshelf