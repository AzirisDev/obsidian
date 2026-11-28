# Ingress + TLS for n8n on AKS (Traefik + cert-manager + Cloudflare)

## Flow
Browser → Cloudflare DNS (A record) → Azure LB (Traefik Service) → Traefik → Service n8n:5678 → pod
cert-manager gets a Let's Encrypt cert → stores it in secret `n8n-tls-prod` → Traefik serves HTTPS with it.

## 1. Ingress controller (Traefik)
Docs: https://doc.traefik.io/traefik/getting-started/kubernetes/

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik
kubectl get svc traefik      # note EXTERNAL-IP, e.g. 52.140.82.73
```

## 2. DNS (do this BEFORE the ingress)
Cloudflare → A record `customer1.mercury` → `52.140.82.73`, **DNS only (grey cloud)**.

Verify with public DNS, not the local resolver (the router may cache NXDOMAIN):
```bash
dig +short customer1.mercury.azimsattykov.org @1.1.1.1
```

## 3. cert-manager
Docs: https://cert-manager.io/docs/tutorials/getting-started-aks-letsencrypt/

```bash
helm install cert-manager oci://quay.io/jetstack/charts/cert-manager \
  --namespace cert-manager --create-namespace \
  --version v1.21.3 --set crds.enabled=true
```

`cluster-issuer.yaml`:
```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    email: azim@azimsattykov.com
    privateKeySecretRef:
      name: letsencrypt-staging
    solvers:
      - http01:
          ingress:
            class: traefik
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: azim@azimsattykov.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: traefik
```

```bash
kubectl apply -f cluster-issuer.yaml
```

## 4. Service + Ingress
Service must be ClusterIP (only Traefik is public):
```yaml
apiVersion: v1
kind: Service
metadata:
  name: n8n
spec:
  type: ClusterIP
  ports:
    - port: 5678
      targetPort: 5678
  selector:
    app: n8n
```

`ingress.yaml` (start with staging, switch to prod when it works):
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: n8n-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod   # or letsencrypt-staging
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - customer1.mercury.azimsattykov.org
      secretName: n8n-tls-prod
  rules:
    - host: customer1.mercury.azimsattykov.org
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: n8n
                port:
                  number: 5678   # must match the Service port
```

```bash
kubectl apply -k .     # in the n8n folder
kubectl get certificate -n n8n   # READY=True → done
```

## Debugging

### Certificate not issued
Chain: Certificate → CertificateRequest → Order → Challenge. The real error is usually in the Challenge.
```bash
kubectl get certificate,certificaterequest,order,challenge -n n8n
kubectl describe challenge -n n8n <name>
```
Hit: `lookup ... on 10.0.0.10:53: no such host` → CoreDNS can't resolve the domain → DNS record missing.
cert-manager retries automatically once DNS exists.

### DNS
- `dig @1.1.1.1` → public DNS (what Let's Encrypt sees)
- `dig @192.168.1.1` → my router; it cached NXDOMAIN after I created the record
- Fix locally: wait, reboot router, or `sudo resolvectl dns <iface> 1.1.1.1`

### Traefik `404 page not found`
Means no router matched. Test without DNS:
```bash
curl -vk https://customer1.mercury.azimsattykov.org/ \
  --resolve customer1.mercury.azimsattykov.org:443:52.140.82.73
```
Causes I hit / to check:
- Ingress backend port 3008 ≠ Service port 5678 → Traefik drops the route
- Using http:// — with a `tls:` block, Traefik routes HTTPS only
- Service has no endpoints (selector doesn't match pod labels)
```bash
kubectl describe ingress n8n-ingress -n n8n
kubectl get endpoints n8n -n n8n
kubectl logs -n default deploy/traefik --tail=50 | grep -iE "n8n|error"
```

## Lessons
- Create DNS before applying the ingress (avoids cached NXDOMAIN)
- Debug layer by layer: DNS → reachability (curl LB IP) → routing (Traefik) → TLS (cert-manager)
- Staging issuer first (prod rate limits)
- Cloudflare: grey cloud for nested subdomains + HTTP-01
- App Services = ClusterIP; only the ingress controller gets a public IP


#### Summary of those two things

**cert-manager doesn't create two certificates.** The two things in `cluster-issuer.yaml` are **issuers**, not certificates: configurations that say "here's how to get certs from Let's Encrypt staging" and "here's how to get them from prod". The annotation on your Ingress picks one (`letsencrypt-prod`). cert-manager then obtains **one certificate** for `customer1.mercury.azimsattykov.org`, proving domain ownership via the HTTP-01 challenge, and stores it in the cluster as a **Secret** (`n8n-tls-prod`, holding the cert and its private key). It also renews it automatically before it expires, roughly every 60 days, which is the main reason to use it.

**Traefik: the Helm install did two things.** It deployed the **Traefik controller** pods, and it created a **Service of type LoadBalancer**. Azure saw that Service and created a real Azure Load Balancer with the public IP `52.140.82.73`. So Azure exposes the IP, and Traefik receives everything that arrives on it.

There's one piece missing from your summary: **your Ingress YAML is the routing rule.** The controller is the router; the Ingress is the configuration that tells it "requests for `customer1.mercury.azimsattykov.org` go to Service `n8n` on 5678, using the TLS cert in `n8n-tls-prod`". Without that rule, Traefik returns 404, which is what you saw when the port was wrong.
