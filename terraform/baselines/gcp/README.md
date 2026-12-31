# GCP security services baseline (Lab 5.4)

| File | What it does | Controls |
|---|---|---|
| `audit_logs.tf` | Turns on Data Access audit logs for Cloud Storage, KMS and IAM. | AU-2, AU-12 |
| `org_policy.tf` | Organization policies: uniform bucket-level access, no service-account keys, OS Login required. Gated by `enable_org_policy` because it needs a GCP organization. | AC-3, IA-5, CM-6 |
| `wif.tf` | Workload Identity Federation so GitHub Actions authenticates with no stored service-account key. | IA-2, IA-5 |

**The lesson to remember: Data Access logs are off by default in GCP.** Admin Activity logs are always on, but reads and writes of data (who opened which object, who used which key) are not recorded until you enable them per service, which is what `audit_logs.tf` does. Without it there is no evidence for "who accessed the data".

## Status: validated, not applied

`terraform validate` passes. This was not applied to a GCP project, so `evidence/lab-5-4/iam-policy.json` has not been captured, and `.github/workflows/gcp-wif-demo.yml` still has placeholder values for the project number and service account. To finish: set `gcp_project` and `github_repo`, apply, fill the two workflow values from `terraform output`, and capture the IAM policy as the guide shows.
