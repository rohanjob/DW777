# 🚀 Deployment Quick Reference

> **Quick commands for deploying Darksite**

---

## 🎯 Choose Your Deployment Method

| Method | Best For | Time | Cost | Difficulty |
|--------|----------|------|------|------------|
| **Azure** | Production | 1 hour | ~$18/mo | Medium |
| **Docker** | Containers | 30 min | Free | Easy |
| **IIS** | Windows | 45 min | Free | Medium |
| **Linux** | Servers | 1 hour | Free | Hard |
| **Local** | Development | 5 min | Free | Very Easy |

---

## ⚡ Method 1: Azure (Production Ready)

### Prerequisites
```bash
# Install Azure CLI
# Windows: https://aka.ms/installazurecliwindows
winget install Microsoft.AzureCLI
```

### One-Command Setup
```bash
# Login to Azure
az login

# Set variables
$RG="darksite-rg"
$LOCATION="centralindia"
$SQL_SERVER="darksite-sql-$(Get-Random -Maximum 9999)"
$SQL_PASS="SecureP@ssw0rd123!"
$API_APP="darksite-api-$(Get-Random -Maximum 9999)"
$WEB_APP="darksite-web-$(Get-Random -Maximum 9999)"

# Create everything
az group create --name $RG --location $LOCATION
az sql server create --name $SQL_SERVER --resource-group $RG --location $LOCATION --admin-user sqladmin --admin-password $SQL_PASS
az sql server firewall-rule create --resource-group $RG --server $SQL_SERVER --name AllowAzure --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0
az sql db create --resource-group $RG --server $SQL_SERVER --name DarksiteDb --service-objective Basic
az appservice plan create --name darksite-plan --resource-group $RG --sku B1 --location $LOCATION
az webapp create --resource-group $RG --plan darksite-plan --name $API_APP --runtime "DOTNET:8"
az webapp create --resource-group $RG --plan darksite-plan --name $WEB_APP --runtime "DOTNET:8"

# Show results
Write-Host "✅ Resources created!"
Write-Host "SQL Server: $SQL_SERVER.database.windows.net"
Write-Host "Backend API: https://$API_APP.azurewebsites.net"
Write-Host "Frontend Web: https://$WEB_APP.azurewebsites.net"
```

### Deploy Code
```bash
# Backend
cd backend/Darksite.API
dotnet publish -c Release -o ./publish
Compress-Archive -Path ./publish/* -DestinationPath ./publish.zip -Force
az webapp deployment source config-zip --resource-group $RG --name $API_APP --src ./publish.zip

# Frontend
cd ../../frontend/Darksite.Web
dotnet publish -c Release -o ./publish
Compress-Archive -Path ./publish/* -DestinationPath ./publish.zip -Force
az webapp deployment source config-zip --resource-group $RG --name $WEB_APP --src ./publish.zip

# Test
start "https://$WEB_APP.azurewebsites.net"
```

### Cleanup
```bash
# Delete everything
az group delete --name $RG --yes --no-wait
```

---

## 🐳 Method 2: Docker (Fastest)

### Create Files

**1. Create `backend/Darksite.API/Dockerfile`:**
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
EXPOSE 80
COPY bin/Release/net8.0/publish/ .
ENTRYPOINT ["dotnet", "Darksite.API.dll"]
```

**2. Create `frontend/Darksite.Web/Dockerfile`:**
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
EXPOSE 80
COPY bin/Release/net8.0/publish/ .
ENTRYPOINT ["dotnet", "Darksite.Web.dll"]
```

**3. Create `docker-compose.yml` (root):**
```yaml
version: '3.8'
services:
  database:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      SA_PASSWORD: "YourSecure123!"
      ACCEPT_EULA: "Y"
    ports:
      - "1433:1433"

  api:
    build: ./backend/Darksite.API
    environment:
      ConnectionStrings__DarksiteDb: "Server=database;Database=DarksiteDb;User=sa;Password=YourSecure123!;TrustServerCertificate=True;"
    ports:
      - "7001:80"
    depends_on:
      - database

  web:
    build: ./frontend/Darksite.Web
    environment:
      ApiSettings__BaseUrl: "http://api:80"
    ports:
      - "5001:80"
    depends_on:
      - api
```

### Run
```bash
# Publish both apps first
cd backend/Darksite.API
dotnet publish -c Release
cd ../../frontend/Darksite.Web
dotnet publish -c Release
cd ../..

# Start everything
docker-compose up -d

# Init database (first time only)
docker exec -it <db-container-id> /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P "YourSecure123!" -Q "CREATE DATABASE DarksiteDb"

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

---

## 🪟 Method 3: Windows IIS

### One-Time Setup
```powershell
# Run as Administrator

# Install IIS
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServerRole
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServer

# Install .NET Hosting Bundle
# Download from: https://dotnet.microsoft.com/download/dotnet/8.0
# Run installer, then:
iisreset
```

### Deploy
```powershell
# Publish applications
cd backend\Darksite.API
dotnet publish -c Release -o C:\inetpub\darksite-api

cd ..\..\frontend\Darksite.Web
dotnet publish -c Release -o C:\inetpub\darksite-web

# Create sites (PowerShell as Admin)
Import-Module WebAdministration

New-WebAppPool -Name "DarksiteAPI"
New-WebAppPool -Name "DarksiteWeb"

New-Website -Name "Darksite-API" -PhysicalPath "C:\inetpub\darksite-api" -ApplicationPool "DarksiteAPI" -Port 7001
New-Website -Name "Darksite-Web" -PhysicalPath "C:\inetpub\darksite-web" -ApplicationPool "DarksiteWeb" -Port 5001

# Test
start http://localhost:7001/swagger
start http://localhost:5001
```

---

## 💻 Method 4: Local Development

### Super Quick Start
```bash
# Terminal 1: Backend
cd backend/Darksite.API
dotnet run

# Terminal 2: Frontend (new terminal)
cd frontend/Darksite.Web
dotnet run

# Open browser
start https://localhost:5001
```

### Or Use Script

**Create `run-all.ps1`:**
```powershell
Start-Process powershell -ArgumentList "-NoExit", "-Command", "cd backend/Darksite.API; dotnet run"
Start-Sleep -Seconds 2
Start-Process powershell -ArgumentList "-NoExit", "-Command", "cd frontend/Darksite.Web; dotnet run"
Start-Sleep -Seconds 5
Start-Process "https://localhost:5001"
```

**Run:**
```bash
.\run-all.ps1
```

---

## 🔧 Common Issues

### Issue: "Cannot connect to database"
```bash
# Check SQL Server is running
# Windows:
Get-Service | Where-Object {$_.DisplayName -like "*SQL*"}

# Fix connection string in appsettings.json:
"ConnectionStrings": {
  "DarksiteDb": "Server=(localdb)\\mssqllocaldb;Database=DarksiteDb;Trusted_Connection=True;"
}
```

### Issue: "CORS error"
```csharp
// In backend Program.cs, add:
builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy =>
        policy.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader());
});

app.UseCors();
```

### Issue: "Port already in use"
```bash
# Find process using port
netstat -ano | findstr :7001

# Kill process (replace PID)
taskkill /PID <PID> /F

# Or change port in Properties/launchSettings.json
```

### Issue: "Cannot find DLL"
```bash
# Rebuild project
dotnet clean
dotnet restore
dotnet build
```

---

## 📊 Health Check Commands

### Azure
```bash
# Check if app is running
az webapp browse --name darksite-api --resource-group darksite-rg

# View logs
az webapp log tail --name darksite-api --resource-group darksite-rg

# Restart app
az webapp restart --name darksite-api --resource-group darksite-rg
```

### Docker
```bash
# Check status
docker ps

# View logs
docker logs <container-name>

# Restart
docker restart <container-name>

# Shell into container
docker exec -it <container-name> /bin/bash
```

### Local
```bash
# Check if backend is running
curl https://localhost:7001/swagger

# Check if frontend is running
curl https://localhost:5001

# Check database
sqlcmd -S (localdb)\mssqllocaldb -Q "SELECT name FROM sys.databases"
```

---

## 🎯 Test Endpoints

### Backend API
```bash
# Get all bounties
curl https://localhost:7001/api/bounty

# Login
curl -X POST https://localhost:7001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@darksite.com","password":"password123"}'

# Register
curl -X POST https://localhost:7001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@test.com","password":"test123"}'
```

### Frontend
```bash
# Just open in browser
start https://localhost:5001

# Login credentials:
# Email: admin@darksite.com
# Password: password123
```

---

## 💡 Pro Tips

### Parallel Execution (PowerShell)
```powershell
# Run everything at once
$backend = Start-Job { cd backend/Darksite.API; dotnet run }
$frontend = Start-Job { cd frontend/Darksite.Web; dotnet run }

# Check status
Get-Job

# View output
Receive-Job -Id $backend.Id
Receive-Job -Id $frontend.Id

# Stop all
Get-Job | Stop-Job
```

### Watch Mode (Auto-reload)
```bash
# Backend with hot reload
cd backend/Darksite.API
dotnet watch run

# Frontend with hot reload
cd frontend/Darksite.Web
dotnet watch run
```

### Environment Variables
```bash
# Set API URL for frontend
$env:ApiSettings__BaseUrl="https://darksite-api.azurewebsites.net"
dotnet run

# Or Linux
export ApiSettings__BaseUrl="https://darksite-api.azurewebsites.net"
dotnet run
```

---

## 📚 More Help

- **Full Guide:** `DEPLOYMENT_COMPLETE.md`
- **Quick Start:** `QUICKSTART.md`
- **Project Info:** `README.md`
- **Azure Details:** `DEPLOYMENT.md`

---

**Choose your method and get deploying! 🚀**
