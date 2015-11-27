### Class `pal.Store(path)`

+ `path` {String} Path to data file.

Load a store from an existing file. See `Store.createWriteStream` for how to create such a file.

#### `store.getTimestamp()`

Get store creation timestamp.

#### `store.getNumValues()`

Get total number of values. If the store wasn't fully compacted, this might be greater than the actual number of active keys.

#### `store.getMetadata()`

Returns a buffer containing the store's metadata (if any).

#### `store.read(key, buf)`

+ `key` {Buffer} Key to get.
+ `buf` {Buffer} Destination buffer.

Copies bytes for a given key. Returns the number of bytes written, `-1` if the key wasn't found and `~N` if the buffer was too short (where `N` is the positive number of bytes by which it was short).

#### `store.createReadStream()`

Get a readable stream of all the store's keys and values (`{key, value}`).

#### `Store.createWriteStream(path, [opts])`

+ `path` {String} File path, where the file will be stored.
+ `opts` {Object} Options.
  + `metadata` {Buffer} Store metadata, accessible via `store.getMetadata`.
  + `compactionThreshold` {Number} Ratio of overwritten keys to active keys over which the store will be compacted (`1` is never compact). Defaults to `0.1`.
  + `noDistinct` {Boolean} Allow the last value written for a key to overwrite previous ones (or delete an existing key if `undefined` is passed as value). By default, an error is thrown when a duplicate key is encountered. 

Returns a writable stream which will create a store on `'end'`. It expects objects `{key, value}` (where both are `Buffer`s).