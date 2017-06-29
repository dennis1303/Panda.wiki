Here the cache has been implemented with the help of a hashmap and a list.The cache class 'LRUCache' also encapsulates the information related to a cache, i.e., capacity.

The assumptions are as below:

1.LRU cache is represented by an LRUCache class object.
2.Pages to be loaded in and out of memory are being represented as integers simply.
3.The window of cache is represented as capacity(integer variable defined while constructor initialization) of the LRUCache object.
4.Each (k,v) pair write to cache memory is represented as put operation on the cache.
5.Each get operation on cache memory is represented as get operation on LRUCache class.
6.It is assumed that the put and get methods are being called by OS to load pages from disk to cache memory and to check availability of page in cache memory respectively.
