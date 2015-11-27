### Class `pal.Store(path)`

+ `path` {String} Path to data file.

Load a store from an existing file. See `Store.createWriteStream` for how to create such a file.

#### `store.getStatistics()`

Get store information, for example:

```javascript
{
  creationTimestamp: 124154232,
  numValues: 13891, // Total number of values in the store.
  indexSize: 92098, // Index size in bytes.
  dataSize: 9078324 // Data size in bytes.
}
```

#### `store.getMetadata()`

Returns a buffer containing the store's metadata (if any).

#### `store.read(key, buf)`

+ `key` {Buffer} Key to get.
+ `buf` {Buffer} Destination buffer.

Copies bytes for a given key. Returns the number of bytes written, `-1` if the key wasn't found and `~N` if the buffer was too short (where `N` is the positive number of bytes by which it was short).

#### `store.createReadStream()`

Get a readable stream of all the store's keys and values (`{key, value}`).

#### `Store.createWriteStream(path, [opts,] [cb])`

+ `path` {String} File path, where the file will be stored.
+ `opts` {Object} Options.
  + `metadata` {Buffer} Store metadata, accessible via `store.getMetadata`.
  + `loadFactor` {Number} Index load factor. Closer to `1` will yield a more compact index at the cost of more collisions. Defaults to `0.6`.
  + `noDistinct` {Boolean} Allow the last value written for a key to overwrite previous ones (or delete an existing key if `undefined` is passed as value). By default, an error is thrown when a duplicate key is encountered. 
  + `compactionThreshold` {Number} Only applicable when `noDistinct` is set. Ratio of active values to all values under which the store will be compacted (e.g. `0.9` would trigger compaction when 10% of values are orphaned). Defaults to `0.8`.
+ `cb(err)` {Function} Function called when the store has been created. If an error occurred, it will be passed as single argument.

Returns a writable stream which will create a store on `'end'`. It expects objects `{key, value}` (where both are `Buffer`s).