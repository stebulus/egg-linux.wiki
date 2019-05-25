## Disk space

Building egg-linux [commit b660447][b660447] uses
* <abbr title='366384242 bytes'>350&nbsp;MB</abbr> in the `package` directory, for downloaded sources,
* <abbr title='about 2.7 billion bytes'>2.5&nbsp;GB</abbr> in the output directory (the `x` in `./hatch x`), for installed packages, and
* <abbr title='about 8.2 billion bytes'>7.7&nbsp;GB</abbr> in `$TMPDIR`, for unpacking sources and building them

So you should make sure you have about 11&nbsp;GB free space before running `hatch`.

The actual output &mdash; the content of `x/tree` after `./hatch x` &mdash; is 1.3&nbsp;GB.

[b660447]: https://github.com/stebulus/egg-linux/commit/b6604475c2d77a5c06dda6c4f0e95e36c872bd3e
