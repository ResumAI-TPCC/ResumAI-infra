# Request-Based Billing Rollout

This release changes analysis from an in-process background queue to work that
completes within the HTTP request. Deploy the compatible application before
relying on idle CPU throttling or scale-to-zero.

## Target Configuration

The same policy applies to `test-service` and `prod-service` in project
`resumai-platform`, region `asia-southeast1`:

| Setting | Target | Application CD flag |
| --- | --- | --- |
| Scaling mode | Automatic | `--scaling=auto` |
| Service minimum | 0 | `--min=0` |
| Revision minimum | 0 | `--min-instances=0` |
| Service maximum | 1 | `--max=1` |
| Revision maximum | 1 | `--max-instances=1` |
| Billing | Request-based | `--cpu-throttling` |
| Request timeout | 300 seconds | `--timeout=300s` |

The existing one-instance ceiling is retained for the initial rollout. It is a
capacity limit, not a guarantee that overlapping revisions or tagged revisions
can never create additional billable instances.

The Terraform environment stacks contain matching recovery annotations. The
Cloud Run module ignores service annotations, the revision template, and traffic
after creation. A Terraform plan or apply therefore does **not** switch the live
service to this policy. Application CD owns that deployment. A new Cloud Run
service uses the platform's 300-second request timeout unless overridden by CD.

## Frontend Routing and Access

Firebase Hosting's `/api/**` rewrite has a 60-second timeout. Production
frontend CD therefore resolves the existing service's `status.url` after WIF
authentication and builds with `VITE_API_BASE_URL=<service-url>/api`. It no longer
uses the old `PROD_VITE_API_BASE_URL` secret, which could contain relative `/api`.
Production CD already allows unauthenticated invocation; this release does not
expand that access.

QA retains its existing `VITE_API_BASE_URL` secret, route, and
`--no-allow-unauthenticated` setting. QA backend CD and its recovery configuration
set `LLM_REQUEST_TIMEOUT_SECONDS=50` to leave headroom below the Hosting rewrite
limit. Application timeout returns a readable `504`; the frontend does not
automatically retry the analysis. Cold-start and network time also consume the
proxy's budget, so verify the actual route during rollout.

Production uses `LLM_REQUEST_TIMEOUT_SECONDS=240`, a 270-second browser deadline,
and the 300-second Cloud Run request timeout. The longer production budget
depends on calling the direct service URL instead of the Hosting rewrite.

Before publishing the production frontend:

1. Confirm the service's default HTTPS URL is enabled and reachable by the
   intended browser users. CORS configuration does not grant Cloud Run IAM
   invocation permission; do not change QA invocation access for this rollout.
2. Confirm `ALLOWED_ORIGINS` includes the exact frontend origins in use:
   `https://resumai-platform.web.app` for QA and
   `https://resumai-application.web.app` for production, plus any actual custom
   domains or alternate Firebase domains. Do not use `*` to bypass this check.
3. Verify the browser's CORS preflight and analysis request from each allowed
   origin. Resolve missing invocation access or CORS before changing the
   production frontend's API route. Changing a GitHub secret alone does not update an
   already running revision's environment variables.

## Release Order

1. Publish the frontend that accepts both legacy `202` job responses and new
   synchronous `200` results. Confirm it still works against the old backend.
2. For QA, backend CD waits for frontend CI and Firebase CD to succeed for its
   exact source commit and CI attempt. Frontend CD records the triggering CI's
   SHA, run ID, and attempt in its run name; the gate does not trust the CD
   workflow's own default-branch SHA. The gate has only Actions read permission,
   polls every 15 seconds, and blocks after 15 minutes or any matching failed or
   cancelled run. If a retry is needed, fix/rerun frontend CI or CD first, then
   rerun backend CD; the gate never dispatches or modifies another workflow.
3. For production, selecting both deploy inputs makes backend deployment wait
   for a successful frontend deployment. A frontend failure blocks the backend.
   Backend-only deployment is allowed when the compatible frontend is already
   live; do not use it to skip the compatibility step.
4. Deploy the new backend image with the flags above in the same operation.
   Do not apply only the billing flags to the old background-worker image.
5. For disaster recovery, replace the historical image references in the
   Terraform environment stacks with a verified compatible release before
   recreating a service, or finish application CD before exposing it to users.

### Existing Browser Tabs and Legacy Jobs

Publishing the compatible frontend only affects newly loaded pages. A tab that
was already open continues running its old JavaScript until reloaded and can
still expect a `202` job response. Before the first backend cutover, let existing
users finish their current operation and reload their tabs to load the new
bundle. Verify no old client is submitting work during the transition.

Let previously accepted jobs finish and their clients collect the results while
the old backend is still serving them. The old queue and completed-result cache
live in process memory and are not migrated by this release; switching backends
does not drain them automatically. If active clients or jobs cannot be cleared,
use a separate frontend compatibility release and a quiet cutover window before
deploying this backend. The workflow gates verify deployment completion, not
browser refreshes or the absence of pending jobs.

## Verify After an Authorized Deployment

Check both services in Cloud Run for the target settings above. Confirm the
production frontend bundle uses the direct API URL and that an analysis returns a `200`
result without depending on follow-up polling or another instance's memory.
Exercise the timeout/error path through the same public route the browser uses.

Read the active revision and traffic assignments without printing environment
variables or secret values:

```powershell
foreach ($service in @("test-service", "prod-service")) {
  gcloud run services describe $service `
    --project=resumai-platform `
    --region=asia-southeast1 `
    --format="yaml(status.latestReadyRevisionName,status.traffic)"
}
```

Review older revisions that still receive traffic or have traffic tags. An old
tagged revision with a positive revision minimum can remain billable even when
the new revision's minimum is zero. This change does not remove any tags or
alter an existing rollout's traffic assignments; clean up only tags confirmed
to be unused as a separate reviewed action.

After traffic is idle, verify instance count falls to zero and compare Cloud
Run CPU/memory billing SKUs over a complete day. Usage, cold starts, storage,
and model API calls can still incur charges. Allow for billing-report latency.

## References

- [Cloud Run billing settings](https://docs.cloud.google.com/run/docs/configuring/billing-settings)
- [Minimum instances and tagged revisions](https://docs.cloud.google.com/run/docs/configuring/min-instances)
- [Maximum instances](https://docs.cloud.google.com/run/docs/configuring/max-instances)
- [gcloud run deploy flags](https://docs.cloud.google.com/sdk/gcloud/reference/run/deploy)
- [Firebase Hosting with Cloud Run](https://firebase.google.com/docs/hosting/cloud-run)
