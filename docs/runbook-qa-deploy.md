# QA Backend Deploy Runbook

QA backend deploys are owned by the application repository `ResumAI-TPCC/ResumAI`.

## Trigger

The workflow `.github/workflows/backend-cd.yml` runs after `Backend CI (Test and Lint)` completes successfully on `develop`.

The frontend has an independent CI/CD trigger. Backend CD now gates deployment
on frontend CI and Firebase CD success for the same source commit and CI attempt.
The read-only gate uses the source identity encoded in frontend CD's run name,
not its own default-branch `head_sha`. Failure, cancellation, or a 15-minute wait
timeout blocks the backend. Only GitHub Actions read permission is added.

Before the first backend cutover, let legacy jobs finish and reload existing
browser tabs to load the compatible frontend. The gate verifies deployment
completion; it cannot replace a bundle already running in a tab or drain the
old backend's in-memory queue. See the
[request-based billing rollout](runbook-request-based-billing.md) for QA's
50-second analysis budget, existing route, CORS, and post-deployment checks.

## Authentication

GitHub Actions uses OIDC through Workload Identity Federation:

- Provider: `projects/367288272676/locations/global/workloadIdentityPools/github-actions/providers/github`
- Service account: `deploy-staging@resumai-platform.iam.gserviceaccount.com`
- Allowed subject: `repo:ResumAI-TPCC/ResumAI:ref:refs/heads/develop`

No service account JSON key is required.

## Image

P1.5 keeps the existing GCR target:

```text
gcr.io/resumai-platform/backend-test:<workflow_run.head_sha>
```

Artifact Registry migration remains a later phase.

## Cloud Run

The workflow deploys:

- Service: `test-service`
- Region: `asia-southeast1`
- Port: `8000`
- Bucket: `resumai-platform-resumes`
- Secret: `GEMINI_API_KEY=gemini-api-key:1`

The deploy workflow must use `--update-secrets` for `GEMINI_API_KEY`; do not pass the Gemini key as a GitHub Actions secret or plaintext env var.

Backend CD explicitly selects automatic scaling, zero minimum instances at
service and revision levels, a maximum of one at both levels, request-based
billing (`--cpu-throttling`), and a 300-second request timeout. These settings
must ship with the backend that finishes analysis before returning its response.
QA also sets `LLM_REQUEST_TIMEOUT_SECONDS=50` below Firebase Hosting's 60-second
rewrite limit. Its existing frontend API URL secret and private Cloud Run
invocation policy are retained.

## Verification

After a successful workflow run:

```powershell
gcloud run services describe test-service `
  --project=resumai-platform `
  --region=asia-southeast1 `
  --format="value(status.latestReadyRevisionName)"
```

Terraform should still treat app revision changes as expected runtime drift:

```powershell
$env:GOOGLE_IMPERSONATE_SERVICE_ACCOUNT="tf-runner-staging@resumai-platform.iam.gserviceaccount.com"
cd envs/staging
terraform plan -detailed-exitcode
```

