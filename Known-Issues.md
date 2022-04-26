- Visual Studio Tools for Tizen
  - Need to be updated to fit on the new way of selecting target frameworks for MAUI app in Visual Studio 2022.

- Tizen Emulator supporting .NET6 
  - Tizen emulators and devices that support .NET6 have not yet been officially released, and we will announce a binary for testing soon.

- HotReload Support

- Tizen Workload Installation
  - Due to the 3rd-party workload policy of dotnet 6.0 sdk (see [this issue](https://github.com/dotnet/sdk/issues/20381)), Tizen workload could not installed through `dotnet workload install`. Please use [workload-install.sh](https://github.com/Samsung/Tizen.NET/tree/main/workload/scripts) script instead.
