# GitHub CI/CD Pipeline — Windows Server Deployment

## Architecture

```
feature/* ──► dev (auto-deploy)  ──► staging (PR approval required)
```

| Branch    | Trigger              | Approval | Environment |
|-----------|----------------------|----------|-------------|
| `dev`     | Push / merged PR     | None     | DEV server  |
| `staging` | Push / merged PR     | Required | STAGING server |

---

## Step-by-Step Setup

### 1. Install Self-Hosted Runner on Windows Server

On your Windows Server, run as Administrator:

```powershell
# Go to: GitHub Repo → Settings → Actions → Runners → New self-hosted runner
# Choose Windows, then follow the commands shown. Example:

mkdir actions-runner; cd actions-runner
Invoke-WebRequest -Uri https://github.com/actions/runner/releases/download/v2.315.0/actions-runner-win-x64-2.315.0.zip -OutFile actions-runner-win-x64.zip
Add-Type -AssemblyName System.IO.Compression.FileSystem
[System.IO.Compression.ZipFile]::ExtractToDirectory("$PWD\actions-runner-win-x64.zip", "$PWD")

# Register (use token from GitHub UI)
.\config.cmd --url https://github.com/YOUR_ORG/YOUR_REPO --token YOUR_TOKEN

# Install as Windows Service
.\svc.cmd install
.\svc.cmd start
```

> ⚠️ The runner must have IIS WebAdministration module and sufficient permissions.

---

### 2. Configure GitHub Secrets

Go to: **Repo → Settings → Secrets and variables → Actions**

| Secret Name             | Example Value                          |
|-------------------------|----------------------------------------|
| `DEV_DEPLOY_PATH`       | `C:\inetpub\wwwroot\myapp-dev`         |
| `DEV_BACKUP_PATH`       | `C:\deployments\backups\dev`           |
| `DEV_APP_POOL`          | `MyApp-Dev`                            |
| `DEV_HEALTH_URL`        | `http://localhost:8080/health`         |
| `STAGING_DEPLOY_PATH`   | `C:\inetpub\wwwroot\myapp-staging`     |
| `STAGING_BACKUP_PATH`   | `C:\deployments\backups\staging`       |
| `STAGING_APP_POOL`      | `MyApp-Staging`                        |
| `STAGING_HEALTH_URL`    | `http://localhost:8081/health`         |

---

### 3. Configure GitHub Environments (for PR Approval)

Go to: **Repo → Settings → Environments**

#### `dev` environment
- No protection rules needed (auto-deploys)

#### `staging` environment
- ✅ Enable **Required reviewers** → add your team leads
- ✅ Enable **Wait timer** (optional, e.g. 5 min)
- ✅ Restrict to `staging` branch only

This means every push to `staging` will **pause** and wait for a reviewer to approve before the deployment job runs.

---

### 4. Configure Branch Protection Rules

Go to: **Repo → Settings → Branches → Add rule**

#### For `dev` branch:
- ✅ Require a pull request before merging
- ✅ Require at least **1 approval**
- ✅ Dismiss stale reviews on new commits
- ✅ Require status checks to pass: `Build & Test`

#### For `staging` branch:
- ✅ Require a pull request before merging
- ✅ Require at least **2 approvals**
- ✅ Require status checks to pass: `Build & Test`
- ✅ Restrict who can push (only leads/CI bot)

---

### 5. CODEOWNERS

Edit `.github/CODEOWNERS` and replace `@your-org/dev-leads` with your GitHub team or usernames.

---

### 6. How to Rollback

1. Go to **Actions → 🔄 Rollback Deployment**
2. Click **Run workflow**
3. Choose environment (`dev` or `staging`)
4. Leave backup folder empty for latest, or enter a specific backup name like `backup_20240301_143000`
5. Click **Run workflow**

Backups are kept automatically (last 5 per environment) on the server at the path you configured.

---

## File Structure

```
.github/
├── workflows/
│   ├── ci.yml              # Build & test on every PR
│   ├── deploy-dev.yml      # Auto-deploy on push to dev
│   ├── deploy-staging.yml  # Deploy to staging (with approval gate)
│   └── rollback.yml        # Manual rollback trigger
└── CODEOWNERS              # PR review requirements
```

---

## Customizing for Your Stack

### Node.js
Replace the `.NET` steps with:
```yaml
- uses: actions/setup-node@v4
  with: { node-version: '20' }
- run: npm ci
- run: npm run build
- run: npm test
```

### Python
```yaml
- uses: actions/setup-python@v5
  with: { python-version: '3.12' }
- run: pip install -r requirements.txt
- run: pytest
```
