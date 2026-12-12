# FeedbackApp

I’m building this website to collect feedback from the people I work with. I want to understand what’s working well, notice when several colleagues raise the same concern, and use what I learn to decide what to keep doing or change.

## Current status

The ASP.NET Core API runs locally and serves a sample weather forecast. The feedback form, feedback storage, and review workflow are still to be built.

## Run the API locally

Install a stable .NET 10 SDK. From the repository root, run these commands to start the API with its local HTTP profile.

```sh
cd backend
dotnet run --project src/PrometheusRise.Monolith.Web --launch-profile http
```

Open the [sample endpoint](http://localhost:5182/weatherforecast) to confirm the API is running. It returns five forecasts as JSON. The development profile also serves the [OpenAPI document](http://localhost:5182/openapi/v1.json).

## Docker metadata

Run `docker compose build` from the repository root. The API image identifies the service as `prometheus-rise/feedback-api`. Compose passes `VERSION` (default `dev`) and `GIT_SHA` (default `unknown`) to the image build. For example, in PowerShell you can build a release from a clean checkout.

```powershell
$env:VERSION = "1.3.0"
$env:GIT_SHA = git rev-parse HEAD
docker compose build
docker image inspect prometheusrise.monolith.web --format '{{json .Config.Labels}}'
```

Compose sets the container label `deployment.environment.name` from `DEPLOYMENT_ENVIRONMENT` (default `development`) and generates a unique name for each replica. This label is for telemetry and does not set the ASP.NET Core environment.

For a one-off Compose run that needs an explicit `container.name` label, use the same value for the Docker name and label.

```powershell
$name = "feedback-api-1"
docker compose run --rm --name $name --label "container.name=$name" prometheusrise.monolith.web
```

## Project layout

Open [the backend solution](backend/PrometheusRise.Monolith.slnx) in Rider. Production projects live in `backend/src/`, with `backend/tests/` reserved for tests and `frontend/` for the website.

Each arrow in the diagram points from a project to a project it directly references.

```mermaid
flowchart TD
    Web["Web"] --> Application["Application"]
    Web --> Postgres["Persistance.PostgreSQL"]
    Application --> Abstractions["Application.Abstractions"]
    Abstractions --> Domain["Domain"]
    Postgres --> Domain
```
