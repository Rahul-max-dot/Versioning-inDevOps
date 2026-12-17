# DevOps Git Project

A version-controlled project that practises Git and GitHub workflows.

## Structure
- `scripts/health_check.sh`: prints hostname, uptime and root disk usage
- `docs/TASKS.md`: steps performed
- `screenshots/`: proof of work

## Usage
~~~bash
./scripts/health_check.sh
~~~

## Branching Strategy
- `main`: stable code
- `dev`: integration branch
- `feature/*`: one branch per change

Flow: `feature/*` → pull request → `dev` → pull request → `main` → tag
