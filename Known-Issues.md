- Plan for adding Tizen back-end
  - Would ".NET MAUI in .NET 6 Preview 7 (August 2021)" be a possible candidate?

- HotReload Support
  - May need to request Hotreload support for Tizen. (ex. enable Tizen on Visual Studio.)

- Visual Studio Tools for Tizen on Visual Studio 2022
  - Visual Studio 2022 support will arrive in a future release.

- Tizen Emulator supporting .NET6 
  - Tizen emulators and devices that support .NET6 have not yet been officially released, and we will announce a binary for testing soon.

- Tizen Workload Installation
  - Due to the 3rd-party workload policy of dotnet 6.0 sdk (see [this issue](https://github.com/dotnet/sdk/issues/20381)), Tizen workload could not installed through `dotnet workload install`. Please use [workload-install.sh](https://github.com/Samsung/Tizen.NET/tree/main/workload/scripts) script instead.
