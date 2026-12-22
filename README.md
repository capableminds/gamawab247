# GamaWabs247

GamaWabs247 is a 24/7 WhatsApp business automation platform built with ASP.NET Core. It manages customer conversations, interactive WhatsApp messages, broadcasts, business forms, requests and complaints, payment processing, and background integrations.

The solution provides a main business API, a bill/payment processing API, and several worker services for scheduled or asynchronous processing.

## Features

- User registration, authentication, JWT authorization, and password recovery
- WhatsApp and 360dialog inbound/outbound message processing
- Text, button, and list interactive messages
- Conversation flows for industries and businesses
- Broadcast message management and direct broadcasts
- Configurable business forms and form response processing
- Customer request, complaint, ticket, and resolution tracking
- Dashboard statistics and message logs
- Business, partner, industry, and system configuration management
- Bill lookup, charge calculation, transaction verification, and payment-provider integrations
- Hangfire/background jobs and Redis-backed caching
- Swagger/OpenAPI documentation

## Solution Architecture

```text
Gamawabs247/
├── src/
│   ├── services/
│   │   ├── Gamawabs247API/       Main business REST API
│   │   └── BillProcessorAPI/     Billing and payment REST API
│   ├── Jobs/
│   │   ├── Gamasoft.Worker/      Response-processing worker
│   │   ├── FormProcessingWorker/ Form-processing worker
│   │   ├── Gamasoft.360WebhookConfig/ 360dialog webhook worker
│   │   └── BroadcastMessageServiceWorker/ Broadcast worker
│   └── Libraries/
│       ├── Application/          Application services, DTOs, and workflows
│       ├── Domian/               Domain entities and models
│       ├── Infrastructure/       Shared infrastructure
│       ├── Infrastructure.Data/  EF Core context and migrations
│       └── ApiCustomization/     External API and partner integrations
├── tests/UnitTests/              xUnit test project
├── docker-compose.yml            Container service definitions
└── GamaWabs247.sln
```

The main API and workers use PostgreSQL and Redis. The main application also includes Hangfire integration and integrations for 360dialog, email, Azure Storage, URL shortening, and payment/billing providers.

## Technology Stack

- ASP.NET Core / C# / .NET 6
- Entity Framework Core
- PostgreSQL
- Redis
- Hangfire
- JWT authentication
- Autofac and AutoMapper
- Swagger / Swashbuckle
- Serilog and NLog
- Docker and Docker Compose
- xUnit and Coverlet

## Prerequisites

For a local deployment, install:

- .NET 6 SDK or a compatible SDK capable of targeting `net6.0`
- PostgreSQL 15+ (PostgreSQL 15.1 is used by the compose setup)
- Redis 6.2+
- Docker Desktop or Docker Engine with Docker Compose
- Entity Framework CLI tools for migrations

Install the EF CLI tool when needed:

```bash
dotnet tool install --global dotnet-ef --version 7.0.0
```

> The repository's `global.json` requests SDK 5.0 with major roll-forward. The projects target .NET 6. Use a .NET 6 or later SDK that can restore and build this solution.

## Quick Start with Docker Compose

Docker Compose starts the APIs, PostgreSQL, Redis, and worker services:

```bash
docker compose -f docker-compose.yml -f docker-compose.override.yml up --build
```

Default host ports are:

| Service | Host URL |
|---|---|
| Gamawabs247 API | http://localhost:8000/swagger |
| Bill Processor API | http://localhost:8020/swagger |
| Response processing worker | http://localhost:8030 |
| Form processing worker | http://localhost:8040 |
| Broadcast worker | http://localhost:8046 |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6370 |

Stop the stack:

```bash
docker compose -f docker-compose.yml -f docker-compose.override.yml down
```

To remove PostgreSQL and Redis data volumes:

```bash
docker compose -f docker-compose.yml -f docker-compose.override.yml down --volumes
```

## Run Locally

Restore and build the solution:

```bash
dotnet restore GamaWabs247.sln
dotnet build GamaWabs247.sln --no-restore
```

Run the main API:

```bash
dotnet run --project src/services/Gamawabs247API/Gamawabs247API.csproj
```

Run the bill processor API:

```bash
dotnet run --project src/services/BillProcessorAPI/BillProcessorAPI.csproj
```

The launch settings can also open each API in Swagger from Visual Studio or `dotnet run`.

## Configuration

Each executable contains an `appsettings.json`, and environment-sensitive overrides may be supplied through `appsettings.Development.json`, `customizations.Config.json`, or standard ASP.NET Core environment variables.

The main API uses these configuration sections:

- `ConnectionStrings:DefaultConnection`
- `JwtSettings`
- `EmailSettings`
- `MailSettings`
- `HangFireSettings`
- `Config`
- `Dialog360Setting`
- `RedisCacheConfig`
- `CutlyOptions`
- `billProcessor`
- `alphaBetaConfig` (through `customizations.Config.json`)

The bill processor API additionally uses:

- `RevpayConfig`
- `PaythruOptions`
- `FlutterWaveOptions`
- `businessesPhoneNumberConfig`
- `receiptBroadcastSettings`
- `transactionOptions`

Environment variables can override JSON configuration using the standard double-underscore hierarchy, for example:

```bash
export ConnectionStrings__DefaultConnection='Host=localhost;Port=5432;Database=gamawabsdb;Username=admin;Password=<password>'
export JwtSettings__Secret='<development-or-production-secret>'
export RedisCacheConfig__Server='localhost'
export RedisCacheConfig__Port='6370'
export Dialog360Setting__BaseUrl='https://waba.360dialog.io'
```

Docker Compose overrides `ConnectionStrings__DefaultConnection` and service URLs through `docker-compose.override.yml`. Replace the development defaults and keep secrets outside source control.

### Security Note

Some checked-in configuration files contain example or legacy credentials, API keys, and connection settings. Treat every value in `appsettings*.json` and compose files as untrusted. Rotate any real or reused credentials before deploying, and provide all production secrets through environment variables or a secret manager.

## Database Setup and Migrations

Create or update migrations from the repository root.

Main API:

```bash
dotnet ef migrations add <MigrationName> \
  --project src/Libraries/Infrastructure.Data/Infrastructure.Data.csproj \
  --startup-project src/services/Gamawabs247API/Gamawabs247API.csproj

dotnet ef database update \
  --project src/Libraries/Infrastructure.Data/Infrastructure.Data.csproj \
  --startup-project src/services/Gamawabs247API/Gamawabs247API.csproj
```

Bill processor API:

```bash
dotnet ef migrations add <MigrationName> \
  --project src/Libraries/Infrastructure.Data/Infrastructure.Data.csproj \
  --startup-project src/services/BillProcessorAPI/BillProcessorAPI.csproj

dotnet ef database update \
  --project src/Libraries/Infrastructure.Data/Infrastructure.Data.csproj \
  --startup-project src/services/BillProcessorAPI/BillProcessorAPI.csproj
```

Ensure `ConnectionStrings:DefaultConnection` points to the intended database before applying migrations.

## API Overview

Both APIs expose Swagger UI in development:

- Main API: `/swagger`
- Bill Processor API: `/swagger`

The main API is versioned under routes such as `api/v1/...`. Major resource groups include:

- `/api/v1/users`
- `/api/v1/business`
- `/api/v1/industry`
- `/api/v1/dashboard`
- `/api/v1/business-form`
- `/api/v1/request-and-complaint`
- `/api/v1/messagebroadcast`
- `/api/v1/messagelogs`
- `/api/v1/wausers`
- `/api/v1/partner`
- `/api/v1/systemsettings`

The bill processor API includes invoice lookup and bill reporting under `/v1/abc`, charge calculation under `/api/v1/charge`, and payment endpoints for Paythru and Flutterwave.

Route names and availability can vary by API version and controller configuration; Swagger is the source of truth for a running instance.

## Background Services

| Worker | Responsibility |
|---|---|
| `Gamasoft.Worker` | Processes response and background conversation workflows |
| `FormProcessingWorker` | Processes form submissions and form-conclusion actions |
| `Gamasoft.360WebhookConfig` | Registers and maintains 360dialog webhook configuration |
| `BroadcastMessageServiceWorker` | Dispatches scheduled or queued broadcast messages |

Workers share application/domain infrastructure and should be configured with the same database, Redis, 360dialog, and application URL settings used by the main API.

## Tests

Run the solution test project:

```bash
dotnet test GamaWabs247.sln
```

To run the tests with coverage:

```bash
dotnet test tests/UnitTests/GabaWabs247.Test/GabaWabs247.Test.csproj \
  --collect:"XPlat Code Coverage"
```

The repository also contains `run-tests.sh` and `run-tests.bat`; the shell script is designed to install ReportGenerator and generate coverage reports. Before relying on it, verify that its test-project path matches the current project layout.

## Deployment

The GitHub Actions workflow in `.github/workflows/dotnet-desktop.yml` deploys the `prod` branch over SSH and runs Docker Compose on the remote server.

Configure these GitHub Actions secrets before deployment:

- `DEV_HOST`
- `DEV_USERNAME`
- `DEV_PORT`
- `SSH_KEY`

The deployment workflow expects the application checkout at `/var/www/html/gamawab247` on the target host. Review the workflow and server environment before using it.

## Contributing

1. Create a feature branch from `develop`.
2. Make focused changes and follow the existing solution structure.
3. Restore and build the affected projects.
4. Add or update tests for behavioral changes.
5. Run the relevant test suite and verify Swagger/API behavior locally.
6. Open a pull request using `pull_request_template.md`.

Keep configuration and credential values out of commits. Do not commit database backups, generated reports, or local secret files.

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
