# AAP-AI: Ansible Content Development with Goose on OpenShift Dev Spaces

This repository demonstrates how to use [Goose](https://goose-docs.ai/) — an open-source AI agent — running inside [OpenShift Dev Spaces](https://developers.redhat.com/products/openshift-dev-spaces/overview) to accelerate Ansible content development (playbooks, roles, collections).

The LLM backend is provided by [LlamaStack](https://github.com/meta-llama/llama-stack) running on the same OpenShift cluster, proxying to `gemini/models/gemini-2.5-flash`. No per-user API keys are required.

## Architecture

```
┌───────────────────────────────────────────────────────────────┐
│  OpenShift Cluster                                            │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  Dev Spaces Workspace                                   │  │
│  │  ┌─────────────┐                                       │  │
│  │  │  Goose CLI  │──┐                                    │  │
│  │  │  (AI Agent) │  │  OpenAI-compatible API              │  │
│  │  └──────┬──────┘  │                                    │  │
│  │         │          ▼                                    │  │
│  │  ┌──────▼───┐  ┌──────────────────────┐               │  │
│  │  │ Ansible  │  │  LlamaStack Service  │───► Gemini API │  │
│  │  │ Tooling  │  │  (llamastack ns)     │               │  │
│  │  └──────────┘  └──────────────────────┘               │  │
│  │                                                         │  │
│  │  Project Files: playbooks/ roles/ recipes/ inventory/   │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Quick Start

### 1. Deploy Dev Spaces (Cluster Admin)

```bash
oc login https://api.cluster-4l6x6.4l6x6.sandbox1213.opentlc.com:6443 -u admin -p <CLUSTER_ADMIN_PASSWORD>

# Install operator and create instance
oc apply -f deploy/devspaces-subscription.yaml
# Wait for operator, then:
oc apply -f deploy/devspaces-checluster.yaml
```

### 2. Launch Dev Space

Open the Dev Spaces dashboard and create a workspace from this Git repo:

```
https://<devspaces-dashboard>/f?url=https://github.com/rrbanda/aap-ai
```

The devfile automatically installs Goose CLI, Ansible tools, and configures the LlamaStack connection.

### 3. Start Developing Ansible Content

Once the workspace is ready, Goose is pre-configured — no manual setup needed:

```bash
# Interactive session for playbook development
goose session

# Or run a recipe for specific Ansible tasks
goose run --recipe recipes/ansible-playbook.yaml
```

## What's Included

| Directory | Purpose |
|-----------|---------|
| `.devfile.yaml` | OpenShift Dev Spaces workspace configuration |
| `recipes/` | Goose recipes for Ansible content workflows |
| `playbooks/` | Example Ansible playbooks generated/improved by Goose |
| `roles/` | Ansible roles structure |
| `inventory/` | Inventory examples |
| `collections/` | Ansible collection scaffolding |
| `.goose/` | Goose session configuration and instructions |
| `deploy/` | OpenShift manifests for Dev Spaces operator |
| `docs/` | Full demo guide and walkthrough |

## Goose Recipes

| Recipe | Description |
|--------|-------------|
| `ansible-playbook.yaml` | Generate production-ready playbooks with FQCN, error handling |
| `ansible-role.yaml` | Scaffold complete roles with Molecule tests |
| `ansible-lint-fix.yaml` | Run ansible-lint and auto-fix violations |
| `ansible-collection.yaml` | Build Ansible collections with proper structure |
| `ansible-molecule-test.yaml` | Generate Molecule test scenarios |
| `ansible-devspaces-setup.yaml` | Verify environment readiness |

## Demo Scenarios

### Scenario 1: Generate a Playbook from Requirements

```
You: Create an Ansible playbook that deploys a 3-tier web application on RHEL 9 
     with nginx load balancer, application servers, and PostgreSQL database.
     Include proper error handling, handlers, and idempotent tasks.
```

### Scenario 2: Refactor Existing Playbooks into Roles

```
You: Refactor the monolithic playbook in playbooks/deploy-app.yml into a proper 
     role structure with separate tasks, handlers, defaults, and templates.
```

### Scenario 3: Generate Molecule Tests

```
You: Create Molecule test scenarios for the webserver role that test on 
     RHEL 9 and Ubuntu 22.04 containers.
```

### Scenario 4: Lint and Fix Playbooks

```
You: Run ansible-lint on all playbooks in this repository, fix any issues found, 
     and explain the changes you made.
```

## Configuration

Goose is auto-configured via environment variables in the devfile:

| Variable | Value | Purpose |
|----------|-------|---------|
| `GOOSE_PROVIDER` | `openai` | Use OpenAI-compatible API mode |
| `GOOSE_MODEL` | `gemini/models/gemini-2.5-flash` | Best model available via LlamaStack |
| `OPENAI_BASE_URL` | `https://llamastack-llamastack.apps.cluster-4l6x6.4l6x6.sandbox1213.opentlc.com/v1` | LlamaStack endpoint |
| `OPENAI_API_KEY` | `no-key-needed` | LlamaStack handles auth centrally |

## Prerequisites

- OpenShift 4.12+ cluster with Dev Spaces operator
- LlamaStack running in `llamastack` namespace (already deployed on this cluster)
- Basic familiarity with Ansible and OpenShift

## License

Apache-2.0
