# Compliance policies (Rego)

Each policy is a set of `deny` rules that read a Terraform plan (`terraform show -json tfplan`). An empty `deny` set means the plan is compliant. Unit tests are in `tests/`; run them with `opa test -v policies/`.

| File | Control | Severity | Requires | Remediation |
|---|---|---|---|---|
| `sc28_encryption.rego` | SC-28 | high | Every `google_storage_bucket` encrypts at rest with a customer-managed key. | Add `encryption { default_kms_key_name = ... }` referencing a `google_kms_crypto_key` you control. |
| `ac3_no_public.rego` | AC-3 | critical | Buckets enforce uniform access and public access prevention; firewalls do not open ports 22 or 3389 to `0.0.0.0/0`. | Set `uniform_bucket_level_access = true` and `public_access_prevention = "enforced"`; narrow `source_ranges` or remove the rule. |
| `cm6_required_tags.rego` | CM-6 | medium | Every labelable resource carries `project`, `environment`, `managed_by`, `compliance_scope`. | Add the missing labels to the resource. |

## AWS variants (Lab 3.4)

The control IDs are the same on both clouds; the resource types differ, so each control has one file per cloud. A GCP rule run against an AWS plan passes with zero coverage, which is why `scripts/policy-gate.sh` runs only the `_aws` namespaces against AWS plans.

| File | Cloud | Control | Severity | Requires |
|---|---|---|---|---|
| `sc28_encryption.rego` | GCP | SC-28 | high | CMEK on every `google_storage_bucket`. |
| `sc28_encryption_aws.rego` | AWS | SC-28 | high | Every `aws_s3_bucket` has a matching `aws_s3_bucket_server_side_encryption_configuration`. |
| `ac3_no_public.rego` | GCP | AC-3 | critical | Uniform access and public access prevention; no open management ports. |
| `ac3_no_public_aws.rego` | AWS | AC-3 | critical | Every `aws_s3_bucket` has an `aws_s3_bucket_public_access_block` with all four flags true. |
| `cm6_required_tags.rego` | GCP | CM-6 | medium | Labels `project`, `environment`, `managed_by`, `compliance_scope`. |
| `cm6_required_tags_aws.rego` | AWS | CM-6 | medium | Tags `Project`, `Environment`, `ManagedBy`, `ComplianceScope`. |

Run the gate: `bash scripts/policy-gate.sh --workspace terraform/primitives/compliant-s3` (needs a saved `tfplan` in the workspace).
