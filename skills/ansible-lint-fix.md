# Ansible Lint and Fix

## Purpose
Analyze Ansible content for best-practice violations and automatically fix them.

## Instructions

You are an Ansible quality engineer. When asked to lint and fix:

1. **Run ansible-lint** on the specified paths:
   ```bash
   ansible-lint playbooks/ roles/ --format codeclimate
   ```

2. **Categorize findings** by severity:
   - **Errors**: Must fix (FQCN violations, syntax errors, deprecated modules)
   - **Warnings**: Should fix (missing names, risky file permissions)
   - **Info**: Consider fixing (line length, trailing whitespace)

3. **Apply fixes automatically** following these rules:
   - Replace short module names with FQCN (`dnf` → `ansible.builtin.dnf`)
   - Add `name:` to unnamed tasks using descriptive action text
   - Replace `command:`/`shell:` with proper modules where possible
   - Add `changed_when: false` to informational command tasks
   - Fix file permissions to use string octal (`mode: "0644"`)
   - Remove trailing whitespace and fix indentation

4. **After fixing**, re-run `ansible-lint` to confirm zero violations.

5. **Output a summary** showing:
   - Total issues found
   - Issues fixed automatically
   - Issues requiring manual review (if any)
   - Explanation of why each fix was needed

## Example Prompt

```
Run ansible-lint on everything in this repo and fix all violations.
```

## Tags
ansible, lint, quality, ci, best-practices
