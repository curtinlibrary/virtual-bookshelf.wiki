Editing and Compiling
=====================

The source for the Virtual Bookshelf is in the project's `src` directory.  This contains a collection of .js files which can be compiled together using the [Google Closure Compiler][closure], to produce a minified `public/bookshelf.js`:

	cd src
	make

This will automatically download the latest [Closure][closure] jar using `curl`.  If for some reason this doesn't work, you can just download and extract closure into the `tools/closure` directory yourself (at the time of this documentation, version 2013/02/28 16:05 of Closure works).

A few other methods of compiling are available:

- `make debug` Checks the code with Closure, but then just concatenates the files to produce `public/bookshelf.js`.
- `make debug-opt` Compiles the code with advanced optimisations but uses debugging name mangling and pretty formatting.  Very useful for fixing JavaScript optimisation problems.
- `make debug-webkit` Similar to `make debug`, but the Webkit debugger presents each file separately instead of one big file.

[Google Closure](closure) will compile the code with advanced optimisations.  If you plan to edit the code, it is important you read Closure's documentation and understand the difference between how it interprets `object.key` and `object['key']`.

[closure]: https://developers.google.com/closure/compiler/