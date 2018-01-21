Think of this as a "reading list" for this project. It'd be helpful to include some salient points on each one.
## Bitmap Indexing
- **BBC/WAH/PAC**: Wu, et al. [*Notes on Design and Implementation of Compressed Bit Vectors*](https://sdm.lbl.gov/~kewu/ps/PUB-3161.html)
- **VAL**: Guzun, et al. [*A Tunable Compression Framework for Bitmap Indices*](http://cs.pugetsound.edu/~dchiu/research/Papers/guzun-ICDE2014.pdf)
## Operating Systems
- Silbershcatz et al. *Operating System Concepts*, 9th ed.
This provides a good general description of the fundamental components of computer systems (processes, threads, locks, etc.)
- CS475
## Distributed Systems
### General
- Van Steen/Tanenbaum: [*Distributed Systems*](https://www.distributed-systems.net/index.php/books/distributed-systems-3rd-edition-2017/), 3rd ed.
- Tanenbaum, *Distributed Operating Systems*. This is a bit easier to approach book than VS/T, but is not freely obtained.
- Silberschatz, Chap. 17
- DeCandia et al. [*Dynamo: Amazon’s Highly Available Key-value Store*](http://courses.cse.tamu.edu/caverlee/csce438/readings/dynamo-paper.pdf)
### Consistent hashing
This is a simple algorithm used in many distributed systems such as Dynamo/Voldemort and Chord.
- Karger et al. [*Web Caching with Consistent Hashing*](http://www8.org/w8-papers/2a-webserver/caching/paper2.html) (this is a watered-down version of their research paper on it)