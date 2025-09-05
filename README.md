# AIC Nexus - AI-Native PaaS Monorepo

This monorepo contains all components of the AI-native PaaS:

- apps/            → Web dashboard, API gateway, notebooks, playground
- infra/           → Terraform + Helm charts + Kustomize overlays
- packages/        → SDKs, CLI, shared utilities
- models/          → Example ML models and registry
- docs/            → Architecture, API specs, runbooks

## Getting Started

1. `git clone <repo-url>`
2. `cd aic-nexus`
3. Follow `infra/terraform/README.md` to spin up cluster
4. Deploy Helm charts using `infra/helm/`
