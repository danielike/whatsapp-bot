FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
ARG CA_REPO_TOKEN
ARG CA_USER
ARG CA_REPO
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl openssl ca-certificates \
    && rm -rf /var/lib/apt/lists/*
RUN curl -H "Authorization: token ${CA_REPO_TOKEN}" \
     -H "Accept: application/vnd.github.v3.raw" \
     https://api.github.com/repos/${CA_USER}/${CA_REPO}/contents/${CA_NAME} \
     --output /usr/local/share/ca-certificates/${CA_NAME} && \
     test -s /usr/local/share/ca-certificates/${CA_NAME}
RUN update-ca-certificates && \
    test -s /etc/ssl/certs/ca-certificates.crt
USER $APP_UID
WORKDIR /app
EXPOSE 5013

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["WhatsappBot/WhatsappBot.csproj", "WhatsappBot/"]
RUN dotnet restore "WhatsappBot/WhatsappBot.csproj"
COPY . .
WORKDIR "/src/WhatsappBot"
RUN dotnet build "./WhatsappBot.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./WhatsappBot.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "WhatsappBot.dll"]
