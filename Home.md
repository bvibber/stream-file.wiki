Welcome to the stream-file wiki!

Todo

* tinyevents off looks buggy
* Use a special cursor item which gets split into new writes. Seek removes, searches, reinsert
* Touched timestamp and gc
* Fix up the using code
* Enforce adjacency invariant
* Enforce empty continguousness invariant
* Rewrite the ugly dowritebytes in cachepool
* don't really need double linked list, just optimize a tail and cursors. Go single link on items.