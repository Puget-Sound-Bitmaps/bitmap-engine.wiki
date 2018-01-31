# Master node
- Bitmap Query processing
- Routing to slaves (in a hopefully optimal way)
- Construct message for slaves.
# Slave node
- Perform query on its requested vector.
# DBMS
- Convert SQL query into bitmap query.
- Take bitmap result, read data from disk block, return.