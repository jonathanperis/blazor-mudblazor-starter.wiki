# Configuration

## MudBlazor Setup

In `Program.cs`:

```csharp
builder.Services.AddMudServices();
builder.Services.AddMudTranslations();
```

## Build Optimization

The `.csproj` includes aggressive optimization flags:

```xml
<PublishAot>true</PublishAot>
<PublishTrimmed>true</PublishTrimmed>
<StripSymbols>true</StripSymbols>
```

These produce smaller, faster binaries for production.

## Environment

| File | Purpose |
|---|---|
| `appsettings.json` | Base configuration |
| `appsettings.Development.json` | Development overrides |
| `global.json` | .NET SDK version pin (9.0.202) |
