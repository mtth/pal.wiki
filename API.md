### class `pal.Store(path, [opts])`

+ `path` {String} Path to store file.
+ `opts` {Object} Options.


#### `store.get(key, cb)`

+ `key` {Buffer} Key to get.
+ `cb(err, val)` {Function} Callback.

Retrieve a single key.


#### `store.createReadStream()`

Get a readable stream of all the store's keys and values (`{key, value}`).


#### `Store.createWriteStream([path,] [opts])`

+ `path` {String} Optional file path. If unspecified, this function will return a duplex stream which can then be piped to another stream (e.g. a socket).
+ `opts` {Object} Options.

Returns a writable stream which will create a store on `'end'`. It expects objects `{key, value}` (where both values are `Buffer`s).