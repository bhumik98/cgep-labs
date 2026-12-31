# cgep-labs

My lab work for the Certified GRC Engineer Practitioner (CGE-P) course by the GRC Engineering Club. Lab guides: https://github.com/GRCEngClub/cgep-labs

- **[WALKTHROUGH.md](WALKTHROUGH.md)**: what each lab builds, where the files are, what proves it, and what is still open.
- **[WRITEUP.md](WRITEUP.md)**: chain-of-custody properties and design choices.

Quick checks:

```bash
opa test -v policies/                                   # 8/8 policy tests
bash scripts/policy-gate.sh --workspace terraform/primitives/compliant-s3   # needs a saved tfplan
```

Pipeline: `.github/workflows/grc-gate.yml` runs on every pull request (plan, Conftest gate, tfsec, Cosign-signed evidence). Green PR #1, blocked red PR #2, signing PR #3.
