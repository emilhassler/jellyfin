# Repository Guidelines

## Project Overview

Jellyfin is a free and open-source media server — a .NET/C# application that streams media (movies, TV, music, photos, live TV) to clients. It handles library management, metadata fetching, transcoding, user management, and multi-device streaming with web, mobile, and TV clients.

## Architecture & Data Flow

**Pattern**: Modular monolith with strong interface-based separation. Controllers depend on interfaces from `MediaBrowser.Controller`; implementations live in `Emby.Server.Implementations` and `Jellyfin.Server.Implementations`.

**Request flow**:
```
HTTP → Kestrel → Middleware pipeline → Controller (BaseJellyfinApiController)
    → Service interfaces (MediaBrowser.Controller) → Implementation (Emby.Server.Implementations)
    → EF Core (Jellyfin.Data / Jellyfin.Database.Implementations) → SQLite
```

**DI**: Native ASP.NET Core `IServiceCollection` / `IServiceProvider` (no Autofac).

**Plugin system**: Runtime assembly loading via `PluginManager` / `PluginLoadContext` (`AssemblyLoadContext` isolation). Plugins register services via `IPluginServiceRegistrator`.

**Database**: EF Core with `JellyfinDbContext` and `IJellyfinDatabaseProvider` abstraction — SQLite default; custom providers via plugins. Migrations managed via `dotnet-ef` tool.

**Server startup sequence** (see `Jellyfin.Server/Program.cs`):
```
CLI parsing → Logging init → Storage checks → Migrations (Pre, Core, App stages)
    → CoreAppHost.Init(services) → Kestrel web host → Service initialization → Startup tasks
```

**Entity/DTO separation**:
- `Jellyfin.Data` / `Jellyfin.Database.Implementations` — EF Core entities
- `MediaBrowser.Model.Entities` / `MediaBrowser.Model.Dto` — DTOs and plain data objects
- `MediaBrowser.Controller.Entities.BaseItem` (~99KB) — root in-memory item model hierarchy

## Key Directories

| Path | Purpose |
|---|---|
| `Jellyfin.Api/` | Controllers, middleware, auth handlers, formatters, model binders |
| `Jellyfin.Server/` | Entry point (`Program.cs`), startup (`Startup.cs`, `CoreAppHost.cs`), migrations |
| `MediaBrowser.Controller/` | **Interfaces only** — core abstractions (user manager, library, session, providers, entities) |
| `MediaBrowser.Model/` | DTOs, enums, configuration, query objects |
| `MediaBrowser.Common/` | Plugin interfaces, configuration, networking, logging |
| `Emby.Server.Implementations/` | Business logic — library, session, metadata, DTO service, sorting, plugin manager |
| `Jellyfin.Server.Implementations/` | User management, activity, devices, events, item repository, backup |
| `Jellyfin.Data/` | EF Core entities, enums, DTOs, queries |
| `src/Jellyfin.Database/` | EF Core `JellyfinDbContext`, providers, migrations |
| `MediaBrowser.Providers/` | Metadata providers (TMDB, OMDB, MusicBrainz, audio, books, lyrics) |
| `MediaBrowser.MediaEncoding/` | Transcoding, subtitle handling, FFprobe probing |
| `tests/` | 16 test projects (unit + integration) |
| `src/Jellyfin.Networking/` | Network manager, happy eyeballs, UDP auto-discovery |
| `src/Jellyfin.Drawing.Skia/` | SkiaSharp-based image processing (collages, splash screens) |

## Development Commands

All commands run from repo root:

```bash
# Build the server
dotnet build Jellyfin.Server/Jellyfin.Server.csproj

# Build entire solution
dotnet build Jellyfin.sln

# Test (full suite with coverage)
dotnet test Jellyfin.sln --configuration Release --collect:"XPlat Code Coverage" --settings tests/coverletArgs.runsettings

# Single test project (example)
dotnet test tests/Jellyfin.Server.Implementations.Tests/Jellyfin.Server.Implementations.Tests.csproj

# Check formatting
dotnet format --verify-no-changes

# Apply formatting (if needed)
dotnet format

# Run the server (via VS Code launch or directly)
dotnet run --project Jellyfin.Server

# Generate EF migration
dotnet ef migrations add <Name> --project src/Jellyfin.Database/Jellyfin.Database.Implementations

# List outdated packages
dotnet list package --outdated
```

**SDK**: .NET 10.0 (pinned in `global.json`, rollForward=latestMinor). Target framework: `net10.0`.

## 💻 Environment & Testing Commands

This is a headless LXC development environment. To test the backend server, ALWAYS use the following isolated command so it does not conflict with production databases:

`ASPNETCORE_URLS="http://0.0.0.0:8097" dotnet run --project Jellyfin.Server -- --datadir /root/jf-dev/data --configdir /root/jf-dev/config --cachedir /root/jf-dev/cache`

If a build fails, read the compiler output, fix the C# syntax, and re-run `dotnet build`.

## Code Conventions & Common Patterns

### Formatting & Style
- 4-space indentation, LF line endings, UTF-8
- Open braces on new line, else/catch/finally on new lines
- `_camelCase` for instance fields, `_camelCase` for static fields, `PascalCase` for constants
- `PascalCase` for methods, properties, types, local functions
- `camelCase` for locals and parameters
- `var` preferred (built-in types, apparent types, elsewhere)
- Expression-bodied properties/accessors OK; methods/constructors use block bodies
- Pattern matching over `is`/`as` with cast checks
- Null propagation, coalescing preferred
- XML doc comments required on all public members

### Conventions enforced as errors
- `TreatWarningsAsErrors` enabled
- StyleCop rules: SA1000, SA1001, SA1028, SA1106, SA1107, SA1117, SA1137, SA1142, SA1210, SA1316, SA1414, SA1513, SA1518, SA1629
- CA rules: CA1001, CA1012, CA1063, CA1305, CA1307, CA1309, CA1310, CA1513, CA1725, CA1727, CA1813, CA1834, CA1843, CA1845, CA1849, CA1851, CA1854, CA1860–CA1872, CA2016, CA2201, CA2215, CA2249, CA2254
- RS0030 (banned APIs): `Task<T>.Result`, `Guid.op_Equality`, `Guid.op_Inequality`, `Guid.Equals(object)` — use `==` for Guid, `await` instead of `.Result`
- Custom `Jellyfin.CodeAnalysis` analyzer enforces async disposal patterns

### Async patterns
- `ConfigureAwait(false)` on awaits (enforced in non-test code)
- `CancellationToken` forwarding enforced via CA2016
- `async Task` return type preferred over `void` (except event handlers)
- No async void methods

### Controller pattern
All API controllers inherit `BaseJellyfinApiController`:

```csharp
[ApiController]
[Route("[controller]")]
[Produces(MediaTypeNames.Application.Json, "...")]
public class MediaInfoController : BaseJellyfinApiController
{
    private readonly IServiceInterface _service;

    public MediaInfoController(IServiceInterface service)
    {
        _service = service;
    }

    [HttpGet("Items/{itemId}/PlaybackInfo")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<PlaybackInfoResponse>> GetPlaybackInfo(
        [FromRoute, Required] Guid itemId,
        [FromQuery] Guid? userId)
    {
        // ... implementation
    }
}
```

### Authentication & Authorization
- Custom `CustomAuthenticationHandler` wrapping legacy `IAuthService`
- Policy-based authorization: 6 handler classes, 18 named policies
- Key policies: `DefaultAuthorizationPolicy`, `UserPermissionPolicy`, `FirstTimeSetupPolicy`, `LocalAccessOrRequiresElevationPolicy`, `SyncPlayAccessPolicy`, `AnonymousLanAccessPolicy`
- Claims include: `Jellyfin-UserId`, `Jellyfin-DeviceId`, `Jellyfin-Device`, `Jellyfin-Client`, `Jellyfin-Version`, `Jellyfin-Token`, `Jellyfin-IsApiKey`

### API conventions
- Routes: `[Route("[controller]")]` by default, explicit `[Route("Items/{itemId}/...")]` per controller
- Response types: `ActionResult<T>`, custom `OkResult<T>` for IEnumerable; standard `NotFound()`, `Unauthorized()`, `BadRequest()`
- Formatters: CamelCase JSON (application/json-patch+json), PascalCase JSON (default for application/json), XML (text/xml), CSS
- Model binders: Pipe-delimited and comma-delimited collections, nullable enums, legacy date-time

## Important Files

| File | Description |
|---|---|
| `Jellyfin.Server/Program.cs` | Entry point — CLI parsing, startup orchestration, restart loop, shutdown cleanup |
| `Jellyfin.Server/Startup.cs` | ASP.NET middleware pipeline — CORS, auth, Swagger, WebSockets, HTTPS, static files, metrics |
| `Jellyfin.Server/CoreAppHost.cs` | Concrete ApplicationHost — registers all core services (Skia encoder, UserManager, WebSocket listeners) |
| `Emby.Server.Implementations/ApplicationHost.cs` | Abstract base — plugin loading, type scanning, configuration, DI init, assembly discovery (1077 lines) |
| `Jellyfin.Api/BaseJellyfinApiController.cs` | Base controller — [ApiController], [Route("[controller]")], [Produces(...)] |
| `Jellyfin.Server/Extensions/ApiServiceCollectionExtensions.cs` | Central API DI config — CORS, MVC, Swagger, auth policies |
| `MediaBrowser.Common/IApplicationHost.cs` | Core host interface — Init, GetExports, Resolve, ServiceProvider |
| `src/Jellyfin.Database/Jellyfin.Database.Implementations/JellyfinDbContext.cs` | EF Core DbContext — all DbSets |
| `MediaBrowser.Controller/Entities/BaseItem.cs` | Root entity (~99KB) — in-memory item model with provider/location/image metadata |
| `Emby.Server.Implementations/Session/SessionManager.cs` | Session management — 79KB, largest service implementation |
| `Jellyfin.Api/Middleware/ExceptionMiddleware.cs` | Global exception handler — maps exception types to HTTP status codes |
| `Directory.Build.props` | Root build properties — Nullable, TreatWarningsAsErrors, analyzers |
| `Directory.Packages.props` | Central package management — 80+ package versions |
| `.editorconfig` | 543-line comprehensive coding standards |

## Runtime & Tooling Preferences

- **Runtime**: .NET 10.0 SDK (`dotnet`) — NOT Mono, NOT .NET Framework
- **Package manager**: NuGet (central `Directory.Packages.props`, no `PackageReference` version overrides in csproj)
- **EF tooling**: `dotnet-ef` (local tool, version 10.0.10)
- **Testing**: `dotnet test` with coverlet + xUnit v3
- **Formatting**: `dotnet format` (StyleCop + .editorconfig driven)
- **VS Code**: Tasks and launch configs provided in `.vscode/`
- **Devcontainer**: `.devcontainer/devcontainer.json` with .NET 10 Noble image, includes ffmpeg install
- **CI**: GitHub Actions — test matrix across Ubuntu/macOS/Windows, CodeQL, format check, ABI compat, OpenAPI generation
- **SonarQube**: ProjectGuid in csproj files for analysis (SonarQube only)

## Testing & QA

- **Framework**: xUnit v3 (`xunit.v3` 3.2.2) exclusively
- **Mocking**: Moq 4.18.4
- **AutoFixture**: 4.18.1 with `AutoFixture.AutoMoq` and `AutoFixture.Xunit3` integrations (`[AutoData]`, `[InlineAutoData]` attributes)
- **Integration tests**: `WebApplicationFactory<Startup>` via `JellyfinApplicationFactory` — creates ephemeral temp dirs, performs static init and migrations, disables ffmpeg validation
- **Coverage**: coverlet in Cobertura format, excludes Moq/coverlet assemblies and test code
- **Parallel execution**: Disabled (`parallelizeAssembly=false`, `parallelizeTestCollections=false`)
- **Integration test ordering**: `Xunit.v3.Priority` — `[Priority(N)]` attributes with `PriorityOrderer`
- **Test file naming**: `{ClassName}Tests.cs` matching project structure (e.g. `Users/UserManagerTests.cs`)
- **Test method naming**: `{Method}_{Scenario}_{ExpectedResult}` or `Method_WhenCondition_DoesThing`
- **Test patterns**:
  - Pure unit: `[Theory]` `[InlineData]` on static methods, no mocks
  - Unit with mocks: Manual `Mock<T>`, or AutoFixture `[AutoData]` with frozen mocks
  - Integration: `IClassFixture<JellyfinApplicationFactory>`, `HttpClient`, static state caching
- **Property-based testing**: FsCheck.Xunit.v3 available (`[Property]`) in some projects
- **16 test projects** in `tests/` directory, each mirroring a source project