##Table of Contents
* [Project Details](#project_details)
  * [Overview](#overview)
  * [Supported Platforms](#supported_platforms)
  * [Downloads](#downloads)
* [Build](#build)
  * [Requirements](#requirements)
  * [Preparation](#preparation)
  * [Build Steps](#build_steps)
* [Usage](#usage)
  * [Install](#install)
  * [Key generation](#key_generation)
  * [Encryption](#encryption)
  * [Signing](#signing)

## <a name='project_details' >Project Details</a>
Learn more about the Virgil Lib project for C#, supported platforms, build details, etc.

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
This section describes how to build Virgil.Net library yourself.

To build library on a Windows machine you will need following tools:
### <a name='requirements'>Requirements</a>
* [Visual Studio 2013 +](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx) 
* [Python](https://www.python.org/downloads/) Minimum version: 2.6. 
* [python-yaml](http://pyyaml.org/wiki/PyYAML) 
* [Swigwin](http://www.swig.org/download.html) Minimum version: 3.0
* [CMake](http://www.cmake.org/download/)  Minimum version: 2.8.


### <a name='preparation'>Preparation</a>

**python**, **swig** and **cmake** should be accessible through command line. Open a new terminal window and check each. 

To add Python go to Advanced System Settings > Environment variables. Choose variable "Path", click Edit and prepend its value with the path to python installation folder, in my case it will look like this :  **C:\Python34\;**C:\ProgramData\Oracle\Jav...

Do same steps for cmake and swig. 

To check setup open new terminal window and type **python**, **swig** and **cmake** commands. None should return
 `'* is not recognized as internal or external command, operable program of batch file'`
error.

### <a name='preparation'>Compilation</a>

After you finished downloading sources, navigate to the projects folder.

Open a new terminal window in this folder and execute this lists of commands: 

    setlocal enabledelayedexpansion
    rmdir /s /q build 
    rmdir /s /q install
    
    echo "Build for i386 architecture..."
    call "C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools\VsDevCmd.bat"
    
    mkdir build\x86
    cd build\x86
    
    cmake ../.. -DCMAKE_INSTALL_PREFIX=../../install -DCMAKE_BUILD_TYPE=Release -DPLATFORM_NAME=CSharp -G"NMake Makefiles"
    
    nmake
    nmake install
    
    cd ../..
    
    echo "Build for x86_64 architecture..."
    call "C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat" x86_amd64
    
    mkdir build\x64
    cd build\x64
    
    cmake ../.. -DCMAKE_INSTALL_PREFIX=../../install -DCMAKE_BUILD_TYPE=Release -DPLATFORM_NAME=CSharp -G"NMake Makefiles"
    
    nmake
    nmake install
    
    cd ../..

If you have different version of Visual Studio installed or if it installed not in standard path, don't forget to change paths in command list. We recommend to store this command in a bat file for easier use.


### <a name='preparation'>Build Artifacts</a>

After build is done, navigate to the [PROJECT_ROOT]\install\csharp\lib\ folder. It will contain x64 and x86 versions of native DLL's and a C# wrapper DLL virgil.assembly.dll. 
  

## <a name='usage' >Usage</a>
### <a name='install' >Install</a>
Install the **Virgil.Net** with Visual Studio NuGet UI or run command in the Package Management console:
```
PM> Install-Package Virgil.Net
```
Run with ` -version ` for option
### <a name='key_generation'>Key generation</a>
#####Generate private/public keypair
```C#
using (var keypair = new VirgilKeyPair())
{
    Console.WriteLine(Encoding.UTF8.GetString(keypair.publicKey()));
    Console.WriteLine(Encoding.UTF8.GetString(keypair.privateKey()));
}
```
```
-----BEGIN PUBLIC KEY-----
MIGbMBQGByqGSM49AgEGCSskAwMCCAEBDQOBggAECiU2UWAr3V/1UTN1RwmHfcFt
ETwDTj3GOVPmP3H8SEzZCk8TN2ufSSE4Af+l3TMPVRYUt2YPe+4NpZKTaU5T0YY2
22P12OfEPf2shLJWh9XYtPB5JV0vH/GmE2+Va2L9PiUWZKyacip36xdwBA8bT9fg
Cm8xKekKJrbRvpzFqak=
-----END PUBLIC KEY-----

-----BEGIN EC PRIVATE KEY-----
MIHaAgEBBEBVsSlBg4OWcjemar1tvDK80gt0ykU1FSUBBwajdBah0pgY9nj0rxsZ
GuFxVSEXydDIeDlDTcx/S2j1BLPdEWnJoAsGCSskAwMCCAEBDaGBhQOBggAECiU2
UWAr3V/1UTN1RwmHfcFtETwDTj3GOVPmP3H8SEzZCk8TN2ufSSE4Af+l3TMPVRYU
t2YPe+4NpZKTaU5T0YY222P12OfEPf2shLJWh9XYtPB5JV0vH/GmE2+Va2L9PiUW
ZKyacip36xdwBA8bT9fgCm8xKekKJrbRvpzFqak=
-----END EC PRIVATE KEY-----
```
Generate keypair with encrypted private key
```C#
using (var keypair = new VirgilKeyPair(Encoding.UTF8.GetBytes("password")))
{
    Console.WriteLine(Encoding.UTF8.GetString(keypair.publicKey()));
    Console.WriteLine(Encoding.UTF8.GetString(keypair.privateKey()));
}
```
```
-----BEGIN PUBLIC KEY-----
MIGbMBQGByqGSM49AgEGCSskAwMCCAEBDQOBggAEVMDDR8qtzvIt1B1TTqZRNSdh
kjcPv9zPuwaApaCdRgXkfmyY1+85ZHTcQw9sJoW3bDU5UCzjvRpyWe4sFX1yCjb+
TEyyoHPfdekAMiEXQDQZTZPy2FPSzhqDl1GJSHhKLcMNhntcdRP5Zeyc9jDtu1+m
/Wjz83ch3CPTSHzCnJE=
-----END PUBLIC KEY-----

-----BEGIN ENCRYPTED PRIVATE KEY-----
MIIBMTA0BgoqhkiG9w0BDAEDMCYEIDlkC4sYtI8BqGfVe2F0VjBN6cuuRA5+uPu5
4b+x8cj2AgIgAASB+HJ3quJkjrTdMpiVw5ZtsS20QSyYZ3BC6lQJJg1nXEWn0yBV
9xxdkMaPdiZmax2XrZXJmGzvLwH8x7B3u28PwpN710hsDHBqqn4jpuZWNjC6RsOd
DaiDcBJpYnwm8Y6Rf+7bWko0NiCv08y7P9jV0D1x28yNZBPX+Nw5/mUFj4KP+aIa
8M50h5EoTiAYjiOy597s+i4YX2z004xFvfl3K+qY6rUhi/xpDQlJezOxzNJJZlHj
CvoT1urViYtrKz2eXaA4ZUVtHrEixHx01eqYhfWgpwWXiqdG5yVT3IQJzzwXLakZ
H6PaFZvLr+PSnrAjiXYWApAW0pee
-----END ENCRYPTED PRIVATE KEY-----
```
### <a name='encryption'>Encryption</a>
The Virgil Lib allows to encrypt data using several types of recipients such as password recipient and key transport recipient. The following example shows encryption with only one recipient. 
```C#
using (var keyPair = new VirgilKeyPair())
using (var cipher = new VirgilCipher())
{
    const string text = "Encrypt me";
    const string certId = "AB82FD88-3DAE-420C-BED0-8D47B7DA497F";

    cipher.addKeyRecipient(Encoding.UTF8.GetBytes(certId), keyPair.publicKey());

    var encryptedData = cipher.encrypt(Encoding.UTF8.GetBytes(text), true);

    var decryptedData = cipher.decryptWithKey(encryptedData, 
        Encoding.UTF8.GetBytes(certId), keyPair.privateKey());

    Console.WriteLine(Encoding.UTF8.GetString(decryptedData));
}
```
Encrypt data for multiple number of recipients.
```C#
using (var keyPair = new VirgilKeyPair())
using (var cipher = new VirgilCipher())
{
    const string text = "Encrypt me";
    const string password = "uS8wsWvc77";
    const string certId = "AB82FD88-3DAE-420C-BED0-8D47B7DA497F";

    cipher.addPasswordRecipient(Encoding.UTF8.GetBytes(password));
    cipher.addKeyRecipient(Encoding.UTF8.GetBytes(certId), keyPair.publicKey());

    var encryptedData = cipher.encrypt(Encoding.UTF8.GetBytes(text), true);

    var decryptedData1 = cipher.decryptWithPassword(encryptedData, 
        Encoding.UTF8.GetBytes(password));
    var decryptedData2 = cipher.decryptWithKey(encryptedData,
        Encoding.UTF8.GetBytes(certId), keyPair.privateKey());

    Console.WriteLine(Encoding.UTF8.GetString(decryptedData1));
    Console.WriteLine(Encoding.UTF8.GetString(decryptedData2));
}
```
#####Encryption Content Info
Content Info - it is a specified data structure which contains information about encryption algorithm, recipients and other. The Content Info generated on encryption stage and have to be defined on decryption stage.
Usually the ContentInfo packed into encrypted data as it was shown in examples above. To keep the ContentInfo embedded into encrypted data, just use parameter in method encrypt.
Here is example of usage Content Info separately from encrypted data.
```C#
const string text = "Encrypt me";
const string password = "uS8wsWvc77";

byte[] encryptedData;
byte[] contentInfo;

using (var cipher = new VirgilCipher())
{
    cipher.addPasswordRecipient(Encoding.UTF8.GetBytes(password));
    encryptedData = cipher.encrypt(Encoding.UTF8.GetBytes(text), false);
    contentInfo = cipher.getContentInfo();
}

using (var cipher = new VirgilCipher())
{
    cipher.setContentInfo(contentInfo);
    var decryptedData = cipher.decryptWithPassword(encryptedData, 
        Encoding.UTF8.GetBytes(password));
    Console.WriteLine(Encoding.UTF8.GetString(decryptedData));
}
```
### <a name='signing'>Signing</a>
#####Using sign/verify for encrypted data
```C#
using (var keyPair = new VirgilKeyPair())
using (var signer = new VirgilSigner())
using (var cipher = new VirgilCipher())
{
    const string text = "Encrypt me";
    const string certId = "AB82FD88-3DAE-420C-BED0-8D47B7DA497F";

    var certIdBytes = Encoding.UTF8.GetBytes(certId);
    
    cipher.addKeyRecipient(certIdBytes, keyPair.publicKey());
    var encryptedData = cipher.encrypt(Encoding.UTF8.GetBytes(text), true);

    var sign = signer.sign(encryptedData, certIdBytes, keyPair.privateKey());
    Console.WriteLine(Encoding.UTF8.GetString(sign.toJson()));

    if (signer.verify(encryptedData, sign, keyPair.publicKey()))
    {
        var decryptedData = cipher.decryptWithKey(encryptedData,
        certIdBytes, keyPair.privateKey());

        Console.WriteLine(Encoding.UTF8.GetString(decryptedData));
    }
    else
    {
        Console.WriteLine("Signer is not valid.");
    }
}
```