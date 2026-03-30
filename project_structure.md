# Project Structure

```
blazor-mudblazor-starter/
├── src/WebClient/
│   ├── Program.cs                  # App entry, MudBlazor service registration
│   ├── WebClient.csproj            # .NET 9, MudBlazor 8.3, AOT/Trim flags
│   ├── Dockerfile                  # Multi-stage build (AMD64 + ARM64)
│   ├── appsettings.json
│   ├── Properties/
│   ├── wwwroot/                    # Static assets
│   └── Components/
│       ├── App.razor               # Root component
│       ├── Routes.razor            # Router setup
│       ├── _Imports.razor          # Global usings
│       ├── Layout/
│       │   ├── MainLayout.razor    # MudBlazor layout shell
│       │   └── Breadcrumb.razor    # Navigation breadcrumbs
│       ├── Pages/
│       │   ├── Home.razor          # Landing page
│       │   ├── Counter.razor       # Interactive counter demo
│       │   ├── Weather.razor       # Weather data table with CRUD
│       │   └── Error.razor         # Error page
│       └── Weather/
│           ├── AddWeather.razor    # Add dialog
│           ├── EditWeather.razor   # Edit dialog
│           └── RemoveWeather.razor # Delete confirmation
├── .github/workflows/
│   └── main-release-pipeline.yml   # CI/CD pipeline
├── WebClient.sln
├── global.json                     # .NET 9.0.202
└── LICENSE
```
