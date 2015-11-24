### class `pal.Store(path)`

+ `path` {String} Path to store file.

#### `store.get(key)`

+ `key` {Buffer} Key to get.

Returns bytes for a given key.

#### `store.copy(key, buf)`

+ `key` {Buffer} Key to get.
+ `buf` {Buffer} Destination buffer.

Copies bytes for a given key. Returns the number of bytes written, `0` if the key wasn't found and `-N` if the buffer was too short. (Much faster than `store.get`.)

#### `store.createReadStream()`

Get a readable stream of all the store's keys and values (`{key, value}`).

#### `Store.createWriteStream([opts])`

+ `opts` {Object} Options.
  + `path` {String} Optional file path. If unspecified, this function will return a duplex stream which can then be piped to another stream (e.g. a socket).
  + `noDistinct` {Boolean} Allow the last value written for a key to overwrite previous ones. By default, an error is thrown when a duplicate key is encountered. 

Returns a writable stream which will create a store on `'end'`. It expects objects `{key, value}` (where both values are `Buffer`s).