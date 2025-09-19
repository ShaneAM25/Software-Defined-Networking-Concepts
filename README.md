# Software Defined Networking Concepts Lab

**Description:** Documentation and artifacts for the *Software Defined Networking Concepts* lab.  
Covers automation using **Ansible** and version control using **Git** for CompTIA Network+ N10-009 exam preparation.

> Source: Provided lab PDF. Use this repository for **personal study** and do not redistribute proprietary content.

---

## Structure
```
.
├── docs/
│   └── Software Defined Networking Concepts Lab.pdf  # original lab PDF
├── exercises/
│   ├── 01-ansible/      # Install & deploy playbook
│   └── 02-git/          # Git init, commit, modify, log
├── logs/
│   └── EXERCISE-LOG-TEMPLATE.md
├── artifacts/           # extra captures, screenshots
└── scripts/             # helper scripts
```

## Quick Start
1. Create a **private** GitHub repo and push this scaffold.
2. Work through each exercise and save:
   - Commands in the `README.md` or `outputs/`.
   - Logs using the provided template.
   - Artifacts in `/artifacts`.

---

## Suggested commit flow
```bash
# after finishing Exercise 1
git add exercises/01-ansible logs artifacts
git commit -m "Exercise 1: Ansible install and playbook deployment"

# after finishing Exercise 2
git add exercises/02-git logs
git commit -m "Exercise 2: Git version control and modification tracking"
```
