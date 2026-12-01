# devops-course-config

Kubernetes configuration for the todo project of
[devops-course](https://github.com/alirezamor2021/devops-course). The application code and
Dockerfiles live in that repository; this one holds only what Argo CD deploys.

```
argocd/
├── the-project-staging.yaml      # Argo CD Application → namespace "staging"
└── the-project-production.yaml   # Argo CD Application → namespace "production"
the-project/
├── base/                         # everything shared (namespace "project", replaced by overlays)
├── components/                   # manifests per component
│   ├── shared/                   # Namespace, Postgres, Gateway, HTTPRoute, ConfigMaps, PVC
│   ├── todo-app/  todo-backend/  broadcaster/
│   └── wiki-todo-cronjob/  db-backup-cronjob/
└── overlays/
    ├── staging/                  # broadcaster only logs, no database backup
    └── production/
```

## Environments

| | Staging | Production |
|---|---|---|
| Namespace | `staging` | `production` |
| Deployed on | every commit to `main` of devops-course | every pushed git tag of devops-course |
| Broadcaster | only logs the messages | forwards them to the webhook |
| Database backup | none | daily `todo-db-backup` CronJob |

## How a release gets here

The `Release application` workflow in devops-course builds the images, pushes them to Artifact
Registry, then clones this repository with a deploy key and commits the new image tags to
`the-project/overlays/staging` (commit to `main`) or `the-project/overlays/production` (git tag).
Argo CD watches this repository and syncs the change. Nothing else should edit the `images:`
sections by hand.

## Setup

Secrets are applied by hand, outside Argo CD: `todo-postgres-secret` in both namespaces,
`broadcaster-secret` and `storage-sa-key` in `production` only (see devops-course's
`the_project/ENVIRONMENTS.md`).

```bash
kubectl apply -f argocd/the-project-staging.yaml
```

```bash
kubectl apply -f argocd/the-project-production.yaml
```
