### class `pal.BinaryStore([opts])`

+ `path` {String} Path to store file.
+ `opts` {Object} Options.

#### `store._copy(key, buf)`

+ `key` {Buffer} Key to get.
+ `buf` {Buffer} Destination buffer.

Retrieves bytes for a given key. Returns the number of bytes written (or `-1` if the key wasn't found).


#### `store.createReadStream()`

Get a readable stream of all the store's keys and values (`{key, value}`).


#### `Store.createWriteStream([path,] [opts])`

+ `path` {String} Optional file path. If unspecified, this function will return a duplex stream which can then be piped to another stream (e.g. a socket).
+ `opts` {Object} Options.

Returns a writable stream which will create a store on `'end'`. It expects objects `{key, value}` (where both values are `Buffer`s).