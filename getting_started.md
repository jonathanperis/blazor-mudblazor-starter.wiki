# Getting Started

## Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Docker](https://www.docker.com/) (optional)

## Run Locally

```bash
git clone https://github.com/jonathanperis/blazor-mudblazor-starter.git
cd blazor-mudblazor-starter
dotnet restore
cd src/WebClient
dotnet run
```

Open `https://localhost:5001` in your browser.

## Run with Docker

```bash
docker build -t blazor-mudblazor -f src/WebClient/Dockerfile .
docker run -p 5000:5000 blazor-mudblazor
```
