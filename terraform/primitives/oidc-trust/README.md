# oidc-trust

Creates the GitHub Actions OIDC provider and a read-only IAM role (`cgep-grc-gate`) that only workflows in one named repository can assume.

**Not applied.** The only AWS account available while doing these labs was not a personal sandbox, so this trust was deliberately not created there. The code is validated (`terraform validate`) and ready to apply in a sandbox account:

```bash
terraform init
terraform apply -var=github_org=<owner> -var=github_repo=cgep-labs
gh variable set AWS_ROLE_ARN --body "$(terraform output -raw role_arn)"
```

Until `AWS_ROLE_ARN` is set, `.github/workflows/grc-gate.yml` runs in offline mode: it plans with placeholder credentials and never contacts AWS.
