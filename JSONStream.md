# JSONStream

The JSONStream is an implementation of the [Stream][] interface, for loading items from JSON files.

## new VirtualBookshelf.JSONStream(baseURL)

Creates a new JSONStream.

When the stream attempts to load a segment `id`, it will append that `id` to the `baseURL` to find the path.  For example, if a [bookshelf](Bookshelf) is constructed with `options.startSegment = "items.json"` and the `baseURL` is `http://example.com/`, it will load the file `http://example.com/items.json`.

The JSON file should contain an object with these attributes:

- `prev` The id of the previous segment.  This is appended to `baseURL` to find the path of the JSON file.
- `next` The id of the next segment.  This is appended to `baseURL` to find the path of the JSON file.
- `items` An array of item objects:
	- `item.image` The image URL
	- `item.link` (optional) <a> element href.
	- `item.target` (optional) <a> element target.  '_blank' will open the link in a new window.
	- `item.title` (optional) <img> element title.


## jsonStream.loadSegment(id, context, onload)

Implements [stream][Stream].loadSegment()

The JSON file to load is found by appending `id` to the `baseURL`.  `onload` is called once this file is asynchronously loaded.


## jsonStream.createItem(segment, index, context)

Implements [stream][Stream].createItem()

Creates the item at position `index` of the loaded segment's items.


[Stream]: Stream