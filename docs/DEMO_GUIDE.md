# Demo Guide: Goose AI Agent + OpenShift Dev Spaces for Ansible

This guide walks through the demo of using Goose (open-source AI agent) inside
OpenShift Dev Spaces to develop Ansible automation content.

## Demo Narrative

> "Imagine a developer who needs to create Ansible content but wants AI assistance
> directly in their cloud development environment — no local setup, consistent
> tooling, and an AI agent that understands Ansible best practices."

## Cluster Details

| Resource | URL |
|----------|-----|
| OpenShift Console | https://console-openshift-console.apps.cluster-4l6x6.4l6x6.sandbox1213.opentlc.com |
| OpenShift API | https://api.cluster-4l6x6.4l6x6.sandbox1213.opentlc.com:6443 |
| LlamaStack API | https://llamastack-llamastack.apps.cluster-4l6x6.4l6x6.sandbox1213.opentlc.com/v1 |
| LLM Model | `gemini/models/gemini-2.5-flash` (via LlamaStack proxy) |

## Pre-Demo Setup

### 1. Install OpenShift Dev Spaces (One-Time)

```bash
# Login as cluster admin
oc login https://api.cluster-4l6x6.4l6x6.sandbox1213.opentlc.com:6443 -u admin -p <CLUSTER_ADMIN_PASSWORD>

# Install the Dev Spaces operator
oc apply -f deploy/devspaces-subscription.yaml

# Wait for operator to be ready (2-3 minutes)
oc get csv -n openshift-devspaces -w
# Wait until PHASE shows "Succeeded"

# Create the Dev Spaces instance
oc apply -f deploy/devspaces-checluster.yaml

# Wait for Dev Spaces to become ready (3-5 minutes)
oc get checluster devspaces -n openshift-devspaces -w
# Wait until status shows "Available"

# Get the Dev Spaces dashboard URL
oc get route -n openshift-devspaces che -o jsonpath='{.spec.host}'
```

### 2. Verify LlamaStack is Running

```bash
# Test the LlamaStack API from your local machine
curl -s https://llamastack-llamastack.apps.cluster-4l6x6.4l6x6.sandbox1213.opentlc.com/v1/models \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'Models available: {len(d[\"data\"])}')"

# Quick smoke test — should return "Hello" or similar
curl -s -X POST https://llamastack-llamastack.apps.cluster-4l6x6.4l6x6.sandbox1213.opentlc.com/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"gemini/models/gemini-2.5-flash","messages":[{"role":"user","content":"Say hello"}],"max_tokens":50}'
```

### 3. Launch the Workspace

Navigate to the Dev Spaces dashboard and create a workspace from this Git repo:

```
https://<devspaces-dashboard>/f?url=https://github.com/rrbanda/aap-ai
```

The devfile will automatically:
- Pull the Universal Developer Image (UDI)
- Install Goose CLI
- Install Ansible, ansible-lint, molecule, yamllint
- Configure Goose to use the LlamaStack endpoint (no API key needed)

## Demo Flow

### Act 1: Environment Overview (2 min)

Show the Dev Spaces workspace:
- Terminal is ready with all tools
- Repository structure is pre-configured
- Goose is auto-configured to use LlamaStack (no manual `goose configure` needed)

```bash
# Show tools are ready
goose --version
ansible --version
ansible-lint --version

# Show Goose is configured via environment variables
echo "Provider: $GOOSE_PROVIDER"
echo "Model: $GOOSE_MODEL"
echo "LlamaStack: $OPENAI_BASE_URL"

# Show recipes available
ls recipes/

# Quick connectivity test
curl -s "$OPENAI_BASE_URL/models" | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'Connected to LlamaStack — {len(d[\"data\"])} models available')"
```

### Act 2: Interactive Playbook Development (5 min)

Start a Goose session and create a playbook interactively:

```bash
goose session
```

Example prompts to use in the session:

```
Create an Ansible playbook that:
1. Deploys a PostgreSQL 15 database on RHEL 9
2. Creates a database and application user
3. Configures pg_hba.conf for application access
4. Sets up automated backups with a cron job
5. Opens firewall port 5432 for the app subnet only

Put it in playbooks/deploy-postgresql.yml
```

**Key points to highlight:**
- Goose uses FQCN as instructed (via `.goose/instructions.md`)
- Error handling with block/rescue
- Idempotent tasks
- Proper variable usage
- Model is served from the same OpenShift cluster via LlamaStack

### Act 3: Using Recipes for Repeatable Workflows (3 min)

Show how recipes provide consistent, team-shareable workflows:

```bash
# Generate a role using the recipe
goose run --recipe recipes/ansible-role.yaml

# When prompted, describe:
# "Create a role for managing chrony NTP configuration on RHEL 9"
```

**Key points to highlight:**
- Recipes encode team standards
- Consistent output regardless of who runs them
- Shareable via Git
- Same LlamaStack backend serves all developers on the cluster

### Act 4: Quality Checks with AI (3 min)

Demonstrate the lint-and-fix workflow:

```bash
# First, show current lint status
ansible-lint playbooks/

# Then let Goose fix issues
goose run --recipe recipes/ansible-lint-fix.yaml
```

**Key points to highlight:**
- AI understands *why* lint rules exist
- Fixes are contextual, not just pattern matching
- Explains changes for learning

### Act 5: Headless/CI Integration (2 min)

Show how this same workflow runs in CI/CD:

```bash
# Headless mode - no interaction needed
goose run -t "Run ansible-lint on playbooks/ and fix all violations. \
  Output a summary of changes made."
```

**Key points to highlight:**
- Same agent, same quality, no human needed
- Can integrate into OpenShift Pipelines / Tekton
- Recipes work in both interactive and headless mode
- LlamaStack provides the LLM without per-user API keys

## Demo Script Cheat Sheet

| Step | Command | Duration |
|------|---------|----------|
| Setup verification | `goose --version && ansible --version` | 30s |
| Show config | `echo $GOOSE_MODEL` | 10s |
| Connectivity test | `curl -s $OPENAI_BASE_URL/models \| ...` | 10s |
| Start session | `goose session` | 5s |
| Generate playbook | (interactive prompt) | 3-4 min |
| Run recipe | `goose run --recipe recipes/ansible-role.yaml` | 2-3 min |
| Lint fix | `goose run --recipe recipes/ansible-lint-fix.yaml` | 1-2 min |
| Headless demo | `goose run -t "..."` | 1 min |

**Total demo time: ~15 minutes**

## Talking Points

1. **Why Dev Spaces + LlamaStack?**
   - Consistent environment for the whole team
   - No "works on my machine" problems
   - No per-user API keys — LlamaStack handles LLM access centrally
   - Ephemeral — spin up, use, tear down
   - Everything runs on the same OpenShift cluster

2. **Why Goose?**
   - Open source (Apache 2.0) — no vendor lock-in
   - Works with any OpenAI-compatible API (including LlamaStack)
   - Extensible via MCP protocol
   - Recipes make team standards enforceable
   - Runs headless for CI/CD integration

3. **Why Ansible + AI?**
   - Ansible has strict best practices that are hard to memorize
   - AI ensures FQCN, proper error handling, idempotency
   - Dramatically reduces time from requirements to working automation
   - Quality built in from the start

4. **Architecture Benefits**
   - LlamaStack proxies to Gemini — swap to any other model without changing workspaces
   - Dev Spaces provides governed, secure development environments
   - Git-based workflows — devfile and recipes all in version control

## Troubleshooting During Demo

| Issue | Fix |
|-------|-----|
| Goose not found | `export PATH=$HOME/.local/bin:$PATH` |
| "Connection refused" to LlamaStack | Check route: `oc get route -n llamastack` |
| Empty/null model response | Switch model to `gemini/models/gemini-2.5-flash` (2.5-pro has thinking-token issues) |
| ansible-lint not found | `pip install --user ansible-lint` |
| Slow responses | `gemini-2.5-flash` is fast; if slow, check LlamaStack pod health |
| Recipe not found | Ensure CWD is project root: `cd ${PROJECT_SOURCE}` |
| Dev Spaces workspace won't start | Check `oc get events -n <user>-devspaces` |
