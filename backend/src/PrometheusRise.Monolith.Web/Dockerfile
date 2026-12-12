FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS publish
ARG BUILD_CONFIGURATION=Release
WORKDIR /src/backend

# Keep restore cached when only source files change.
COPY backend/global.json ./
COPY backend/src/PrometheusRise.Monolith.Web/PrometheusRise.Monolith.Web.csproj src/PrometheusRise.Monolith.Web/
COPY backend/src/PrometheusRise.Monolith.Application/PrometheusRise.Monolith.Application.csproj src/PrometheusRise.Monolith.Application/
COPY backend/src/PrometheusRise.Monolith.Application.Abstractions/PrometheusRise.Monolith.Application.Abstractions.csproj src/PrometheusRise.Monolith.Application.Abstractions/
COPY backend/src/PrometheusRise.Monolith.Domain/PrometheusRise.Monolith.Domain.csproj src/PrometheusRise.Monolith.Domain/
COPY backend/src/Adapters/PrometheusRise.Monolith.Persistance.PostgreSQL/PrometheusRise.Monolith.Persistance.PostgreSQL.csproj src/Adapters/PrometheusRise.Monolith.Persistance.PostgreSQL/
RUN dotnet restore src/PrometheusRise.Monolith.Web -p:Configuration=$BUILD_CONFIGURATION

COPY backend/.editorconfig ./
COPY backend/src/ src/
RUN dotnet publish src/PrometheusRise.Monolith.Web -c $BUILD_CONFIGURATION --no-restore -o /app/publish -p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .

ARG VERSION=dev
ARG GIT_SHA=unknown
LABEL org.opencontainers.image.title="FeedbackApp API" \
      org.opencontainers.image.description="API for collecting and reviewing colleague feedback" \
      org.opencontainers.image.vendor="Prometheus Rise" \
      org.opencontainers.image.source="https://github.com/Prometheus-Rise/FeedbackApp" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${GIT_SHA}" \
      service.name="feedback-api" \
      service.namespace="prometheus-rise" \
      service.version="${VERSION}"

ENTRYPOINT ["dotnet", "PrometheusRise.Monolith.Web.dll"]
