# 📚 Documentation Overview

Welcome to the Darksite project documentation!

---

## 🚀 Quick Start

**New to Darksite?** Start here:
1. Read the main [README.md](../README.md) in the project root
2. Follow the [Quick Start Guide](guides/QUICKSTART.md) for local setup (5 minutes)
3. Choose a [deployment method](deployment/DEPLOYMENT_INDEX.md) when ready

---

## 📖 Documentation Structure

### 📂 `/docs/deployment/`
**Complete deployment documentation for all environments**

| Document | Description | For |
|----------|-------------|-----|
| [DEPLOYMENT_INDEX.md](deployment/DEPLOYMENT_INDEX.md) | 🗂️ **START HERE** - Complete guide to all deployment docs | Everyone |
| [DEPLOYMENT_COMPLETE.md](deployment/DEPLOYMENT_COMPLETE.md) | 📖 Complete guide with 5 deployment methods | First-time deployers |
| [DEPLOYMENT_QUICKREF.md](deployment/DEPLOYMENT_QUICKREF.md) | ⚡ Quick reference with copy-paste commands | Experienced users |
| [DEPLOYMENT_CHECKLIST.md](deployment/DEPLOYMENT_CHECKLIST.md) | ✅ Verification checklist for all deployments | QA/Team leads |
| [DEPLOYMENT.md](deployment/DEPLOYMENT.md) | ☁️ Azure-specific deployment guide | Azure specialists |

### 📂 `/docs/guides/`
**User guides and tutorials**

| Document | Description |
|----------|-------------|
| [QUICKSTART.md](guides/QUICKSTART.md) | 🚀 5-minute local development setup |

---

## 🎯 Quick Links by Role

### 👨‍💻 Developers
- **Local Setup:** [Quick Start Guide](guides/QUICKSTART.md)
- **API Documentation:** Backend Swagger at `https://localhost:7001/swagger`
- **Project Structure:** See main [README.md](../README.md#-project-structure)

### 🚀 DevOps Engineers
- **Deployment Index:** [All Deployment Options](deployment/DEPLOYMENT_INDEX.md)
- **Azure Deployment:** [Azure Guide](deployment/DEPLOYMENT.md)
- **Docker Deployment:** [Complete Guide - Docker Section](deployment/DEPLOYMENT_COMPLETE.md#-method-2-docker-deployment)
- **CI/CD Pipeline:** See `/pipelines/azure-pipelines.yml`

### 🧪 QA/Testers
- **Testing Checklist:** [Deployment Checklist](deployment/DEPLOYMENT_CHECKLIST.md#-testing-checklist)
- **Demo Credentials:** See [Quick Start](guides/QUICKSTART.md#-demo-data)
- **Test Endpoints:** [Quick Reference](deployment/DEPLOYMENT_QUICKREF.md#--test-endpoints)

### 📊 Project Managers
- **Project Overview:** Main [README.md](../README.md)
- **Deployment Options:** [Comparison Table](deployment/DEPLOYMENT_INDEX.md#-deployment-methods-comparison)
- **Cost Estimation:** [Azure Costs](deployment/DEPLOYMENT_COMPLETE.md#-cost-optimization)

---

## 🔍 Find What You Need

### I want to...

**...deploy to production**
→ [Azure Deployment Guide](deployment/DEPLOYMENT.md)

**...deploy locally for testing**
→ [Quick Start Guide](guides/QUICKSTART.md)

**...use Docker containers**
→ [Docker Deployment](deployment/DEPLOYMENT_COMPLETE.md#-method-2-docker-deployment)

**...set up CI/CD**
→ [Azure Pipeline Configuration](deployment/DEPLOYMENT.md#phase-4-setup-cicd-with-azure-devops)

**...troubleshoot issues**
→ [Troubleshooting Guide](deployment/DEPLOYMENT_COMPLETE.md#-troubleshooting-guide)

**...verify deployment**
→ [Deployment Checklist](deployment/DEPLOYMENT_CHECKLIST.md)

**...understand the architecture**
→ [Main README - Architecture](../README.md#-high-level-architecture)

---

## 📊 Deployment Decision Tree

```
┌─────────────────────────────────┐
│  What are you trying to do?    │
└─────────────┬───────────────────┘
              │
    ┌─────────┴─────────┐
    │                   │
   Test              Deploy
    │                   │
    ▼                   ▼
Quick Start      Production Ready?
    │                   │
    │         ┌─────────┴──────────┐
    │        Yes                   No
    │         │                     │
    │    Cloud Hosting?        Docker/IIS/Linux
    │         │                     │
    │    ┌────┴────┐               │
    │   Yes       No               │
    │    │         │                │
    │  Azure   Windows/Linux       │
    │    │         │                │
    ▼    ▼         ▼                ▼
  Local│Azure   IIS/Linux      Container
       │Guide    Guide          Guide
       │
       └─ See DEPLOYMENT_COMPLETE.md
```

---

## 🔄 Documentation Updates

This documentation is maintained alongside the codebase. 

- **Last Major Update:** 2025-12-17
- **Version:** 1.0
- **Status:** ✅ Complete

### Contributing to Docs
See [CONTRIBUTING.md](../.github/CONTRIBUTING.md) (if available)

---

## 📞 Need Help?

1. **Check the docs:** Most questions are answered in the deployment guides
2. **Check troubleshooting:** [Common issues](deployment/DEPLOYMENT_COMPLETE.md#-troubleshooting-guide)
3. **Check checklists:** [Verification steps](deployment/DEPLOYMENT_CHECKLIST.md)

---

## 📚 External Resources

- **ASP.NET Core Docs:** https://docs.microsoft.com/aspnet/core
- **Azure Documentation:** https://docs.microsoft.com/azure
- **Docker Documentation:** https://docs.docker.com
- **Entity Framework Core:** https://docs.microsoft.com/ef/core

---

**Happy Learning! 📖**
