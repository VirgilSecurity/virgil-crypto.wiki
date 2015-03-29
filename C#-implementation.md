##Table of Contents
* [Project Details](#project_details)
  * [Overview](#overview)
  * [Supported Platforms](#supported_platforms)
  * [Downloads](#downloads)
* [Build](#build)
  * [Requirements](#requirements)
  * [Preparation](#preparation)
  * [Build Steps](#build_steps)
* [Getting Started](#getting_started)
  * [Usage](#usage)
  * [Examples](#examples)

## <a name='project_details' >Project Details</a>
Learn more about the Virgil Lib project for C#, supported platforms, build details and other.

### <a name='overview' >Overview</a>

The Virgil.Net allows you to encrypt, decrypt, sign, verify data from your Web, Desktop and Mobile applications. The Virgil.Net should be straightforward to use if you are comfortable with C# development. 

Note that this Virgil.Net covers all the same functionality as the [C++](https://github.com/VirgilSecurity/virgil/wiki/C---implementation) implementation.

### <a name='supported_platforms' >Supported Platforms</a>
* .NET Framework 4+
* Windows Store
* Windows Phone 8+
* Silverlight 5
* Xamarin IOS/Android

### <a name='downloads'>Downloads</a>
The Virgil.Net is released as Nuget packages. Please see [NuGet](https://www.nuget.org/) package for the latest stable and pre-release versions. The Virgil.Net NuGet package contain everything you needed in your .NET application. 

## <a name='build' >Build</a>
This section describes how to build Virgil.Net library.
### <a name='requirements'>Requirements</a>
* Windows 7+
* Visual Studio 2013+
* Python/Python-Yaml
* Swig
* CMake

### <a name='preparation'>Preparation</a>
Configure environment PATH to use Python. 
```
set PYTHONPATH=%PYTHONPATH%;C:\My_python_lib)
```
Configure environment PATH to use Swig. 
```
set SWIGPATH=%SWIGPATH%;c:\My_Swig
```
## <a name='getting_started' >Getting Started</a>
Install the Virgil.Net with Visual Studio NuGet UI or at the Package Management Console with command:
```
PM> Install-Package Virgil.Net
```
Run with ` -version ` for option