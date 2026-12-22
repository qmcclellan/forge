# Forge

[![tests](https://github.com/qmcclellan/forge/actions/workflows/test.yml/badge.svg)](https://github.com/qmcclellan/forge/actions/workflows/test.yml)

**Forge is a command-line tool that starts new software projects the same, tested way every time.**

One command gives you a working project: folder layout, README, runbook, a passing smoke test, and, if you ask for them, a Dockerfile, a Jenkins pipeline and a Git repository with its first commit. Forge also writes a small receipt into each project so you can check later how it was made.

I built it for my home lab, where I run several projects side by side (including supporting services for StarkGrid, my private document-intelligence platform). Case study: [quentinmcclellan.com/forge.html](https://quentinmcclellan.com/forge.html)

## Why it matters

Every new project used to start with the same hour of copying folders, test setup, Docker files and CI config, and each copy drifted a little. Forge turns that into one repeatable step, the way an internal developer platform team would for a company:

- **Same shape every time.** Every project starts with tests, docs and a runbook, not "I'll add them later."
- **Checked templates.** A template is only accepted after Forge renders a throwaway project from it and runs that project's own tests.
- **Traceable output.** Each generated project carries a `.forge/project.json` receipt, and `forge project inspect` reports what a project has and what it's missing.
- **No hidden dependencies.** Forge itself uses only the Python standard library.

## Try it in two minutes

Needs Python 3.10 or newer. Git and Docker are optional.

```bash
git clone https://github.com/qmcclellan/forge.git
cd forge
python3 -m forge.cli doctor
python3 -m forge.cli new "demo-worker" --template python-worker --output-dir ./generated-projects
python3 -m forge.cli project inspect ./generated-projects/demo-worker
```

Always pass `--output-dir`; the default points at a folder on my lab server.

What `new` creates:

```text
demo-worker/
├── .forge/project.json        # receipt: template, slug, options, timestamp
├── README.md
├── docs/runbook.md
├── docs/interview-talk-track.md
├── pyproject.toml
├── src/demo_worker/main.py
└── tests/test_smoke.py
```

Add `--with-docker`, `--with-jenkins`, `--git-init` and `--remote-url <url>` to get a Dockerfile and compose file, a Jenkinsfile, and a Git repository with a first commit and remote.

## Commands

| Command | What it does |
| --- | --- |
| `forge doctor [--json]` | Checks Python, Git, Docker, write access, templates and optional Nexus settings |
| `forge new <name> --template <t>` | Creates a project from a template |
| `forge project inspect <path>` | Reports which expected files and receipts a project has |
| `forge template validate <t>` | Checks a template's structure, then renders and tests a sample project from it |
| `forge template package / publish / pull` | Versions a template and moves it through a Nexus artifact repository, with checksum checks on pull |
| `forge template list / info` | Shows templates available in the registry |
| `forge template convert-coder <t>` | Turns the Node dashboard template into a Coder (Terraform) workspace definition, for one supported template shape |

## Templates

| Template | Starts |
| --- | --- |
| `python-worker` | A Python background worker with pytest |
| `python-cli` | A Python command-line tool with subcommands |
| `python-fastapi-service` | A FastAPI HTTP service with a health endpoint and locked dependencies |
| `node-api` | A Node.js HTTP API with no runtime dependencies |
| `node-dashboard` | A Vite-style front-end dashboard |
| `java-spring-service` | A Spring Boot-style service with Maven |
| `java-batch-job` | A standalone Java batch job with Maven |
| `docs-control-plane` | A documentation and planning repo: project registry, backlog, decisions, session workflows (no runtime code) |

## How it works

```mermaid
flowchart LR
    T[templates/NAME/<br/>template.json + *.tmpl] --> V[template validate]
    T --> R[renderer]
    CLI[forge CLI] --> R
    R --> P[New project<br/>+ .forge/project.json]
    CLI --> G[git_ops<br/>init, first commit, remote]
    G --> P
    P --> I[project inspect]
    T --> A[template_artifacts<br/>package / publish / pull]
    A <--> N[(Nexus<br/>artifact repo)]
```

- `forge/cli.py`: argument parsing and the command flow
- `forge/renderer.py`: fills `*.tmpl` files with the project name, slug and options
- `forge/template_artifacts.py`: packaging, publishing, pulling and validating templates
- `forge/project_metadata.py` and `forge/project_inspector.py`: write and read the receipt
- `forge/git_ops.py`: Git setup for new projects
- `forge/doctor.py`: environment checks
- `forge/coder_target.py`: the Coder/Terraform conversion
- `forge/operational_artifact.py`: writes an evidence package from Forge validating its own templates (sample in `evidence/operational/`)

## Tests and CI

```bash
python3 -m pip install pytest
python3 -m pytest -q
```

GitHub Actions runs the full pytest suite (about 250 tests) on every push and pull request to `main`; the badge above shows the latest result. Tests cover rendering, slug rules, Git error handling, receipts, template packaging and anonymous registry reads. Test names like `test_ks0017_...` point to issue IDs in my private backlog; each marks a regression test for a fixed defect.

## Artifact publishing (optional)

Templates and generated projects can publish packages, Docker images and evidence files to a self-hosted Nexus repository. Point Forge at your own Nexus with `FORGE_NEXUS_RAW_URL` (template registry) and `FORGE_NEXUS_BASE_URL` (Maven and npm templates). Both default to `http://localhost:8082`. Details: [docs/artifact-publishing.md](docs/artifact-publishing.md) and [docs/template-registry-runbook.md](docs/template-registry-runbook.md).

## What it doesn't do yet

Forge is small and local-first on purpose. It does not create remote repositories, push code, create Jenkins jobs, create Coder workspaces or manage secrets. Next on the list: a push workflow to my Git server, generated Jenkins job notes, and dev-container templates.

## More

- Case study: [quentinmcclellan.com/forge.html](https://quentinmcclellan.com/forge.html)
- Runbook: [docs/runbook.md](docs/runbook.md)
- Interview notes: [docs/interview-talk-track.md](docs/interview-talk-track.md)
- Development happens on a private Git server in my home lab, and this repository is its public mirror.

Built by [Quentin McClellan](https://quentinmcclellan.com).
