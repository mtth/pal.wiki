### Class `pal.Store(path)`

+ `path` {String} Path to data file.

Load a store from an existing file. See `Store.createWriteStream` for how to create such a file.

#### `store.getTimestamp()`

Get store creation timestamp.

#### `store.getNumKeys()`

Get total number of keys.

#### `store.getMetadata()`

Returns a buffer containing the store's metadata (if any).

#### `store.read(key, buf)`

+ `key` {Buffer} Key to get.
+ `buf` {Buffer} Destination buffer.

Copies bytes for a given key. Returns the number of bytes written, `-1` if the key wasn't found and `~N` if the buffer was too short (where `N` is the positive number of bytes by which it was short).

#### `store.createReadStream()`

Get a readable stream of all the store's keys and values (`{key, value}`).

#### `Store.createWriteStream([opts])`

+ `opts` {Object} Options.
  + `metadata` {Buffer} Store metadata, accessible via `store.getMetadata`.
  + `path` {String} File path. If specified, the duplex stream will be piped to this file.
  + `noDistinct` {Boolean} Allow the last value written for a key to overwrite previous ones (or delete an existing key if `undefined` is passed as value). By default, an error is thrown when a duplicate key is encountered. 
  + `createStream` {Function} Stream factory function used to buffer value writes. Defaults to a pass-through stream keeping all values in memory.

Returns a duplex stream which will create a store on `'end'`. It expects objects `{key, value}` (where both are `Buffer`s).