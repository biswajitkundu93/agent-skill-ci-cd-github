---
name: ci-cd-github
description: Author secure GitHub Actions workflows with least-privilege permissions, pinned action SHAs, caching, and OIDC authentication.
---
# GitHub Actions CI/CD Skill
1. Set `permissions: read-all` at workflow top-level and grant write scopes only per-job.
2. Pin third-party actions to full commit SHAs rather than mutable tags.
3. Use OIDC (`id-token: write`) instead of long-lived cloud access keys.
