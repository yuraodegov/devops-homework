# Lesson 8 Homework: ArgoCD

Environment: Docker Desktop Kubernetes v1.36.1 (kind mode, 2 nodes), WSL2 Ubuntu, ArgoCD v3.6.6.

## Task 1: Install ArgoCD and open the UI

ArgoCD was already installed during the lesson 8 class exercises (namespace `argocd`),
so I did not reset the cluster. I only updated it to the current stable release:

```bash
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl port-forward svc/argocd-server -n argocd 8081:443
```

UI: https://localhost:8081 (user `admin`). Port 8081 was used because 8080 is kept for Jenkins.

## Task 2: Jenkins from the official Helm repository

File: `task2-jenkins-app.yaml` (source `https://charts.jenkins.io`, chart `jenkins`, `targetRevision: "*"`).

```bash
kubectl apply -f task2-jenkins-app.yaml
kubectl get pods -n jenkins          # jenkins-0 2/2 Running
kubectl get svc -n jenkins           # jenkins ClusterIP 8080
```

`http://localhost:8080` does not open: the chart's default service type is ClusterIP,
so Jenkins is not exposed outside the cluster. That is what Task 3 fixes.

## Task 3: Jenkins chart in my own public repo, exposed as NodePort

Repo: https://github.com/yuraodegov/devops-hw8-jenkins
- `jenkins/` is a copy of `charts/jenkins` from jenkinsci/helm-charts (chart 5.15.15)
- `jenkins/values-nodeport.yaml` overrides only what I changed:

```yaml
controller:
  serviceType: NodePort
  nodePort: 30808
  admin:
    createSecret: false
    existingSecret: jenkins-admin
```

Application file: `task3-jenkins-nodeport-app.yaml` (`path: jenkins`, `valueFiles: [values.yaml, values-nodeport.yaml]`).

```bash
kubectl apply -f task3-jenkins-nodeport-app.yaml
kubectl get svc -n jenkins-nodeport  # jenkins-nodeport NodePort 8080:30808/TCP
```

Two problems I hit:

1. Docker Desktop runs Kubernetes in kind mode, so a NodePort is not reachable on
   localhost:30808. I opened Jenkins through a port-forward instead:
   `kubectl port-forward -n jenkins-nodeport svc/jenkins-nodeport 8080:8080`
2. The login failed with "Invalid username or password". The chart generates the admin
   password with `randAlphaNum` and keeps it via `lookup`. ArgoCD renders charts with
   `helm template`, where `lookup` always returns nothing, so every render produced a new
   password and the Secret kept changing. Fix: create the Secret by hand (not in git)
   and point the chart to it with `existingSecret`:

```bash
kubectl create secret generic jenkins-admin -n jenkins-nodeport \
  --from-literal=jenkins-admin-user=admin \
  --from-literal=jenkins-admin-password='<my password>'
```

After that the login worked ("Welcome to Jenkins!").

## Task 4: Hooks and sync waves

Jobs YAML: https://github.com/yuraodegov/devops-hw8-jenkins/blob/main/hooks/hooks-jobs.yaml
Application file: `task4-hooks-app.yaml` (manual sync, namespace `hw8-hooks`).

| Job   | Hook     | Wave |
|-------|----------|------|
| one   | PreSync  | 1    |
| two   | PreSync  | 2    |
| three | Sync     | 1    |
| four  | Sync     | 2    |
| five  | Sync     | 3    |
| six   | PostSync | -    |

All Jobs use `hook-delete-policy: BeforeHookCreation`, so they stay in the cluster after
the sync and the order can be checked.

The app contains only hooks, so ArgoCD shows it as Synced right after creation and runs
the hooks only when a sync operation starts. The SYNCHRONIZE button did nothing for me,
so I started the sync from the CLI:

```bash
kubectl apply -f task4-hooks-app.yaml
kubectl patch application hooks-demo -n argocd --type merge \
  -p '{"operation":{"sync":{"syncOptions":["CreateNamespace=true"]}}}'
kubectl get jobs -n hw8-hooks -w
```

Result, sorted by start time:

```
JOB     HOOK       WAVE     START                  END
one     PreSync    1        2026-12-17T18:40:59Z   2026-12-17T18:41:18Z
two     PreSync    2        2026-12-17T18:41:24Z   2026-12-17T18:41:37Z
three   Sync       1        2026-12-17T18:41:43Z   2026-12-17T18:41:57Z
four    Sync       2        2026-12-17T18:42:02Z   2026-12-17T18:42:16Z
five    Sync       3        2026-12-17T18:42:21Z   2026-12-17T18:42:35Z
six     PostSync   <none>   2026-12-17T18:42:40Z   2026-12-17T18:42:55Z
```

Each Job starts only after the previous one finished: PreSync waves 1-2, then Sync waves
1-3, then PostSync.
