# Stream functions

A Virtual Bookshelf stream is an object which is responsible for loading 'segments' of items.  Each segment is identified by an id, which is usually a string or number.  Each segment refers to its previous and next segments by these ids.  These next or previous segments will be progressively loaded if they are within the [Bookshelf][]/[Carousel][]'s `options.preload` distance.

Any object is a 'stream' if it defines the `loadSegment` and `createItem` functions below.  You may choose to implement these yourself, or use the included [ArrayStream][] or [JSONStream][] types.

## stream.loadSegment(id, context, onload)

Called to asynchronously load a list of items.  `onload` must be called with the resulting segment object, containing these properties:

- `segment.prev` The id of the segment before this one.  Use undefined to indicate that there is no previous segment.
- `segment.next` The id of the segment after this one.  Use undefined to indicate that there is no next segment.
- `segment.length` The number of items in this segment.  `Stream.createItem` will be called for each index, 0 to length - 1.

`context` is the Carousel or Bookshelf that is requesting the segment.

## stream.createItem(segment, index, context)

This must create an item object, given a `segment` object (previously returned by onload in `Stream.loadSegment`) and item index position.  The item object contains the following properties:

- `item.element` The HTML or jQuery element for this item.  For a 2D [Bookshelf][] this can be anything.  For [Carousel][] displays the contents must be resizable using CSS width and height, otherwise it will not function correctly in all browsers.
- `item.width` (Carousel only) The width of the item in pixels.
- `item.height` (Carousel only) The height of the item in pixels.

If the item changes size after createItem returns, you should call `context.refresh()` to ensure that the new position is immediately recalculated.

[Bookshelf]: Bookshelf
[Carousel]: Carousel
[ArrayStream]: ArrayStream
[JSONStream]: JSONStream
