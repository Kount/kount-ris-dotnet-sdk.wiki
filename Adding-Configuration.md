It's important to configure the .NET SDK with your credentials, and other information.

## Instructions
* In order to utilize the .NET SDKs, several required static settings must be configured 
in `.NET App.config`(see sample below). 
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    
    <add key="Ris.MerchantId" value="999666" />
     
    <add key="Ris.Url" value="https://risk.test.kount.net" />
   
    <add key="LOG.LOGGER" value="SIMPLE" />
    <!--
    Logging level for SimpleLogger if it is enabled.
    Acceptable logging levels in order of decreasing severity are FATAL,
    ERROR, WARN, INFO, and DEBUG.
    -->
    <add key="LOG.SIMPLE.LEVEL" value="DEBUG" />
    <!--
    Specify the file name where the SimpleLogger will log messages to.
    -->
    <add key="LOG.SIMPLE.FILE" value="Kount-Ris-DotNet-SDK.log" />
    <!--
    SimpleLogger log path. This is the directory where the log file will be
    located. This directory must already exist.
    -->
    <add key="LOG.SIMPLE.PATH" value="C:\Logs" />
  </appSettings>
</configuration>
```

## Next Step
* [[Making First Call | Making-First-Call]]