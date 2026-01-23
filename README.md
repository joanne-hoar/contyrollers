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


## JWT Authentication

This project includes JWT (JSON Web Token) authentication for securing API endpoints.

### How It Works
- Users authenticate and receive a JWT token.
- Protected endpoints require the JWT token in the `Authorization` header as a Bearer token.

### Usage
1. Create a JWT token for testing:
   ```
   dotnet user-jwts create
   ```
   Copy the token value from the output.
2. Run the project:
   ```
   dotnet run
   ```
3. Use the token in API requests:
   - In Swagger UI, click "Authorize" and paste the token as a Bearer token.
    - In Postman, choose **Auth Type: Bearer Token** in the Authorization tab and paste your token into the field.

### Configuration
- JWT settings are configured in `appsettings.json` and/or `appsettings.Development.json`.
- Update issuer, audience, and secret key as needed for your environment.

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
