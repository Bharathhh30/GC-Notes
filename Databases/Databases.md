- [ ] SQL
- [ ] No SQL
- [ ] Database design
- [ ] Locks 
- [ ] Look up table vs enums
- [ ] given a scenario which DB would suit better
- [ ] Read heavy vs write heavy scenarios
- [x] ACID - BASE
- [x] Normalization
- [x] Evaluation Order
- [x] Indexes
- [ ] The query planner determines this based on table size statistics and available memory (`work_mem` in Postgres or the buffer pool in MySQL). in hash joins vs nested subqueries
- [ ] IN vs EXISTS 
- [ ] Write ahead log
- [x] CTE vs Sub queries
- [ ] DDL, DML , etc ?
- [x] MVCC ?
- [x] What is pessismistic locking and optimistic locking ?
- [ ] window functiouns
- [ ] stored procedures
- [x] Identity map in sqlalchemy?
- [x] Object States in the Session Lifecycle
- [ ] scalars
- [ ] N+1 query problem
- [ ] lazy vs eager loading
- [ ] what is bridge table (or association table) in case of M-M relationship
- [ ] what is Base.metadata
- [ ] oltp vs olap
- [ ] what does default.now do 
----
For a tiny lookup table (100 rows) and a massive table (10M rows), the engine will choose a **Hash Join**. It takes the _small_ table, scans it once, and builds an in-memory **Hash Table** using the join key. Then, it streams the 10-million-row table, hashing each row's key and checking it against the memory map in $O(1)$ constant time. This requires enough memory to hold the tiny table's hash map.

A **Nested Loop Join** is only chosen if the outer table is incredibly small and the inner table has a highly optimized index on the join key. If it used a Nested Loop without an index here, it would scan the 10-million-row table 100 times over, causing severe performance degradation."



----
- "When executing an unindexed `GROUP BY`, the engine attempts to build an in-memory **Hash Aggregation** table. Each unique group becomes a key, and the running aggregate values are updated in place.
    

> If the number of unique keys grows so large that it exceeds the allocated execution memory (`work_mem` in PostgreSQL), the engine cannot expand the hash table in RAM. Instead of crashing, it gracefully falls back to an **External Merge Sort**. It flushes the partially grouped data chunks onto the local disk (temporary files), sorts them by the grouping keys, and then merges them back together. While this prevents a crash, swapping from ultra-fast RAM to disk storage drops query performance by orders of magnitude."

what is this in memory hash aggregation table

![[Pasted image 20260616114247.png]]

In modern asynchronous frameworks like FastAPI, we resolve this by utilizing a **Scoped Session** pattern (or an async session factory dependency) that yields a brand-new, isolated `Session` per incoming HTTP request container and cleanly disposes of it when the request closes."