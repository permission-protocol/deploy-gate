# Install Deploy Gate

Use this guide to check receipts in GitHub Actions. For the hosted GitHub App workflow, follow the [first signed approval guide](https://github.com/permission-protocol/docs#get-a-signed-approval-on-your-own-github-repository).

---

## Step 1: Get Your API Key (1 min)

1. Go to [app.permissionprotocol.com](https://app.permissionprotocol.com)
2. Sign up / log in
3. Go to **Settings → API Keys → Create Key**
4. Name: `deploy-gate` 
5. Scopes: `receipts.verify,deployRequests.create`
6. **Copy the key** (shown only once)

> 🔒 **Security note:** This key can create approval requests and verify receipts. It CANNOT approve requests or access other tenants. Least privilege by design.

A modern API key with the scopes above can create requests automatically when a receipt is missing, subject to workspace and repository rules. You only need a separate request-create token if your setup uses that authentication method.

---

## Step 2: Add Secret (30 sec)

**Option A: GitHub CLI**
```bash
gh secret set PP_API_KEY
# Only if your setup uses a separate trusted request-create token
gh secret set PP_REQUEST_CREATE_TOKEN
```

**Option B: GitHub UI**
1. Go to your repo → **Settings → Secrets and variables → Actions**
2. Click **New repository secret**
3. Name: `PP_API_KEY`
4. Value: paste your key
5. Click **Add secret**
6. If your setup uses a separate trusted request-create token, add `PP_REQUEST_CREATE_TOKEN`.

---

## Step 3: Add Workflow (1 min)

Create `.github/workflows/deploy-gate.yml`:

```yaml
name: Deploy Gate

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    branches: [main]

jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: permission-protocol/deploy-gate@v2
        with:
          pp-api-key: ${{ secrets.PP_API_KEY }}
```

For setups with a separate trusted request-create token, replace the Deploy Gate step with this version.

```yaml
      - uses: permission-protocol/deploy-gate@v2
        with:
          pp-api-key: ${{ secrets.PP_API_KEY }}
          pp-request-create-token: ${{ secrets.PP_REQUEST_CREATE_TOKEN }}
```

Carried-forward approvals are rejected before redemption. Each pushed PR head needs a fresh approval for its exact SHA; there is no carry-forward opt-in. This behavior is unreleased until included in a new Action release.

Commit and push.

---

Draft PRs stop with `PP_DRAFT_PR_BLOCKED` without creating or verifying a receipt. Mark the PR ready for review to rerun the gate for the same head SHA. A valid receipt is still required; there is no draft-skip opt-in. This behavior is unreleased until included in a new Action release.

---

## Step 4: Test a pull request

```bash
git checkout -b test-gate
echo "# test" >> README.md
git add README.md
git commit -m "test: trigger deploy gate" -- README.md
git push origin test-gate
```

Open a ready-for-review PR into `main` with auto-merge off. Check the Actions log for the PR number and head SHA. The example runs on README changes too. The `protected-paths` pattern supplies risk metadata and does not filter workflow triggers.

- **Approval required with a review link.** Check the repository, PR and commit before signing. Rerun the job for that commit after approval. A PR comment may be unavailable, so check the job log.
- **No review link.** If the log says [Request creation skipped](#request-creation-skipped), follow the reason printed there. The general requests page can appear without a request ID. Check the repository, PR number and head SHA when looking for an existing request.
- **Check passed.** Verify GitHub requires this check on the target branch before relying on it to block merges. Close the practice PR without merging.

---

## Two approval links on one PR

Run `gh pr checks 123 --repo OWNER/REPOSITORY --required` with your PR number and repository. Follow the links to distinguish the Actions job from the GitHub App status (`permission-protocol/approval`). Check the target branch rules as well. GitHub CLI can omit a check that hasn't reported yet.

Compare the repository, PR number, full head SHA, environment and capability on each request with the workflow inputs. This branch adds a **Workflow scope** line in the job log and links the Action comment to its run attempt. For older versions, check the workflow file and resolved inputs.

For example, a local wrapper can request `deploy:main` while the App uses its default `deploy:production`. Both can target the same commit and environment. A receipt for one capability cannot satisfy the other. If the scopes differ unexpectedly, pause and ask the repository owner which permissions are intended. Keep both checks in place. If both are intentional, review each request separately and verify each required check on the current revision.

## What You'll See In PRs

```
═══════════════════════════════════════════════════════════
  🔐 PERMISSION PROTOCOL - Deploy Authorization Required
═══════════════════════════════════════════════════════════

❌ NO RECEIPT - Human approval required

A human must approve before merge.

👉 APPROVE HERE: https://app.permissionprotocol.com/pp/deploy-requests/dr_abc123

After approval, re-run this workflow.
═══════════════════════════════════════════════════════════
```

PR comment (auto-approved / verified):
```markdown
✅ **Permission Protocol:** Approved
[View receipt →](https://app.permissionprotocol.com/pp/deploy-requests/{requestId})
```

PR comment (approval required):
```markdown
⏳ **Permission Protocol:** Approval required
[Review & approve →](https://app.permissionprotocol.com/pp/deploy-requests/{requestId})
```

---

## ⚠️ CRITICAL: GitHub Rulesets & Strict Mode

If you use **GitHub Repository Rulesets** (recommended) to enforce this check, follow these rules to avoid merge loops:

1. **Create TWO rulesets** instead of one.
2. **Ruleset 1: "Permission Protocol"**
   - Required status check: `Permission Protocol`
   - **Strict mode: OFF** (`strict_required_status_checks_policy: false`)
   - *Why?* Authorization doesn't go stale when `main` advances. Strict mode creates phantom "Expected" errors that block merges unnecessarily.
3. **Ruleset 2: "Build Protection"**
   - Required status check: `Build and test` (or your CI check)
   - **Strict mode: ON** (`strict_required_status_checks_policy: true`)
   - *Why?* This ensures your code actually compiles with the latest `main` before merging.

**Result:** Your code stays fresh, but your human approvals don't get wiped out every time someone else merges to `main`.

---

## Gate the deploy itself (Vercel, Netlify, Railway, Fly.io)

The PR gate stops unapproved code merging. To also stop it shipping, run the deploy from a workflow that redeems the same approval. In `mode: deploy` (the default on `push` and `workflow_dispatch`), Deploy Gate:

1. Finds the pull request that merged the commit being deployed.
2. Verifies the receipt a signer approved for that PR's head commit.
3. Redeems it, so one approval ships once.

It fails closed when the commit did not come from a merged PR (a direct push), when no approval exists, or when the approval was already used. `redeem: false` and `fail-on-missing: false` are rejected in this mode.

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

concurrency:
  group: production-deploy
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production        # holds the provider token; restrict it to main
    permissions:
      contents: read
      pull-requests: read          # to find the merged PR
    steps:
      - uses: actions/checkout@v4
      - uses: permission-protocol/deploy-gate@v2
        with:
          pp-api-key: ${{ secrets.PP_API_KEY }}
          # Must match the PR gate's environment and capability.
      - run: npx vercel deploy --prod --yes --token "$VERCEL_TOKEN"
        env:
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
          VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
          VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
```

Swap the last step for your provider:

| Provider | Deploy step | Turn off its own deploys |
| --- | --- | --- |
| Vercel | `npx vercel deploy --prod --yes --token "$VERCEL_TOKEN"` | `"git": { "deploymentEnabled": false }` in `vercel.json` |
| Netlify | `npx netlify-cli deploy --prod --dir <build dir>` with `NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_ID` | Site settings → Build & deploy → Stop builds |
| Railway | `npx @railway/cli up --service <service>` with `RAILWAY_TOKEN` | Service settings → disconnect the GitHub repo trigger |
| Fly.io | `flyctl deploy --remote-only` with `FLY_API_TOKEN` (via `superfly/flyctl-actions/setup-flyctl`) | Remove any GitHub deploy integration |

The gate only holds if this workflow is the only way to deploy:

- **Turn off the provider's own Git deploys** (table above). Otherwise the provider ships every push to `main` before this workflow runs.
- **Keep the provider token in a GitHub Environment** restricted to `main`, so a pull request workflow cannot read it.
- **Gate changes to `.github/workflows/`** at the PR gate, so nobody can delete the deploy gate step without a signature.
- **Anyone with the provider's dashboard, CLI or token can still deploy around it.** Limit who holds them.

Production approvals expire 15 minutes after they are signed, so merge promptly after approval (GitHub auto-merge does this for you). Deploy mode now waits up to 30 minutes when an approval is missing or eligible for renewal, prints the signing link, and resumes automatically after the human signs. `wait-for-approval: false` returns these failures immediately. Temporary verification errors are retried using non-redeeming reads; denials, invalid scope/signatures, revocations and unavailable tenant keys remain terminal. If the gate passed but a later step failed, the approval is already used; re-running fails with `RECEIPT_ALREADY_REDEEMED`. A lost final redemption response is never replayed. Read-back can recover only the exact still-valid consumed attempt after current policy and signer checks; unresolved results require inspection. For proposed, unreleased stopped-workflow recovery setup, see [RECOVERY.md](RECOVERY.md).

---

## Common Errors

### Request creation skipped

If the log says the repository was removed from the workspace, signing cannot resolve that error. Check that the workflow uses credentials for the intended workspace. An active GitHub App installation can still have an excluded repository.

1. Ask the workspace owner to open [Connections](https://app.permissionprotocol.com/c/connections) and expand **Excluded from this workspace**. Keep intentional exclusions in place.
2. If the owner wants to restore the repository, confirm the GitHub App still has access and choose **Reconnect**.
3. Reconnecting clears previous setup evidence. Open [Protection](https://app.permissionprotocol.com/c/protection) and confirm the merge requirements again. If the plan limit is reached, the repository can be listed without enforcement. Resolve capacity before relying on the gate.
4. Rerun the PR check for the current head and look for a request or receipt. Reconnecting does not approve a change.

For other skip reasons, check the message before changing credentials.

- **API key missing required scope: deployRequests.create** — Confirm the workflow uses the intended key. Ask the owner to check the Step 1 scopes or the separate trusted token if configured.
- **Repo … not in allowlist** — Ask the owner whether the repository should be included. Keep intentional restrictions in place.

Never paste secrets into a PR or job log.

### 401 Unauthorized
```
Error: Request failed with status code 401
```
**Fix:** Your API key is invalid or expired.
- Check the key is correct (starts with `pp_live_` or `pp_test_`)
- Regenerate if needed

### 403 Forbidden  
```
Error: Request failed with status code 403
```
**Fix:** Your API key is missing required scopes.
- Go to Settings → API Keys
- Ensure scopes include: `receipts.verify,deployRequests.create`
- Regenerate key with correct scopes

### 404 Not Found

On a PR check, HTTP 404 with `PP_NO_RECEIPT` or `RECEIPT_NOT_FOUND` can be the first run of a connected repository. Check the error code before changing the installation.

- **APPROVE HERE** — Open the linked request. Confirm the repository, PR and current head SHA. Have an eligible reviewer sign if they approve, then check the result for that same commit. Rerun the PR check if it hasn't restarted.
- **Request creation skipped** — Follow the [reported reason](#request-creation-skipped). The general requests page alone does not confirm that a request exists.
- **Other 404 responses** — Check the configured service URL and the failing endpoint before reconnecting a repository.

### 409 WORKSPACE_SIGNATURE_REQUIRED

The workspace requires a human signature. On a PR check, inspect the `approval-url` output for the review link. The unreleased version on this branch also prints the link or the reason request creation was skipped when the service provides one. Setting `fail-on-missing: false` cannot satisfy this requirement.

### Verification API unavailable

Verification failures default to closed. Production forces closed mode even if the workflow requests open mode. Check service availability and retry the PR check after recovery. A non-production workflow explicitly configured to fail open may continue during an outage. That result does not prove a receipt was verified.

### Workflow not triggering
**Fix:** Make sure the workflow triggers on `pull_request` to `main`:
```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    branches: [main]
```

---

## Optional: Risk Metadata Paths

Default protected paths: `deploy/` and `.github/workflows/`

To send different risk metadata signals:

```yaml
- uses: permission-protocol/deploy-gate@v2
  with:
    pp-api-key: ${{ secrets.PP_API_KEY }}
    protected-paths: '^(src/critical/|infra/|k8s/|terraform/)'
```
These paths are sent to PP as metadata and do not decide whether the gate runs.

---

## Need Help?

- [Documentation](https://permissionprotocol.com/docs)
- [Discord](https://discord.gg/permissionprotocol)
- [GitHub Issues](https://github.com/permission-protocol/deploy-gate/issues)

---

<p align="center">
<strong>Total install time: ~3 minutes</strong><br>
<sub>Time to first blocked PR: ~1 minute after that</sub>
</p>
