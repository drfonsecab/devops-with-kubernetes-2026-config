# DevOps with Kubernetes 2026 — GitOps Configuration Repository

Repositorio declarativo de configuración de Kubernetes (**GitOps**) para el proyecto del curso **DevOps with Kubernetes 2026 (MOOC.fi)** — Ejercicio **4.10 (*The project, the grande finale*)**.

## Separación Código vs. Configuración
Siguiendo las mejores prácticas de GitOps con ArgoCD, el proyecto está dividido en dos repositorios independientes:
- **Repositorio de código fuente y CI:** [drfonsecab/devops-with-kubernetes-2026](https://github.com/drfonsecab/devops-with-kubernetes-2026)
  - Contiene el código fuente de `todo_app`, `todo_backend` y `broadcaster`, junto con los workflows de GitHub Actions (`.github/workflows/project-staging.yaml` y `.github/workflows/project-production.yaml`).
  - Tras construir y subir las imágenes a Docker Hub, los workflows hacen checkout de este repositorio de configuración mediante una **SSH Deploy Key** (`CONFIG_REPO_DEPLOY_KEY`) y actualizan automáticamente los tags de imagen con `kustomize edit set image`.
- **Repositorio de configuración (este repo):** [drfonsecab/devops-with-kubernetes-2026-config](https://github.com/drfonsecab/devops-with-kubernetes-2026-config)
  - Es observado continuamente por **ArgoCD** (`project-staging` y `project-production`) como única fuente de verdad (*Single Source of Truth*) del estado deseado del clúster.

## Estructura del Repositorio
```text
.
├── base/                           # Manifiestos Kustomize base sin namespace fijo
│   ├── kustomization.yaml
│   ├── todo-app-*.yaml
│   ├── todo-backend-*.yaml
│   ├── todo-postgres-statefulset.yaml
│   ├── wiki-todo-cronjob.yaml
│   └── broadcaster-*.yaml
├── overlays/
│   ├── staging/                    # Namespace staging (host: staging.local, log-only broadcaster, sin backup)
│   │   └── kustomization.yaml
│   └── production/                 # Namespace production (host: production.local, broadcaster activo, backup diario)
│       ├── kustomization.yaml
│       └── db-backup-cronjob.yaml
└── argocd/                         # Aplicaciones declarativas de ArgoCD apuntando a este repo
    ├── project-staging-app.yaml
    └── project-production-app.yaml
```

> **Seguridad:** Los `Secret`s (`todo-db-secret`) nunca se almacenan en este repositorio; se gestionan manualmente fuera de ArgoCD en los namespaces `staging` y `production`.

## Validación y Registro en ArgoCD
```bash
# Validar ambos overlays con Kustomize
kubectl kustomize overlays/staging
kubectl kustomize overlays/production

# Aplicar aplicaciones de ArgoCD
kubectl apply -f argocd/project-staging-app.yaml
kubectl apply -f argocd/project-production-app.yaml
kubectl get applications -n argocd
```
