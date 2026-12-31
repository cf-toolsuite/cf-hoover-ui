# cf-hoover-ui

Dashboards for [cf-hoover](https://github.com/cf-toolsuite/cf-hoover), built with Spring Boot and Vaadin. `docs/` has
the guides, linked from `README.md`.

## Commands

Use Java 25, the version in `pom.xml` (`.sdkmanrc` is older).

```bash
./mvnw --batch-mode -P production clean verify   # full build with tests
```

CI skips the tests, so run this yourself before a pull request.

## Rules

- The code is in `src/main/java/org/cftoolsuite/cfapp/`. Screens are in `ui/`, and calls to cf-hoover in `client/`.
- The data comes from cf-hoover. If a field is missing, it may need a change there first.
- Vaadin writes files under `src/main/frontend/generated/` when it builds. Don't edit or commit them.
- When an endpoint or setting changes, update `docs/ENDPOINTS.md` or `docs/CONFIGURATION.md`.
- `scripts/deploy.sh` and `scripts/destroy.sh` change a real foundation. Ask before running them.
- This repo is public. Never commit a real foundation address, password or token. `config/*.json` and
  `application-*.yml` files are ignored by Git; copy the examples in the docs and keep real values there.
- Dependency updates come from Renovate. Leave them to their own pull requests, unless a security fix needs one.
- Keep the versions pinned for security in `pom.xml`. Don't remove one without checking its advisory.

## Changes

Work on a branch and open a pull request against `main`. CI builds every push, and CodeQL scans pull requests. A release
is started by hand on GitHub, so ask first.
