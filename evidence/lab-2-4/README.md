# Lab 2.4 evidence

This lab was completed as code, `terraform validate`, and the negative test only. It was **not applied to a GCP project**, so `plan.json` and `attestation.json` (which need a real project and Application Default Credentials) are not here yet.

- `negative-test.txt`: the validation error `terraform plan` raises when a prod consumer asks for 30-day retention.

To finish: set a real project ID and a unique `bucket_name_suffix` in `terraform/primitives/compliant-gcs/main.tf`, run `gcloud auth application-default login`, then apply and capture as the guide's "Capture your evidence" section shows.
