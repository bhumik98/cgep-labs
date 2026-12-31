# compliant-gcs-bucket

A reusable module that creates a hardened Google Cloud Storage bucket with its own customer-managed encryption key. Callers choose business settings (project, environment, retention, name suffix); the security floor is fixed inside the module and cannot be switched off.

| Control | How the module enforces it |
|---|---|
| **SC-12** | Creates a KMS key ring and crypto key the project owns (`google_kms_key_ring`, `google_kms_crypto_key`). |
| **SC-13** | The key rotates on a schedule (`rotation_period`, 90 days). |
| **SC-28** | The bucket is encrypted at rest with that key (`encryption { default_kms_key_name }`). |
| **AC-3** | `uniform_bucket_level_access = true` and `public_access_prevention = "enforced"`. |
| **AU-11** | `retention_policy`; validation requires at least 365 days when `environment = "prod"`. |
| **CM-6** | Required labels are merged in last so a caller cannot drop them; versioning is on. |

The `compliance_attestation` output reports these settings in machine-readable form.

Consumers: `terraform/primitives/compliant-gcs` (dev), `compliant-gcs-prod` (plan only), `compliant-gcs-negative` (must fail at plan).
