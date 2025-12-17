# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Future Plans
- Add JWT authentication
- Implement BCrypt password hashing
- Add automated tests
- Create GitHub Actions workflow
- Add API rate limiting

## [1.0.0] - 2025-12-17

### Added - Initial Release

#### Features
- **Backend API** (.NET 8 Web API)
  - RESTful API endpoints for bounties and authentication
  - Entity Framework Core integration
  - Azure SQL Database support
  - Swagger/OpenAPI documentation
  
- **Frontend Web** (ASP.NET Core MVC)
  - Cyberpunk-themed UI with dark aesthetics
  - Animated spider effects
  - Responsive design
  - Integration with backend API
  
- **Database**
  - SQL Server support (LocalDB, Express, Azure SQL)
  - Database creation scripts
  - Seed data with demo bounties and hunters
  
- **DevOps**
  - Azure Pipelines CI/CD configuration
  - Multi-environment deployment support
  - Automated build and deployment

#### Documentation
- Comprehensive README with project overview
- Quick Start guide (5-minute setup)
- Complete deployment guide (5 deployment methods)
  - Azure Cloud deployment
  - Docker containerization
  - Windows IIS deployment
  - Linux server deployment
  - Local development setup
- Deployment quick reference
- Deployment checklist
- Deployment index with decision tree
- Documentation organization in `/docs` folder
- Contributing guidelines
- MIT License

#### Project Structure
- Organized folder structure
- Separated frontend and backend
- Database scripts directory
- Pipeline configurations
- Comprehensive .gitignore

### Technical Details

#### Backend
- .NET 8.0 Web API
- Entity Framework Core
- SQL Server database
- CORS configuration
- Swagger UI integration

#### Frontend
- ASP.NET Core MVC
- Razor views
- Custom CSS with cyberpunk theme
- JavaScript animations
- API client integration

#### Database Schema
- `Hunters` table for user accounts
- `Bounties` table for target listings
- Demo data seeding

#### Deployment Methods
- Azure App Service deployment
- Docker containerization with docker-compose
- IIS integration on Windows
- systemd services on Linux
- Local development environment

### Known Limitations
- Simplified password hashing (SHA256) - **not production-ready**
- No JWT authentication
- Basic error handling
- Minimal input validation
- No automated tests yet

### Security Notes
⚠️ **This is a study project** - not production-ready without:
- Implementing BCrypt/Argon2 password hashing
- Adding JWT authentication
- Input validation and sanitization
- HTTPS enforcement
- Azure Key Vault for secrets
- Application Insights monitoring
- Rate limiting

---

## Version History

### Version Numbering
- **Major** (1.x.x): Breaking changes
- **Minor** (x.1.x): New features, backward compatible
- **Patch** (x.x.1): Bug fixes

---

**Note:** This project is for educational purposes. Always follow security best practices for production deployments.
