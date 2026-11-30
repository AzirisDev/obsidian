
This phase adds GitOps using the **Azure Flux extension**. Manifests are stored in the `mercury-gitops` repository.
https://github.com/AzirisDev/mercury-workflows/tree/main/phase-5-gitops

There we have terraform file with whole cluster yaml files. Go through commits and file contents to learn.
## Prerequisites
 
Register the Kubernetes Configuration provider:

```bash
az provider register --namespace Microsoft.KubernetesConfiguration
```

## SSH Deploy Key Setup

1````markdown
Flux needs its own key. Don't reuse the personal account key `~/.ssh/mercury`, which has access to all repos.

1. Generate a key pair:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/mercury-flux -N "" -C "mercury-flux-deploy-key"
```

2. Add the public key to `mercury-workflows` as a read-only deploy key:

```bash
gh repo deploy-key add ~/.ssh/mercury-flux.pub \
  --repo AzirisDev/mercury-workflows \
  --title "flux-deploy-key"
```


> [!note]
> Replace `<your-username>` with your GitHub username. `--allow-write` gives Flux push access to the repo.

## Deploy

```bash
terraform init
terraform plan
terraform apply
```

## Verify

```bash
kubectl get pods -n flux-system
kubectl get gitrepositories -n flux-system
kubectl get kustomizations -n flux-system
```


Links:

202611291702

