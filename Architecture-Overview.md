# Architecture Overview

## System diagram

```
┌─────────────────────────────────────────────────────────┐
│                      Azure VNet                         │
│   (AzureCRMVnet)                                        │
│                                                         │
│   ┌─────────────────────┐   ┌────────────────────────┐  │
│   │  App Service (B1)   │   │  PostgreSQL Flexible    │  │
│   │  AzureCRM           │──▶│  Server (B1ms)          │  │
│   │  Node 24 LTS        │   │  cpcrm-bn-uks-3243242  │  │
│   │                     │   │  v14, 128GB storage     │  │
│   │  Subnet:            │   │                         │  │
│   │  AzureCRMAppSubnet  │   │  Subnet:                │  │
│   └─────────────────────┘   │  AzureCRMDbSubnet       │  │
│                             │  Private DNS zone        │  │
│                             └────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
         │                              │
         │ HTTPS                        │ Private endpoint only
         ▼                              │ (no public access)
    End users                           │
         │                              │
         ▼                              │
    Descope (external)                  │
    Authentication + RBAC               │
```

## Key design decisions

### VNet integration
The App Service and PostgreSQL server are on the same VNet but different subnets. The database has `publicNetworkAccess: Disabled` — it's only reachable from within the VNet. The App Service has VNet integration with `applicationTraffic: true` routing through the VNet.

### Descope for auth
All authentication and role management is handled by Descope. The Node.js backend validates Descope JWTs on every request. Roles and permissions are stored in Descope and delivered via JWT claims. The app database stores fine-grained object permissions but delegates identity to Descope.

### Dynamic object engine
Instead of creating a new database table for every CRM entity, CPCRM uses a metadata-driven architecture. Object definitions, field definitions, and layouts are stored in metadata tables. All record data lives in a single `records` table using JSONB for flexible field storage. See [Dynamic Object Engine](Dynamic-Object-Engine) for details.

### System-assigned managed identity
The App Service uses a system-assigned managed identity (`keyVaultReferenceIdentity: SystemAssigned`) for accessing Azure resources securely.

## Azure resources

| Resource | Name | SKU | Region |
|----------|------|-----|--------|
| Resource group | CPCRM-RG2 | — | — |
| App Service Plan | ASP-CPCRMRG2-ac41 | B1 (Basic) | West Central US |
| App Service | AzureCRM | Linux, Node 24 LTS | West Central US |
| PostgreSQL | cpcrm-bn-uks-3243242 | Standard_B1ms (Burstable) | West Central US |
| VNet | AzureCRMVnet | — | West Central US |
| Private DNS | privatelink.postgres.database.azure.com | — | — |

## URL

- App: `https://azurecrm-bggvbddkbsbdbtdx.westcentralus-01.azurewebsites.net`
- DB: `cpcrm-bn-uks-3243242.postgres.database.azure.com` (private endpoint only)
