# Write-up

## Chain of custody: the four properties (Lab 4.4)

Evidence is only as good as the chain behind it. Each property below is tied to the artifact that proves it for workflow run [52903514566](https://github.com/bhumik98/cgep-labs/actions/runs/52903514566).

| Property | Question it answers | Mechanism | Artifact that proves it | Status |
|---|---|---|---|---|
| **Authenticity** | Did this come from who it claims? | Cosign keyless signing: Fulcio issues a short-lived certificate bound to this repo's `grc-gate.yml` workflow identity through GitHub OIDC. | `evidence/lab-4-4/*.tar.gz.sig.bundle`; `cosign verify-blob` with the workflow identity returns `Verified OK`. | Met |
| **Integrity** | Has it changed since it was produced? | SHA-256 of the bundle recorded at signing time; the signature covers the same bytes. | `evidence/lab-4-4/*.tar.gz.sha256` and `receipt.json`; recomputed hash matches. | Met |
| **Timeliness** | When was it produced? | The signature is recorded in Sigstore's public transparency log (Rekor) with a timestamp outside my control. | The Rekor entry inside the `.sig.bundle`. | Met |
| **Preservation** | Is it still there, protected? | S3 Object Lock retention on the evidence vault (Lab 2.5). | Lab 2.5 showed the mechanism on a live vault: `Access Denied because object protected by object lock`. | **Not met for pipeline runs** |

### The honest gap

The pipeline runs with no AWS account connected, so signed bundles are kept as GitHub workflow artifacts (90-day retention) and committed under `evidence/lab-4-4/`, not in an Object Lock vault. A repository admin could delete an artifact or rewrite history. The signature would still expose tampering with a bundle, but it cannot prove a bundle was never removed. Until a vault is connected, this is a signed record, not a complete chain.

Closing it needs a sandbox AWS account: apply `terraform/primitives/evidence-vault` and `terraform/primitives/oidc-trust`, set the `EVIDENCE_VAULT` and `AWS_ROLE_ARN` repo variables, and the same workflow uploads each bundle to the vault. `scripts/verify-evidence.sh <run_id>` then checks all three of hash, signature and retention.

### Design choices

- **Sign before deciding pass or fail.** The gate steps record their outcome and a final `Enforce gate` step fails the build. Failed runs are the ones most worth keeping, so they are signed too.
- **Offline plan instead of a trust into a shared account.** A read-only role assumable from a public personal repo was not appropriate for the only AWS account available. The trade-off is that the plan is computed against an empty state, so it proves what the code would create, not drift against live resources.
- **GOVERNANCE mode for the lab vault.** It allows teardown. Real evidence should use COMPLIANCE mode, where nobody can shorten retention.
