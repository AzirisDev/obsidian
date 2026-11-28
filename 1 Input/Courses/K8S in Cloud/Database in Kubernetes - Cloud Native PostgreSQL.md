`CloudNativePG` is the Kubernetes operator that covers the full lifecycle of a highly available PostgreSQL database cluster with a primary/standby architecture, using native streaming replication. It has payed version EDB Postgres.

#### Quickstart

- https://cloudnative-pg.io/docs/1.30/quickstart
- Install `CloudNativePG`
- ```
  kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.30/releases/cnpg-1.30.2.yaml
  ```
- `kubectl get all -n cnpg-system` - now we have operator that ehlps us to create custom kubernetes resource
- lets create `cluster-example.yaml` :
```
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: cluster-example
spec:
  instances: 3

  storage:
    size: 1Gi
```
and lets apply it.

In order to get more information, we can install `cnpg` plugin to `kubectl`.
https://cloudnative-pg.io/docs/1.30/kubectl-plugin#generation-of-installation-manifests
```
curl -sSfL \
  https://github.com/cloudnative-pg/cloudnative-pg/raw/main/hack/install-cnpg-plugin.sh | \
  sudo sh -s -- -b /usr/local/bin
```
Now we can do `kubectl cnpg status cluster-example` and get more detailed information.
  
Links:

202611281906

