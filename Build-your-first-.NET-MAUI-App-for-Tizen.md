## Prerequisites

- An environment that has been configured for .NET MAUI development. For more information, see [Install latest .NET 6](https://docs.microsoft.com/ko-kr/dotnet/maui/get-started/installation#install-latest-net-6-preview).

- An environment that has been configured for Tizen .NET development. For more information, see [Install latest Tizen workload for .NET 6.0](https://github.com/Samsung/Tizen.NET#installing-tizen-workload-for-net-60-preview). 

## Get started with .NET command-line interface

>  ℹ️ Visual Studio 2022 and Visual Studio for Mac support will arrive in a future release.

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