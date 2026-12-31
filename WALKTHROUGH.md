# Walkthrough

What each lab in this repo builds, where its files are, what proves it, and what is still open. Lab guides: https://github.com/GRCEngClub/cgep-labs

## Status at a glance

| Lab | Topic | Cloud | Status |
|---|---|---|---|
| 2.3 | First compliant resource | AWS | Deployed, verified, evidence captured, destroyed |
| 2.4 | Compliance module | GCP | Code validated; not applied |
| 2.5 | Evidence vault + capture script | AWS | Deployed, tested, receipt captured, destroyed |
| 3.3 | Rego policies | GCP plan | Complete (8/8 tests) |
| 3.4 | Conftest gate | AWS plan | Complete (pass and fail evidence) |
| 4.3 | Evidence pipeline | GitHub Actions | Complete in offline mode (green PR, red PR) |
| 4.4 | Chain of custody | GitHub Actions | Signed and verified; no Object Lock vault |
| 5.2 | AWS security baseline | AWS | Code validated; not applied |
| 5.4 | GCP security baseline | GCP | Code validated; not applied |
| 6.1 | OSCAL | none | Complete (trestle validates) |
| 7.x | Capstone | AWS | Not started (separate repo) |

**Why some labs are "not applied".** The only AWS account available was not a personal sandbox, so after Labs 2.3 and 2.5 nothing further was created there: no IAM role or OIDC trust, no Security Hub, no extra CloudTrail trail. No GCP project was available either. Everything that can be proven without a cloud account (validation, policy tests, the pipeline, signing, OSCAL) is done.

## Repo layout

```
terraform/primitives/   things deployed directly (compliant-s3, evidence-vault, oidc-trust, GCP consumers, policy fixture)
terraform/modules/      reusable modules (compliant-gcs-bucket)
terraform/baselines/    account-level baselines (aws, gcp)
policies/               Rego policies and tests
scripts/                capture-evidence.sh, policy-gate.sh, verify-evidence.sh
.github/workflows/      grc-gate.yml (the pipeline), gcp-wif-demo.yml
oscal/                  component definition and profile
evidence/lab-X-Y/       captured proof, one folder per lab
```

## Lab 2.3: first compliant resource

`terraform/primitives/compliant-s3` creates a data bucket and a log bucket. Each control is one piece of code:

| Control | Meaning | Code |
|---|---|---|
| SC-28 | Encrypted at rest | `aws_s3_bucket_server_side_encryption_configuration` (AES256) |
| AC-3 | No public access | `aws_s3_bucket_public_access_block`, all four flags true |
| AU-3 / AU-6 | Access is logged and reviewable | `aws_s3_bucket_logging` to a separate log bucket |
| CM-6 | Approved configuration | versioning, plus four required tags via provider `default_tags` |

Proof: `evidence/lab-2-3/plan.json` (what Terraform intended) and `state.json` (what existed after apply, 11 resources). The same settings were confirmed by asking AWS directly with `aws s3api get-bucket-encryption`, `get-bucket-versioning` and `get-public-access-block`. The buckets were then destroyed.

## Lab 2.4: a module that enforces compliance

`terraform/modules/compliant-gcs-bucket` wraps a GCS bucket and its own KMS key. Callers pick business settings; the security floor (customer-managed key with rotation, uniform access, public access prevention, retention, required labels) is fixed inside. `compliant-gcs` and `compliant-gcs-prod` call it with different retention.

The key lesson is the negative test: `compliant-gcs-negative` asks for 30-day retention in prod, and `terraform plan` refuses before anything is built. That error is saved in `evidence/lab-2-4/negative-test.txt`.

Open: `plan.json` and `attestation.json` need a real GCP project.

## Lab 2.5: evidence that cannot be quietly deleted

`terraform/primitives/evidence-vault` is an S3 bucket with Object Lock (GOVERNANCE mode, 1-day default retention). `scripts/capture-evidence.sh` collects a workspace's plan, state, git commit and Terraform version, hashes each into a manifest, tars them and uploads the bundle.

What was shown on the live vault:

- The upload returned a receipt with a `version_id` (`evidence/lab-2-5/receipt.json`).
- Retention was applied automatically at upload.
- Deleting the object version was refused: `Access Denied because object protected by object lock`.

The vault was then emptied with the governance bypass and destroyed, so the receipt now points at a vault that no longer exists. The optional Cosign signing from a laptop was skipped; Lab 4.4 signs in CI.

## Lab 3.3: controls as programs

Three Rego policies in `policies/` read a Terraform plan and add a message to `deny` for each violation: `sc28_encryption.rego`, `ac3_no_public.rego`, `cm6_required_tags.rego`. Each has a `# METADATA` block naming the control, severity and remediation, and tests in `policies/tests/`.

- `opa test -v policies/` passes 8/8 (`evidence/lab-3-3/opa-test-results.json`).
- Against the deliberately mixed fixture in `terraform/primitives/policy-fixture`, each broken resource is flagged once by the right control and the good bucket is silent.

The fixture plan was generated without a GCP login (it creates nothing and has no data sources), using the placeholder project `your-gcp-project`.

## Lab 3.4: one control ID, two clouds

The GCP rules pass an AWS plan with zero coverage, because they look for `google_*` resource types. So each control gets an AWS variant (`*_aws.rego`) with the same control ID. `scripts/policy-gate.sh` runs the three AWS namespaces with Conftest and exits non-zero on any violation.

Proof: `evidence/lab-3-4/conftest-pass.json` (the Lab 2.3 code) and `conftest-fail.json` (a throwaway copy with the encryption resource removed, failing SC-28).

## Lab 4.3: the gate nobody can skip

`.github/workflows/grc-gate.yml` runs on every pull request to `main`: Terraform plan, Conftest policy gate, tfsec scan, evidence artifact, PR comment. `main` is protected so the `grc-gate` check must pass before merging.

- Green PR, merged: https://github.com/bhumik98/cgep-labs/pull/1
- Red PR (encryption removed), blocked by Conftest with an SC-28 failure and closed unmerged: https://github.com/bhumik98/cgep-labs/pull/2

**Offline mode.** The lab has the workflow assume an AWS role through OIDC. That trust was not created (see `terraform/primitives/oidc-trust/README.md`), so when the repo variable `AWS_ROLE_ARN` is unset the workflow plans against an empty state with placeholder credentials and never contacts AWS. The plan JSON has the same shape, so the gates run unchanged. Setting `AWS_ROLE_ARN` switches it to the lab's connected mode.

`terraform/primitives/compliant-s3/.tfsec/config.yml` excludes one tfsec check (`aws-s3-encryption-customer-key`), because the lab accepts SSE-S3 until a later KMS lab.

Proof: `evidence/lab-4-3/` (plan, Conftest results, tfsec SARIF from a real run).

## Lab 4.4: chain of custody

The workflow now bundles the evidence, hashes it, and signs it with Cosign keyless signing (the signature is tied to this repo's workflow and logged in Sigstore's public transparency log). A final `Enforce gate` step decides pass or fail, so a failing run still leaves signed evidence first. Merged in https://github.com/bhumik98/cgep-labs/pull/3.

Verified from the downloaded artifact (`evidence/lab-4-4/verification.txt`): the SHA-256 matches and `cosign verify-blob` returns `Verified OK` for this repo's workflow identity.

Open: there is no Object Lock vault connected, so the signed bundle lives in the workflow artifact (90 days) and in `evidence/lab-4-4/`, not in immutable storage. `scripts/verify-evidence.sh` is committed but needs a vault to run. See `WRITEUP.md` for the four chain-of-custody properties and which are met.

## Labs 5.2 and 5.4: account baselines

`terraform/baselines/aws` (CloudTrail with log file validation, Security Hub with two standards) and `terraform/baselines/gcp` (Data Access audit logs, organization policies, Workload Identity Federation). Each README maps services to controls. Both pass `terraform validate`; neither was applied, so their evidence files are not captured. `gcp-wif-demo.yml` still has placeholder values.

## Lab 6.1: OSCAL

`oscal/components/compliant-s3.json` states, in a machine-readable standard format, which controls the Lab 2.3 module implements, which Terraform resource enforces each, and where the evidence is. `oscal/profiles/cge-p-minimum.json` selects those four controls from the NIST SP 800-53 Rev 5 catalog. Both pass `trestle validate` (`evidence/lab-6-1/trestle-validate.txt`), and the profile resolves against the catalog.

The evidence links point at files in this repo, not at vault objects.

## To finish with a sandbox account

1. AWS: apply `evidence-vault` and `oidc-trust`, set repo variables `EVIDENCE_VAULT` and `AWS_ROLE_ARN`, grant the role write access to the vault (Lab 4.4 Step 2), re-run the pipeline, then run `scripts/verify-evidence.sh <run_id>`.
2. AWS: apply `terraform/baselines/aws`, capture Security Hub findings, destroy.
3. GCP: apply `compliant-gcs` and `terraform/baselines/gcp` in a project and capture their evidence.
4. Point the OSCAL evidence links at the signed vault objects.
5. Capstone: fork `GRCEngClub/cgep-app-starter` into its own repo.
