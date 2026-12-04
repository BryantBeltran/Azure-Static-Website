# Static Websites in Azure

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
[![Deploy Azure Blob Static Website](https://github.com/BryantBeltran/Azure-Static-Website/actions/workflows/deploy-static-website.yml/badge.svg)](https://github.com/BryantBeltran/Azure-Static-Website/actions/workflows/deploy-static-website.yml)

I deployed a public website on Azure without building or managing a single server. The site runs on Azure Blob Storage static website hosting, a fully managed Platform as a Service (PaaS) feature. Azure handles availability, scaling, and patching, so the only things I manage are the content and the configuration.

## Link Demonstration
[Click here to view the live demo](https://www.loom.com/share/646248df79074ce68135bde4f5f38ea9)

---

## Architecture

```mermaid
flowchart LR
    user["Visitor<br/>(browser)"]
    dev["Developer"]

    subgraph azure["Azure · Static_Website; · East US"]
        subgraph sa["Storage account · Static_Website;"]
            endpoint["Static website endpoint<br/>(public, HTTPS)"]
            blob["Blob endpoint<br/>(anonymous access OFF)"]
            web[("$web<br/>index.html · styles.css · 404.html")]
        end
    end

    gh["GitHub Actions<br/>(OIDC sign-in)"]

    user -->|"HTTPS GET"| endpoint --> web
    user -.->|"blocked"| blob
    dev -->|"git push"| gh -->|"upload"| web
```

- **Visitors** read the site through the public static website endpoint.
- **Only GitHub Actions** (or you, signed in) can write files. The raw blob endpoint stays private.

---

## Before You Start

- Azure subscription (free tier works)
- Text editor (VS Code recommended)
- Resource needed for static website:

| Resource| Rule |
|---|---|
| Resource group  | Unique in your subscription |
| Storage account  | Globally unique, 3–24 chars, **lowercase letters and numbers only** |
| Region | Keep everything in one region |

---

## Steps

### 1. Create the resource group

[Azure Portal](https://portal.azure.com) → **Resource groups** → **+ Create** → **Name** , region **East US** → **Review + create** → **Create**.


<img src="docs/images/01_Resource.png" alt="Step 1: Creating the resource group" width="300">

<img src="docs/images/02_Resource.png" alt="Step 1: Creating the resource group" width="300">

<img src="docs/images/03_Resource.png" alt="Step 1: Creating the resource group" width="300">

### 2. Create the storage account

**Storage accounts** → **+ Create**, using the resource group and name from [Before You Start](#before-you-start):

| Tab | Setting | Value |
|---|---|---|
| Basics | Region / Performance / Redundancy | East US / Standard / **LRS** |
| Advanced | Require secure transfer | ✅ Enabled |
| Advanced | Allow anonymous access on containers | ❌ Disabled |
| Advanced | Minimum TLS version | **1.2** |

**Review + create** → **Create** → **Go to resource**.

<!-- TODO: replace with your screenshot of the storage account Advanced tab -->
<img src="docs/images/01_Storage.png" alt="Step 2: Creating the storage group" width="300">

<img src="docs/images/02_Storage.png" alt="Step 2: Creating the storage group" width="300">

### 3. Turn on static website hosting

**Data management** → **Static website** → **Enabled**:

- Index document: `index.html`
- Error document: `404.html`

**Save**, then copy the **Primary endpoint**. That's your site's URL.

<!-- TODO: replace with your screenshot of the Static website blade -->
<img src="docs/images/01_Static.png" alt="Enabling static website hosting" width="300">

<img src="docs/images/02_Static.png" alt="Enabling static website hosting" width="350">

<img src="docs/images/03_Static.png" alt="Enabling static website hosting" width="350">

### 4. Upload the site

**Data storage** → **Containers** → open **`$web`** → **Upload** all three files from [`site/`](site/):

- [`site/index.html`](site/index.html): portfolio home page (about, projects, contact)
- [`site/styles.css`](site/styles.css): shared stylesheet, with light and dark mode
- [`site/404.html`](site/404.html): error page

<!-- TODO: replace with your screenshot of the $web container after upload -->
<img src="docs/images/01_Web.png" alt="Files uploaded to the $web container" width="300">

<img src="docs/images/02_Web.png" alt="Files uploaded to the $web container" width="300">

### 5. Validate

| Test | How | Expected |
|---|---|---|
| Site loads | Open the primary endpoint | Portfolio page, fully styled |
| Error page works | Open `<endpoint>/nope` | Custom 404 page |
| Storage is private | `curl -I https://<sa>.blob.core.windows.net/$web/index.html` | 404 or 409 (anonymous access denied) |



---

## Automate with GitHub Actions

Once it's set up, every push to `main` that changes `site/` redeploys automatically through **[Deploy Azure Blob Static Website](.github/workflows/deploy-static-website.yml)**.

```mermaid
sequenceDiagram
    autonumber
    participant GH as GitHub Actions
    participant ID as Microsoft Entra ID
    participant SA as $web container
    participant WEB as Live site

    GH->>ID: Sign in with OIDC (no stored password)
    ID-->>GH: Short-lived token (this repo + main only)
    GH->>SA: Upload site/
    GH->>WEB: Smoke test: GET / = 200, GET /missing = 404
```

### One-time setup

Run everything in [Azure Cloud Shell](https://shell.azure.com) (Bash). Nothing needs to be added by hand in GitHub; the script saves the secrets for you.

**a. Sign in to GitHub** (the [GitHub CLI](https://cli.github.com/) is preinstalled in Cloud Shell). Choose GitHub.com → HTTPS → Login with a web browser:

```bash
gh auth login
```

**b. Create the identity and save the secrets.** Replace `RG` and `SA` with your names:

```bash
RG="{add your resource group name here}"
SA="{add your storage account name here}"
REPO="BryantBeltran/Azure-Static-Website"

SA_ID=$(az storage account show -n "$SA" -g "$RG" --query id -o tsv)
echo "Storage account: $SA_ID"   # must print /subscriptions/...; if empty, fix RG/SA first

# 1. Create an identity for GitHub
APP_ID=$(az ad app create --display-name "gh-azure-static-website" --query appId -o tsv)
az ad sp create --id "$APP_ID"

# 2. Trust only this repo's main branch
az ad app federated-credential create --id "$APP_ID" --parameters "{
  \"name\": \"github-main\",
  \"issuer\": \"https://token.actions.githubusercontent.com\",
  \"subject\": \"repo:${REPO}:ref:refs/heads/main\",
  \"audiences\": [\"api://AzureADTokenExchange\"]
}"

# 3. Least privilege: this storage account only
az role assignment create --assignee "$APP_ID" --role "Storage Blob Data Contributor" --scope "$SA_ID"
az role assignment create --assignee "$APP_ID" --role "Reader" --scope "$SA_ID"

# 4. Save IDs to GitHub (IDs, not passwords)
gh secret set AZURE_CLIENT_ID       -R "$REPO" -b "$APP_ID"
gh secret set AZURE_TENANT_ID       -R "$REPO" -b "$(az account show --query tenantId -o tsv)"
gh secret set AZURE_SUBSCRIPTION_ID -R "$REPO" -b "$(az account show --query id -o tsv)"
gh variable set AZURE_STORAGE_ACCOUNT -R "$REPO" -b "$SA"
```

**c. Deploy.** Wait about 5 minutes for the role assignments to take effect, then go to **Actions → Deploy Azure Blob Static Website → Run workflow**. After that, every push to `main` that changes `site/` deploys automatically.



## Troubleshooting

| Problem | Fix |
|---|---|
| 404 on the home page | File must be named exactly `index.html` (case-sensitive) and be in `$web` |
| Name already taken | Storage names are global. Add digits: e.g., `stlab01222` |
| `AuthorizationPermissionMismatch` | Assign **Storage Blob Data Contributor**, wait a few minutes, retry |
| Workflow: `No matching federated identity record` | Subject must match exactly: `repo:BryantBeltran/Azure-Static-Website:ref:refs/heads/main` |
| Workflow didn't run | Only changes in `site/` trigger it. Use **Run workflow** instead |

---

## Key Takeaways

1. **Static sites don't need servers.** PaaS removes patching and scaling.
2. **Public site ≠ public storage.** The website and blob endpoints are secured separately.
3. **Identity beats keys.** OIDC + least-privilege RBAC means nothing to leak.

---

## Live Site 🌐

 **[stlab01bryantbeltran.z13.web.core.windows.net](https://stlab01bryantbeltran.z13.web.core.windows.net/)**

