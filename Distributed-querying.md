## Overview
The purpose of this page is to describe the distributed querying process as well as the necessary structures for doing so.
## DBMS
The DBMS passes a query message to the master process in this form. Point queries look like
```
P:vid
```
while range queries are of the form
```
R:R_1[<op>R_2[<op>...]]
```
where `R_i` is a range of vector IDs and `<op> ∈ {&, |}`. The DBMS will pre-process the query, passing the master process a pointer to 2-length arrays (upper and lower bounds of each range) and an array of op characters.
## Master
### Point queries
Point queries are resolved with a single remote procedure call to the machine containing the vector id. The master process passes the result to the DBMS.
### Range queries
1. Associate each vector id in the ranges with the machine they're on and sort. In Pythonese:
```
res := []
for r in R:
    sublist := []
    for vec in r:
        res.append((consistent_hash(vec), vec))
    sublist.sort()
    res.append(sublist)
```
where `consistent_hash` maps vector IDs to slave IP addresses. Since we handle the query one vector/machine at a time, by handling the query in machine order we're minimizing the number of RPCS that actually need to be made.

2. In a random, round-robin, or bandwidth-considerate way, delegate a new `COORDINATOR` slave and pass it `res`.

3. If the coordinator crashes, repeat 2 with a new `COORDINATOR`.

## Slave
There are 2 types of slaves, coordinators and handlers.
### `COORDINATOR`
The coordinator takes the list of lists `(machine, vec_id)` tuples, `res`, from the master.
```
/* Globals */
failed_slaves
vector_array
mutex_lock

function query(res, op):
    failed_slaves := []
    num_threads := len(res)
    vector_array := word[num_threads]
    for list in res:
        Spawn new thread of the handler_call function, passing global_vector_array index and list
    Join all threads
    if any slaves failed: return failed_slaves
    v := 0xffffffffffffffff
    for v[i] in vector_array:
        v = op[i](v, v[i])
    return v


function handler_call(index, current_machine_vec):
    client := clnt_create(current_machine_vec.machine, ...)
    result := handle_query_rpc(machine_vec_list, 0x0, client)
    if timeout or result.failed_machine != NULL:
        lock(mutex_lock)
        failed_slaves += result
        unlock(mutex_lock)
    /* otherwise, it succeeded */
    vector_array[index] := result.vector

```
### `HANDLER`
```
function handle_query_rpc(current_machine_vec, result, ...):
    while current_machine_vec.machine = this machine:
        result |= get_vector(current_machine_vec.vec)
        current_machine_vec = current_machine_vec->next
    if current_machine_vec = NULL:
        return result in new query_return_value
    /* otherwise, pass on to the next client */
    result := compressUsingWAH_single_vector(result)
    client := clnt_create(current_machine_vec, result, ...)
    result := handle_query_rpc([current_machine_vec, result], client)
    if timeout or result.failed_machine != NULL:
        return current_machine_vec.name in new query_return_value
    return result
```
## Structures
A lot of the pseudocode above used Python-esque structures, but in C/RPC we need well-defined `struct`s.
### Machine-vector list (input to handler)
```
struct machine_vec_node {
    char *machine_addr;
    vec_id_t vector_id;
    struct machine_vec_node *next;
};

```
### Query result (returned by handler)
If the query failed, `failed_machine` denotes the machine that failed. Otherwise it is `NULL` and vector is the result of the query.
```
struct query_return_value {
    vec_t vector;
    char *failed_machine;
}
```
## Newstyle RPC
Since the handler call RPC takes more than 1 argument, be sure to run `rpcgen` with the `-N` flag.