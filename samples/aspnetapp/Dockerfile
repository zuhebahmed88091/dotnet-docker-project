# ---- Stage 1: Build ----
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /source

COPY aspnetapp/*.csproj .
RUN dotnet restore -a amd64

COPY aspnetapp/. .
RUN dotnet publish -a amd64 --no-restore -c Release -o /app

# ---- Stage 2: Runtime ----
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app

# Use Microsoft's pre-built non-root user — don't create your own
USER app

COPY --from=build --chown=app:app /app .

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
    CMD curl -f http://localhost:8080/Environment || exit 1

ENTRYPOINT ["dotnet", "aspnetapp.dll"]