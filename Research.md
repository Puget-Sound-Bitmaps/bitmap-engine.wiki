Think of this as a "reading list" for this project. It'd be helpful to include some salient points on each one.
## Bitmap Indexing
- **BBC/WAH/PAC**: Wu, et al. [*Notes on Design and Implementation of Compressed Bit Vectors*](https://sdm.lbl.gov/~kewu/ps/PUB-3161.html)
- **VAL**: Guzun, et al. [*A Tunable Compression Framework for Bitmap Indices*](http://cs.pugetsound.edu/~dchiu/research/Papers/guzun-ICDE2014.pdf)
## Operating Systems
- Silbershcatz et al. *Operating System Concepts*, 9th ed.
This provides a good general description of the fundamental components of computer systems (processes, threads, locks, etc.)
- CS475
## Linux/Unix
- Kerrisk, *The Linux Programming Interface*. A comprehensive description of what it says it's on that may just subsume other (programming, esp.) resources suggested here.
## Network/Interprocess Programming
- [*Beej's Guide to Network Programming*](http://beej.us/guide/bgnet/) is very helpful for understand sockets and the C socket library.
- [An Introductory 4.4BSD Interprocess Communication Tutorial](https://docs.freebsd.org/44doc/psd/20.ipctut/paper.pdf)
- [Socket programming in C on Linux – tutorial](http://www.binarytides.com/socket-programming-c-linux-tutorial)
- Kerrisk, Chap. 56
### Remote Procedure Call
- (Start here) [Jeff Bezanson's RPC Tutorial](https://www.cprogramming.com/tutorial/rpc/remote_procedure_call_start.html)
- [Oracle ONC+ Developer's Guide](https://docs.oracle.com/cd/E23824_01/html/821-1671/docinfo.html#scrolltoc)
## Distributed Systems
### General
- Van Steen/Tanenbaum: [*Distributed Systems*](https://www.distributed-systems.net/index.php/books/distributed-systems-3rd-edition-2017/), 3rd ed.<br>
This is a high-level and theoretical overview of distributed systems. Applicability is thus not immediately visible but still contains many essential notes and references. Should look to this in later stages of design once the basic concepts are well-understood.
- Tanenbaum, *Distributed Operating Systems*.<br> This is a bit easier to approach book than VS/T, but is not freely obtained.
- Silberschatz, Chap. 17<br>
Describes DS through the lens of OS, but also covers networking and gives an extended distributed filesystem example.
- DeCandia et al. [*Dynamo: Amazon’s Highly Available Key-value Store*](http://courses.cse.tamu.edu/caverlee/csce438/readings/dynamo-paper.pdf) <br>
This paper describes the architecture of Dynamo. It uses various tricks of the trade such as consistent hashing and Merkel trees to optimize its scalability and performance. A good concentrated look
### Consistent hashing
This is a simple algorithm used in many distributed systems such as Dynamo/Voldemort and Chord.
- Karger et al. [*Consistent hashing and random trees*](https://dl.acm.org/citation.cfm?id=258660) (this is the research paper)
- Karger et al. [*Web Caching with Consistent Hashing*](http://www8.org/w8-papers/2a-webserver/caching/paper2.html) (this is a watered-down version of the research paper)
- Tom White. [*Consistent Hashing*](http://www.tom-e-white.com/2007/11/consistent-hashing.html) (a blog post that provides a concise overview as well as a Java code sample)
- Lamping and Veach. [*A Fast, Minimal Memory, Consistent Hash Algorithm*](https://arxiv.org/abs/1406.2294)