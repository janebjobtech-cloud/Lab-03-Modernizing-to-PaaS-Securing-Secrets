# Lab-03-Modernizing-to-PaaS-Securing-Secrets
Lab 03 — Modernizing to PaaS &amp; Securing Secrets. Covers the IaaS-to-PaaS migration, Azure SQL Database deployment, Key Vault secret storage, Managed Identity configuration, RBAC role assignments, end-to-end CLI validation via SSH, and Azure Monitor observability. Built to demonstrate Zero Trust and least-privilege security principles

# 🔑 Lab 03 — Modernizing to PaaS & Securing Secrets

![Azure](https://img.shields.io/badge/Azure-PaaS%20%2F%20Key%20Vault%20%2F%20SQL-0078d4?style=flat&logo=microsoftazure&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-yellow?style=flat)
![Time](https://img.shields.io/badge/Estimated%20Time-60%20Minutes-blue?style=flat)
![Security](https://img.shields.io/badge/Security-Zero%20Trust%20%2F%20Least%20Privilege-red?style=flat)
![Identity](https://img.shields.io/badge/Identity-Managed%20Identity%20%2B%20RBAC-purple?style=flat)

---

## 📋 Overview

This lab represents a meaningful architectural evolution: replacing the self-managed database VM from Lab 02 with **Azure SQL Database** — a fully managed PaaS service — and securing its credentials using **Azure Key Vault** and **Managed Identity**.

The result is an end-to-end secure access pipeline where the web server retrieves the SQL password from Key Vault using its own cloud identity, connects to the database, and executes queries — **without a single hardcoded credential anywhere in the environment.**

This pattern — Managed Identity + Key Vault + PaaS database — is the standard used in enterprise-grade Azure production environments and directly maps to Zero Trust and least-privilege security principles.

---

## 🏗️ Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                          AZURE SUBSCRIPTION                                  │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │                  Resource Group: rg-lab03-[yourname]                    │ │
│  │                                                                         │ │
│  │   ┌─────────────────────┐          ┌──────────────────────────────┐    │ │
│  │   │   Azure Key Vault   │          │       Azure SQL Server        │    │ │
│  │   │  kv-lab03-[yourname]│          │   sql-server-[yourname]       │    │ │
│  │   │─────────────────────│          │──────────────────────────────│    │ │
│  │   │ Secret:             │          │  Database: sqldb-app          │    │ │
│  │   │ SqlAdminPassword ───┼──────┐   │  Tier: Basic (DTU)           │    │ │
│  │   │                     │      │   │  FQDN: *.database.windows.net│    │ │
│  │   │ Permission Model:   │      │   │  Auth: SQL Authentication     │    │ │
│  │   │ Azure RBAC          │      │   │  Firewall: Public Endpoint    │    │ │
│  │   └─────────────────────┘      │   └──────────────────────────────┘    │ │
│  │            ▲                   │                   ▲                    │ │
│  │            │ RBAC Role:        │                   │                    │ │
│  │            │ Key Vault         │                   │ sqlcmd connection  │ │
│  │            │ Secrets User      │                   │ using retrieved pw │ │
│  │            │                   │                   │                    │ │
│  │   ┌────────┴──────────────────────────────────────┴──────────────────┐ │ │
│  │   │                  vm-web-01  (from rg-lab02-[yourname])           │ │ │
│  │   │──────────────────────────────────────────────────────────────────│ │ │
│  │   │  OS: Linux (Ubuntu)          Azure CLI installed                 │ │ │
│  │   │  System-Assigned             mssql-tools / sqlcmd installed      │ │ │
│  │   │  Managed Identity ✅         Retrieves secret via az keyvault    │ │ │
│  │   │  Object ID: [auto-generated] Connects to SQL — no stored pw      │ │ │
│  │   └──────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                         │ │
│  │   ✖ vm-db-01 ← DECOMMISSIONED (IaaS DB replaced by PaaS SQL)          │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Secure Access Pipeline — End-to-End Flow:**
```
vm-web-01
   │
   ├─[1]──► Managed Identity authenticates to Azure AD (no password)
   │
   ├─[2]──► az keyvault secret show → retrieves SqlAdminPassword from Key Vault
   │              (RBAC: Key Vault Secrets User role grants read-only access)
   │
   ├─[3]──► sqlcmd -S sql-server-[yourname].database.windows.net
   │              -U sqladmin -P "<secret from vault>" -d sqldb-app
   │
   └─[4]──► SELECT @@VERSION; GO
               → Microsoft SQL Azure (RTM) - 12.0.2000.8  ✅
```

**IaaS → PaaS Modernization:**
```
LAB 02                              LAB 03
──────────────────────────────────────────────────────────
vm-db-01 (Ubuntu VM)          →    Azure SQL Database (PaaS)
  You manage: OS patches             Azure manages: OS, patches,
  You manage: SQL install            backups, HA, scaling
  You manage: backups
  You manage: uptime
  Public IP exposure risk       →   No VM, no OS, no SSH surface
  Password stored on disk       →   Password stored in Key Vault
  Hard-coded credentials        →   Managed Identity retrieval
```

---

## 🛠️ Services & Concepts Used

| Service / Concept | Description |
|---|---|
| **Azure SQL Database** | Fully managed PaaS relational database; Microsoft handles OS, patches, backups, and HA |
| **Azure Key Vault** | Centralized secure store for secrets, keys, and certificates — replaces config files and hardcoded credentials |
| **Managed Identity (System-Assigned)** | Auto-managed Azure AD identity tied to the VM; allows it to authenticate to Key Vault without any password |
| **RBAC (Role-Based Access Control)** | Azure's permission model; grants the minimum required access to each identity per resource |
| **Key Vault Secrets User** | Built-in RBAC role granting read-only access to Key Vault secret values — what the VM receives |
| **Key Vault Administrator** | Built-in RBAC role granting full management of Key Vault contents — what you (the lab author) receive |
| **Azure CLI (`az`)** | Command-line tool installed on the VM to authenticate and retrieve secrets using Managed Identity |
| **sqlcmd** | Microsoft SQL command-line client used on Linux to connect to Azure SQL Database |
| **Azure Monitor / Metrics** | Observability tool used to confirm the database is live and measurable (DTU or CPU %) |
| **Least Privilege** | Security principle: grant only the exact permissions required — nothing more |
| **Zero Trust** | Security model: never assume trust; verify every identity, every access attempt, every time |
| **PaaS vs IaaS** | PaaS = managed service, you use it; IaaS = you manage the VM, OS, and software |

---

## ✅ Prerequisites

Before starting this lab, confirm the following:

- [ ] Active **Azure Subscription** with access to [portal.azure.com](https://portal.azure.com)
- [ ] **Lab 02 complete** — `vm-web-01` must be running in `rg-lab02-[yourname]`
- [ ] A **terminal** with SSH capability (Linux/macOS Terminal or Windows PuTTY)
- [ ] Completed **Week 3 Video Modules** (if following a course curriculum)

**Verify Lab 02 is ready:**
1. Go to the Azure Portal → **Resource groups** → `rg-lab02-[yourname]`
2. Confirm `vm-web-01` is present and its **Status = Running**
3. If stopped, click on it → click **Start** → wait for `Running` before proceeding

---

## 📌 Naming Conventions

| Resource | Name | Notes |
|---|---|---|
| Resource Group | `rg-lab03-[yourname]` | e.g., `rg-lab03-jcharles` |
| SQL Server | `sql-server-[yourname]` | Globally unique, all lowercase |
| SQL Database | `sqldb-app` | Exact name, no changes |
| SQL Admin Login | `sqladmin` | Used for `sqlcmd` connection |
| SQL Admin Password | Stored in Key Vault | Never written to disk or code |
| Key Vault | `kv-lab03-[yourname]` | Globally unique |
| Key Vault Secret Name | `SqlAdminPassword` | Letters, numbers, hyphens only |
| Azure Region | `East US` (preferred) | Use closest US region if unavailable |
| Web VM (existing) | `vm-web-01` | Carried over from Lab 02 |

> 💡 **Why globally unique names?** Resources like SQL Servers and Key Vaults get a public DNS hostname (e.g., `sql-server-jcharles.database.windows.net`). No two resources across all of Azure can share the same name — similar to how two websites cannot share the same domain.

---

## 🚀 Step-by-Step Deployment

### Phase 1 — Decommission the Old Database VM

In this phase you decommission `vm-db-01` from Lab 02, simulating the final step of a real database migration — verifying the new platform works, then retiring the old infrastructure.

> ⚠️ A stopped VM still incurs costs for its managed disk and reserved IP. Full deletion is the correct practice when a resource is no longer needed.

1. In the Azure Portal, go to **Resource groups** → `rg-lab02-[yourname]`.
2. Identify the three resources associated with `vm-db-01`:
   - The virtual machine: `vm-db-01`
   - Its OS disk: `vm-db-01_OsDisk_...`
   - Its network interface: `vm-db-01-nic` or similar
3. Check the box next to each of the three resources.
4. Click **Delete** at the top → type `delete` to confirm → click **Delete**.

> ⚠️ **Do NOT delete** `vm-web-01`, its disk, its NIC, or the resource group itself. Only remove the three resources tied to `vm-db-01`.

**Verify:** Refresh the resource group. `vm-db-01`, its disk, and its NIC should be gone. `vm-web-01` and its resources must still be present.

---

### Phase 2 — Deploy Azure SQL Database (PaaS)

You are replacing the deleted database VM with **Azure SQL Database** — a fully managed service where Microsoft handles the OS, patching, backups, and availability.

> 💡 In Azure, a **SQL Server** is a logical container (admin login, firewall rules, region). A **SQL Database** is the actual database inside that container. You create both in the same wizard.

1. In the top search bar, type **SQL databases** → select it.
2. Click the **dropdown arrow** on `+ Create` → select **SQL database** (standard, not Free offer).

> ⚠️ If a green "Free offer applied" banner appears at the top of the form, click **Remove offer** or **Advanced configuration** and wait for the banner to fully disappear before continuing. The DTU Basic tier is only available after the free offer is removed.

**Basics Tab:**

3. **Subscription:** Leave as default.
4. **Resource group:** Click *Create new* → `rg-lab03-[yourname]` → OK.
5. **Database name:** Clear any auto-filled value → enter `sqldb-app`.
6. **Server:** Click **Create new** → fill in the panel:
   - **Server name:** `sql-server-[yourname]` (all lowercase)
   - **Location:** `East US` (or closest available US region)
   - **Authentication method:** Select `Use SQL authentication`
   - **Server admin login:** `sqladmin`
   - **Password:** Create a strong password — save it, you will store it in Key Vault
   - **Confirm password:** Re-enter → click **OK**
7. **Want to use SQL elastic pool?** → `No`
8. **Workload environment:** Change from `Production` → `Development`

> ⚠️ Production defaults to the Hyperscale tier (~$320+/month). Development unlocks the Basic DTU tier.

9. Click **Configure database** → select **DTU-based** purchasing model → select **Basic** → confirm ~$4.99/month → click **Apply**.
10. **Backup storage redundancy:** Select `Locally-redundant backup storage (LRS)`.

**Networking Tab:**

11. **Connectivity method:** Change from `No access` → `Public endpoint`.
12. **Allow Azure services and resources to access this server:** `Yes`
13. **Add current client IP address:** `Yes`
14. **Connection policy:** Leave as `Default`. **Minimum TLS version:** Leave as `TLS 1.2`.

**Security Tab:**

15. **Enable Microsoft Defender for SQL:** Select `Not now` (avoids $15/server/month charge in lab).

**Review + Create:**

16. Confirm: Tier = `Basic`, Cost ≈ `$4.99/month`, Server = `sql-server-[yourname]`, RG = `rg-lab03-[yourname]`.
17. Click **Create** → wait ~2–3 minutes.

**Verify:** Click **Go to resource**. The Overview page should show `sqldb-app` with Status = `Online`.

---

### Phase 3 — Deploy Azure Key Vault

Key Vault is the secure, centralized home for your SQL admin password. Nothing in your environment will ever store the password in a file, a script, or application code.

1. Search for **Key vaults** → click **+ Create**.

**Basics Tab:**

2. **Subscription:** Leave as default.
3. **Resource group:** Select `rg-lab03-[yourname]`.
4. **Key vault name:** `kv-lab03-[yourname]`
5. **Region:** `East US` (match your SQL Server region).
6. **Pricing tier:** `Standard`.
7. **Purge protection:** Leave as **Disabled** — enabling it prevents vault deletion during cleanup.

**Access Configuration Tab:**

8. **Permission model:** Leave as `Azure role-based access control (RBAC)` ✅
9. All three resource access checkboxes: Leave **unchecked**.

**Networking Tab:**

10. **Enable public access:** Checked ✅ | **Allow access from:** `All networks` ✅

> 💡 Access is still secured by RBAC role assignments — "All networks" only controls the network path, not authorization. In production, you would restrict to Selected networks or a Private endpoint.

**Review + Create:**

11. Confirm the summary → click **Create** → wait for deployment.

**Verify:** Click **Go to resource** → the Vault URI should appear (e.g., `https://kv-lab03-[yourname].vault.azure.net/`).

---

#### ⚠️ Grant Yourself Key Vault Access (Required Before Phase 4)

With RBAC as the permission model, even the vault creator has no secret access by default. You must assign yourself the **Key Vault Administrator** role now.

1. In your Key Vault → click **Access control (IAM)** in the left menu.
2. Click **+ Add** → **Add role assignment**.
3. **Role tab:** Search for `Key Vault Administrator` → select it → click **Next**.
4. **Members tab:** Assign access to `User, group, or service principal` → click **+ Select members** → search your Azure account email → select → click **Select**.
5. Click **Review + assign** → **Review + assign** again.

Wait 1–2 minutes, then navigate to **Objects → Secrets** — the "unauthorized" message should be gone.

---

### Phase 4 — Store the SQL Password as a Secret

1. In your Key Vault → **Objects** → **Secrets** → click **+ Generate/Import**.
2. Fill in the form:

| Field | Value |
|---|---|
| Upload options | `Manual` |
| Name | `SqlAdminPassword` |
| Secret value | *(your SQL admin password from Phase 2)* |
| Content type | Leave blank |
| Activation / Expiration dates | Leave unchecked |
| Enabled | `Yes` |

3. Click **Create**.

**Verify:** `SqlAdminPassword` appears on the Secrets page with status `Enabled`. Click into it → click the current version → you will see metadata but not the value itself (Key Vault hides it intentionally).

---

### Phase 5 — Enable Managed Identity & Grant Key Vault Access

This phase has two parts: give the VM an Azure identity, then grant that identity permission to read secrets.

**Part A — Enable System-Assigned Managed Identity on vm-web-01:**

1. Go to **Resource groups** → `rg-lab02-[yourname]` → click `vm-web-01`.
2. In the left menu → find **Identity** (under Security or via the search box).
3. Stay on the **System assigned** tab → toggle **Status** from `Off` → `On`.
4. Click **Save** → click **Yes** on the confirmation dialog.

**Verify:** An **Object (principal) ID** appears on the page — this is your VM's identity in Azure AD. Copy it for reference.

**Part B — Grant the VM the Key Vault Secrets User Role:**

1. Navigate to `kv-lab03-[yourname]` → **Access control (IAM)** → **+ Add** → **Add role assignment**.
2. **Role tab:** Search `Key Vault Secrets User` → select it → **Next**.
3. **Members tab:** Assign access to `Managed identity` → **+ Select members**:
   - **Managed identity:** Select `Virtual machine`
   - Select `vm-web-01` from the list → **Select**
4. **Review + Assign** → confirm the summary:

| Field | Expected Value |
|---|---|
| Role | `Key Vault Secrets User` |
| Scope | Contains `kv-lab03-[yourname]` |
| Member Name | `vm-web-01` |
| Member Type | `Virtual machine` |

5. Click **Review + assign** → **Review + assign** again.

**Verify:** On the **Role assignments** tab, `vm-web-01` appears with role `Key Vault Secrets User`.

---

### Phase 6 — Validate: SSH into VM, Retrieve Secret, Connect to SQL

This is the payoff phase — you prove the entire secure pipeline works end-to-end from inside the VM.

**Step 1 — SSH into vm-web-01:**

```bash
chmod 400 key-lab02.pem
ssh -i key-lab02.pem azureuser@<PUBLIC-IP-OF-VM-WEB-01>
```

**Step 2 — Install Azure CLI:**

```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

**Step 3 — Verify Azure CLI:**

```bash
az version
```

Expected output:
```json
{
  "azure-cli": "2.85.0",
  "azure-cli-core": "2.85.0",
  "azure-cli-telemetry": "1.1.0",
  "extensions": {}
}
```

**Step 4 — Authenticate Using Managed Identity (no password):**

```bash
az login --identity
```

Expected output (confirms passwordless auth via system-assigned identity):
```json
[
  {
    "environmentName": "AzureCloud",
    "user": {
      "assignedIdentityInfo": "MSI",
      "name": "systemAssignedIdentity",
      "type": "servicePrincipal"
    }
  }
]
```

**Step 5 — Retrieve the SQL Password from Key Vault:**

```bash
az keyvault secret show \
  --vault-name "kv-lab03-[yourname]" \
  --name "SqlAdminPassword" \
  --query "value" \
  -o tsv
```

Expected output: Your SQL admin password printed to the terminal. The VM retrieved it — no password was ever stored on the VM itself.

**Step 6 — Install SQL Tools:**

```bash
curl https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
curl https://packages.microsoft.com/config/ubuntu/24.04/prod.list | \
  sudo tee /etc/apt/sources.list.d/msprod.list
sudo apt-get update
sudo apt-get install mssql-tools unixodbc-dev -y
```

**Step 7 — Validate DNS Resolution:**

```bash
nslookup sql-server-[yourname].database.windows.net
```

Expected: A non-authoritative answer resolving to an Azure IP — confirms the SQL server is reachable by name.

**Step 8 — Connect to Azure SQL Database:**

```bash
sqlcmd -S sql-server-[yourname].database.windows.net \
  -U sqladmin \
  -P "<password-retrieved-from-vault>" \
  -d sqldb-app
```

**Step 9 — Run a Verification Query:**

```sql
SELECT @@VERSION;
GO
```

Expected output (confirms successful connection and query execution):
```
Microsoft SQL Azure (RTM) - 12.0.2000.8
Mar 13 2026 08:25:28
Copyright (C) 2025 Microsoft Corporation

(1 rows affected)
```

> ✅ **End-to-end pipeline validated:** VM → Managed Identity → Key Vault → SQL Password → Azure SQL Database → query execution. Zero hardcoded credentials at any point.

---

### Phase 7 — Observability with Azure Monitor

Confirming your infrastructure runs is only half the job. The other half is confirming it's **observable**.

1. In the Azure Portal, search **SQL databases** → click `sqldb-app`.
2. In the left menu → **Monitoring** → **Metrics**.
3. **Metric:** `DTU percentage` | **Aggregation:** `Max`
4. A chart renders — even near-zero activity confirms the database is live and monitored.

> 💡 **DTU (Database Transaction Unit)** is a blended measure of CPU, memory, and I/O. The Basic tier provides 5 DTUs. In production, you would alert on DTU % > 80 before queries slow down. Seeing any value on this chart confirms the database is active and Azure is collecting telemetry — the observability habit this phase builds.

---

## 🔍 Troubleshooting

| Symptom | Root Cause | Resolution |
|---|---|---|
| SQL Server name already taken | Name not globally unique | Append birth year or random digits: `sql-server-jcharles1990` |
| Database deployed on Free/Serverless tier instead of Basic | Free offer not removed before creation | Do not try to change tier post-deployment (vCore tiers can cost $400+/month). Proceed as-is and use `CPU percentage` instead of `DTU percentage` in Phase 7 |
| "Unauthorized to view these contents" on Key Vault Secrets | You haven't assigned yourself Key Vault Administrator | Go to Key Vault → Access control (IAM) → Add role assignment → assign yourself `Key Vault Administrator` → wait 1–2 min |
| `vm-web-01` doesn't appear in Managed Identity selection | Managed Identity not saved | Go to `vm-web-01` → Identity → confirm Object ID is present. Wait 60 seconds and retry |
| `az keyvault secret show` returns error | RBAC not yet propagated | Wait 2–3 minutes after role assignment and retry |
| `NXDOMAIN` on nslookup | Wrong SQL server hostname | Verify the exact server name in Azure Portal — use the FQDN shown on the server Overview page |
| `sqlcmd` login fails | Wrong password or server name | Re-retrieve the secret with `az keyvault secret show` and verify it matches what was stored in Phase 4 |
| DTU metric shows no data | Database just deployed | Wait 5 minutes and refresh the Metrics page |
| Database created with wrong name | Database name field not cleared | Delete the incorrectly named database → go to SQL databases → Create → select the existing server → enter `sqldb-app` |

---

## 🧹 Clean Up Resources

> ⚠️ Before deleting, check Lab 04 prerequisites. If Lab 04 requires `vm-web-01`, do not delete `rg-lab02-[yourname]` yet.

**Delete the Lab 03 resource group** (removes SQL Server, SQL Database, and Key Vault):

1. Go to **Resource groups** → `rg-lab03-[yourname]`.
2. Click **Delete resource group**.
3. Type the resource group name → click **Delete**.

**Optionally delete the Lab 02 resource group** (removes `vm-web-01` and VNet):

1. Go to **Resource groups** → `rg-lab02-[yourname]`.
2. Click **Delete resource group** → confirm → **Delete**.

---

## 💡 Key Takeaways

- **PaaS databases eliminate operational overhead.** Azure SQL Database removes the need to manage OS patches, SQL installs, backups, and uptime — Microsoft handles it. You focus on the data.
- **Managed Identity is the gold standard for credential-free authentication.** No passwords on disk, no service accounts, no rotation headaches. Azure handles the credential lifecycle automatically.
- **Key Vault is not just storage — it's an access control boundary.** Secrets are encrypted at rest, access is RBAC-controlled, and every retrieval is audit-logged. This is how enterprise environments handle secrets.
- **RBAC enforces least privilege at scale.** Assigning `Key Vault Secrets User` to the VM (read-only) vs. `Key Vault Administrator` to yourself (full management) is a direct implementation of the principle of least privilege.
- **Zero Trust means verify every access, every time.** The VM proves its identity to Azure AD on every `az login --identity` call — there's no implicit trust just because it's on the same network.
- **Observability is not optional.** Confirming that DTU metrics emit data is the same habit that, in production, powers alerting, capacity planning, and incident response.
- **Region flexibility is a real skill.** When East US was restricted for SQL Server creation, deploying in West US 2 — and knowing why it doesn't affect functionality — demonstrates practical cloud adaptability.

---

## 📊 IaaS vs PaaS Comparison

| Responsibility | IaaS (Lab 02 — vm-db-01) | PaaS (Lab 03 — Azure SQL Database) |
|---|---|---|
| OS Management | ❌ You | ✅ Microsoft |
| SQL Server Install | ❌ You | ✅ Microsoft |
| Patching & Updates | ❌ You | ✅ Microsoft |
| Backups | ❌ You | ✅ Microsoft |
| High Availability | ❌ You | ✅ Microsoft |
| Credential Storage | ❌ Risk: on disk/in code | ✅ Azure Key Vault |
| Authentication | ❌ Password-based | ✅ Managed Identity |
| Cost Model | Pay per VM hour (even idle) | Pay per DTU consumed |
| Attack Surface | Full OS + network | No OS, no SSH, no VM |

---

## 🔐 RBAC Role Assignment Summary

| Identity | Role Assigned | Scope | Permission |
|---|---|---|---|
| Your Azure Account | `Key Vault Administrator` | `kv-lab03-[yourname]` | Full management of secrets, keys, certificates |
| `vm-web-01` (Managed Identity) | `Key Vault Secrets User` | `kv-lab03-[yourname]` | Read-only access to secret values |

---

## 📁 Repository Structure

```
lab-03-modernizing-paas-securing-secrets/
│
└── README.md          # This file — full lab documentation
```

---

## 📚 References

- [Azure SQL Database Documentation](https://learn.microsoft.com/en-us/azure/azure-sql/database/)
- [Azure Key Vault Overview](https://learn.microsoft.com/en-us/azure/key-vault/general/overview)
- [Managed Identities for Azure Resources](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview)
- [Azure RBAC Documentation](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Key Vault Secrets User Role](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
- [Azure CLI — az keyvault secret show](https://learn.microsoft.com/en-us/cli/azure/keyvault/secret)
- [sqlcmd Utility — Linux](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility)
- [Azure Monitor Metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/metrics-getting-started)

---

*Lab authored by Jhante Charles | Azure Cloud Labs Series | Lab 03 of Series*
