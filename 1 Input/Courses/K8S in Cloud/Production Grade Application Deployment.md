This is will be making the application that runs on kubernetes secure and safe.
https://github.com/AzirisDev/mercury-workflows/pull/3

### Pod Security standards
https://kubernetes.io/docs/concepts/security/pod-security-standards/

We setup this in `namespace.yaml` setting up the label of `pod-security`. If we applied the `restricted` profile, it will allowed only following in the pod:
- Normal app containers running as a non-root UID
- ConfigMaps, Secrets, PVCs, and emptyDir
- `readOnlyRootFilesystem`. It isn't required, but it's recommended.
- Binding to ports below 1024 if you add `NET_BIND_SERVICE`.
The point is to limit the blast radius if a container gets compromised. If an attacker breaks into your app, they land as a non-root user with no capabilities, no host access, and a seccomp filter blocking dangerous syscalls. 

|Profile|Description|
|---|---|
|**Privileged**|Unrestricted policy, providing the widest possible level of permissions. This policy allows for known privilege escalations.|
|**Baseline**|Minimally restrictive policy which prevents known privilege escalations. Allows the default (minimally specified) Pod configuration.|
|**Restricted**|Heavily restricted policy, following current Pod hardening best practices.|

### Deployment Security Context
#### Pod-level
- `runAsNonRoot: true`: prevents running as root
- `runAsUser: 1000` / `runAsGroup: 1000`: runs as the `node` user (UID/GID 1000)
- `fsGroup: 1000`: sets group ownership on mounted volumes
- `seccompProfile: RuntimeDefault`: kernel syscall filtering
#### Container-level
- `allowPrivilegeEscalation: false`: no privilege escalation (blocks setuid etc.)
- `readOnlyRootFilesystem: true`: immutable container filesystem
- `capabilities.drop: [ALL]`: no Linux capabilities

But as long we restricted to write anywhere, we have to give application to write somewhere and work.
### Read-Only Filesystem and emptyDir Volumes

- [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Volumes: emptyDir](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir)

With `readOnlyRootFilesystem: true`, the container's filesystem becomes immutable. The NSA/CISA Kubernetes Hardening Guidance recommends this to limit execution and tampering inside containers at runtime.

Most applications still need to write temporary files, so `emptyDir` volumes provide writable paths for specific directories:

| Path                | Purpose                                         |
| ------------------- | ----------------------------------------------- |
| `/tmp`              | Node.js temp files, workflow execution scratch space |
| `/home/node/.cache` | npm cache, n8n credential cache                 

### emptyDir behaviour

An `emptyDir` volume:

- Is created when a Pod is assigned to a node (initially empty)
- Persists across container crashes (data survives container restarts)
- Is deleted permanently when the Pod is removed from the node
- Is isolated per pod (not shared between pods)

## Example

```yaml
volumeMounts:
  - mountPath: /tmp
    name: tmp
  - mountPath: /home/node/.cache
    name: cache

volumes:
  - name: tmp
    emptyDir: {}
  - name: cache
    emptyDir: {}
```

> [!note] Not for persistent data
> emptyDir is scratch space only. Anything that must survive a pod reschedule (n8n database, encryption key) belongs on a PVC or in Postgres.
### Resource Management

- [AKS: Define pod resource requests and limits](https://learn.microsoft.com/en-us/azure/aks/developer-best-practices-resource-management#define-pod-resource-requests-and-limits)

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "1Gi"
    cpu: "1000m"
```

- **Requests**: guaranteed resources, used by the scheduler to pick a node
- **Limits**: maximum resources the container can use

> [!warning] What happens at the limit
> - **CPU** over limit → the container is **throttled** (slowed down, not killed)
> - **Memory** over limit → the container is **OOMKilled** and restarted

> [!tip] Units
> `100m` = 0.1 CPU core, `1000m` = 1 core. `Mi`/`Gi` are binary units (1Mi = 1024², 1Gi = 1024³ bytes); `M`/`G` are decimal.

### Health Probes

#### Liveness Probe

Restarts the container if it becomes unresponsive:

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 3008
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3
```

#### Readiness Probe

Removes the pod from Service endpoints until it's ready:

```yaml
readinessProbe:
  httpGet:
    path: /healthz
    port: 3008
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 3
```

##### Liveness vs Readiness

| Probe     | On failure                        | Question it answers         |
| --------- | --------------------------------- | --------------------------- |
| Liveness  | Container is **restarted**        | "Is the process stuck/dead?" |
| Readiness | Pod removed from **Service** (no traffic), not restarted | "Can it serve traffic right now?" |

### CiliumNetworkPolicy — n8n

Locks down the `customer1-n8n` pod: traffic in only from Traefik, traffic out only to its database, DNS, and external HTTPS.

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: customer1-n8n
spec:
  endpointSelector:
    matchLabels:
      app: customer1-n8n

  ingress:
    # Allow from Traefik ingress controller
    - fromEndpoints:
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: traefik
      toPorts:
        - ports:
            - port: "3008"
              protocol: TCP

  egress:
    # Allow to CNPG database
    - toEndpoints:
        - matchLabels:
            cnpg.io/cluster: customer1-db
      toPorts:
        - ports:
            - port: "5432"
              protocol: TCP
    # Allow DNS resolution
    - toEndpoints:
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: kube-system
            k8s-app: kube-dns
      toPorts:
        - ports:
            - port: "53"
              protocol: UDP
    # Allow external HTTPS (for webhooks, integrations)
    - toEntities:
        - world
      toPorts:
        - ports:
            - port: "443"
              protocol: TCP
```

#### Rules

| Direction | From / To                              | Port     | Why                                  |
| --------- | -------------------------------------- | -------- | ------------------------------------ |
| Ingress   | Any pod in `traefik` namespace         | 3008/TCP | Only the ingress controller reaches n8n |
| Egress    | CNPG cluster `customer1-db`            | 5432/TCP | Postgres connection                  |
| Egress    | `kube-dns` in `kube-system`            | 53/UDP   | Resolve service and external hostnames |
| Egress    | `world` (anything outside the cluster) | 443/TCP  | Webhooks, API integrations           |

#### Key concepts

- **`endpointSelector`**: which pods the policy applies to (by label).
- **`fromEndpoints` / `toEndpoints`**: match other pods by label. `k8s:io.kubernetes.pod.namespace` is Cilium's special label for matching a namespace.
- **`toEntities: world`**: Cilium shorthand for all IPs outside the cluster.
- **Default deny**: once a pod is selected and a direction (ingress/egress) has rules, everything not explicitly allowed in that direction is dropped.

Links:

202612011440

