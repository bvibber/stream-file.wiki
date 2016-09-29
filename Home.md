Welcome to the stream-file wiki!

Todo

* Empty.split method
* Use a special cursor item which gets split into new writes. Seek removes, searches, reinserts.
* Replace write and read terminology
* Keep track of read and write heads
* Read should happen and looop from the item
* Use iterators: for(let item of this.readCursor) { if(item.start >= end) break; ... }
* Use native promise
* Touched timestamp and gc 
* Remove replace method
* Clean up insert
* Fix up the using code
* Keep a cursor of the current write position so don't have to keep searching it
* Enforce adjacency invariant
* Enforce empty continguousness invariant
* Maybe replace the foreach stuff with iterables 
* Rewrite the ugly dowritebytes in cachepool
* encapsulate the buffer types in th pool, expose only read and write methods on pool
* accept both buffers and strings for write
* read returns buffer
* don't really need double linked list, just optimize a tail and cursors. Go single link on items.