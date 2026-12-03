One name in a list becomes a whole customer: database, backups, secrets, n8n and an HTTPS URL. The same Terraform builds staging and production.
Main changes is in this PR: https://github.com/AzirisDev/mercury-workflows/pull/4
Generated manifests for customer1: https://github.com/AzirisDev/mercury-workflows/commit/8af6aae

## Overview

- **Terraform module `customer-onboarding`**: called with `for_each` over the `customers` list in `customers.tf`
- **Per customer in Azure**: a blob container for backups, a SAS token for it (2 years), Key Vault secrets
- **Per customer in git**: 13 Kubernetes manifests that Terraform writes into the repo with `local_file`
- **Two environments**: `phase-10-onboarding/staging` and `production`, each with its own Terraform state, same module
- **Flux** applies whatever is on `main`. Terraform only writes files locally: I commit and push them.

```
phase-10-onboarding/
├── modules/customer-onboarding/
│   ├── main.tf        storage container + SAS
│   ├── secrets.tf     Key Vault secrets
│   ├── gitops.tf      13 local_file manifests
│   ├── variables.tf   db_instances, n8n_version, sizes...
│   └── outputs.tf     n8n_url, namespace, gitops_path...
├── staging/           main.tf, backups.tf, customers.tf, outputs.tf
└── production/        same files, production names and paths

phase-5-gitops/mercury-gitops/
├── infrastructure/{controllers,configs,cnpg-plugin}/{staging,production}
├── monitoring/{controllers,configs}/{staging,production}
└── apps/{staging,production}/<customer>/   ← written by Terraform
```

## What one customer gets

**Azure** (module `main.tf` + `secrets.tf`):

| Resource | Name | Note |
|---|---|---|
| Blob container | `<customer>` | in the shared backups storage account |
| Key Vault secret | `<customer>-db-user` | `app` |
| Key Vault secret | `<customer>-db-password` | `random_password`, `ignore_changes = all` |
| Key Vault secret | `<customer>-blob-sas` | `ignore_changes = [value]`: the SAS changes on every run |
| Key Vault secret | `<customer>-telegram-bot-token` / `-chat-id` | dummy values, `ignore_changes = [value]` |

**Manifests** in `apps/<env>/<customer>/`: namespace (Pod Security `restricted`), SecretProviderClass, ConfigMap, CNPG `Cluster`, Barman `ObjectStore`, `ScheduledBackup` (03:00 daily), n8n Deployment, Service, Ingress, CiliumNetworkPolicy, PVC, kustomization.

`customers.tf` also writes `apps/<env>/kustomization.yaml` listing every customer.

## Flux dependency chain

```
infra-controllers      Traefik, cert-manager, CNPG operator
   ├──> infra-configs        ClusterIssuers
   │       └──> cnpg-plugin       Barman Cloud plugin (needs cert-manager for its webhook certs)
   │               └──> apps            customers (databases need the plugin)
   ├──> monitoring-controllers   kube-prometheus-stack
   └──> monitoring-configs       Grafana alert rules
```

```hcl
kustomizations {
  name                       = "cnpg-plugin"
  path                       = "./phase-5-gitops/mercury-gitops/infrastructure/cnpg-plugin/staging"
  sync_interval_in_seconds   = 300
  depends_on                 = ["infra-configs"]
  garbage_collection_enabled = true
}

kustomizations {
  name       = "apps"
  path       = "./phase-5-gitops/mercury-gitops/apps/staging"
  depends_on = ["cnpg-plugin"]
  # + post_build substitute, see below
}
```

`monitoring-configs` waits for `infra-controllers`, not `monitoring-controllers`: a broken alert rule crashes Grafana, and the fix would then be stuck behind the crash (the phase 9 deadlock).

## Who does what

| Terraform | Flux | Me, by hand |
|---|---|---|
| Resource group, AKS, node pools | installs everything under `phase-5-gitops/` from `main` | commit + push the generated `apps/<env>/` |
| Key Vault, storage account, role assignments | prunes what disappears from git | Cloudflare DNS record |
| per-customer container, SAS, secrets | | real Telegram token in Key Vault |
| Grafana admin + Telegram secrets | | `git restore` after `terraform destroy` |
| Flux extension + config | | check quota before building |
| manifest files on disk | | |

## How my setup differs from the course README

I started staging from **my phase 9 Terraform**, not the course files, so region, sizes, suffixes and the Flux config name stay mine.

- **Central India, 1 system (D2s_v4) + 1 user (D2s_v5) node**. Course: North Europe, 2 + 4 D2s_v3.
- **`kubernetes_version = "1.36"`**: minor only, AKS picks the newest patch (got 1.36.5).
- **Flux reads the repo over HTTPS**: the repo is public, so no deploy key / `ssh_private_key_base64`.
- **Ingress class `traefik-traefik`** in the module. The course writes `traefik`, which matches no IngressClass in my cluster.
- **`db_instances = 1`, `n8n_version = "2.43.6"`** in the `module "customer"` block. Module defaults: 3 and 1.123.3.
- **`gitops_repo_path = "${path.root}/../../phase-5-gitops/mercury-gitops"`**: relative, so it works in any clone. The course hardcodes `/workspaces/mercury-gitops`, and Terraform does not expand `~`.
- **Random suffixes** on Key Vault and storage names (`kv-mercury-staging-912r`, `mercurybkpstaging4wm2mo`): names are global and soft-deleted vaults block reuse.
- **Barman plugin 0.9.0** moved into `infrastructure/cnpg-plugin/`. Course: 0.3.1.
- **Prometheus storage off**: frees a disk, so a second customer fits. Metrics reset when Prometheus restarts.
- **Grafana identity via `post_build`, not a patch.** The README section "AKS Identity for GitOps SecretProviderClasses" says to copy the new identity into a kustomize patch after every rebuild. Instead, Flux substitutes it:

```hcl
post_build {
  substitute = {
    KEYVAULT_NAME                   = azurerm_key_vault.mercury_vault.name
    AZURE_TENANT_ID                 = data.azurerm_client_config.current.tenant_id
    AKS_KEYVAULT_IDENTITY_CLIENT_ID = azurerm_kubernetes_cluster.main.key_vault_secrets_provider[0].secret_identity[0].client_id
  }
}
```

```yaml
# monitoring/controllers/staging/kube-prometheus-stack/secrets.yaml
userAssignedIdentityID: "${AKS_KEYVAULT_IDENTITY_CLIENT_ID}"
keyvaultName: "${KEYVAULT_NAME}"
tenantId: "${AZURE_TENANT_ID}"
```

So I deleted the `gitops_identity_reminder` output. This also ticks "Automatically update the Object ID in the monitoring manifests" from the course `IDEAS.md`.

## Sizing: what fits on 1 + 1 nodes

- **vCPU quota: 4 in total** in Central India = 2 D2 nodes = **one cluster at a time**. No room for surge nodes either, so Sunday auto-upgrades fail on quota (fine for a lab).
- **Disks run out first**: a D2s_v5 attaches **4** data disks. Each customer needs `db_instances` + 1 (n8n PVC).

| Setup | Disks | Fits |
|---|---|---|
| 1 customer, `db_instances = 1` | 2 of 4 | yes |
| 2 customers, `db_instances = 1` | 4 of 4 | yes |
| 3 customers | 6 of 4 | no, pods Pending |
| 1 customer with module default `db_instances = 3` | 4 of 4 | only that one |
| Prometheus storage back on + 2 customers | 5 of 4 | no |

- 3 database instances on one user node isn't real HA anyway: all copies on the same machine.
- Pod stuck `Pending` → `kubectl describe pod` says disk limit or pod limit.

## Build staging

Files are edited anywhere, but **Terraform runs on one machine only** (the PC): the state lives there.

```bash
cd ~/mercury-workflows && git switch main && git pull --ff-only
cd phase-10-onboarding/staging
terraform init
terraform plan -out=tfplan      # only creates on a fresh build
terraform apply tfplan          # 10-15 min, also writes apps/staging/*

cd ~/mercury-workflows
git add phase-5-gitops/mercury-gitops/apps/staging
git commit -m "phase 10: staging customers from terraform"
git push                        # Flux only reads main

az aks get-credentials -g rg-cloud-course-aks -n mercury-staging --overwrite-existing
kubelogin convert-kubeconfig -l azurecli
flux reconcile source git mercury-system -n flux-system
flux get kustomizations -A --watch

kubectl get pods -A | grep -Ev 'Running|Completed'
kubectl get cluster -A
kubectl get pvc -A
```

## DNS and HTTPS through Cloudflare

1. Traefik's public IP: `kubectl -n traefik get svc` → `EXTERNAL-IP` of `traefik-traefik`
2. Cloudflare: A record **`*.mercury`** → that IP, **DNS only (grey cloud)**
   - Cloudflare's free certificate covers one level (`*.azimsattykov.org`); proxied, `customer1.mercury.…` gets a TLS error
   - the proxy also gets in the way of Let's Encrypt's HTTP-01 check on port 80
   - one wildcard covers every customer and Grafana
3. Check:

```bash
dig +short customer1.mercury.azimsattykov.org grafana.mercury.azimsattykov.org
kubectl get certificate -A        # READY True within ~2 min
```

4. Open `https://customer1.mercury.azimsattykov.org` and `https://grafana.mercury.azimsattykov.org` (user `admin`):

```bash
terraform -chdir=phase-10-onboarding/staging output -raw grafana_admin_password; echo
```

- Stuck certificate: `kubectl get challenges -A` says why. A failed order waits ~1 h; to retry now: `kubectl -n customer1 delete certificate customer1-tls` (the ingress recreates it).
- **Let's Encrypt: max 5 certificates a week for the same hostname** → about 5 rebuilds a week.
- Every new cluster = new IP → update the record.

Fallback without DNS: port-forward on the PC and tunnel from the Mac:

```bash
ssh -L 3008:localhost:3008 -L 3000:localhost:3000 <me>@<pc>
kubectl -n customer1 port-forward svc/customer1-n8n 3008:3008
```

## Onboard a customer

1. Check disk room: `kubectl get pvc -A --no-headers | wc -l` + 2 must stay ≤ 4 per user node
2. Add the name to `staging/customers.tf` (lowercase, starts with a letter, 2-21 chars: `^[a-z][a-z0-9-]{1,20}$`)
3. Plan: only `module.customer["customer2"]` (~20 resources) + an update of `local_file.staging_kustomization`
4. Apply, then push both:

```bash
terraform plan -out=tfplan && terraform apply tfplan
git add phase-10-onboarding/staging/customers.tf phase-5-gitops/mercury-gitops/apps/staging
git commit -m "onboard customer2" && git push
flux reconcile source git mercury-system -n flux-system
kubectl -n customer2 get pods,cluster,certificate
```

The wildcard DNS record already covers `https://customer2.mercury.azimsattykov.org`.

## Offboarding

Remove the name from `customers` → apply → push. Terraform deletes the container (**backups gone**) and the secrets; Flux prunes the namespace (**database gone**). Quick way to practise, dangerous in real life.

## Telegram (from the README)

- Each customer gets dummy `<customer>-telegram-bot-token` = `DEMO:dummy-bot-token-replace-me` and `<customer>-telegram-chat-id` = `000000000`, so everything deploys without real credentials.
- Real values: set them in Key Vault. `ignore_changes = [value]` stops Terraform from overwriting them.
- My Key Vault has a suffix, so take the name from the output:

```bash
KV=$(terraform output -raw key_vault_name)
az keyvault secret set --vault-name "$KV" --name grafana-telegram-bot-token --value "<token>" -o none
kubectl -n monitoring rollout restart deploy -l app.kubernetes.io/name=grafana
```

## Production

- `production/` is a renamed copy: `rg-cloud-course-aks-prod`, `mercury-production`, `kv-mercury-prod-…`, `mercurybkpprod…`, domain `mercury-prod.azimsattykov.org`.
- Same region and quota → **destroy staging first**, or move production to another region with free quota.
- DNS: `*.mercury-prod` → production IP, and `*.mercury` too, because production Grafana keeps the staging hostname (copied `values.yaml`).

## Monitoring folder, explained

- `monitoring/controllers/` → Flux `monitoring-controllers`: installs kube-prometheus-stack (HelmRelease + `values.yaml` + Grafana SecretProviderClass)
- `monitoring/configs/` → Flux `monitoring-configs`: Grafana alerting as ConfigMaps labelled `grafana_alert: "1"`: contact points (Telegram), notification policies, rules (n8n, database, CNPG operator, nodes, pods)
- Each cluster reads only its own `…/staging` or `…/production` paths
- `monitoring/controllers/base/` is **unused**: nothing references it (leftover, same in the course)
- No shared base: staging and production are full copies, so an alert change means editing both

## Teardown

```bash
cd phase-10-onboarding/staging && terraform destroy
cd ~/mercury-workflows && git restore phase-5-gitops/mercury-gitops/apps   # destroy deletes the generated files
az group list -o table                  # only NetworkWatcherRG left
az keyvault list-deleted -o table
kubectl config delete-context mercury-staging
```

Then delete or update the Cloudflare record: it points at an IP Azure has released.

## Gotchas I hit

- **Flux prefixes names**: Kustomizations get the config name (`mercury-system-apps`), HelmRelease release names get the target namespace (`traefik-traefik`) → IngressClass and Service are `traefik-traefik`.
- **`local_file` reverts hand edits**: change customers only via `customers.tf`, never edit `apps/<env>/` by hand.
- **Plans and state hold secrets** (storage key, DB passwords) and the repo is public: `*tfplan*` in `.gitignore`, `git add` by path, never `git add -A`.
- **Entra ID cluster**: `kubelogin convert-kubeconfig -l azurecli` after `get-credentials`, so kubectl reuses the `az` login.
- **Two GitHub identities on the Mac**: the default SSH key and `gh` are the work account. For my repo:

```bash
GIT_SSH_COMMAND='ssh -i ~/.ssh/id_personal -o IdentitiesOnly=yes' git push -u origin <branch>
gh auth switch -u AzirisDev
```

- **zsh**: `read -p` doesn't exist (use `printf 'Token: '; read -rs T`), and pasted commands with inline `# comments` fail unless `setopt interactivecomments`.
- **Working over SSH**: `localhost` on the PC isn't the Mac browser → `ssh -L` tunnel, or use DNS.
- **Flux extension needs a user node**: the system pool is tainted `CriticalAddonsOnly`, so the extension `depends_on` the user pool.
- First build had old phase 9 `apps/base/customer1` in git: removed it before the apply, so Flux found `apps/staging` empty until Terraform's manifests were pushed.

Related: [[Production Grade Monitoring]], [[Terraform modules]], [[GitOps with Terraform]], [[Syncing secrets via Azure Key Vaults]], [[Configuring Ingress and Certificate Manager in AKS]], [[Configuring Backups with the CNPG Operator]]

Links:

202612021442
