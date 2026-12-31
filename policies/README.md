# Compliance policies (Rego)

Each policy is a set of `deny` rules that read a Terraform plan (`terraform show -json tfplan`). An empty `deny` set means the plan is compliant. Unit tests are in `tests/`; run them with `opa test -v policies/`.

| File | Control | Severity | Requires | Remediation |
|---|---|---|---|---|
| `sc28_encryption.rego` | SC-28 | high | Every `google_storage_bucket` encrypts at rest with a customer-managed key. | Add `encryption { default_kms_key_name = ... }` referencing a `google_kms_crypto_key` you control. |
| `ac3_no_public.rego` | AC-3 | critical | Buckets enforce uniform access and public access prevention; firewalls do not open ports 22 or 3389 to `0.0.0.0/0`. | Set `uniform_bucket_level_access = true` and `public_access_prevention = "enforced"`; narrow `source_ranges` or remove the rule. |
| `cm6_required_tags.rego` | CM-6 | medium | Every labelable resource carries `project`, `environment`, `managed_by`, `compliance_scope`. | Add the missing labels to the resource. |
