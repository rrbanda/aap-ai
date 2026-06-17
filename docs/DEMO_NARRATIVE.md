# Demo Narrative: AI-Assisted Ansible Content Development with Goose

## Audience
Ansible developers, platform engineers, automation architects familiar with Ansible Automation Platform (AAP) who want to understand how AI agents can accelerate content development.

---

## TELL: The Problem (3 min)

### Opening Statement

> "Every Ansible developer knows the challenge: you understand *what* you want to automate, but translating that into a production-ready playbook takes time. You need to remember FQCN module names, structure error handling with block/rescue, write idempotent tasks, configure handlers, pass ansible-lint — and that's before you even get to Molecule tests or packaging into collections.
>
> What if you had an AI agent that already knows all of those best practices — and runs right inside your development environment?"

### Introduce the Components

| Component | Role |
|-----------|------|
| **Goose** | Open-source AI agent (Apache 2.0) that executes tasks via tool calls — reads files, writes files, runs commands |
| **Agent Skills** | Markdown files that teach the agent Ansible best practices (FQCN, error handling, role structure) |
| **Goose Recipes** | YAML workflows that encode repeatable, team-standard automation tasks |
| **OpenShift Dev Spaces** | Cloud development environment — consistent tooling, no local setup |
| **OpenShift AI + MaaS** | Serves the LLM (gemma4) on-cluster — no external API keys needed per developer |

### Architecture (Show the diagram)

![Architecture](../assets/aap-ai-architecture.png)

> "Here's how it all connects:
> - Developers work in **Dev Spaces** — a browser-based VS Code with Goose and Ansible tools pre-installed
> - Goose talks to **gemma4** running on **OpenShift AI** via Model-as-a-Service
> - **Skills** tell the agent *how* to write Ansible (the rules)
> - **Recipes** tell the agent *what* to do (the workflow)
> - The agent doesn't just generate text — it **writes files, runs lint, fixes violations** — it's an executor, not a chatbot"

---

## SHOW: Live Demo (10 min)

### Demo 1: Interactive Playbook Generation (4 min)

**Setup**: Terminal is open in Dev Spaces, Goose is ready.

```bash
goose session
```

**Prompt**:
```
Create an Ansible playbook to deploy and configure PostgreSQL 15 on RHEL 9.
Include:
- Package installation
- Database initialization
- Create an application user and database
- Configure pg_hba.conf for app server access
- Firewall rules for port 5432
- A handler to restart postgresql when config changes

Put it in playbooks/deploy-postgresql.yml
```

**What to highlight as it runs**:
- "Notice it's using `ansible.builtin.dnf`, not just `dnf` — that's FQCN, which the skill enforces"
- "It wrapped the tasks in `block/rescue/always` — proper error handling without us asking"
- "The handler is triggered by `notify` — idempotent, only restarts when config actually changes"
- "It wrote the file directly — this isn't copy-paste from a chat window, the agent executed a tool call"

**Verify**:
```bash
cat playbooks/deploy-postgresql.yml
ansible-lint playbooks/deploy-postgresql.yml
```

---

### Demo 2: Skills in Action (2 min)

**Tell**: "The agent knows Ansible best practices because of *skills* — simple markdown files that give it instructions."

**Show the skill**:
```bash
cat skills/ansible-playbook.md
```

> "This skill says: always use FQCN, always include tags, always add error handling. Every time the agent generates a playbook, it follows these rules. Your team can customize these — add your company naming conventions, your preferred module choices, your security requirements."

**Show loading a different skill**:
```
/load skills/ansible-hardening.md
```

> "Now the agent is loaded with CIS benchmark knowledge. Ask it to harden a server and it'll follow Level 1 controls with proper tags for each CIS ID."

---

### Demo 3: Recipes for Team Standards (2 min)

**Tell**: "Skills teach the agent *how*. Recipes tell it *what* — and they're shareable, repeatable, version-controlled."

**Show a recipe**:
```bash
cat recipes/ansible-role.yaml
```

> "This recipe says: when someone asks for a role, scaffold the full Galaxy structure, include Molecule tests, document all variables. Anyone on the team runs this recipe, they get the same quality output."

**Run the recipe**:
```bash
goose run --recipe recipes/ansible-role.yaml
```

When prompted:
```
Create a role for managing firewalld rules on RHEL 9
```

**Highlight**:
- "It created the full directory structure — defaults, handlers, tasks, templates, molecule"
- "The README is pre-written with usage examples"
- "Molecule is configured for podman with ubi9 — ready to test"

---

### Demo 4: Lint-Fix Loop (2 min)

**Tell**: "The agent doesn't just generate — it validates. Watch it run ansible-lint and fix its own mistakes."

```bash
goose run --recipe recipes/ansible-lint-fix.yaml
```

> "It ran ansible-lint, found 3 warnings, fixed them all, and re-ran lint to confirm zero violations. The AI understands *why* each rule exists — it's not just regex replacement."

---

## TELL: The Bigger Picture (3 min)

### Why This Matters for Ansible Teams

> "Let me tie this back to how this changes your daily workflow:"

**1. Onboarding**
> "A new team member opens Dev Spaces, gets the same environment as everyone else, and has an AI agent that already knows your team's conventions. Day-one productivity."

**2. Consistency**
> "Skills and recipes are in Git. They're reviewed, versioned, and enforced. The agent follows them every time — no drift between what one developer writes vs. another."

**3. Speed**
> "What used to take 30 minutes — scaffolding a role, writing Molecule tests, passing lint — now takes 2 minutes. The developer focuses on *requirements*, not boilerplate."

**4. CI/CD Integration**
> "The same agent runs headless in pipelines:
> ```bash
> goose run -t 'Run ansible-lint and fix all violations'
> ```
> Same quality, no human needed."

**5. No Vendor Lock-in**
> "Goose is Apache 2.0 open source. The model runs on your OpenShift AI cluster — your data stays internal. Swap gemma4 for any model by changing one environment variable."

### The Flow Summary

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Skills    │     │   Recipe    │     │   Goose     │
│  (the how)  │────▶│  (the what) │────▶│  (execute)  │
│  .md files  │     │  .yaml file │     │  tool calls │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                         ┌─────────────────────┼─────────────────────┐
                         ▼                     ▼                     ▼
                  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
                  │ Write Files │     │  Run Lint   │     │ Run Tests   │
                  │ (playbooks, │     │ (fix issues │     │ (molecule)  │
                  │  roles)     │     │  in-place)  │     │             │
                  └─────────────┘     └─────────────┘     └─────────────┘
```

---

## Closing

> "To summarize:
> - **Goose** is the open-source AI agent that *executes* — not just suggests
> - **Skills** encode your Ansible expertise as reusable instructions
> - **Recipes** encode your team workflows as shareable YAML
> - **Dev Spaces** gives everyone the same environment instantly
> - **OpenShift AI** serves the model on your infrastructure
>
> The result: consistent, high-quality Ansible content at the speed of conversation."

---

## Quick Reference: Commands for the Demo

| Step | Command |
|------|---------|
| Start session | `goose session` |
| Load a skill | `/load skills/ansible-hardening.md` |
| Run a recipe | `goose run --recipe recipes/ansible-role.yaml` |
| Headless (CI) | `goose run -t "your task"` |
| Check lint | `ansible-lint playbooks/` |
| Exit session | `/exit` or Ctrl+C |

## Environment Variables

```bash
export OPENAI_HOST=https://maas.apps.ocp.cloud.rhai-tmm.dev/prelude-maas/gemma4
export OPENAI_BASE_PATH=v1/chat/completions
export OPENAI_API_KEY=<your-maas-key>
export GOOSE_PROVIDER=openai
export GOOSE_MODEL=gemma4
```
