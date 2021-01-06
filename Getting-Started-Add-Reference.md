# Add Reference to Blazorade Teams

## Create a Blazor Application

The first thing you obviously need to do is to have a Blazor application. Go ahead and create your application using either Visual Studio 2019 or later, or use the [.NET CLI to create one](https://dotnet.microsoft.com/learn/aspnet/blazor-tutorial/create) for developing with Visual Studio Code.

Blazorade Teams supports both Blazor Server and Blazor WebAssembly, so you can choose the hosting mode that best suits your needs.

## Add Reference to Blazorade Teams

Blazorade Teams is [available on Nuget](https://www.nuget.org/packages/Blazorade.Teams), which would be the simplest way to get it. If you want, you can always include Blazorade Teams as a submodule of your Git repo and use it in that way. You find the source code [here](https://github.com/Blazorade/Blazorade-Teams).

Even though not required by Blazorade Teams, it is recommended to also include the **Blazorade Core** library in your application. It's also [available on Nuget](https://www.nuget.org/packages/Blazorade.Core), so you get it easily included too. To learn more about Blazorade Core, please visit the [library's wiki](https://github.com/Blazorade/Blazorade-Core/wiki).