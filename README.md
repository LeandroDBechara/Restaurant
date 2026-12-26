# Restaurant

Starting point for a restaurant management system in .NET 10, with a web app, a desktop app and an API designed to share the same business core.

> **Early stage.** The repository contains the solution structure. Business features have not been implemented yet.

**Stack:** C# · .NET 10 · ASP.NET Core · Blazor · WPF · xUnit

## Solution structure

| Project | Intended role | Type |
|---|---|---|
| `Restaurant.Domain` | Entities and business rules | Class library |
| `Restaurant.Application` | Use cases | Class library |
| `Restaurant.Infrastructure` | Data access and external services | Class library |
| `Restaurant.Shared` | Types shared between projects | Class library |
| `Restaurant.API` | HTTP API | ASP.NET Core Web API |
| `Restaurant.Web` | Web client | Blazor, interactive server rendering |
| `Restaurant.Desktop` | Desktop client | WPF (Windows only) |
| `Restaurant.Tests` | Automated tests | xUnit |

## Getting started

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download). Building the whole solution requires Windows because of the WPF project.

```bash
git clone https://github.com/LeandroDBechara/Restaurant.git
cd Restaurant
dotnet build Restaurant.slnx
dotnet run --project Restaurant.Web
```

## Author

**Leandro David Bechara** · Information Systems Engineer
[Portfolio](https://leandro-d-bechara.vercel.app) · [LinkedIn](https://www.linkedin.com/in/leandrodavidbechara) · [GitHub](https://github.com/LeandroDBechara)
