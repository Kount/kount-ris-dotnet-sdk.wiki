There are three ways to install .NET SDK: 

* **Clone or download** from:
    * [[GitHub - SDK repository|https://github.com/Kount/kount-ris-dotnet-sdk]]
* **Download the .net zipped package**, you could do that by following Direct Download instructions:
    * [[Using Direct Download|Installation-Direct-Download]]
* **Nuget package**, run the following command in the `Package Manager Console`   
```ps
PM> Install-Package Kount.Net.RisSDK
```  

How to build?
=============

## Prerequisites
1. [[.NET Framework 4.5|https://www.microsoft.com/en-us/download/details.aspx?id=30653]] or above (Kount RIS .NET SDK dependency)
2. [[.NET Framework 4.6|https://www.microsoft.com/en-us/download/details.aspx?id=48130]] (docFX dependency)
    *  [[DocFX|https://dotnet.github.io/docfx/index.html]] is a documentation generation tool for API reference.
3. [[Visual Studio 2013 or above(2015 or 2017)|https://www.visualstudio.com/downloads/]]
4. [[PowerShell|https://msdn.microsoft.com/en-us/powershell]] is an automation platform and scripting language 
for Windows and Windows Server. If you already have PowerShell installed, check if its version is at least 4.0. or above, if not you have to update it([[upgrade PowerShell|https://msdn.microsoft.com/en-us/powershell/wmf/5.1/install-configure]]).
Just run from `PowerShell console`:
```ps
PS> $PSVersiontable
```
![Kount](images/check-ps-version.jpg) 

> :information_source: Installing Visual Studio you get PowerShell installation.


## Steps
![Kount](images/folder-structure-tests.jpg)

> As seen in the image above in the folder structure there are two integration tests modules:
>    
>    * **pre-configuration** (`KountRisTest`) - no need for any additional settings in app.config.
>        Those tests are running every time as `build_sdk.bat. 
>    
>    * **post-configuration** (`KountRisConfigTest`) - configuration-dependent tests.
> It means, that we [[need additional settings in app.config|  Adding-Configuration#configuration-prerequisites-and-requirements]].
>        Every time you run `build_sdk.bat`, the build process checks for required settings.
>        In case any setting is missed or not set correctly a message appears(see below image).

![Kount](images/check-config-message.jpg)        

1. **Option 1**: Run `build_sdk.bat` under `builds` folder (*see image above*).
    Before running `build_sdk.bat` change *paths settings* in `zipBuild.ps1`(PS script file) 
    according to the installed VS version.
    * ***Visual Studio 2013***
    ```ps
    # Paths settings for VS 2013
    $VSPath = "C:\Program Files (x86)\Microsoft Visual Studio 12.0" 
    $MSBuildPath = "C:\Program Files (x86)\MSBuild\12.0\Bin"
    ```
    * ***Visual Studio 2015***
    ```ps
    # Paths settings for VS 2015
    $VSPath = "C:\Program Files (x86)\Microsoft Visual Studio 14.0" 
    $MSBuildPath = "C:\Program Files (x86)\MSBuild\14.0\Bin"
    ```
    * ***Visual Studio 2017 (Community edition)***
    ```ps
    # Paths settings for VS 2017
    $VSPath = "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community" 
    $MSBuildPath = "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin"
    ```

> :information_source: Visual Studio 2017 (Professional or Enterprise) has other paths settings.

2. **Option 2**: Open `KountSdk.sln` in *Visual Studio* and build `KountSdk.sln`.

---
## Next Step
* [[ Adding Configuration | Adding-Configuration ]] 