
The Kount RIS .NET SDK includes a basic logging framework abstraction. This allows your logging framework to be integrated with the SDK. By default the SDK provides two basic loggers: `NOP` and `SIMPLE`. 
* **`NOP`** is a logger that silently discards all logging. This is the default logger the SDK uses. SIMPLE is a logger that logs messages to a file that you specify on the machine the SDK is hosted on. 
* **`SIMPLE`** logger can be configured in your App.config. The following logging levels are available in order of decreasing severity: **`FATAL`**, **`ERROR`**, **`WARN`**, **`INFO`**, and **`DEBUG`**.

# Custom logger integration

This is the recommended way to integrate a custom logger with the SDK. For the purpose of clarity suppose your logger is called "loggerX":
1. Create the class **`Kount.Log.Factory.LoggerXFactory`** that implements
    **`Kount.Log.Factory.LoggerFactory`**.
2. Create Kount.Log.Binding.LoggerX class that implements
    **`Kount.Log.Binding.Logger`**. This class will be the facade to your custom
    **`loggerX`**.
3. Set your logger factory using the method
    **`Kount.Log.Factory.LogFactory.SetLoggerFactory()`**.