## Prerequisites

- An environment that has been configured for .NET MAUI development. For more information, see [Install latest .NET 6](https://docs.microsoft.com/ko-kr/dotnet/maui/get-started/installation#install-latest-net-6-preview).

- An environment that has been configured for Tizen .NET development. For more information, see [Install latest Tizen workload for .NET 6.0](https://github.com/Samsung/Tizen.NET#installing-tizen-workload-for-net-60-preview). 

- To create Tizen .NET App with .NET6, you need the latest version of [Visual Studio 2022](https://visualstudio.microsoft.com/)

## Get started with Visual Studio 2022 17.0

> ℹ️ Tizen emulators and devices that support .NET6 have not yet been officially released, and we will announce a binary for testing soon.

In this tutorial, you'll create your first Tizen .NET app in Visual Studio 2022, and run it on an Tizen emulator:

**1**. Launch Visual Studio 2022 17.0, and in the start window click **Create a new project** to create a new project:

![](https://github.com/Samsung/Tizen.NET/blob/a710d7095ca9ba0a759705dc59461140dec13ae4/assets/net6-tizen-vs2022_1.png)

**2**. In the **Create a new project** window, select **Tizen** in the Project type drop-down, select the **Tizen .NET Application** (Preview) template, and click the Next button:

![](https://github.com/Samsung/Tizen.NET/blob/a710d7095ca9ba0a759705dc59461140dec13ae4/assets/net6-tizen-vs2022_2.png)

**3**. In the **Configure your new project** window, name your project, choose a suitable location for it, and click the Create button:

![](https://github.com/Samsung/Tizen.NET/blob/a710d7095ca9ba0a759705dc59461140dec13ae4/assets/net6-tizen-vs2022_3.png)

**4**. Wait for the project to be created, and its dependencies to be restored:

![](https://github.com/Samsung/Tizen.NET/blob/a710d7095ca9ba0a759705dc59461140dec13ae4/assets/net6-tizen-vs2022_5.png)

5. In the Visual Studio toolbar, press the **Start without Debugging button (Ctrl + F5)** button to build and run the app:

> ℹ️ It's recommended to start a Tizen emulator or device before launching your app .

> ℹ️ Debugging and Hot Reload support will arrive in future release.

![](https://github.com/Samsung/Tizen.NET/blob/a710d7095ca9ba0a759705dc59461140dec13ae4/assets/hello-tizen-net6-vs2022.gif)