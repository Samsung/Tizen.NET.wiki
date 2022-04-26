In this tutorial you will learn how to install [Tizen .NET workload](https://github.com/Samsung/Tizen.NET/tree/main/workload), which is essential for building Tizen .NET app with Visual Studio, Visual Studio Tooks for Tizen, and CLI.

## 1. Visual Studio

#### Prerequisites
- [Visual Studio 2022](https://visualstudio.microsoft.com/) (17.0 or higher version)
- [Visual Studio Tools for Tizen](https://docs.tizen.org/application/vstools/install/) (3.6.0.0 or higher version)
  1. Start Visual Studio 2022
  2. Choose **Extensions > ManageExtensions**. Or, type **Extensions**in the search box and choose **Manage Extensions**.
  3. Type **Tizen** in the **Search** window and select **Download** of **Visual Studio Tools for Tizen** extension.
    <img src="https://github.com/Samsung/Tizen.NET/blob/5deb121b8d066bb01b620e5a47c24281c6966a83/assets/install-vs-tools-for-tizen.png" width=640/>

#### Install Tizen .NET Workload
1. Choose **Tools > Options**. Or, type **Options**in the search box and choose **Tools > Options**.
2. Go to **Tizen > Tools**.
3. Select **Install Tizen Workload (Preview)**.
<img src="https://github.com/Samsung/Tizen.NET/blob/5deb121b8d066bb01b620e5a47c24281c6966a83/assets/install-tizen-workload-on-vs.png" width=640/>

## 2. Visual Studio Code

#### Prerequisites
- [.NET6 SDK](https://dotnet.microsoft.com/en-us/learn/dotnet/hello-world-tutorial/install/) (6.0.0 or higher version)
- [Visual Studio Code](https://visualstudio.microsoft.com/) (17.0 or higher version)
- [Visual Studio Code Extension for Tizen](https://docs.tizen.org/application/vscode-ext/Tizen/dotnet/) (3.6.0.0 or higher version)
  1. Start Visual Studio Code
  2. Choose **Extensions** at the bottom of the **Activity Bar**.
  3. Type **Tizen** in the **Search Extensions in Marketplace** and install **Tizen Extension**.
   <img src="https://github.com/Samsung/Tizen.NET/blob/5deb121b8d066bb01b620e5a47c24281c6966a83/assets/install-vs-code-ext-for-tizen.png" width=640/>

#### Install Tizen .NET Workload
1. Choose **View < Command Palette**.
2. Type **Install Dotnet Workload** and select.
<img src="https://github.com/Samsung/Tizen.NET/blob/5deb121b8d066bb01b620e5a47c24281c6966a83/assets/install-tizen-workload-on-vsc.png" width=640/>

## 3. Command Line Interface (CLI)

#### Prerequisites
- [.NET6 SDK](https://dotnet.microsoft.com/en-us/learn/dotnet/hello-world-tutorial/install/) (6.0.0 or higher version)
- [Visual Studio Tools for Tizen](https://docs.tizen.org/application/vstools/install/) (1.5.0 or higher version)

#### Install Tizen .NET Workload
You can install Tizen workload for .NET 6.0 by using the installer script.
  * On Linux / macOS:
  ```sh
  curl -sSL https://raw.githubusercontent.com/Samsung/Tizen.NET/main/workload/scripts/workload-install.sh | sudo bash
  ```
  if you want to install a specific version of Tizen.NET workload or install to a specific directory, use the following command:
  ```sh
  curl -sSL https://raw.githubusercontent.com/Samsung/Tizen.NET/main/workload/scripts/workload-install.sh | bash /dev/stdin -v <version> -d <directory>
  ```
  * On Windows:
  ```powershell
  Invoke-WebRequest 'https://raw.githubusercontent.com/Samsung/Tizen.NET/main/workload/scripts/workload-install.ps1' -Proxy $env:HTTP_PROXY -ProxyUseDefaultCredentials -OutFile 'workload-install.ps1';
  ./workload-install.ps1 [-v <version>] [-d <directory>]
  ```
  
  For an instance:
  ```powershell
  PS D:\workspace> Invoke-WebRequest 'https://raw.githubusercontent.com/Samsung/Tizen.NET/main/workload/scripts/workload-install.ps1' -OutFile 'workload-install.ps1';
  
  PS D:\workspace> .\workload-install.ps1
Installing Samsung.NET.Sdk.Tizen.Manifest-6.0.100/6.5.100-rc.1.114 to C:\Program Files\dotnet\sdk-manifests\6.0.100...
Installing Samsung.Tizen.Sdk/6.5.100-rc.1.114...
Installing Samsung.Tizen.Ref/6.5.100-rc.1.114...
Installing Samsung.Tizen.Templates/6.5.100-rc.1.114...
Installing Samsung.NETCore.App.Runtime.tizen/6.5.100-rc.1.114... 
```
  You can see the Tizen workload as follows if it is properly installed.
  ```powershell
PS D:\workspace> dotnet workload list

This command lists only workloads that were installed via `dotnet workload install` in this version of the SDK and not those that were installed via Visual Studio.

Installed Workload Ids
----------------------
maui
tizen

Use `dotnet workload search` to find additional workloads to install.

Updates are avaliable for the following workload(s): maui tizen. Run `dotnet workload update` to get the latest  
  ```
