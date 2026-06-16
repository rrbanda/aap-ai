# Goose Instructions for Ansible Content Development

## Context

This workspace is for developing Ansible automation content targeting Red Hat platforms.
The environment runs on OpenShift Dev Spaces with Ansible tools pre-installed.

## Conventions

- All playbooks go in `playbooks/`
- All roles go in `roles/`
- All collections go in `collections/`
- Inventory examples go in `inventory/`
- Always use FQCN (Fully Qualified Collection Names)
- Target RHEL 8/9 by default unless otherwise specified
- Follow ansible-lint rules strictly
- Use `ansible.builtin.*` for all built-in modules

## Quality Standards

- Every playbook must pass `ansible-lint` without errors
- Every role must include a `molecule/` test directory
- All variables must be documented in `defaults/main.yml` or `vars/main.yml`
- Tasks must have descriptive `name:` fields
- Use `block/rescue/always` for error handling
- Include `tags:` on all tasks for selective execution

## File Naming

- Playbooks: `<action>-<target>.yml` (e.g., `deploy-webserver.yml`)
- Roles: lowercase with hyphens (e.g., `nginx-proxy`)
- Variables: snake_case
- Templates: `<name>.j2`
