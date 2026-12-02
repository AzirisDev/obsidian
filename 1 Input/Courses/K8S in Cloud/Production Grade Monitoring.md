End-to-end application monitoring with Telegram notifications.
Feat PR is here: https://github.com/AzirisDev/mercury-workflows/commit/29bce3e20608d0e269905b842ec603d88d1eb9c1
## Overview

- **kube-prometheus-stack**: Prometheus, Grafana and the related exporters
- **Grafana Alerting**: native Grafana alerts (not Alertmanager)
- **Telegram Bot**: real-time notifications for critical alerts

## Prerequisites

### 1. Create a Telegram bot

1. In Telegram, open `@BotFather`
2. Send `/newbot`
3. Choose a name (e.g. "Mercury Alerts") and a username ending in `bot` (e.g. `mercury_alerts_bot`)
4. BotFather replies with the **bot token**. Store it securely.

### 2. Get the chat ID

**Option A: private chat (alerts to yourself)**
1. Open the bot and press **Start**
2. Send it any message
3. Open `https://api.telegram.org/bot<BOT_TOKEN>/getUpdates`
4. Find `"chat":{"id":123456789}`. That number is the chat ID.

**Option B: group chat (alerts to a team)**
1. Create a group and add the bot
2. Send a message in the group
3. Open the same `getUpdates` URL
4. Group IDs are **negative** (e.g. `-4259759959`)

### 3. Store secrets in Azure Key Vault

```bash
KEY_VAULT_NAME="kv-mercury-staging"
BOT_TOKEN="<bot-token-from-botfather>"
CHAT_ID="<chat-id>"   # quote it, group IDs are negative

az keyvault secret set \
  --vault-name "$KEY_VAULT_NAME" \
  --name "grafana-telegram-bot-token" \
  --value "$BOT_TOKEN"

az keyvault secret set \
  --vault-name "$KEY_VAULT_NAME" \
  --name "grafana-telegram-chat-id" \
  --value "$CHAT_ID"
  
az keyvault secret set --vault-name "$KEY_VAULT_NAME" --name grafana-admin-user --value admin

az keyvault secret set --vault-name "$KEY_VAULT_NAME" --name grafana-admin-password --value "$(openssl rand -base64 24)"

# Verify
az keyvault secret list --vault-name "$KEY_VAULT_NAME" -o table
```

## Deployment

### 1. Apply Terraform

```bash
cd /workspaces/mercury-workflows/phase-9-monitoring
terraform init
terraform apply
```

Adds two Flux Kustomizations:

| Kustomization            | Deploys                     |
| ------------------------ | --------------------------- |
| `monitoring-controllers` | kube-prometheus-stack       |
| `monitoring-configs`     | Grafana alert rules         |

### 2. Verify

```bash
flux get kustomizations
kubectl get pods -n monitoring
```

### 3. Access Grafana

Open Grafana through the configured domain. Admin password:

```bash
terraform output -raw grafana_admin_password

# or directly from Key Vault
az keyvault secret show \
  --vault-name kv-mercury-staging \
  --name grafana-admin-password \
  --query value -o tsv
```

## Testing alerts

> [!warning] Suspend Flux first
> Flux reconciles drift, so it will undo manual scaling before the alert fires.
> ```bash
> flux suspend kustomization --all
> # ...run tests...
> flux resume kustomization --all
> ```

### Test 1: n8n application down

```bash
kubectl scale deployment customer1-n8n -n customer1 --replicas=0
# wait ~1 min → Telegram "FIRING" with namespace info

kubectl scale deployment customer1-n8n -n customer1 --replicas=1
# → Telegram "RESOLVED"
```

The alert matches `deployment=~".*n8n.*"`, so it covers every n8n deployment in every customer namespace.

### Test 2: CNPG operator down

```bash
kubectl -n cnpg-system scale deployment cnpg-system-cnpg-cloudnative-pg --replicas=0
# wait ~1 min → check Telegram

kubectl -n cnpg-system scale deployment cnpg-system-cnpg-cloudnative-pg --replicas=1
```

### Test 3: database pod failure

```bash
# Delete the primary; CNPG recreates it and fails over
kubectl delete pod customer1-db2-1 -n customer1

# Watch for replication alerts during failover
kubectl get pods -n customer1 -w
```

The cluster should self-heal within a few minutes.

### Test 4: long-running transaction

```bash
kubectl exec -it customer1-db2-1 -n customer1 -- psql -U postgres -d app
```

```sql
BEGIN;
SELECT pg_sleep(600);  -- 10 min, don't COMMIT
-- alert fires after ~5 min
-- cancel with Ctrl+C, then ROLLBACK; or \q
```

### Test 5: bot only (no Kubernetes)

```bash
curl -X POST "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
  -H "Content-Type: application/json" \
  -d "{\"chat_id\": \"${CHAT_ID}\", \"text\": \"🔥 Test alert from Mercury!\"}"
```

Useful to rule out bot/chat ID problems before debugging Grafana.

Related: [[mercury-workflows]], [[CiliumNetworkPolicy — n8n]], [[Health Probes]]

Links:

202612011818

