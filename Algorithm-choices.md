## Distributed systems
- Distributed hashing, such as Chord. Picking one and going with it is a good early first step. Such algorithms are designed to be fault tolerant
## Bitmap indexing scheme
- We should start with the algorithms that have been implemented (BBC, WAH, VAL)
- It'd be best to decide on one and focus on implementing it. From the papers, it seems that WAH has better performance than BBC, and VAL may be better than WAH but is more complex. Since WAH is fairly simple, it may be best to go with that one.