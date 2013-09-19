The `Kernel` is the engine component responsible for transactional integrity, primarily *Atomicity* and *Consistency*. Isolation and Durability depend on which ISynchronizer and Store are used. The default OrigoDb configuration is very strict with 100% ACID promise.

There are 3 kernels to choose from:

* Optimistic Kernel
* Pessimistic Kernel
* Royal Food Taster

The `Kernel` has the only reference to the in-memory model and controls all access to it. The Kernel loads, restores, creates, executes commands and queries, reads and writes snapshots. All operations 

