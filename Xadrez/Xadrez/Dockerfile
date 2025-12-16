# Build
FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /app

COPY Xadrez/Xadrez.csproj ./Xadrez/
RUN dotnet restore ./Xadrez/Xadrez.csproj

COPY . .
WORKDIR /app/Xadrez
RUN dotnet publish -c Release -o out

# Runtime
FROM mcr.microsoft.com/dotnet/runtime:6.0
WORKDIR /app

COPY --from=build /app/Xadrez/out .

ENTRYPOINT ["dotnet", "Xadrez.dll"]
