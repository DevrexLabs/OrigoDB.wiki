OrigoDb writes trace, debug, info, warnings and exceptions using the `ILogger` interface. The implementation included in the core library has (currently) no output. You can plug in any logging framework by implementing a custom ILoggerFactory or choosing an existing module.

    what().happened().to().code;
    formatting()?
Existing modules:
* log4net
* [Blackbox](https://github.com/patriksvensson/blackbox)

## Using BlackBox
* Add a reference to `OrigoDb.Modules.BlackBox`
* Add [BlackBox Configuration](https://github.com/patriksvensson/blackbox/configuration) to your application configuration file
* Do the rest from your application code

     var config = EngineConfiguration.Create();
     config.SetLoggerFactory(cfg => new BlackBoxLoggerFactory());
     db = Db.For<MyModel>(config);

