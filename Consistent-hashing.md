Consistent hashing is a technique for mapping resources (in our case, bit vectors) to machines. The client will write a query involving vectors `v1, v2, ..., vn` and send it to the master node. The master will map each vector to its location (really a set of locations; it can pick one) and distribute the query across the machines that have that machine. There are two algorithms, Ring and Jump, that we have implemented for this system with ease.<br>
The advantage of consistent hashing over conventional hashing is that on average only `K/n` keys, where `K` is the number of keys and `n` the number of buckets, need to be remapped when we add or remove a cache. This provides us with a bit of fault/addition tolerance since the master node won't be kept busy for terribly long when the network changes.
## Ring
Ring is the classical CH algorithm introduced in Karger et al. It basically maps each machine (cache) to different points on a circle.
### Algorithm
```
For every cache_id...
```
### Implementation
Implemented by Sam.
## Jump
Implemented by Jahrme.