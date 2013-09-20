OrigoDb writes trace, debug, info, warnings, errors and exceptions using an `ILogger` interface. The implementation included in the core library is (currently) just a stub with no output. To capture log data you can plug in any logging framework by implementing a custom `ILoggerFactory` or choosing an existing module:

* log4net
* [Blackbox](https://github.com/patriksvensson/blackbox)
* nlog (coming soon!)

Implementing a module means implementing `ILogger` and an `ILoggerFactory` which returns `ILogger` instances. See the source for examples.

The `ILoggerFactory` has these members:
```csharp
    ILogger GetLoggerForCallingType();
    ILogger GetLogger(Type type);
```
Origo components call the `GetLoggerForCurrentClass()` which should return the fullname of the type including the namespace. Most log frameworks can filter and dispatch to different targets based on these names.

##  Configuring a logging module
1. Add a reference to the logging module, eg `OrigoDb.Modules.BlackBox`. 
2. Add module specific configuration to the application configuration file
3. Tell your`EngineConfiguration` to use the module

using code like this:
```csharp
     var config = EngineConfiguration.Create();
     config.SetLoggerFactory(cfg => new BlackBoxLoggerFactory());
     db = Db.For<MyModel>(config);
```