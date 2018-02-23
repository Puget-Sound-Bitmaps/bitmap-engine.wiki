## Overview
The purpose of this page is to describe the distributed querying process as well as the necessary structures for doing so.
## DBMS
The DBMS passes a query message to the master process in this form. Point queries look like
```
P:vid
```
while range queries are of the form
```
R:R_1[&R_2[&...]]
```
where `R_i` is a range of vector IDs.
## Master
### Point queries
Point queries are resolved with a single remote procedure call to the machine containing the vector id. The master process passes the result to the DBMS.
### Range queries
1. Split query message based on `&`, obtaining the set `R = {R_1, R_2, ..., R_n}`
```
for r in R:

```
2. In a random, round-robin, or bandwidth-considerate way, delegate a new COORDINATOR slave and pass it `R`.
3. If the coordinator crashes, repeat 2 with a new COORDINATOR.
## Slave