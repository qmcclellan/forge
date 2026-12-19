# Forge

[![tests](https://github.com/qmcclellan/forge/actions/workflows/test.yml/badge.svg)](https://github.com/qmcclellan/forge/actions/workflows/test.yml)

Forge is a CLI-first developer-platform tool for creating standardized project lanes with test scaffolding, documentation, Docker/Jenkins readiness, metadata receipts, local environment checks, and project inspection.

## What this demonstrates

Forge demonstrates CLI-first internal developer tooling, repeatable scaffolding, test-backed automation, Docker/Jenkins readiness, Git workflow automation, local environment validation, and public-safe project documentation.

It creates new projects from templates and standardizes:

- folder layout
- README files
- runbooks
- interview/demo documentation
- pytest smoke tests
- optional Git initialization
- optional Docker scaffolding
- optional Jenkins scaffolding

## Goal

Reduce project startup friction and make every new project production-style from day one.

Forge is intended for portfolio projects, internal tooling, and future Coder workspace workflows in my home lab. It also scaffolds supporting services for StarkGrid, my private document-ingestion platform (for example the SRE Log Pipeline).

## Current Features

- forge doctor
- forge project inspect <path>
- generated .forge/project.json metadata receipts
- Java Spring service template
- Node dashboard template
- Nexus-backed template package/publish/pull workflow

- `python-worker` template rendering
- generated README
- generated `.gitignore`
- generated `pyproject.toml`
- generated Python package under `src/`
- generated smoke test under `tests/`
- generated runbook under `docs/`
- generated interview talk track under `docs/`
- `--git-init`
- `--with-docker`
- `--with-jenkins`
- `--remote-url`

## Example

    python3 -m forge.cli new "sre-log-pipeline" \
  --template python-worker \
  --output-dir ./generated-projects \
  --description "A small SRE-style log ingestion pipeline." \
  --with-docker \
  --with-jenkins \
  --git-init \
  --remote-url git@github.com:example/sre-log-pipeline.git

## Local Setup

    git clone https://github.com/qmcclellan/forge.git
    cd forge
    python3 -m venv .venv
    source .venv/bin/activate
    python3 -m pip install pytest

## Run Tests

    python3 -m pytest -q

The suite runs on every push and pull request in GitHub Actions (see the badge above).

Test names and comments such as `KS-0016` refer to issue IDs in my private project backlog; each one marks a regression test for a fixed defect.

## Generated Python Worker Usage

Generated `python-worker` projects use a `src/` layout with setuptools package discovery.
Install the generated project before running tests so imports resolve as a normal Python package:

    cd ./generated-projects/sre-log-pipeline
    python -m pip install -e ".[dev]"
    python -m pytest
    python -m sre_log_pipeline.main

## Current Scope

Forge is intentionally small and local-first.

It does not yet:

- create Gitea repositories
- push generated projects to remotes
- create Jenkins jobs
- create Coder workspaces
- manage secrets

## Roadmap

- `--remote-url`
- Gitea push workflow
- generated Jenkins job notes
- Coder/devcontainer templates
- more templates

## Repository

Public mirror: https://github.com/qmcclellan/forge

Development happens in a private Git server in my home lab and is mirrored here.

## Artifact publishing

Forge-generated projects can publish Python packages, Docker images, and raw evidence files into a self-hosted Nexus artifact hub. Point Forge at your own Nexus with the `FORGE_NEXUS_RAW_URL` (template registry) and `FORGE_NEXUS_BASE_URL` (Maven/npm templates) environment variables; both default to `http://localhost:8082`.

See `docs/artifact-publishing.md`.
