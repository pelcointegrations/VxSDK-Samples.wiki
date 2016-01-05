### How to setup your environment to work with the Pelco VideoXpert SDK

**Install the VxSDK Installer**
* This will install two small applications and .zip files for x86 and x64 versions of the VxSDK
* VxSDK KeyGen - This application must be ran to generate a key, this key will be used to initialize the VxSDK
* VxSDK Feedback - This application allows the VxSDK user to provide comments on the integration process, good, bad, or otherwise... feedback welcome!
* The VxSDK SDK itself (headers/libs/dlls) can be found in zip files at "C:\Program Files (x86)\Pelco\VideoXpertSDK\SDK"

**Pelco VideoXpert SDK**
* 32/64 bit architecture.
* Exposes a C interface for integration.
* Logs to 'C:\ProgramData\Pelco\VxSdk\Logs'.
* Requires Visual Studio 2013 runtime

**Development Environment**
* Add the SDK’s ‘Include’ directory to your project to locate necessary header files.
* Add the SDK’s ‘Lib’ directory to your project to locate necessary lib files.
* Copy the files from the SDK’s ‘Bin’ directory to your project’s output directory.