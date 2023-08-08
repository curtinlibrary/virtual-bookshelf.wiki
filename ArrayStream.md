# ArrayStream

The ArrayStream is a simple implementation of the [Stream][] interface, for displaying a JavaScript array containing image items.

## new VirtualBookshelf.ArrayStream(array, options)

Each item in the `array` is an object containing these attributes:

- `item.image` The image URL
- `item.link` (optional) <a> element href.
- `item.target` (optional) <a> element target.  '_blank' will open the link in a new window.
- `item.title` (optional) <img> element title.

By default the items in the array will be looped forever.  You can disable this behaviour by supplying `options.looping = false`.


## arrayStream.loadSegment(id, context, onload)

Implements [stream][Stream].loadSegment()

`onload` will be immediately called with a segment representing the array of items.  `id` is ignored.


## arrayStream.createItem(segment, index, context)

Implements [stream][Stream].createItem()

Creates the item at position `index` in the original array.

[Stream]: Stream