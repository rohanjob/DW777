# ✅ Deployment Checklist - Darksite Project

> **Step-by-step checklist to ensure successful deployment**

---

## 📋 Pre-Deployment Checklist

### Code Preparation
- [ ] All code committed to Git
- [ ] No sensitive data in appsettings.json
- [ ] Connection strings use environment variables/configuration
- [ ] All dependencies in .csproj files are up to date
- [ ] Project builds without errors: `dotnet build`
- [ ] All tests pass (if applicable): `dotnet test`
- [ ] Database scripts are ready (create_tables.sql, seed_data.sql)

### Environment Setup
- [ ] .NET 8 SDK installed
- [ ] SQL Server accessible
- [ ] Azure CLI installed (for Azure deployment)
- [ ] Docker Desktop installed (for Docker deployment)
- [ ] Required ports are available (5001, 7001, 1433)
- [ ] Firewall rules configured

---

## 🌐 Azure Deployment Checklist

### Phase 1: Azure Account Setup
- [ ] Azure account created
- [ ] Valid payment method added
- [ ] Azure CLI installed and logged in: `az login`
- [ ] Azure subscription verified: `az account show`

### Phase 2: Resource Creation
- [ ] Resource group created: `darksite-rg`
- [ ] Azure SQL Server created: `darksite-sql-server`
- [ ] SQL Server firewall rules configured:
  - [ ] Azure services allowed (0.0.0.0)
  - [ ] Your IP address added
- [ ] Azure SQL Database created: `DarksiteDb`
- [ ] Database service tier selected (Basic/Standard)
- [ ] App Service Plan created: `darksite-plan`
- [ ] Backend App Service created: `darksite-api`
- [ ] Frontend App Service created: `darksite-web`

### Phase 3: Database Setup
- [ ] Connected to Azure SQL via sqlcmd or Azure Data Studio
- [ ] `create_tables.sql` executed successfully
- [ ] `seed_data.sql` executed successfully
- [ ] Test data visible in database:
  ```sql
  SELECT * FROM Bounties;
  SELECT * FROM Hunters;
  ```

### Phase 4: Backend Configuration
- [ ] Connection string set in App Service configuration
- [ ] Connection string type set to `SQLAzure`
- [ ] CORS origins configured:
  - [ ] Frontend URL added
  - [ ] `https://localhost:5001` added (for testing)
- [ ] Environment variables set (if any)

### Phase 5: Frontend Configuration
- [ ] API base URL set in configuration: `ApiSettings__BaseUrl`
- [ ] CORS policy matches backend URL
- [ ] Static files configured properly

### Phase 6: Code Deployment
- [ ] Backend published locally: `dotnet publish -c Release`
- [ ] Backend ZIP created
- [ ] Backend deployed to Azure: `az webapp deployment source config-zip`
- [ ] Frontend published locally: `dotnet publish -c Release`
- [ ] Frontend ZIP created
- [ ] Frontend deployed to Azure: `az webapp deployment source config-zip`

### Phase 7: Verification
- [ ] Backend URL accessible: `https://darksite-api.azurewebsites.net`
- [ ] Swagger UI loading: `/swagger/index.html`
- [ ] API endpoints responding:
  - [ ] `GET /api/bounty` returns data
  - [ ] `POST /api/auth/login` accepts credentials
- [ ] Frontend URL accessible: `https://darksite-web.azurewebsites.net`
- [ ] Can click "ENTER DARKSITE" button
- [ ] Login page loads
- [ ] Can login with demo credentials
- [ ] Bounty board displays data from API
- [ ] No console errors in browser (F12)

### Phase 8: Monitoring
- [ ] Application Insights enabled
- [ ] Logs configured and visible
- [ ] Alerts set up (optional)
- [ ] Metrics dashboard created (optional)

---

## 🐳 Docker Deployment Checklist

### Preparation
- [ ] Docker Desktop installed and running
- [ ] Docker Compose installed
- [ ] Dockerfiles created:
  - [ ] `backend/Darksite.API/Dockerfile`
  - [ ] `frontend/Darksite.Web/Dockerfile`
- [ ] `docker-compose.yml` created in project root

### Build Process
- [ ] Backend published: `dotnet publish -c Release`
- [ ] Frontend published: `dotnet publish -c Release`
- [ ] Docker images built: `docker-compose build`
- [ ] No build errors in output

### Container Setup
- [ ] Docker Compose file configured with:
  - [ ] Database service (SQL Server)
  - [ ] Backend API service
  - [ ] Frontend Web service
  - [ ] Network configuration
  - [ ] Volume mounts
- [ ] Environment variables set in compose file
- [ ] Port mappings correct:
  - [ ] Database: 1433:1433
  - [ ] Backend: 7001:80
  - [ ] Frontend: 5001:80

### Startup
- [ ] Containers started: `docker-compose up -d`
- [ ] All containers running: `docker ps`
- [ ] No error logs: `docker-compose logs`
- [ ] Database initialized:
  - [ ] Database created
  - [ ] Tables created
  - [ ] Seed data inserted

### Verification
- [ ] Backend accessible: `http://localhost:7001/swagger`
- [ ] Frontend accessible: `http://localhost:5001`
- [ ] API returning data
- [ ] Frontend communicates with backend
- [ ] Login functionality works
- [ ] Bounties load correctly

---

## 🪟 IIS Deployment Checklist

### IIS Setup
- [ ] Windows Server or Windows 10/11 Pro
- [ ] IIS role installed
- [ ] IIS Management Console accessible
- [ ] .NET 8 Hosting Bundle installed
- [ ] IIS restarted after hosting bundle: `iisreset`

### Application Setup
- [ ] Backend published to: `C:\inetpub\darksite-api`
- [ ] Frontend published to: `C:\inetpub\darksite-web`
- [ ] App Pools created:
  - [ ] `DarksiteAPI` (No Managed Code)
  - [ ] `DarksiteWeb` (No Managed Code)
- [ ] Websites created in IIS:
  - [ ] `Darksite-API` on port 7001
  - [ ] `Darksite-Web` on port 5001
- [ ] Application Pool assigned to websites

### Configuration
- [ ] Connection strings updated in:
  - [ ] `C:\inetpub\darksite-api\appsettings.json`
- [ ] API URL updated in:
  - [ ] `C:\inetpub\darksite-web\appsettings.json`
- [ ] Permissions set:
  - [ ] IIS_IUSRS has read/execute on folders
  - [ ] Application pool identity has access

### Testing
- [ ] Backend loads: `http://localhost:7001/swagger`
- [ ] Frontend loads: `http://localhost:5001`
- [ ] Event Viewer shows no errors
- [ ] IIS logs accessible
- [ ] Application pool stays running (doesn't crash)

---

## 🐧 Linux Deployment Checklist

### Server Setup
- [ ] Ubuntu 22.04 LTS (or compatible)
- [ ] Server accessible via SSH
- [ ] User has sudo privileges
- [ ] Firewall configured (ufw/iptables)

### Software Installation
- [ ] .NET 8 SDK installed: `dotnet --version`
- [ ] SQL Server for Linux installed
- [ ] SQL Server running: `systemctl status mssql-server`
- [ ] Nginx installed: `nginx -v`

### Application Deployment
- [ ] Applications copied to server:
  - [ ] `/var/www/darksite-api/`
  - [ ] `/var/www/darksite-web/`
- [ ] Ownership set: `chown -R www-data:www-data`
- [ ] Permissions correct: `chmod -R 755`

### Service Configuration
- [ ] Systemd service created: `/etc/systemd/system/darksite-api.service`
- [ ] Systemd service created: `/etc/systemd/system/darksite-web.service`
- [ ] Services enabled: `systemctl enable`
- [ ] Services started: `systemctl start`
- [ ] Services running without errors: `systemctl status`

### Nginx Configuration
- [ ] Nginx config created for API: `/etc/nginx/sites-available/darksite-api`
- [ ] Nginx config created for Web: `/etc/nginx/sites-available/darksite-web`
- [ ] Configs symlinked to sites-enabled
- [ ] Nginx config tested: `nginx -t`
- [ ] Nginx reloaded: `systemctl reload nginx`

### Verification
- [ ] API accessible via domain/IP
- [ ] Frontend accessible via domain/IP
- [ ] Services auto-restart on failure
- [ ] Logs visible: `journalctl -u darksite-api`
- [ ] No permission errors
- [ ] Database connection working

---

## 💻 Local Development Checklist

### Initial Setup
- [ ] .NET 8 SDK installed
- [ ] SQL Server LocalDB or Express installed
- [ ] Visual Studio Code or Visual Studio 2022 installed
- [ ] Git repository cloned

### Backend Setup
- [ ] Navigated to `backend/Darksite.API`
- [ ] Packages restored: `dotnet restore`
- [ ] Project builds: `dotnet build`
- [ ] Connection string in `appsettings.json` correct
- [ ] Database created (auto or manual)
- [ ] Backend running: `dotnet run`
- [ ] Swagger accessible: `https://localhost:7001/swagger`

### Frontend Setup
- [ ] Navigated to `frontend/Darksite.Web`
- [ ] Packages restored: `dotnet restore`
- [ ] Project builds: `dotnet build`
- [ ] API URL in `appsettings.json` correct
- [ ] Frontend running: `dotnet run`
- [ ] Website accessible: `https://localhost:5001`

### Testing
- [ ] Can navigate to landing page
- [ ] "ENTER DARKSITE" button works
- [ ] Login page loads
- [ ] Can login with demo credentials
- [ ] Bounty board loads with data
- [ ] Spider animation working
- [ ] No console errors
- [ ] API calls successful (check Network tab)

---

## 🔒 Security Checklist (Production)

### Pre-Production Security
- [ ] Passwords NOT in source code
- [ ] Secrets in Azure Key Vault (not appsettings.json)
- [ ] HTTPS enabled and enforced
- [ ] CORS properly configured (not `AllowAny`)
- [ ] Password hashing changed from SHA256 to BCrypt/Argon2
- [ ] JWT authentication implemented
- [ ] Input validation added
- [ ] SQL injection protection verified
- [ ] XSS protection implemented
- [ ] CSRF tokens added (for forms)
- [ ] Rate limiting configured
- [ ] Error messages don't expose stack traces in production

### Infrastructure Security
- [ ] Firewall rules limit access
- [ ] SQL Server not publicly accessible
- [ ] App Service using managed identity
- [ ] Least privilege access configured
- [ ] Backup policy in place
- [ ] SSL/TLS certificates valid
- [ ] Security headers added (HSTS, X-Frame-Options)

---

## 🧪 Testing Checklist

### Functional Testing
- [ ] Can view landing page
- [ ] Can navigate to login
- [ ] Can register new user
- [ ] Can login with existing user
- [ ] Can view all bounties
- [ ] Can filter by threat level (if implemented)
- [ ] Mobile responsive design works
- [ ] Animations load correctly
- [ ] API returns correct data
- [ ] Error handling works (try invalid login)

### Performance Testing
- [ ] Page load time < 3 seconds
- [ ] API response time < 500ms
- [ ] Images optimized
- [ ] No memory leaks
- [ ] Concurrent users supported

### Browser Testing
- [ ] Works in Chrome
- [ ] Works in Firefox
- [ ] Works in Edge
- [ ] Works in Safari (if applicable)
- [ ] Mobile browsers tested

---

## 📊 Post-Deployment Checklist

### Monitoring
- [ ] Application logs reviewed
- [ ] No critical errors in logs
- [ ] Performance metrics baseline established
- [ ] Uptime monitoring configured
- [ ] Error tracking configured (Application Insights)

### Documentation
- [ ] Deployment documented
- [ ] Credentials stored securely
- [ ] Runbook created for common issues
- [ ] Team notified of deployment
- [ ] Rollback plan documented

### Maintenance
- [ ] Backup schedule confirmed
- [ ] Update strategy defined
- [ ] Monitoring alerts configured
- [ ] Support contacts defined
- [ ] Disaster recovery plan created

---

## 🚨 Troubleshooting Checklist

### Database Issues
- [ ] SQL Server running
- [ ] Connection string correct
- [ ] Firewall allows connections
- [ ] Database exists
- [ ] Tables created
- [ ] User has permissions

### API Issues
- [ ] App Service running
- [ ] Correct runtime (.NET 8)
- [ ] Environment variables set
- [ ] Connection string configured
- [ ] CORS configured
- [ ] Logs show no errors

### Frontend Issues
- [ ] App Service running
- [ ] Static files deployed
- [ ] API URL correct in config
- [ ] CORS allows frontend origin
- [ ] Browser cache cleared
- [ ] JavaScript console shows no errors

### Network Issues
- [ ] Firewall ports open
- [ ] DNS resolving correctly
- [ ] SSL certificate valid
- [ ] Load balancer configured (if used)
- [ ] CDN configured (if used)

---

## 📈 Performance Optimization Checklist

### Backend
- [ ] Database queries optimized
- [ ] Indexes added to frequently queried columns
- [ ] Response compression enabled
- [ ] Caching implemented (if needed)
- [ ] Connection pooling configured

### Frontend
- [ ] Static files minified
- [ ] Images compressed
- [ ] CSS/JS bundled
- [ ] Lazy loading implemented
- [ ] CDN configured for static assets

### Infrastructure
- [ ] Auto-scaling configured
- [ ] Load balancing set up (if needed)
- [ ] Database read replicas (if needed)
- [ ] Content delivery network (CDN) configured

---

## 💰 Cost Optimization Checklist

### Azure Resources
- [ ] Right-sized App Service Plan
- [ ] Database tier appropriate for load
- [ ] Unused resources deleted
- [ ] Auto-shutdown configured for non-prod
- [ ] Reserved instances considered (if long-term)
- [ ] Cost alerts set up
- [ ] Resource tags applied for tracking

---

## ✅ Final Sign-Off

### Before Going Live
- [ ] All checklists above completed
- [ ] Stakeholders notified
- [ ] Documentation updated
- [ ] Backup verified
- [ ] Rollback plan tested
- [ ] Support team briefed
- [ ] Monitoring confirmed working
- [ ] Performance acceptable
- [ ] Security scan passed
- [ ] Load testing completed (if production)

### Sign-Off
- [ ] **Deployed by:** _______________
- [ ] **Date:** _______________
- [ ] **Environment:** Production / Staging / Dev
- [ ] **Version:** _______________
- [ ] **Approved by:** _______________

---

## 📚 Reference Documents

- **Complete Deployment Guide:** `DEPLOYMENT_COMPLETE.md`
- **Quick Reference:** `DEPLOYMENT_QUICKREF.md`
- **Azure Guide:** `DEPLOYMENT.md`
- **Quick Start:** `QUICKSTART.md`
- **Project Overview:** `README.md`

---

**Use this checklist for every deployment to ensure nothing is missed! ✅**
