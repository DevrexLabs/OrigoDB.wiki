### OrigoDb.Core 0.10.2
* Basic console logging with loglevel filtering
* Logging redesign

### OrigoDb.SqlStorage 0.1.2
* Rename to OrigoDb

### OrigoDb.Protobuf 0.1.2
* Rename to OrigoDb

### OrigoDb.Log4Net 0.1.2
* Rename to OrigoDb
* Adapted to redesigned logging

### OrigoDb.BlackBox 0.1.2
* Rename to OrigoDb
* Adapted to redesigned logging

# 0.9.0
* Renamed to OrigoDB
* New packet format for journal with compression and checksums
* protocol buffers serialization *Experimental feature!*

# 0.8.0-preview
This is a preview release of an exciting new child model feature. The feature allows reuse of existing models by including them as children. Engine.Execute will dispatch commands and queries to the correct child model using type inference. [Child Models](child_models) also work with the proxy feature.

**Broken** - the experimental compiled linq query feature is broken in this release. 

# 0.7.0-preview
* Client library now included in core making LiveDomain.Enterprise.Client obolete
* *Redesigned client libary* - Flexible and extensible client architecture allowing switching between remote and embedded mode without rebuilding
* PartitionClusterClient - connect to a LiveDB Server cluster with horizontally partitioned data
* Performance optimizations and hooks to reduce serialization

# 0.6.0-preview
* Journal utility flaws fixed and renamed to [Store Utility](store_tility)
* [Compiled Linq Queries](compiled_linq_queries)


# 0.5.0-preview
This release introduces BREAKING CHANGES and contains several new experimental features, therefore it is tagged as prerelease. If upgrading, you need to convert the journal files to the new format. We recommend not using this version in a production environment!
* [Sql Storage](sql_storage) - Journal stored in RDBMS
* [Model Proxy](model_proxy) - Now you don't even have to write commands and queries!
* [Journal utility](store_utility) - tool to convert between storage formats.
* New [Journal file scheme](file_storage) - Journal file names have the format 0002.0425.journal
* [Extensibility](extensibility) - Extend LiveDb with custom storage, logging, serialization, synchronization, etc

# 0.4.1
Added Command.Abort() helper method and fixed a bug, see http://livedomain.codeplex.com/workitem/2485

#0.4.0
Added initial support for different types of storage.

#0.3.0