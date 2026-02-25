# CI/CD Demo: Claude Code Skills + AAP MCP + EDA

## Context

Build an end-to-end CI/CD demo where a developer uses Claude Code to write and deploy application code, with AAP as the "guardian" enforcing content signing, policy, compliance, and consistent deployments at every stage. The demo reinforces AAP as the control factor -- all code flows through AAP via MCP, and unsigned or non-compliant submissions are visibly killed.

Three phases: dev deploy (Claude skill + AAP MCP), promotion (git PR/merge), production pipeline (EDA + AAP workflow).

The demo app is a trivial placeholder (any app with a port and health endpoint). The demo is about the **pipeline and guardrails**, not the app. Deploy playbooks are platform-agnostic stubs -- swap in `kubernetes.core`/`redhat.openshift` for OCP audiences or VM provisioning for traditional infra, without changing the workflow structure, skills, or EDA integration.

---

## Phase 1: Dev Inner Loop -- `/deploy-dev` Skill

### What the skill does

```
Developer writes code with Claude
  -> /deploy-dev
     1. Extract app metadata (ports, name, health endpoint) from source
     2. Write deploy/app-metadata.yaml
     3. Sign content with ansible-sign
     4. Commit to dev branch, push
     5. Call AAP MCP: launch "CICD | Deploy to Dev" job template
     6. Poll job status via MCP every 10s until complete
     7. Get job stdout + host summaries via MCP
     8. Return: site URL, ports, job ID, status
```

### Skill file: `.claude/skills/deploy-dev/SKILL.md`

```yaml
---
name: deploy-dev
description: Deploy application to dev environment via AAP
allowed-tools: Bash(git *), Bash(ansible-sign *), Bash(cat *), Bash(sleep *)
argument-hint: [app-name]
---
```

Body instructs Claude to:
- Scan for `Dockerfile` EXPOSE lines, `server.py` port bindings, existing `deploy/app-metadata.yaml`
- Write/update `deploy/app-metadata.yaml` with extracted metadata
- Run `ansible-sign project gpg-sign .`
- Git: checkout/create `dev` branch, stage all, commit, push
- MCP: `job_templates_list(search="Deploy Dev")` to find template
- MCP: `job_templates_launch_create(id="<id>", requestBody={extra_vars: {app_name, ports, image_name, git_repo, git_branch, commit_sha}})`
- MCP: poll `jobs_retrieve(id="<job_id>")` until status is terminal
- MCP: `jobs_stdout_retrieve` + `jobs_job_host_summaries_list` for results
- Present summary table

### Metadata carrier: `deploy/app-metadata.yaml`

```yaml
app_name: demo-app
ports: [8080]
health_endpoint: /health
image_name: demo-app
```

This file flows through the entire pipeline -- committed to git, signed, read by the production workflow.

---

## Phase 2: Promotion -- `/promote` Skill

### Skill file: `.claude/skills/promote/SKILL.md`

```yaml
---
name: promote
description: Open PR to promote dev branch to main, triggering production pipeline
allowed-tools: Bash(git *), Bash(gh *)
---
```

Body instructs Claude to:
- Verify current branch is `dev` and pushed
- `gh pr create --base main --head dev` with app metadata in the PR body
- Return PR URL

Merge is manual (reviewer approval). Merge triggers Phase 3.

---

## Phase 3: Production Pipeline -- EDA + AAP Workflow

### EDA Rulebook: `rulebooks/git-merge-trigger.yml`

```yaml
- name: Git Merge to Main
  hosts: all
  sources:
    - ansible.eda.webhook:
        host: 0.0.0.0
        port: 5000
  rules:
    - name: Main branch push triggers production pipeline
      condition: event.payload.ref == "refs/heads/main"
      action:
        run_workflow_template:
          name: "CICD | Production Deploy Pipeline"
          extra_vars:
            git_repo: "{{ event.payload.repository.clone_url }}"
            commit_sha: "{{ event.payload.after }}"
            requestor: "{{ event.payload.pusher.login }}"
```

### AAP Workflow: `CICD | Production Deploy Pipeline`

```
[Open ITSM Ticket]
       |
   success
       |
[Verify Content Signatures] --failure--> [Close ITSM: FAILED - unsigned content]
       |
   success
       |
[Check Policy] --failure--> [Close ITSM: FAILED - policy violation]
       |
   success
       |
[Deploy Infrastructure]
       |
   success
       |
[Run Compliance Scan] --failure--> [Close ITSM: FAILED - compliance violation]
       |
   success
       |
[Configure Firewall]  (uses ports from deploy/app-metadata.yaml)
       |
   success
       |
[Deploy to Prod]
       |
   success
       |
[Close ITSM: SUCCESS - all details]
```

### Job Templates Needed (9 total)

| Name | Playbook | Purpose |
|------|----------|---------|
| `CICD \| Deploy to Dev` | `deploy-dev.yml` | Dev environment deploy |
| `CICD \| Open ITSM Ticket` | `open-itsm-ticket.yml` | Create ServiceNow change request |
| `CICD \| Verify Content Signatures` | `verify-signatures.yml` | ansible-sign verification |
| `CICD \| Check Policy` | `check-policy.yml` | Verify approved change |
| `CICD \| Deploy Infrastructure` | `deploy-infrastructure.yml` | Provision prod infra (stub: swap for OCP namespace/VM provisioning) |
| `CICD \| Run Compliance Scan` | `run-compliance-scan.yml` | STIG/CIS scan (or Compliance Operator on OCP) |
| `CICD \| Configure Firewall` | `configure-firewall.yml` | Open ports from metadata (or NetworkPolicy on OCP) |
| `CICD \| Deploy to Prod` | `deploy-prod.yml` | Production deploy |
| `CICD \| Close ITSM Ticket` | `close-itsm-ticket.yml` | Close SNOW ticket with results |

---

## Content Signing

- **Signing**: `/deploy-dev` skill runs `ansible-sign project gpg-sign .` before committing
- **Verification**: AAP Project has a GPG Public Key credential attached; AAP verifies on project sync. Additionally, the `Verify Content Signatures` workflow node runs `ansible-sign project gpg-verify .`
- **Negative demo**: Push modified code without re-signing -> workflow node fails -> pipeline killed -> ITSM closed with "unsigned content detected"

## Vault Integration

AAP credentials use **HashiCorp Vault Secret Lookup** as source credential:
- DB passwords, API keys -> `secret/data/apps/<app_name>/`
- ServiceNow creds -> `secret/data/itsm/servicenow`
- Registry creds -> `secret/data/cicd/registry`

Playbooks reference vars like `{{ db_password }}`; AAP injects them from Vault at runtime.

## Negative Demo Scenarios

1. **Unsigned content**: Modify file, skip `ansible-sign`, push to main -> Verify Signatures node fails -> pipeline killed
2. **Compliance failure**: Deploy container running as root -> Compliance Scan node fails -> pipeline killed
3. **Policy violation**: Push without approved change request -> Check Policy node fails -> pipeline killed

All failures close the ITSM ticket with the specific failure reason.

---

## Repository Structure

### New repo: demo application

The app is a trivial placeholder -- any containerized app with a port and health endpoint. The framework/language doesn't matter; the pipeline does.

```
demo-app/
  app/server.py              # Minimal app (Flask, FastAPI, Go, Node -- anything)
  app/Dockerfile
  deploy/app-metadata.yaml   # Port/app metadata (created by /deploy-dev skill)
  MANIFEST.in                # ansible-sign inclusion rules
  .ansible-sign/             # Generated signatures
```

### New repo: AAP playbooks

Deploy playbooks are stubs that print what they would do. For a real demo, swap the deploy tasks for the target platform (OCP: `kubernetes.core.k8s`, VMs: `amazon.aws.ec2_instance`, containers: `containers.podman`). The workflow, skills, EDA, signing, ITSM, and compliance layers stay identical regardless.

```
aap-cicd-playbooks/
  playbooks/
    deploy-dev.yml
    deploy-prod.yml
    open-itsm-ticket.yml
    close-itsm-ticket.yml
    verify-signatures.yml
    check-policy.yml
    deploy-infrastructure.yml
    run-compliance-scan.yml
    configure-firewall.yml
  rulebooks/
    git-merge-trigger.yml
  MANIFEST.in
  .ansible-sign/
```

### Skills added to this repo (llamastack-aap / agentic-aiops-aap)

```
.claude/skills/
  deploy-dev/SKILL.md
  promote/SKILL.md
  check-deployment/SKILL.md    # Optional: query job status via MCP
```

---

## Implementation Order

1. Create the demo app repo with a simple Flask app + Dockerfile
2. Create the AAP playbooks repo with all 9 playbooks (can be stubbed initially)
3. Create the 3 Claude Code skills in `.claude/skills/`
4. Write a setup script to create all AAP job templates + workflow template (using MCP tools or the AAP API)
5. Configure AAP: project (with GPG credential), inventory, Vault credentials, SNOW credentials
6. Configure EDA: rulebook activation + git webhook
7. Test Phase 1: `/deploy-dev` end-to-end
8. Test Phase 3: merge to main, verify full workflow
9. Test negative paths: unsigned content, compliance failure

## Verification

- **Phase 1**: Run `/deploy-dev my-app` in Claude Code -> verify dev deployment succeeds, site URL returned
- **Phase 2**: Run `/promote` -> verify PR created with metadata in body
- **Phase 3**: Merge PR -> verify EDA fires -> verify all 8 workflow nodes pass -> verify ITSM ticket opened and closed
- **Negative**: Push unsigned file to main -> verify workflow fails at signature verification node -> verify ITSM closed with failure
