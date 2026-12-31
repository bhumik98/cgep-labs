# AWS security services baseline (Lab 5.2)

Account-level baseline: an audit trail and a findings aggregator, both as code.

| Service | File | Controls |
|---|---|---|
| CloudTrail (multi-region management trail, log file validation, private encrypted log bucket) | `cloudtrail.tf` | AU-2 (event logging), AU-12 (audit record generation), AU-10 (non-repudiation, via log file validation) |
| Security Hub (NIST 800-53 and AWS Foundational Security Best Practices standards) | `security_hub.tf` | RA-5 (vulnerability monitoring), SI-4 (system monitoring) |
| AWS Config | not included (`config.tf` is optional in the lab) | CM-2, CM-6, CM-8 |

## Status: validated, not applied

`terraform validate` passes. The baseline was **not applied**, because the only AWS account available was not a personal sandbox and already has organization-level trails; turning on Security Hub and a second trail there would be an account-wide change. For the same reason `evidence/lab-5-2/security-hub-findings.json` has not been captured.

To finish in a sandbox account: `terraform init && terraform apply`, wait for Security Hub to produce findings, then capture them as the guide's evidence step shows, and `terraform destroy` the same day (Security Hub and Config bill per check).
