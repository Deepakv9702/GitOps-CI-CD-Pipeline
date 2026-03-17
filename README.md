# GitOps CI/CD Pipeline — GitLab + ArgoCD + EKS

> **Real-world project** — mirrors the Internal Developer Platform (IDP) built at Mercedes-Benz Financial Services, enabling self-service deployments for 30+ microservices. Reduced DevOps bottlenecks by 70%.

## Outcomes
- Build-to-deploy time: 3 hours → 20 minutes (89% faster)
- Zero-downtime blue-green deployments for 2M+ user customer portal
- Rollback under 90 seconds
- 80% fewer failed deployments

## Architecture
```
Developer → GitLab Push
     ↓
GitLab CI/CD Pipeline
     ├── Stage 1: Build & Test
     ├── Stage 2: Security Scan (Trivy + SonarQube)
     ├── Stage 3: Docker Build → ECR Push
     └── Stage 4: Helm Chart Update → GitOps Repo
           ↓
       ArgoCD (watches GitOps repo)
           ↓
       EKS Cluster
       ├── Blue deployment (current)
       └── Green deployment (new)
```

## Tech Stack
| Tool | Purpose |
|------|---------|
| GitLab CI/CD | Pipeline orchestration |
| ArgoCD | GitOps continuous delivery |
| Helm | Kubernetes package manager |
| AWS EKS | Target cluster |
| AWS ECR | Container registry |
| Trivy | Container image scanning |
| SonarQube | Code quality gate |

## Blue-Green Strategy
1. Deploy new version to `green` slot
2. Run smoke tests against green
3. Switch ALB target group to green
4. Keep blue for 10 min (instant rollback window)
5. Terminate blue after stability confirmed

## Quick Start
```bash
# Update image tag in values file
helm upgrade --install myapp ./helm/app \
  --set image.tag=v1.2.3 \
  --namespace production

# ArgoCD sync (auto-triggered on git push)
argocd app sync myapp
```

## Author
**Deepak Vaida** | [LinkedIn](https://www.linkedin.com/in/deepak-vaida-0a66a12a5/)
