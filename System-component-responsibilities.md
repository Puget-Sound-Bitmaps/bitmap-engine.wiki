# Master node
- Bitmap Query processing
- Routing to slaves (in a hopefully optimal way)
- Construct message for slaves.
# Slave node
- If `COORDINATOR`: spawn threads to handle range query, `AND` results together.
- Perform query on its requested vector and input.
# DBMS
- Convert SQL query into bitmap query.
- Take bitmap result, read data from disk block, return.
