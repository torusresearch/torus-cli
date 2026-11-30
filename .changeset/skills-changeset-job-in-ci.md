---
"@toruslabs/torus-scripts": patch
---

Teach the CI-upgrade skills to put the changeset check in the main CI workflow instead of a standalone `changeset.yml`. GitHub runs `pull_request` workflows from the PR branch's workflow files, so a standalone workflow never runs on a PR branch forked before it existed, and nothing requires a check that never starts: auth-dashboard#83 merged with no changeset that way, and auth-dashboard#95 fixed it by carrying the `changeset` job in the Validate workflow. `torus-backend-ci-upgrade` and `torus-frontend-ci-upgrade` now add the job to `ci.yml`/`validate.yml` with the `labeled`/`unlabeled` trigger types, the `github.event_name == 'pull_request'` and base-ref conditions, and no standalone workflow running the check twice.
