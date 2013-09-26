OrigoDb writes trace, debug, info, warnings, errors and exceptions using an `ILogger` interface. A simple `ConsoleLogger` is included in the core library and used by default. You can adjust the amount of detail  or disable logging altogether by assigning the static `ConsoleLogger.MinimumLevel` property with one of the `LogLevel` enumeration values: `Trace, Debug, Info, Warn, Error, Fatal, Off`. The default level is `LogLevel.Info`

## Advanced logging
OrigoDb can integrate with any logging framework by implementing a custom `ILoggerFactory` or choosing an existing module:

* log4net
* [Blackbox](https://github.com/patriksvensson/blackbox)
* nlog (coming soon!)

Implementing a module means an `ILoggerFactory` which returns `ILogger` instances. See the source for examples.

The `ILoggerFactory` has these members:
```csharp
    ILogger GetLoggerForCallingType();
    ILogger GetLogger(Type type);
```
Origo components call the `GetLoggerForCurrentType()` which should return the fullname of the type including the namespace. Most log frameworks can filter and dispatch to different targets based on the name of the logger.

##  Configuring a custom logging module
1. Add a reference to the logging module, eg `OrigoDb.Modules.BlackBox`. 
2. Add module specific configuration to the application configuration file
3. Register your custom `ILoggerFactory` with the `LogProvider` class

using code like this:
```csharp
   LogProvider.SetFactory(new BlackboxLoggerFactory());
```