# 📁 Project Structure

Complete overview of the Darksite repository organization.

---

## 🗂️ Directory Tree

```
darksite/
├── 📄 README.md                    # Project overview and main documentation
├── 📄 LICENSE                      # MIT License
├── 📄 CHANGELOG.md                 # Version history and changes
├── 📄 .gitignore                   # Git ignore rules
│
├── 📂 .github/                     # GitHub-specific files
│   └── 📄 CONTRIBUTING.md          # Contribution guidelines
│
├── 📂 docs/                        # 📚 All Documentation
│   ├── 📄 README.md                # Documentation index
│   │
│   ├── 📂 deployment/              # Deployment guides
│   │   ├── 📄 DEPLOYMENT_INDEX.md          # Guide to all deployment docs
│   │   ├── 📄 DEPLOYMENT_COMPLETE.md       # Complete guide (5 methods)
│   │   ├── 📄 DEPLOYMENT_QUICKREF.md       # Quick reference commands
│   │   ├── 📄 DEPLOYMENT_CHECKLIST.md      # Verification checklist
│   │   └── 📄 DEPLOYMENT.md                # Azure-specific guide
│   │
│   └── 📂 guides/                  # User guides
│       └── 📄 QUICKSTART.md        # 5-minute local setup
│
├── 📂 backend/                     # 🔧 Backend API
│   └── 📂 Darksite.API/
│       ├── 📂 Controllers/         # API Controllers
│       │   ├── AuthController.cs   # Authentication endpoints
│       │   └── BountyController.cs # Bounty CRUD operations
│       │
│       ├── 📂 Data/               # Database context
│       │   └── DarksiteDbContext.cs
│       │
│       ├── 📂 Models/             # Data models
│       │   ├── Bounty.cs
│       │   ├── Hunter.cs
│       │   └── AuthModels.cs
│       │
│       ├── 📄 Program.cs           # Application entry point
│       ├── 📄 appsettings.json     # Configuration
│       └── 📄 Darksite.API.csproj  # Project file
│
├── 📂 frontend/                    # 🎨 Frontend Web
│   └── 📂 Darksite.Web/
│       ├── 📂 Controllers/         # MVC Controllers
│       │   ├── HomeController.cs
│       │   └── BountyController.cs
│       │
│       ├── 📂 Models/             # View models
│       │   └── ErrorViewModel.cs
│       │
│       ├── 📂 Views/              # Razor views
│       │   ├── 📂 Home/
│       │   │   ├── Index.cshtml    # Landing page
│       │   │   └── Login.cshtml    # Login page
│       │   │
│       │   ├── 📂 Bounty/
│       │   │   └── Index.cshtml    # Bounty board
│       │   │
│       │   └── 📂 Shared/
│       │       ├── _Layout.cshtml  # Layout template
│       │       └── Error.cshtml    # Error page
│       │
│       ├── 📂 wwwroot/            # Static files
│       │   ├── 📂 css/
│       │   │   └── site.css        # Main stylesheet
│       │   │
│       │   ├── 📂 js/
│       │   │   ├── spider.js       # Spider animation
│       │   │   ├── scroll-effects.js
│       │   │   └── api-client.js   # API integration
│       │   │
│       │   └── 📂 images/         # Static images
│       │
│       ├── 📄 Program.cs           # Application entry point
│       ├── 📄 appsettings.json     # Configuration
│       └── 📄 Darksite.Web.csproj  # Project file
│
├── 📂 database/                    # 🗄️ Database Scripts
│   └── 📂 scripts/
│       ├── 📄 create_tables.sql    # Schema creation
│       └── 📄 seed_data.sql        # Sample data
│
└── 📂 pipelines/                   # 🚀 CI/CD
    └── 📄 azure-pipelines.yml      # Azure DevOps pipeline
```

---

## 📊 File Count Summary

| Directory | Files | Purpose |
|-----------|-------|---------|
| **Root** | 4 | Core project files |
| **docs/** | 7 | All documentation |
| **backend/** | ~15 | Backend API code |
| **frontend/** | ~25 | Frontend web code |
| **database/** | 2 | Database scripts |
| **pipelines/** | 1 | CI/CD configuration |
| **.github/** | 1 | GitHub files |
| **Total** | ~55 | Complete project |

---

## 🎯 Key Files Explained

### Root Level

#### `README.md`
- **Purpose:** Main project documentation
- **Contains:** Overview, tech stack, architecture, deployment info
- **Target audience:** Everyone

#### `LICENSE`
- **Purpose:** Legal licensing information
- **Type:** MIT License
- **Note:** Includes educational use disclaimer

#### `CHANGELOG.md`
- **Purpose:** Version history and release notes
- **Format:** Keep a Changelog standard
- **Use:** Track project evolution

#### `.gitignore`
- **Purpose:** Files to exclude from Git
- **Includes:** 
  - Build outputs (`bin/`, `obj/`)
  - User-specific files (`.vs/`, `.vscode/`)
  - Environment files (`.env`)
  - Secrets and credentials

---

## 📚 Documentation Organization

All documentation is now centralized in `/docs/`:

### `/docs/deployment/`
**Complete deployment documentation**
- 5 different deployment guides
- Quick reference commands
- Verification checklists
- Azure-specific instructions

### `/docs/guides/`
**User guides and tutorials**
- Quick start for local development
- Feature walkthroughs
- Best practices

---

## 🔧 Backend Structure

### Controllers (`/backend/Darksite.API/Controllers/`)
- **AuthController.cs:** Login, registration, authentication
- **BountyController.cs:** CRUD operations for bounties

### Models (`/backend/Darksite.API/Models/`)
- **Bounty.cs:** Bounty entity definition
- **Hunter.cs:** User/Hunter entity
- **AuthModels.cs:** DTOs for authentication

### Data Layer (`/backend/Darksite.API/Data/`)
- **DarksiteDbContext.cs:** Entity Framework database context
- Handles database connections and migrations

---

## 🎨 Frontend Structure

### Controllers (`/frontend/Darksite.Web/Controllers/`)
- **HomeController.cs:** Landing page, login routing
- **BountyController.cs:** Bounty board display

### Views (`/frontend/Darksite.Web/Views/`)
Organized by feature:
- **Home/:** Landing page and login
- **Bounty/:** Bounty board and details
- **Shared/:** Layout templates and partials

### Static Files (`/frontend/Darksite.Web/wwwroot/`)

#### CSS (`/wwwroot/css/`)
- **site.css:** Main stylesheet
  - Cyberpunk theme
  - Dark background (#0a0a0f)
  - Neon accents
  - Animations

#### JavaScript (`/wwwroot/js/`)
- **spider.js:** Spider drop animation
- **scroll-effects.js:** Parallax and scroll effects
- **api-client.js:** Backend API integration

#### Images (`/wwwroot/images/`)
- Static image assets
- Icons and graphics

---

## 🗄️ Database Organization

### `/database/scripts/`

#### `create_tables.sql`
Creates database schema:
- `Hunters` table (users)
- `Bounties` table (targets)
- Indexes and constraints

#### `seed_data.sql`
Populates demo data:
- 3 demo hunter accounts
- 8 fictional bounty targets
- Test credentials

---

## 🚀 Pipeline Configuration

### `/pipelines/azure-pipelines.yml`
Azure DevOps pipeline that:
1. Restores NuGet packages
2. Builds backend and frontend
3. Runs tests (if present)
4. Publishes artifacts
5. Deploys to Azure App Services

Supports multiple environments:
- Development
- Staging
- Production

---

## 📦 Project Files

### Backend (`Darksite.API.csproj`)
**NuGet Packages:**
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.SqlServer
- Swashbuckle.AspNetCore (Swagger)
- Microsoft.AspNetCore.OpenApi

### Frontend (`Darksite.Web.csproj`)
**NuGet Packages:**
- Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation (Dev)

---

## 🔍 How to Navigate

### For Development
1. **Backend code:** `/backend/Darksite.API/`
2. **Frontend code:** `/frontend/Darksite.Web/`
3. **Styles:** `/frontend/Darksite.Web/wwwroot/css/`
4. **Scripts:** `/frontend/Darksite.Web/wwwroot/js/`

### For Deployment
1. **Start here:** `/docs/README.md`
2. **Quick local setup:** `/docs/guides/QUICKSTART.md`
3. **Production deployment:** `/docs/deployment/DEPLOYMENT_INDEX.md`

### For Database
1. **Schema:** `/database/scripts/create_tables.sql`
2. **Sample data:** `/database/scripts/seed_data.sql`
3. **DbContext:** `/backend/Darksite.API/Data/DarksiteDbContext.cs`

---

## 🎯 File Naming Conventions

### Backend
- **Controllers:** `[Feature]Controller.cs`
- **Models:** `[Entity].cs`
- **Services:** `[Feature]Service.cs` (if used)

### Frontend
- **Views:** `[Page].cshtml`
- **Controllers:** `[Feature]Controller.cs`
- **Styles:** `[feature].css` or `site.css`
- **Scripts:** `[feature].js`

### Documentation
- **Guides:** `[TOPIC].md` (UPPERCASE)
- **Special:** `README.md`, `CHANGELOG.md`, `LICENSE`

---

## 📈 Project Size

### Code Statistics
- **C# Files:** ~20 files
- **Razor Views:** ~10 files
- **JavaScript Files:** ~3 files
- **CSS Files:** ~1 file
- **SQL Scripts:** 2 files
- **Documentation:** 7 files
- **Configuration:** ~5 files

### Lines of Code (Approximate)
- **Backend:** ~1,500 lines
- **Frontend:** ~1,000 lines
- **Documentation:** ~3,000 lines
- **Total:** ~5,500 lines

---

## 🔄 Workflow

### Development Flow
```
1. Clone repository
2. Navigate to backend → Run API
3. Navigate to frontend → Run web
4. Make changes
5. Test locally
6. Commit to Git
```

### Deployment Flow
```
1. Read deployment docs
2. Choose deployment method
3. Follow guide
4. Verify with checklist
5. Monitor & maintain
```

---

## 📝 Maintenance Notes

### Regular Updates
- **Dependencies:** Update NuGet packages regularly
- **Documentation:** Keep deployment guides current
- **Database:** Version migrations properly
- **Changelog:** Document all significant changes

### Code Organization
- Keep controllers thin
- Use services for business logic
- Separate concerns (MVC pattern)
- Document public APIs

---

**Project structure is optimized for:**
- ✅ Easy navigation
- ✅ Clear separation of concerns
- ✅ Professional organization
- ✅ Scalable architecture
- ✅ Comprehensive documentation

---

**Last updated:** 2025-12-17
