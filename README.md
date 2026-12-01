# Smile Project

Smile is an ASP.NET Core web application and API for sending categorized messages to registered users by SMS. Users can sign in with a one-time code, choose message categories, and enable or disable message delivery. The project also includes a board message endpoint and a service that selects messages for active users.

## Requirements

- .NET 10 SDK
- SQL Server
- SMS.ir credentials and an account configured for the application's sender

## Configure the database

The application reads the SQL Server connection string from `ConnectionStrings:DefaultConnection`. Supply it through an environment variable rather than committing credentials. For example, in PowerShell:

```powershell
$env:ConnectionStrings__DefaultConnection = "Server=localhost;Database=Smile;User Id=<user>;Password=<password>;TrustServerCertificate=True;"
```

Restore the repository's local Entity Framework tool and apply the checked-in migrations:

```sh
dotnet tool restore
dotnet ef database update --project SmileProject.csproj
```

The local tool manifest pins `dotnet-ef` 7.0.10; the project uses the SQL Server EF Core provider and contains migrations.

## Run

From the repository root:

```sh
dotnet run --project SmileProject.csproj
```

Swagger UI is enabled in the Development environment at `/swagger`. The application serves its static pages from `wwwroot`; the dashboard page is redirected to the login page for unauthenticated visitors.

## SMS setup

OTP sign-in and message delivery use the SMS.ir client. In the current implementation, provider credentials are created directly in the service code rather than read from configuration. Replace them with valid credentials through an appropriate secure configuration approach before expecting live SMS delivery. Do not commit provider credentials or production connection strings.

## Notes

- The application uses cookie authentication and Entity Framework Core with SQL Server.
- Message categories and user selections are persisted in the database.
- Real SMS delivery requires working provider credentials and sender configuration; running the web app alone does not provide those external services.
