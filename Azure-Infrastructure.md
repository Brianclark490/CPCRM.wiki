# Azure Infrastructure

## Resource group

**CPCRM-RG2** in West Central US.

## App Service

| Property | Value |
|----------|-------|
| Name | AzureCRM |
| Plan | ASP-CPCRMRG2-ac41 (B1, Basic) |
| OS | Linux |
| Runtime | Node 24 LTS |
| URL | azurecrm-bggvbddkbsbdbtdx.westcentralus-01.azurewebsites.net |
| Always On | Disabled (B1 limitation) |
| HTTPS Only | **false** (needs fixing) |
| Managed Identity | System-assigned |
| VNet Integration | AzureCRMVnet / AzureCRMAppSubnet |
| Outbound routing | Application traffic via VNet |

### Startup

The app is built by Oryx and starts with `npm start`, which runs `node dist/index.js`. Node modules are extracted from a tar.gz archive at startup.

### Known issues

- `httpsOnly` is set to `false` — should be enabled
- `alwaysOn` is disabled (B1 tier doesn't support it) — expect cold start delays
- `http20Enabled` is false — consider enabling for performance

## PostgreSQL

| Property | Value |
|----------|-------|
| Name | cpcrm-bn-uks-3243242 |
| SKU | Standard_B1ms (Burstable) |
| Version | 14.21 |
| Storage | 128GB, P10 tier, auto-grow disabled |
| Backup | 7 day retention, no geo-redundancy |
| HA | Disabled |
| Admin user | tszopegcfd |
| Auth | Password only (Entra AD disabled) |
| Public access | **Disabled** |
| Subnet | AzureCRMDbSubnet |
| Private DNS | privatelink.postgres.database.azure.com |

### Extensions

Currently allow-listed:
- **pgcrypto** — used for gen_random_uuid()

To add more:
```bash
az postgres flexible-server parameter set \
  --resource-group CPCRM-RG2 \
  --server-name cpcrm-bn-uks-3243242 \
  --name azure.extensions \
  --value pgcrypto,<new_extension>
```

### Connection from GitHub Actions

The DB has no public access. For CI/CD workflows that need DB connectivity:
1. Enable "Allow access to Azure services" on the PG server (quickest)
2. Use `azure/login` to add a temp firewall rule for the runner IP
3. Use a self-hosted runner inside the VNet (most secure)

## Networking

### VNet: AzureCRMVnet

| Subnet | Used by | Purpose |
|--------|---------|---------|
| AzureCRMAppSubnet | App Service | VNet integration for outbound traffic |
| AzureCRMDbSubnet | PostgreSQL | Delegated subnet for DB private endpoint |

The App Service connects to PostgreSQL via the private DNS zone (`privatelink.postgres.database.azure.com`), which resolves to the private IP on AzureCRMDbSubnet.

## Bicep conventions

- Entry point: `infra/main.bicep`
- Modules: `infra/modules/`
- Resource naming: `{app}-{env}-{resource}` (e.g. `cpcrm-prod-webapp`)
- Required tags: `environment`, `managedBy`
- Secrets in Key Vault with `@Microsoft.KeyVault` references
- `@secure()` decorator on sensitive parameters
- Managed identities preferred over connection strings

## Cost notes

| Resource | Approx monthly cost |
|----------|-------------------|
| App Service B1 | ~$13 |
| PostgreSQL B1ms | ~$15 |
| VNet / DNS | Free |
| **Total** | **~$28/month** |

The free offer on the App Service Plan expires 2026-04-12.
