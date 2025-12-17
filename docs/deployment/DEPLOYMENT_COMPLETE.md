# 🚀 Complete Deployment Guide - Darksite Project

> **Comprehensive step-by-step deployment guide for all environments**

This guide covers **5 deployment methods**:
1. ✅ Azure Cloud (Recommended for production-like environment)
2. ✅ Docker Containers (Best for consistency)
3. ✅ Windows IIS (For Windows servers)
4. ✅ Linux Server (Using systemd)
5. ✅ Local Development (For testing)

---

## 📋 Prerequisites Checklist

Before starting, ensure you have:

### Required for All Deployments
- [ ] **.NET 8 SDK** installed ([Download](https://dotnet.microsoft.com/download/dotnet/8.0))
- [ ] **Git** installed ([Download](https://git-scm.com/downloads))
- [ ] **Text editor** (VS Code, Visual Studio 2022, or similar)
- [ ] **SQL Server** access (LocalDB, Express, or Azure SQL)

### For Azure Deployment
- [ ] **Azure Account** ([Free Trial](https://azure.microsoft.com/free/))
- [ ] **Azure CLI** installed ([Download](https://docs.microsoft.com/cli/azure/install-azure-cli))
- [ ] Valid payment method (even for free tier)

### For Docker Deployment
- [ ] **Docker Desktop** installed ([Download](https://www.docker.com/products/docker-desktop))
- [ ] **Docker Compose** (included with Docker Desktop)

### For IIS Deployment
- [ ] **Windows Server** or Windows 10/11 Pro
- [ ] **IIS** enabled with ASP.NET Core hosting bundle
- [ ] **SQL Server** installed locally

---

## 🎯 Method 1: Azure Cloud Deployment (RECOMMENDED)

### Why Azure?
- ✅ Production-ready environment
- ✅ Auto-scaling capabilities
- ✅ Built-in monitoring and logging
- ✅ CI/CD integration
- ✅ Global availability

### Step-by-Step Process

#### Phase 1: Setup Azure Resources (30 minutes)

##### 1.1 Create Azure Account
```bash
# Visit https://portal.azure.com
# Sign up for free tier (includes $200 credit)
```

##### 1.2 Login via Azure CLI
```bash
# Install Azure CLI first
# Windows: Download from https://aka.ms/installazurecliwindows
# Mac: brew install azure-cli
# Linux: curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Login to your account
az login

# Verify login
az account show
```

##### 1.3 Create Resource Group
```bash
# Create a resource group to organize all resources
az group create \
  --name darksite-rg \
  --location centralindia

# Verify creation
az group list --output table
```

**Via Azure Portal:**
1. Go to [Azure Portal](https://portal.azure.com)
2. Click "Resource groups" in left menu
3. Click "+ Create"
4. Name: `darksite-rg`
5. Region: `Central India` (or your preference)
6. Click "Review + Create" → "Create"

##### 1.4 Create Azure SQL Server
```bash
# Create SQL Server
az sql server create \
  --name darksite-sql-server \
  --resource-group darksite-rg \
  --location centralindia \
  --admin-user sqladmin \
  --admin-password "YourSecureP@ssw0rd123!"

# Note: Password must be at least 8 characters with uppercase, lowercase, numbers, and symbols
```

##### 1.5 Configure SQL Server Firewall
```bash
# Allow Azure services to access
az sql server firewall-rule create \
  --resource-group darksite-rg \
  --server darksite-sql-server \
  --name AllowAzureServices \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0

# Add YOUR IP address (find it at https://whatismyipaddress.com)
az sql server firewall-rule create \
  --resource-group darksite-rg \
  --server darksite-sql-server \
  --name AllowMyIP \
  --start-ip-address YOUR_IP_HERE \
  --end-ip-address YOUR_IP_HERE

# Example: --start-ip-address 203.0.113.45
```

##### 1.6 Create SQL Database
```bash
# Create the database
az sql db create \
  --resource-group darksite-rg \
  --server darksite-sql-server \
  --name DarksiteDb \
  --service-objective Basic \
  --backup-storage-redundancy Local

# Verify creation
az sql db list \
  --resource-group darksite-rg \
  --server darksite-sql-server \
  --output table
```

##### 1.7 Run Database Scripts
```bash
# Option 1: Using sqlcmd (must be installed separately)
sqlcmd -S darksite-sql-server.database.windows.net \
  -U sqladmin \
  -P "YourSecureP@ssw0rd123!" \
  -d DarksiteDb \
  -i database/scripts/create_tables.sql

sqlcmd -S darksite-sql-server.database.windows.net \
  -U sqladmin \
  -P "YourSecureP@ssw0rd123!" \
  -d DarksiteDb \
  -i database/scripts/seed_data.sql

# Option 2: Use Azure Data Studio (GUI)
# Download from: https://docs.microsoft.com/sql/azure-data-studio/download
# Connect to: darksite-sql-server.database.windows.net
# Run scripts manually
```

##### 1.8 Create App Service Plan
```bash
# Create a shared hosting plan for both apps
az appservice plan create \
  --name darksite-plan \
  --resource-group darksite-rg \
  --sku B1 \
  --location centralindia

# B1 = Basic tier (~$13/month)
# For free tier: --sku F1 (limited to 60 min/day runtime)
```

##### 1.9 Create Backend App Service
```bash
# Create app service for API
az webapp create \
  --resource-group darksite-rg \
  --plan darksite-plan \
  --name darksite-api-YOUR_UNIQUE_ID \
  --runtime "DOTNET:8"

# Note: Replace YOUR_UNIQUE_ID with random numbers (e.g., darksite-api-12345)
# because app names must be globally unique
```

##### 1.10 Create Frontend App Service
```bash
# Create app service for Web
az webapp create \
  --resource-group darksite-rg \
  --plan darksite-plan \
  --name darksite-web-YOUR_UNIQUE_ID \
  --runtime "DOTNET:8"
```

---

#### Phase 2: Configure Applications (15 minutes)

##### 2.1 Configure Backend Connection String
```bash
# Set the database connection string
az webapp config connection-string set \
  --resource-group darksite-rg \
  --name darksite-api-YOUR_UNIQUE_ID \
  --connection-string-type SQLAzure \
  --settings DarksiteDb="Server=tcp:darksite-sql-server.database.windows.net,1433;Database=DarksiteDb;User ID=sqladmin;Password=YourSecureP@ssw0rd123!;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
```

**Via Azure Portal:**
1. Go to `darksite-api` App Service
2. Click "Configuration" in left menu
3. Click "Connection strings" tab
4. Click "+ New connection string"
5. Enter:
   - Name: `DarksiteDb`
   - Value: `Server=tcp:darksite-sql-server.database.windows.net,1433;Database=DarksiteDb;User ID=sqladmin;Password=YourSecureP@ssw0rd123!;Encrypt=True;`
   - Type: `SQLAzure`
6. Click "OK" → "Save"

##### 2.2 Configure CORS for Backend
```bash
# Allow frontend to call backend API
az webapp cors add \
  --resource-group darksite-rg \
  --name darksite-api-YOUR_UNIQUE_ID \
  --allowed-origins "https://darksite-web-YOUR_UNIQUE_ID.azurewebsites.net" "https://localhost:5001"
```

**Via Portal:**
1. Go to `darksite-api` App Service
2. Click "CORS" in left menu
3. Add Allowed Origins:
   - `https://darksite-web-YOUR_UNIQUE_ID.azurewebsites.net`
   - `https://localhost:5001` (for local testing)
4. Click "Save"

##### 2.3 Configure Frontend API URL
```bash
# Tell frontend where backend is located
az webapp config appsettings set \
  --resource-group darksite-rg \
  --name darksite-web-YOUR_UNIQUE_ID \
  --settings ApiSettings__BaseUrl="https://darksite-api-YOUR_UNIQUE_ID.azurewebsites.net"
```

---

#### Phase 3: Deploy Code (20 minutes)

##### 3.1 Prepare Backend for Deployment
```bash
# Navigate to backend project
cd backend/Darksite.API

# Restore packages
dotnet restore

# Build in Release mode
dotnet build --configuration Release

# Publish to folder
dotnet publish --configuration Release --output ./publish

# Create ZIP file
# Windows PowerShell:
Compress-Archive -Path ./publish/* -DestinationPath ./publish.zip -Force

# Linux/Mac:
# cd publish && zip -r ../publish.zip . && cd ..
```

##### 3.2 Deploy Backend to Azure
```bash
# Upload the ZIP to Azure
az webapp deployment source config-zip \
  --resource-group darksite-rg \
  --name darksite-api-YOUR_UNIQUE_ID \
  --src ./publish.zip

# Wait for deployment to complete (may take 2-3 minutes)
```

**Alternative: Deploy via Visual Studio**
1. Right-click `Darksite.API` project
2. Click "Publish..."
3. Choose "Azure" → "Azure App Service (Windows)"
4. Select your `darksite-api` app
5. Click "Publish"

##### 3.3 Prepare Frontend for Deployment
```bash
# Navigate to frontend project
cd ../../frontend/Darksite.Web

# Update appsettings.json with API URL
# Edit file to include:
{
  "ApiSettings": {
    "BaseUrl": "https://darksite-api-YOUR_UNIQUE_ID.azurewebsites.net"
  }
}

# Restore packages
dotnet restore

# Build and publish
dotnet build --configuration Release
dotnet publish --configuration Release --output ./publish

# Create ZIP
Compress-Archive -Path ./publish/* -DestinationPath ./publish.zip -Force
```

##### 3.4 Deploy Frontend to Azure
```bash
# Upload the ZIP
az webapp deployment source config-zip \
  --resource-group darksite-rg \
  --name darksite-web-YOUR_UNIQUE_ID \
  --src ./publish.zip
```

---

#### Phase 4: Verify Deployment (10 minutes)

##### 4.1 Test Backend API
```bash
# Check if API is running
curl https://darksite-api-YOUR_UNIQUE_ID.azurewebsites.net/swagger/index.html

# Test bounty endpoint
curl https://darksite-api-YOUR_UNIQUE_ID.azurewebsites.net/api/bounty

# Should return JSON array of bounties
```

##### 4.2 Test Frontend
```bash
# Open in browser
start https://darksite-web-YOUR_UNIQUE_ID.azurewebsites.net

# Or visit manually and:
# 1. Click "ENTER DARKSITE"
# 2. Login with: admin@darksite.com / password123
# 3. Verify bounties load
```

##### 4.3 Check Logs (if issues occur)
```bash
# Stream backend logs
az webapp log tail \
  --resource-group darksite-rg \
  --name darksite-api-YOUR_UNIQUE_ID

# Stream frontend logs
az webapp log tail \
  --resource-group darksite-rg \
  --name darksite-web-YOUR_UNIQUE_ID
```

---

## 🐳 Method 2: Docker Deployment

### Why Docker?
- ✅ Consistent environment across dev/prod
- ✅ Easy to scale and replicate
- ✅ Isolated dependencies
- ✅ Works on any OS

### Step-by-Step Process

#### 2.1 Create Dockerfile for Backend
Create `backend/Darksite.API/Dockerfile`:

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["Darksite.API.csproj", "./"]
RUN dotnet restore "Darksite.API.csproj"
COPY . .
RUN dotnet build "Darksite.API.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "Darksite.API.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Darksite.API.dll"]
```

#### 2.2 Create Dockerfile for Frontend
Create `frontend/Darksite.Web/Dockerfile`:

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["Darksite.Web.csproj", "./"]
RUN dotnet restore "Darksite.Web.csproj"
COPY . .
RUN dotnet build "Darksite.Web.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "Darksite.Web.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Darksite.Web.dll"]
```

#### 2.3 Create Docker Compose File
Create `docker-compose.yml` in project root:

```yaml
version: '3.8'

services:
  # SQL Server Database
  database:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: darksite-db
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourSecureP@ssw0rd123!
      - MSSQL_PID=Developer
    ports:
      - "1433:1433"
    volumes:
      - sqldata:/var/opt/mssql
    networks:
      - darksite-network

  # Backend API
  api:
    build:
      context: ./backend/Darksite.API
      dockerfile: Dockerfile
    container_name: darksite-api
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ConnectionStrings__DarksiteDb=Server=database;Database=DarksiteDb;User ID=sa;Password=YourSecureP@ssw0rd123!;TrustServerCertificate=True;
    ports:
      - "7001:80"
    depends_on:
      - database
    networks:
      - darksite-network

  # Frontend Web
  web:
    build:
      context: ./frontend/Darksite.Web
      dockerfile: Dockerfile
    container_name: darksite-web
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ApiSettings__BaseUrl=http://api:80
    ports:
      - "5001:80"
    depends_on:
      - api
    networks:
      - darksite-network

networks:
  darksite-network:
    driver: bridge

volumes:
  sqldata:
```

#### 2.4 Build and Run with Docker
```bash
# Navigate to project root
cd c:\Users\Admin\Music\darksite

# Build all containers
docker-compose build

# Start all services
docker-compose up -d

# View running containers
docker ps

# Check logs
docker-compose logs -f

# Access application
# Frontend: http://localhost:5001
# Backend: http://localhost:7001/swagger
# Database: localhost:1433
```

#### 2.5 Initialize Database (First Run)
```bash
# Connect to database container
docker exec -it darksite-db /opt/mssql-tools/bin/sqlcmd \
  -S localhost -U sa -P "YourSecureP@ssw0rd123!" \
  -Q "CREATE DATABASE DarksiteDb"

# Run creation scripts
docker exec -i darksite-db /opt/mssql-tools/bin/sqlcmd \
  -S localhost -U sa -P "YourSecureP@ssw0rd123!" \
  -d DarksiteDb < database/scripts/create_tables.sql

# Run seed scripts
docker exec -i darksite-db /opt/mssql-tools/bin/sqlcmd \
  -S localhost -U sa -P "YourSecureP@ssw0rd123!" \
  -d DarksiteDb < database/scripts/seed_data.sql
```

#### 2.6 Stop and Clean Up
```bash
# Stop all containers
docker-compose down

# Stop and remove volumes (WARNING: deletes database)
docker-compose down -v

# Remove all images
docker-compose down --rmi all
```

---

## 🪟 Method 3: Windows IIS Deployment

### Why IIS?
- ✅ Native Windows integration
- ✅ Robust performance
- ✅ Easy management with GUI
- ✅ Good for corporate environments

### Step-by-Step Process

#### 3.1 Enable IIS on Windows
```powershell
# Run PowerShell as Administrator

# Enable IIS
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServerRole
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServer
Enable-WindowsOptionalFeature -Online -FeatureName IIS-CommonHttpFeatures
Enable-WindowsOptionalFeature -Online -FeatureName IIS-HttpErrors
Enable-WindowsOptionalFeature -Online -FeatureName IIS-ApplicationDevelopment
Enable-WindowsOptionalFeature -Online -FeatureName IIS-NetFxExtensibility45
Enable-WindowsOptionalFeature -Online -FeatureName IIS-HealthAndDiagnostics
Enable-WindowsOptionalFeature -Online -FeatureName IIS-HttpLogging
Enable-WindowsOptionalFeature -Online -FeatureName IIS-Security
Enable-WindowsOptionalFeature -Online -FeatureName IIS-RequestFiltering
Enable-WindowsOptionalFeature -Online -FeatureName IIS-Performance
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServerManagementTools
Enable-WindowsOptionalFeature -Online -FeatureName IIS-ManagementConsole
```

**Via GUI:**
1. Open "Turn Windows features on or off"
2. Check "Internet Information Services"
3. Expand and check:
   - Web Management Tools → IIS Management Console
   - World Wide Web Services → Application Development Features → ASP.NET 4.8
   - World Wide Web Services → Common HTTP Features (all)
4. Click OK and wait for installation

#### 3.2 Install ASP.NET Core Hosting Bundle
```powershell
# Download hosting bundle
# Visit: https://dotnet.microsoft.com/download/dotnet/8.0
# Download: ".NET 8.0 Hosting Bundle"
# Run the installer

# Verify installation
dotnet --list-runtimes

# Restart IIS
iisreset
```

#### 3.3 Publish Applications
```bash
# Backend
cd backend\Darksite.API
dotnet publish -c Release -o C:\inetpub\darksite-api

# Frontend
cd ..\..\frontend\Darksite.Web
dotnet publish -c Release -o C:\inetpub\darksite-web
```

#### 3.4 Create IIS Application Pool
```powershell
# Open IIS Manager
# Or use PowerShell:

Import-Module WebAdministration

# Create app pool for API
New-WebAppPool -Name "DarksiteAPI"
Set-ItemProperty IIS:\AppPools\DarksiteAPI -name "managedRuntimeVersion" -value ""

# Create app pool for Web
New-WebAppPool -Name "DarksiteWeb"
Set-ItemProperty IIS:\AppPools\DarksiteWeb -name "managedRuntimeVersion" -value ""
```

#### 3.5 Create IIS Websites
```powershell
# Create API site
New-Website -Name "Darksite-API" `
  -PhysicalPath "C:\inetpub\darksite-api" `
  -ApplicationPool "DarksiteAPI" `
  -Port 7001

# Create Web site
New-Website -Name "Darksite-Web" `
  -PhysicalPath "C:\inetpub\darksite-web" `
  -ApplicationPool "DarksiteWeb" `
  -Port 5001
```

**Via IIS Manager:**
1. Open IIS Manager
2. Right-click "Sites" → "Add Website"
3. For Backend:
   - Site name: `Darksite-API`
   - Physical path: `C:\inetpub\darksite-api`
   - Port: `7001`
4. Repeat for Frontend with port `5001`

#### 3.6 Configure Connection Strings
Edit `C:\inetpub\darksite-api\appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DarksiteDb": "Server=localhost;Database=DarksiteDb;Integrated Security=True;"
  }
}
```

Edit `C:\inetpub\darksite-web\appsettings.json`:
```json
{
  "ApiSettings": {
    "BaseUrl": "http://localhost:7001"
  }
}
```

#### 3.7 Set Permissions
```powershell
# Grant IIS user access to folders
icacls "C:\inetpub\darksite-api" /grant "IIS_IUSRS:(OI)(CI)F" /T
icacls "C:\inetpub\darksite-web" /grant "IIS_IUSRS:(OI)(CI)F" /T
```

#### 3.8 Test Deployment
```bash
# Open browser
start http://localhost:7001/swagger
start http://localhost:5001
```

---

## 🐧 Method 4: Linux Server Deployment

### Why Linux?
- ✅ Free and open source
- ✅ Lower resource usage
- ✅ Strong security
- ✅ SSH access

### Step-by-Step Process (Ubuntu 22.04)

#### 4.1 Install .NET 8 Runtime
```bash
# Update system
sudo apt update
sudo apt upgrade -y

# Add Microsoft package repository
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb

# Install .NET 8
sudo apt update
sudo apt install -y dotnet-sdk-8.0

# Verify installation
dotnet --version
```

#### 4.2 Install SQL Server for Linux
```bash
# Add Microsoft SQL Server repository
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
sudo add-apt-repository "$(wget -qO- https://packages.microsoft.com/config/ubuntu/22.04/mssql-server-2022.list)"

# Install SQL Server
sudo apt update
sudo apt install -y mssql-server

# Configure SQL Server
sudo /opt/mssql/bin/mssql-conf setup
# Choose: Developer edition
# Set SA password: YourSecureP@ssw0rd123!

# Check status
systemctl status mssql-server
```

#### 4.3 Deploy Applications
```bash
# Create directories
sudo mkdir -p /var/www/darksite-api
sudo mkdir -p /var/www/darksite-web

# Copy published files (from your development machine)
# Use SCP or SFTP
scp -r backend/Darksite.API/bin/Release/net8.0/publish/* user@server:/var/www/darksite-api/
scp -r frontend/Darksite.Web/bin/Release/net8.0/publish/* user@server:/var/www/darksite-web/

# Set ownership
sudo chown -R www-data:www-data /var/www/darksite-api
sudo chown -R www-data:www-data /var/www/darksite-web
```

#### 4.4 Create Systemd Service for API
Create `/etc/systemd/system/darksite-api.service`:
```ini
[Unit]
Description=Darksite API
After=network.target

[Service]
WorkingDirectory=/var/www/darksite-api
ExecStart=/usr/bin/dotnet /var/www/darksite-api/Darksite.API.dll
Restart=always
RestartSec=10
SyslogIdentifier=darksite-api
User=www-data
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=ASPNETCORE_URLS=http://localhost:7001

[Install]
WantedBy=multi-user.target
```

#### 4.5 Create Systemd Service for Web
Create `/etc/systemd/system/darksite-web.service`:
```ini
[Unit]
Description=Darksite Web
After=network.target

[Service]
WorkingDirectory=/var/www/darksite-web
ExecStart=/usr/bin/dotnet /var/www/darksite-web/Darksite.Web.dll
Restart=always
RestartSec=10
SyslogIdentifier=darksite-web
User=www-data
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=ASPNETCORE_URLS=http://localhost:5001

[Install]
WantedBy=multi-user.target
```

#### 4.6 Start Services
```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable services (start on boot)
sudo systemctl enable darksite-api
sudo systemctl enable darksite-web

# Start services
sudo systemctl start darksite-api
sudo systemctl start darksite-web

# Check status
sudo systemctl status darksite-api
sudo systemctl status darksite-web

# View logs
sudo journalctl -u darksite-api -f
sudo journalctl -u darksite-web -f
```

#### 4.7 Install Nginx as Reverse Proxy
```bash
# Install Nginx
sudo apt install -y nginx

# Create API config
sudo nano /etc/nginx/sites-available/darksite-api
```

Add:
```nginx
server {
    listen 80;
    server_name api.yourdomain.com;

    location / {
        proxy_pass http://localhost:7001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Create Web config:
```bash
sudo nano /etc/nginx/sites-available/darksite-web
```

Add:
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:5001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable sites:
```bash
sudo ln -s /etc/nginx/sites-available/darksite-api /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/darksite-web /etc/nginx/sites-enabled/

# Test config
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

---

## 💻 Method 5: Local Development Setup

See `QUICKSTART.md` for complete local development instructions.

**Quick Start:**
```bash
# Terminal 1: Backend
cd backend/Darksite.API
dotnet run

# Terminal 2: Frontend
cd frontend/Darksite.Web
dotnet run

# Access: https://localhost:5001
```

---

## 🔧 Troubleshooting Guide

### Problem: Database Connection Failed

**Symptoms:**
- 500 Internal Server Error
- "Cannot open database" error
- Connection timeout

**Solutions:**
```bash
# 1. Verify connection string is correct
# 2. Check SQL Server is running
systemctl status mssql-server  # Linux
# Or check Services.msc on Windows

# 3. Test connection manually
sqlcmd -S your-server -U username -P password -Q "SELECT 1"

# 4. Check firewall rules
# Azure: Ensure your IP is whitelisted
# Local: Disable Windows Firewall temporarily for testing

# 5. Verify database exists
sqlcmd -S your-server -U username -P password -Q "SELECT name FROM sys.databases"
```

### Problem: API Returns 404

**Symptoms:**
- Cannot reach /api/bounty
- Swagger page not loading

**Solutions:**
```bash
# 1. Check if app is running
# Azure:
az webapp browse --name darksite-api --resource-group darksite-rg

# Local:
curl http://localhost:7001/swagger

# 2. Check application logs
# Azure:
az webapp log tail --name darksite-api --resource-group darksite-rg

# Docker:
docker logs darksite-api

# 3. Verify appsettings.json exists in published folder

# 4. Check port bindings
netstat -ano | findstr :7001  # Windows
ss -tulpn | grep :7001        # Linux
```

### Problem: CORS Error

**Symptoms:**
- Browser console: "blocked by CORS policy"
- API works in Swagger but not from frontend

**Solutions:**
```csharp
// In backend/Darksite.API/Program.cs, ensure CORS is properly configured:

builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend",
        policy => policy
            .WithOrigins("https://localhost:5001", "https://darksite-web.azurewebsites.net")
            .AllowAnyMethod()
            .AllowAnyHeader()
            .AllowCredentials());
});

app.UseCors("AllowFrontend");
```

### Problem: Frontend Shows Blank Page

**Symptoms:**
- White screen
- No errors in browser console
- CSS not loading

**Solutions:**
```bash
# 1. Check browser console for JavaScript errors
# Press F12 → Console tab

# 2. Verify static files are being served
# Check wwwroot folder exists in published app

# 3. Clear browser cache
# Ctrl + Shift + Delete

# 4. Check app is running
curl http://localhost:5001

# 5. Verify appsettings.json has correct API URL
cat appsettings.json | grep ApiSettings
```

### Problem: Docker Container Won't Start

**Symptoms:**
- Container exits immediately
- "Exited (1)" status

**Solutions:**
```bash
# 1. Check container logs
docker logs darksite-api

# 2. Run container interactively to see errors
docker run -it --rm darksite-api /bin/bash

# 3. Verify Dockerfile is correct

# 4. Check if port is already in use
docker ps -a | grep 7001

# 5. Rebuild from scratch
docker-compose down -v
docker-compose build --no-cache
docker-compose up
```

### Problem: 403 Forbidden on Azure

**Symptoms:**
- App Service shows "You do not have permission"
- Works locally but not on Azure

**Solutions:**
```bash
# 1. Check deployment succeeded
az webapp deployment list-publishing-profiles \
  --name darksite-api \
  --resource-group darksite-rg

# 2. Restart app service
az webapp restart \
  --name darksite-api \
  --resource-group darksite-rg

# 3. Check application settings
az webapp config appsettings list \
  --name darksite-api \
  --resource-group darksite-rg

# 4. Enable detailed error messages (temporarily)
# Go to Azure Portal → App Service → Configuration
# Add: ASPNETCORE_ENVIRONMENT = Development
# WARNING: Only for debugging, revert to Production after
```

---

## 📊 Post-Deployment Checklist

After deployment, verify:

- [ ] Backend API is accessible at `/swagger`
- [ ] Database connection is working
- [ ] All bounties load correctly
- [ ] Login functionality works
- [ ] Frontend can communicate with backend
- [ ] CSS and JavaScript are loading
- [ ] Spider animation is working
- [ ] No console errors in browser
- [ ] HTTPS is enabled (if applicable)
- [ ] Logs are being generated
- [ ] Application restarts after server reboot

---

## 🔐 Security Hardening (Production)

Before going to production, implement:

### 1. Password Security
```csharp
// Replace SHA256 with BCrypt
// Install: dotnet add package BCrypt.Net-Next

using BCrypt.Net;

// Hash password
string hashedPassword = BCrypt.HashPassword(password);

// Verify password
bool isValid = BCrypt.Verify(enteredPassword, hashedPassword);
```

### 2. Add JWT Authentication
```csharp
// Install: dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = "darksite-api",
            ValidAudience = "darksite-web",
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes("your-secret-key-here"))
        };
    });
```

### 3. Enable HTTPS Redirect
```csharp
// In Program.cs
app.UseHttpsRedirection();
app.UseHsts(); // HTTP Strict Transport Security
```

### 4. Use Azure Key Vault
```bash
# Store secrets in Key Vault instead of appsettings.json
az keyvault create \
  --name darksite-vault \
  --resource-group darksite-rg \
  --location centralindia

# Add secret
az keyvault secret set \
  --vault-name darksite-vault \
  --name "DbConnectionString" \
  --value "Server=..."

# Grant app access
az webapp identity assign \
  --name darksite-api \
  --resource-group darksite-rg

# Configure app to use Key Vault
az webapp config appsettings set \
  --name darksite-api \
  --resource-group darksite-rg \
  --settings KeyVaultName="darksite-vault"
```

### 5. Add Rate Limiting
```csharp
// Install: dotnet add package AspNetCoreRateLimit

builder.Services.AddMemoryCache();
builder.Services.Configure<IpRateLimitOptions>(options =>
{
    options.GeneralRules = new List<RateLimitRule>
    {
        new RateLimitRule
        {
            Endpoint = "*",
            Limit = 100,
            Period = "1m"
        }
    };
});
```

---

## 📈 Monitoring and Logging

### Enable Application Insights (Azure)
```bash
# Create Application Insights
az monitor app-insights component create \
  --app darksite-insights \
  --location centralindia \
  --resource-group darksite-rg

# Link to app service
az webapp config appsettings set \
  --name darksite-api \
  --resource-group darksite-rg \
  --settings APPLICATIONINSIGHTS_CONNECTION_STRING="<connection-string>"
```

### View Metrics
```bash
# View recent requests
az monitor app-insights metrics show \
  --app darksite-insights \
  --resource-group darksite-rg \
  --metric requests/count

# View failures
az monitor app-insights query \
  --app darksite-insights \
  --resource-group darksite-rg \
  --analytics-query "requests | where success == false | take 10"
```

---

## 💰 Cost Optimization

### Azure Cost Breakdown
- **App Service Plan (B1):** ~$13/month
- **Azure SQL Basic:** ~$5/month
- **Total:** ~$18/month

### Ways to Save:
1. **Use Free Tier** (F1): Free but limited to 60 min/day
2. **Stop resources** when not in use:
   ```bash
   az webapp stop --name darksite-api --resource-group darksite-rg
   az sql db pause --name DarksiteDb --server darksite-sql-server --resource-group darksite-rg
   ```
3. **Use Azure Student Account:** $100 free credit
4. **Delete when not needed:**
   ```bash
   az group delete --name darksite-rg --yes --no-wait
   ```

---

## 📚 Additional Resources

- **Azure Documentation:** https://docs.microsoft.com/azure
- **ASP.NET Core Deployment:** https://docs.microsoft.com/aspnet/core/host-and-deploy
- **Docker Documentation:** https://docs.docker.com
- **IIS Configuration:** https://docs.microsoft.com/iis
- **Linux Deployment:** https://docs.microsoft.com/aspnet/core/host-and-deploy/linux-nginx

---

## 🎓 Next Steps

After successful deployment:
1. **Set up CI/CD** (see `pipelines/azure-pipelines.yml`)
2. **Configure custom domain**
3. **Add SSL certificate**
4. **Implement monitoring**
5. **Set up automated backups**
6. **Create staging environment**
7. **Add automated tests**
8. **Configure auto-scaling**

---

## ✅ Summary

You now have **5 deployment options**:
1. ✅ **Azure** - Best for production
2. ✅ **Docker** - Best for portability
3. ✅ **IIS** - Best for Windows servers  
4. ✅ **Linux** - Best for cost efficiency
5. ✅ **Local** - Best for development

Choose based on your needs, budget, and infrastructure!

---

**Happy Deploying! 🚀**

**Questions?** Check existing documentation:
- `README.md` - Project overview
- `QUICKSTART.md` - Quick local setup
- `DEPLOYMENT.md` - Azure-specific guide
