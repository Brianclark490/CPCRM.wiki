# CPCRM Wiki

## What is CPCRM?

A custom CRM application built on React + TypeScript, Node.js, Descope auth, and Azure PaaS. CPCRM features a Salesforce-style dynamic object engine where admins can create custom objects, fields, relationships, and layouts at runtime without code changes.

## Quick links

| Page | Description |
|------|-------------|
| [Architecture Overview](Architecture-Overview) | Stack, infrastructure, and how the pieces connect |
| [Dynamic Object Engine](Dynamic-Object-Engine) | The metadata-driven data model — objects, fields, records, relationships |
| [RBAC and Permissions](RBAC-and-Permissions) | Roles, object permissions, record visibility, field-level access |
| [Database Schema](Database-Schema) | All tables, relationships, and migration conventions |
| [API Reference](API-Reference) | Every endpoint, request/response shapes, and auth requirements |
| [Agent Setup](Agent-Setup) | GitHub Copilot agents, custom agents, and how to use them |
| [Azure Infrastructure](Azure-Infrastructure) | App Service, PostgreSQL, VNet, Bicep conventions |
| [Development Guide](Development-Guide) | Local setup, commands, Git workflow, CI/CD pipeline |
| [Roadmap](Roadmap) | What's built, what's in progress, what's next |

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript |
| Backend | Node.js API service |
| Auth | Descope (RBAC, session management) |
| Database | Azure PostgreSQL Flexible Server v14 |
| Hosting | Azure App Service (Linux, Node 24 LTS, B1) |
| Infrastructure | Azure Bicep (IaC) |
| Source control | GitHub Enterprise |
| Work tracking | Azure DevOps Boards |
| CI/CD | GitHub Actions + Copilot agents |
