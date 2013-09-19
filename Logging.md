OrigoDb writes trace, debug, info, warnings and exceptions using the `ILogger` interface. The implementation included in the core library has (currently) no output. You can plug in any logging framework by implementing a custom `ILoggerFactory` or choosing an existing module.

The `ILoggerFactory` has these members:

    ILogger GetLoggerForCallingType();
    ILogger GetLogger(Type type);

Implementing a module means implementing ILogger and an ILoggerFactory which returns ILogger instances. See the source for examples.

Origo components call the GetLoggerForCurrentClass() which should return the fullname of the type including the namespace. Most log frameworks can filter or direct to different targets based on these names.

## Available modules
* log4net
* [Blackbox](https://github.com/patriksvensson/blackbox)
* nlog (coming soon!)

##  Configuring a logging module
1. Add a reference to the logging module, eg `OrigoDb.Modules.BlackBox`. 
2. Add module specific configuration to the application configuration file
3. Tell your`EngineConfiguration` to use the module

using code like this:

     var config = EngineConfiguration.Create();
     config.SetLoggerFactory(cfg => new BlackBoxLoggerFactory());
     db = Db.For<MyModel>(config);