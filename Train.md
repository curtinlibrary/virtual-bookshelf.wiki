# Train

A Train displays a series of small items with one large focused item.  Each item may be constructed from any HTML elements, as long as they can be correctly scaled by modifying the `width` and `height` CSS values of the top element.  Some browsers like Chrome, Safari and Firefox use accelerated effects that do not have these restrictions, so be sure to test your page in older browsers like Internet Explorer 9.

If you would like to display anything more complex than an image, you will want to use a [Bookshelf][].

## new VirtualBookshelf.Train(element, options)

Creates a train-style bookshelf in `element`.  A Train can use all options used by the 2D [Bookshelf][], and also:

- `options.unfocusedScale` The relative size of unfocused items.  Default 0.2, meaning 20% the size of a large focused item.
- `options.unfocusedOpacity` The opacity of unfocused items.  Default 0.5.
- `options.transitionOverlap` When transitioning to a new focused item, this is the amount that those transitions overlap.  Default 0.15, meaning 15%.
- `options.transitionFade` Over what amount of the focus-transition is fading between unfocusedFade and fully opaque.  Default 0.2, meaning 20% of the transition.
- `options.focusedPosition` Where the focused item is.  Default 0.5, the center.  0.25 is middle left, and 0.75 is middle right.

## train.remove()

Remove the train from its parent element.  All timers and other event listeners will be correctly removed.

## train.refresh()

You should call this whenever the parent element or an item changes size.

## train.step(dir)

Step this many items either right (+1) or left (-1).


[Bookshelf]: Bookshelf