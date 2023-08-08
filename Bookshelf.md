# Bookshelf

A Bookshelf is a sideways-scrolling display of items.  All items are the same size, and may contain arbitrary HTML.

## new VirtualBookshelf.Bookshelf(element, options)

Creates a 2D bookshelf in `element`.  The exact appearance and behaviour can be customised using `options`:

- `options.stream` An object that implements a [Stream][].  Must be provided.
- `options.itemAspect` The aspect ratio of an item (width / height).  Default 1, meaning the width and height are equal.
- `options.itemWidth` The width of an item in pixels.  The default is the item height multiplied by the aspect ratio.
- `options.itemHeight` The height of an item in pixels.  The default is the height of the containing element.
- `options.spacing` How far apart to position each item, as a multiple of the item width.  Default 1.
- `options.drag` How fast the shelf slows when 'thrown' by a user's mouse or touch.  Default 0.002 pixels/millisecond.
- `options.stepInterval` Automatically step to the next item every this many milliseconds.  Set to `undefined` to stop automatic stepping.  Default 3000, meaning every 3 seconds.  Stepping will temporarily pause while a mouse is moving over the top.
- `options.stepDuration` How long to spend moving to the next item.  Default 1000 milliseconds.
- `options.stepDirection` 1 to automatically move right, and -1 to move left.  Default 1.
- `options.preload` The number of additional items to load to the left and right.  If segments of items load too slowly then you may want to increase this.  Default 20.
- `options.rounding` Set to true to spring back to the nearest item when the user manually moves the display.  Default false.
- `options.maxThrowVelocity` Limit how fast a user can 'throw' the display with their mouse, finger, or prev/next buttons.  Default 4 pixels/millisecond.
- `options.maxThrowItems` Limit the number of items that can be passed by a throw.  Default Infinity.
- `options.onItemFocused` A function(item, segmentId, itemIndex) called whenever a new item is positioned in the middle.
- `options.startSegment` The initial segment id given to `options.stream.loadSegment`.  Default 0.
- `options.startItem` The item to initially focus on.  This may be an index into the initial list of items, or a function predicate that returns true on the item to focus.

## bookshelf.remove()

Remove the bookshelf from its parent element.  All timers and other event listeners will also be properly removed.

## bookshelf.refresh()

You should call this whenever the parent element or an item changes size.

## bookshelf.step(dir)

Step this many items either right (+1) or left (-1).

## bookshelf.stepPage(dir)

Step this many pages of items either right (+1) or left (-1).  Page stepping attempts only move by whole visible items, rather than the viewport width.



[Stream]: Stream