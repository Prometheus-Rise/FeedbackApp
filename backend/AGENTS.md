# ASP.NET Core backend

Run .NET commands from `backend/` so the CLI picks up `global.json`. It accepts stable .NET 10 SDKs starting at 10.0.100 and rolls forward within 10.0.

## Where code belongs

Keep the solution, `global.json`, and `.editorconfig` here. Put production projects in `src/` and test projects in `tests/`. Add new projects to `PrometheusRise.Monolith.slnx`.

The projects share the `PrometheusRise.Monolith.` prefix. Preserve the existing reference direction when adding code.

| Project | Responsibility | Direct project references |
| --- | --- | --- |
| Web | Minimal API routes, HTTP responses, OpenAPI, dependency registration | Application, Persistance.PostgreSQL |
| Application | Coordinate use cases | Application.Abstractions |
| Application.Abstractions | Define contracts used by application code | Domain |
| Domain | Model business rules independently of HTTP and storage | None |
| Persistance.PostgreSQL | Implement PostgreSQL storage under `src/Adapters/` | Domain |

Use the existing spelling `Persistance.PostgreSQL` in paths and references. If a new adapter needs to implement an application contract, check the required project reference and update the README diagram with the change.

Follow `.editorconfig` for C# formatting and naming. Keep nullable reference types and implicit usings enabled. Replace template `Class1.cs` files as their projects gain real types.

## Verification

```sh
dotnet build PrometheusRise.Monolith.slnx
dotnet test PrometheusRise.Monolith.slnx --no-build
```

If parallel MSBuild exits without diagnostics, retry with `-m:1`. There are currently no test projects. A successful test command can run zero tests. Add focused tests for new behavior and report the actual checks performed.

For HTTP changes, start the development server after building.

```sh
dotnet run --no-build --project src/PrometheusRise.Monolith.Web --launch-profile http
```

Check the changed route and [development OpenAPI document](http://localhost:5182/openapi/v1.json). The current [sample request](http://localhost:5182/weatherforecast) returns five forecasts. When replacing the sample, update the Web project's `.http` file and the README smoke check.
