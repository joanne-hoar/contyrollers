# ControllerDemo

**Author:** Joanne

This is an ASP.NET Core Web API project demonstrating basic controller usage, entity models, and Swagger integration.

## Features
- Student model
- Entity Framework Core integration
- Swagger (OpenAPI) UI for API documentation and testing

## Getting Started

### Prerequisites
- .NET 10 SDK or later
- SQL Server (if using EF Core with SQL Server)

### Setup
1. Restore dependencies:
   ```
   dotnet restore
   ```
2. Build the project:
   ```
   dotnet build
   ```
3. Run the project:
   ```
   dotnet run
   ```
4. Access Swagger UI at:
   ```
   https://localhost:<port>/swagger
   ```

## Project Structure
- `Controllers/` - API controllers
- `Models/` - Entity models (e.g., Student)
- `Program.cs` - Main application setup
- `appsettings.json` - Configuration

## Adding Swashbuckle (Swagger)
To add Swashbuckle for Swagger UI:
```
dotnet add package Swashbuckle.AspNetCore
```

## License
MIT
