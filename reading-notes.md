# 📝 Reading Notes — Lab 17.1 CI/CD

## 📰 Article: GitHub Actions vs. GitLab CI vs. Jenkins (DEV Community)
- **GitHub Actions:** native to GitHub, `.github/workflows` files, big marketplace of actions. Quick setup, built-in secrets/OIDC/approvals. Free 2,000 Linux min/month. Cons: YAML and action dependencies get messy, and macOS/Windows runners cost more. **Best for:** code on GitHub, solo devs and small teams.
- **GitLab CI:** an all-in-one DevOps platform with built-in security scans (SAST/DAST), audit logs and Kubernetes support. Free 400 min/month (or self-host and pay for servers). Con: overwhelming for small projects. **Best for:** enterprises, security/compliance, heavy Kubernetes use.
- **Jenkins:** old-school, self-hosted, 3,000+ plugins, scripted with Groovy. Maximum flexibility, but "high-maintenance": you manage plugins, agents and security yourself. No license fee, but servers and DevOps time cost money. **Best for:** full control, legacy/on-prem systems, teams with DevOps staff.
- **Quick rule:** code on GitHub → Actions. Code on GitLab → GitLab CI. Elsewhere or need full control → Jenkins.