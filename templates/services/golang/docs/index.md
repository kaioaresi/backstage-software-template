# Golang Application Template

This is a Backstage template for creating a new Golang service.

## Overview

This template provides a standardized way to create new Golang backend services. It sets up a basic project structure, including:

*   A simple Golang application.
*   A `.gitlab-ci.yml` file for CI/CD pipelines.
*   A `Makefile` with common developer and CI targets.
*   Documentation structure using `mkdocs`.
*   (Optional) Infrastructure as Code using `terragrunt`.

## Quickstart (Step-by-step)

1) Open Backstage → Create → Select "Golang Application Template".

2) Fill the parameters:

   - Name: kebab-case, e.g. "payments-api"
   - Description: short purpose, e.g. "Service that handles payment flows"
   - Owner: select a Group from the catalog, e.g. "group:default/platform"
   - GitLab Owner (repoOwner): group/namespace that will own the repo, e.g. "my-group"

3) Run the template. You will see the steps executing in order (Check Repo → Fetch Base → Publish → Register).

4) After completion, open the provided links:

   - Repository: GitLab project URL
   - Open in catalog: Backstage entity page with TechDocs

5) Clone and run locally:

```bash
git clone https://gitlab.com/<repoOwner>/<name>.git
cd <name>
make deps
make run
```

The binary is built to ./bin/<name> when running make build.

## Parameters (Explained)

| Name          | Example                         | Notes |
| ------------- | -------------------------------- | ----- |
| name          | payments-api                     | Must be kebab-case; becomes folder, module and binary name |
| description   | Service that handles payments    | Shown in Backstage UI and docs |
| owner         | group:default/platform           | Backstage Group that owns the component |
| repoOwner     | my-group                         | GitLab group/namespace for the repository |

## What the template does

1) Check Repo: calls GitLab API to verify if `<repoOwner>/<name>` exists.
   - Exists → skip Publish and proceed to Register using the existing repository
   - Does not exist → continue to Publish

2) Fetch Base: copies the skeleton (code, Makefile, docs, CI config) to the working directory.

3) Publish: creates a private repository on GitLab and pushes the generated code.

4) Register: registers the `catalog-info.yaml` in Backstage and enables TechDocs.

## Output

After the template is executed, you will get the following links:

*   **Repository:** A link to the newly created GitLab repository.
*   **Open in catalog:** A link to the component's page in the Backstage catalog.

## Requirements

* Backstage instance configured with a GitLab integration.
* Environment variable `GITLAB_TOKEN` set in the Backstage backend with `api` scope.
* Default host is `gitlab.com`. For self-managed GitLab, adapt the host and proxy configuration accordingly.

## Troubleshooting

- "No integration found for host …": ensure your Backstage `app-config.local.yaml` has the correct GitLab host configured under `integrations.gitlab` and that the template uses the same host in `repoUrl`.
- 401/403 from GitLab API: check `GITLAB_TOKEN` scope (requires `api`) and that it is available to the Backstage backend process.
- Repository already exists but template failed on publish: re-run after ensuring the name/owner is correct, or rely on the Check Repo step to skip publish; the Register step supports existing repositories.

## What’s included in the generated project

- Go module with `cmd/<name>/main.go` entrypoint
- Makefile: `make help`, `build`, `test`, `cover`, `fmt`, `vet`, `lint`, `verify`
- `.gitlab-ci.yml` with basic pipeline
- TechDocs setup: `mkdocs.yml` and `docs/`

## Next steps (recommended)

- Configure CI variables and environments in GitLab (e.g., registry, cloud credentials)
- Add health checks and basic observability (metrics/logs/traces)
- Extend the docs with API reference and runbooks
