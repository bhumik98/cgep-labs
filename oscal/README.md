# OSCAL artifacts

Machine-readable statements of which controls this repo's code implements and where the proof is. Authored and validated with `compliance-trestle` (`trestle validate`); output in `evidence/lab-6-1/trestle-validate.txt`.

| File | Describes | Controls | Evidence it links to |
|---|---|---|---|
| `components/compliant-s3.json` | The `terraform/primitives/compliant-s3` module (Lab 2.3) | SC-28, AC-3, AU-3, CM-6 | `evidence/lab-2-3/state.json` (state from a real deploy) and `evidence/lab-3-4/conftest-pass.json` (policy gate output) |
| `profiles/cge-p-minimum.json` | The control selection claimed: four controls imported from the NIST SP 800-53 Rev 5 catalog | SC-28, AC-3, AU-3, CM-6 | n/a |

Each `implemented-requirement` names the Terraform resource that enforces the control (`terraform-resource` prop) and carries a `links[rel=evidence]` pointer. The evidence links point at files committed in this repo rather than at an S3 evidence vault, because no vault is deployed; once one is, swap the `href` values for `s3://<vault>/runs/<run_id>/...` objects.
