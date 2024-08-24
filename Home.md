Selected Database
1. Redis
Selected Language
1. Java


Resources:
1. https://betterprogramming.pub/build-a-nosql-database-from-the-scratch-in-1000-lines-of-code-8ed1c15ed924
2. https://cstack.github.io/db_tutorial/


<img width="430" alt="image" src="https://github.com/user-attachments/assets/3cfb8a68-d2fc-41f3-b65c-3197c60506f8">


Components of the Redis:

1. In-Memory Data Store:
Data Structures: Implement efficient in-memory data structures such as strings, lists, sets, sorted sets, hashes, bitmaps, and more.
Memory Management: Handle memory allocation and deallocation effectively, possibly using custom allocators or existing ones like jemalloc.
2. Persistence Mechanism:
RDB (Snapshotting): Create a mechanism to take periodic snapshots of the in-memory data and save it to disk.
AOF (Append-Only File): Implement a logging mechanism to record every write operation to a file for data recovery in case of failure.
3. Networking Layer:
TCP Server: Develop a lightweight, high-performance TCP server to handle client connections.
Event Loop: Implement a non-blocking event loop to process incoming commands, handle I/O, and manage internal timers.
4. Command Processing:
Command Parser: Build a parser to understand and execute commands sent by clients.
Command Execution: Implement the logic for executing various Redis commands atomically.