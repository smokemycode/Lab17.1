# 📝 Reading Notes — Lab 17.1 CI/CD

## 📰 Article: GitHub Actions vs. GitLab CI vs. Jenkins (DEV Community)
- **GitHub Actions:** native to GitHub, `.github/workflows` files, big marketplace of actions. Quick setup, built-in secrets/OIDC/approvals. Free 2,000 Linux min/month. Cons: YAML and action dependencies get messy, and macOS/Windows runners cost more. **Best for:** code on GitHub, solo devs and small teams.
- **GitLab CI:** an all-in-one DevOps platform with built-in security scans (SAST/DAST), audit logs and Kubernetes support. Free 400 min/month (or self-host and pay for servers). Con: overwhelming for small projects. **Best for:** enterprises, security/compliance, heavy Kubernetes use.
- **Jenkins:** old-school, self-hosted, 3,000+ plugins, scripted with Groovy. Maximum flexibility, but "high-maintenance": you manage plugins, agents and security yourself. No license fee, but servers and DevOps time cost money. **Best for:** full control, legacy/on-prem systems, teams with DevOps staff.
- **Quick rule:** code on GitHub → Actions. Code on GitLab → GitLab CI. Elsewhere or need full control → Jenkins.

## 🎥 Video 1: DevOps CI/CD Explained in 100 Seconds (Fireship)
- **DevOps**: a set of practices to build test and release code in small frequent steps
- **Problem before CI/CD:** devs merge big batches of code rarely, then build, test and release by hand. It's slow, and things break when a step gets skipped.
- **CI (Continuous Integration):** push small changes often. Every push automatically **builds + tests** the code on a server, so bugs show up right away.
- **CD (Continuous Delivery/Deployment):** after tests pass, the code is automatically packaged and **released**. Delivery = ready to ship with one click. Deployment = ships by itself.
- **Pipeline flow:** code → commit/push → build → test → release → deploy → monitor
- **Takeaway:** automation means faster releases + better code quality.
- 👉 one thing that stood out to me: I can use github actions to automate finding a small problem early before it becomes a big problem.

## 🎥 Video 2: CI/CD Tutorial using GitHub Actions
- **GitHub Actions** = GitHub's built-in robot that runs tasks when something happens in your repo.
- **Workflow** = the recipe file, written in **YAML**, saved in `.github/workflows/`.
- **Trigger (`on:`)** = what starts it, like `push` to `main` or a pull request.
- **Job** = a group of steps that runs on a **runner** (a fresh virtual computer, like `ubuntu-latest`).
- **Steps** = the actual commands: check out the code → set up Node → `npm install` → `npm test` → deploy.
- **Result:** ✅ green check on the commit if everything passed, ❌ red X if something failed, so you know before it reaches users.
- **Secrets** = passwords and API keys stored safely in repo settings, never in the code.
