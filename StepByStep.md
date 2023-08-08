# Step by Step

You must include both [jQuery][] and `bookshelf.js` in your page.  The [examples][] use a recent version of [jQuery hosted by Google][jQueryGoogle], but much older versions will also work.

	<head>
		...
		<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
		<script src="bookshelf.js" type="text/javascript"></script>
		...
	</head>

Add a `<div>` somewhere on the page, covering the area the bookshelf will be inserted.  It will need a unique `id` that will be referred to later.

	<body>
		...
		<div id="virtual-bookshelf" style="width: 700px; height: 300px"></div>
		...
	</body>

The Virtual Bookshelf needs to get a list of items from somewhere.  If you're comfortable with programming you could generate this list on a server or in JavaScript (see the [Stream][] API), but a simple bookshelf only requires an array of items:

	<script type="text/javascript">
		var books = [
			{
				title: 'The Adventures of Sherlock Holmes',
				image: 'http://covers.openlibrary.org/b/isbn/9780688107826-M.jpg',
				link: 'http://en.wikipedia.org/wiki/The_Adventures_of_Sherlock_Holmes'
			},
			/* ... more items ... */
		];
	</script>

When the page has loaded we're ready to create a bookshelf on that `<div>`.  Here we're creating a [Carousel][] type bookshelf.

	<script type="text/javascript">
		$(function() {
			var bookshelf = new VirtualBookshelf.Carousel('#virtual-bookshelf', {
				stream: new VirtualBookshelf.ArrayStream(books)
			})
		});
	</script>

The `stream` is the only required option when creating a bookshelf.  We're using the convenience class [ArrayStream][] to display the `books` array we previously declared.  See the documentation on [Bookshelf][], [Carousel][] or [Train][] for more options that will customise their appearance and behaviour.

[jQuery]: http://jquery.com/
[jQueryGoogle]: https://developers.google.com/speed/libraries/devguide#jquery
[examples]: Home
[Stream]: Stream
[Carousel]: Carousel
[Train]: Train
[Bookshelf]: Bookshelf
[ArrayStream]: ArrayStream