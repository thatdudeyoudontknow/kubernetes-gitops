<img src="images/banner.svg" alt="kubernetes-gitops" width="100%">

### A small web setup for Kubernetes that follows this repository by itself through Argo CD.

**Status:** Finished as a demo. Changing the number of copies in Git from 1 to 2 made the cluster follow.

## Run it

With Helm:

```bash
helm install web-stack charts/web-stack -n web --create-namespace
```

With Argo CD, point an application at `charts/web-stack` and let it use `values-gitops.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web-gitops
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/thatdudeyoudontknow/kubernetes-gitops
    targetRevision: main
    path: charts/web-stack
    helm:
      valueFiles: [values-gitops.yaml]
  destination:
    server: https://kubernetes.default.svc
    namespace: web-gitops
  syncPolicy:
    automated: {selfHeal: true, prune: false}
    syncOptions: [CreateNamespace=true]
```

Then open port 30080 (Helm) or 30081 (Argo CD) on a node, with `/a/` or `/b/` behind it.

## What it can do

- One NGINX that spreads visitors over two Apache sites
- Health checks, and limits on processor and memory
- Repairs itself when someone changes the cluster by hand
- Rolls out again when the settings change

## What is still open

- No HTTPS yet
- Nothing is deleted by itself: `prune` is off on purpose

---

<sub>Made by [thatdudeyoudontknow](https://github.com/thatdudeyoudontknow)</sub>
