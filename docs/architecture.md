# Architecture

This is a live production homelab k3s cluster on Raspberry Pi 4B ARM64 nodes. It provides LAN infrastructure and public HTTP(S) services from a small, failure-conscious platform.

## Topology

- k3s control plane: one master node, tainted `NoSchedule` so workloads run on the agents.
- Workers: Raspberry Pi 4B nodes run most workloads.
- Ingress: k3s Traefik handles HTTP(S) ingress.
- Storage: Longhorn provides replicated block storage on Pi-attached storage.
- LAN LoadBalancers: Pi-hole, chrony, PostgreSQL, and similar services use LoadBalancer IPs via MetalLB or k3s ServiceLB (verify which implementation is live).
- DNS: Pi-hole is the LAN resolver and must be migrated last.
- NTP: chrony serves time to the LAN.
- Data: PostgreSQL in `platform/data` backs apps such as Shlink.

```mermaid
flowchart TB
  subgraph nodes[Raspberry Pi k3s cluster]
    master[Master / control plane\ntainted NoSchedule]
    w1[Worker]
    w2[Worker]
  end

  lan[LAN clients] --> lb[LoadBalancer services\nDNS / NTP / PostgreSQL]
  internet[Internet clients] --> dns[Public DNS]
  dns --> traefik[Traefik ingress]
  traefik --> svc[Kubernetes Service]
  svc --> pod[App Pod]
  pod --> pg[(PostgreSQL)]
  pod --> lh[(Longhorn volumes)]
  cm[cert-manager] --> tls[TLS Secrets]
  tls --> traefik
```

## Platform vs apps

- `platform/` is shared cluster infrastructure: cert-manager, Longhorn, security/Traefik middleware, PostgreSQL, monitoring, and descheduler. Secrets are pushed from 1Password by `scripts/sync-secrets.sh` (see [secrets.md](secrets.md)), not managed by an in-cluster operator.
- `apps/` contains leaf workloads with minimal blast radius.
- `clusters/rpi/` wires both through ArgoCD: `root.yml` renders `platform-apps.yml` and `apps-appset.yml`.

The sync-wave order and promotion gates are in [gitops.md](gitops.md); this page only summarizes the dependency shape.

## External HTTPS request flow

1. A client resolves the public hostname, e.g. `bmtn.us`, via external DNS.
2. The request reaches the home ingress endpoint and Traefik.
3. Traefik matches an `Ingress`, terminates TLS using a cert-manager-managed Secret, and forwards to a Kubernetes `Service`.
4. The Service selects a Pod.
5. The Pod reads config from ConfigMaps and Secrets; non-secret config comes from the `cluster-config` component, and secret values are pushed into etcd from 1Password by `scripts/sync-secrets.sh`. Stateful dependencies use PostgreSQL or Longhorn-backed volumes.

```mermaid
sequenceDiagram
  participant C as Client
  participant D as DNS
  participant T as Traefik
  participant CM as cert-manager
  participant S as Service
  participant P as Pod
  C->>D: Resolve hostname
  D-->>C: Ingress address
  C->>T: HTTPS request
  CM-->>T: TLS Secret
  T->>S: Route by Ingress
  S->>P: Forward to selected Pod
```

### Print Pantry

`printpantry.themartinez.cloud` serves the public website and cookie-based
browser API through `localproxy` on NGINX port 8081. This listener drops
`Authorization` and rejects normalized MCP paths and residual URL escapes.
The more specific `/api/mcp` Ingress checks the direct client address against
`192.168.16.0/20` before forwarding to port 8080, which preserves Bearer
authentication. Both ports accept only Traefik pods under the same NetworkPolicy.
TLS terminates at Traefik; the NAS receives HTTP on port 18080.

### PiKaraoke

`karaoke.themartinez.cloud` runs on the NAS (`docker/pikaraoke.yml`, songs and
config under `/share/CACHEDEV1_DATA/PiKaraoke`) and is reverse-proxied by
`localproxy` (TLS at Traefik, WebSocket and HLS passthrough) to
`192.168.52.100:15555`. The in-cluster `apps/pikaraoke` Deployment is scaled
to 0 with its PVC retained as a rollback copy of the old library.

## Critical services

- Pi-hole: home DNS; outage affects cluster and operator name resolution.
- chrony: LAN time source.
- PostgreSQL: shared application database in the platform layer.
- Shlink: public URL shortener for `bmtn.us`.

Any migration must be additive, observed, and reversible. Never tear down live services to adopt them into GitOps.
