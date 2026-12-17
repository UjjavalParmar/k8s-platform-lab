# Argo CD on the K3s server

`kubectl` runs on the server over SSH, so these commands never touch the local kubeconfig.
Set `APOLLO=user@address`, or add a `Host apollo` entry to `~/.ssh/config`.

## Install

```bash
make argocd APOLLO=user@address
```

This installs Argo CD and the `root` Application. From then on, Argo CD deploys every
Application in `gitops/apps` from `main`, including itself.

## Open the UI

Nothing is exposed on the network. Keep this running, then open https://localhost:8080:

```bash
ssh -t -L 8080:127.0.0.1:8080 "$APOLLO" KUBECONFIG=.kube/config kubectl -n argocd port-forward svc/argocd-server 8080:443
```

The user is `admin`. Read the first password on the server, change it in the UI, then delete the secret:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n argocd delete secret argocd-initial-admin-secret
```

## Upgrade or roll back

Change the version in `gitops/bootstrap/argocd/kustomization.yaml` in a pull request. To roll back, revert it.
Check https://github.com/argoproj/argo-cd/security/advisories before choosing a version.
