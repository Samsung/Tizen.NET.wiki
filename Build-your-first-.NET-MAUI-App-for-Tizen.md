## Prerequisites

- An environment that has been configured for .NET MAUI development. For more information, see [Install latest .NET 6](https://docs.microsoft.com/ko-kr/dotnet/maui/get-started/installation#install-latest-net-6-preview).

- An environment that has been configured for Tizen .NET development. For more information, see [Install Tizen workload for .NET 6](https://github.com/Samsung/Tizen.NET/wiki/Installing-Tizen-.NET-Workload). 

## Get started with Visual Studio 2022 17.2 (Preivew 5.0+)
>  ℹ️ Visual Studio for Mac support will arrive in a future release.

In this tutorial, you'll create your first .NET MAUI app in Visual Studio 2022:

**1**. Launch Visual Studio 2022 17.2 (Preview 5.0+), and in the start window click **Create a new project** to create a new project.

**2**. In the **Create a new project** window, select **MAUI** in the Project type drop-down, select the **.NET MAUI App** (Preview) template, and click the Next button.

**3**. In the **Configure your new project** window, name your project, choose a suitable location for it, and click the Create button.

**4**. Wait for the project to be created, and its dependencies to be restored.

**5**. Select **Edit Project File** in the **Solution Explorer**.

**6**. Uncomment following line to build tizen app. 
```xml
<TargetFrameworks>$(TargetFrameworks);net6.0-tizen</TargetFrameworks> 
```
**7**. Choose Target Framework to **net6.0-tizen** in the toolbar and build the project. That's all!

> ℹ️ Deploy and Debugging through Visual Studio will arrive in the future. It's recommended to install and run apps through CLI as decribed below.

![Build your first .NET MAUI App for Tizen](https://github.com/Samsung/Tizen.NET/blob/d800bf8606f699deb408a7e9b948ac9c912d52a2/assets/build-yout-first-dotnet-maui-app-for-tizen-vs2022.gif)

## Get started with .NET command-line interface

In this tutorial, you'll create and run your first .NET MAUI app for Tizen using the .NET command-line interface (CLI):

1. In the .NET CLI, create a new .NET MAUI app:

```sh
dotnet new maui -n HelloMaui
```

2. In the .NET CLI, change directory to the newly created project and open the Visual Studio Code:
``` sh 
cd HelloMaui
code .
```

3. Build and launch the app 

> ℹ️ Tizen emulators and devices that support .NET6 have not yet been officially released, and we will announce a binary for testing soon.

```sh
dotnet build -t:Run -f net6.0-tizen
```

> ℹ️ It's recommended to start a Tizen emulator before building and launching your app 

![Build your first .NET MAUI App for Tizen](https://github.com/Samsung/Tizen.NET/blob/b21429637f757550663df36fe5f2b13119d654d1/assets/build-yout-first-dotnet-maui-app-for-tizen.gif)