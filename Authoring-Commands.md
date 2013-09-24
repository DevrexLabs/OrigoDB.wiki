Commands modify the in-memory model when executed. They are persisted to the journal and executed by the engine atomically and in isolation (using an exclusive lock). Modification takes place within the Execute() method. 

Commands must derive from either `Command<M>` or `CommandWithResult<M,R>` where `M` is the type of your model and `R` is the result type. Write code that does the modification in the Execute() method doing as little processing as possible to keep execution time short. This will maximize the total transaction throughput.

If you need to do any time consuming operations as part of the execution consider extracting that to the Prepare() method. The Prepare() method executes with a read lock allowing othher simultaneous readers. Tou must not modify the model within Prepare(). Doing so will temporarily jeopardize the consistency of the model.

To pass data from Prepare() to Execute() assign private NonSerialized fields of the command. Prepare() will be called again during replay.

## Repeatability
When an origodb system starts up the commands in the journal are replayed to restore the in-memory model meaning they are executed again. It is vital that the command makes the exact same change during replay. A good rule is to have no external dependencies that could yield different results during replay. For example calling DateTime.Now, a webservice, reading the file system or a database. Instead, ßet the results of these calls as fields on the command.

## Exceptions and aborting
If any type of exception besides `CommandAbortedException` is thrown by Execute(), the engine will assume the model is in an inconsistent state and perform a rollback. Rollbacks involve a full restore and should be avoided so make sure commands succeed or fail gracefully by calling `Abort()` without having modified the model.

Exceptions thrown by Prepare() are simply thrown back to the calling code assuming the model as unmodified so no rollback necessary.
