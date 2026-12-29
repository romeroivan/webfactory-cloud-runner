# Web Factory Cloud Runner

This is a small public GitHub Actions runner for a separately maintained private project.

- Factory source code and operational state remain in the private `romeroivan/webfactory-private` repository.
- This repository contains only the generic workflow that checks out the private source and invokes its cloud-cycle entry point.
- No factory source, generated sites, state archive, API tokens, or credentials are stored here.
- The separate `hourly-cloud-chain.yml` watchdog checks every five minutes and dispatches one production cycle only when no prior cycle is active. Production runs use GitHub's free public-repository Actions runners; the private source repository does not schedule jobs, avoiding private-repository Actions billing limits. Cycles can also be started manually.

Required Actions secrets (configured by the repository owner):

- `WEBFACTORY_PRIVATE_REPO_TOKEN`: fine-grained token scoped only to `romeroivan/webfactory-private`, with Contents read/write.
- `CLOUDFLARE_API_TOKEN`: account-scoped Cloudflare token with D1 Edit and Pages Edit permissions.
- `WEBFACTORY_ADSTERRA_API_TOKEN` (optional until the owner adds it): Adsterra Publisher API read-only token. It is used only for GET reporting and per-site attribution through `placement_sub_id`; without it, the factory records that reporting is awaiting credentials and continues production.

The workflow intentionally has no pull-request trigger. Do not add one: the job receives credentials that can access the private factory.
