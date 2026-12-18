# HomeCloud

Self-hosted private cloud on bare metal. Talos + Cilium + ArgoCD + Longhorn.

Two nodes today (1 control plane with scheduling on, 1 worker), designed to scale to a 3-node HA control plane.

## Layout

```mermaid
---
config:
  treeView:
    showIcons: true
---
treeView
    cluster/ ## Talos configs and imperative bootstrap
        bootstrap/ ## helmfile: Cilium, ArgoCD, root Application
        talos/ ## machine-config patches, image schematic
        docs/ ## runbooks
    gitops/ ## ArgoCD's source of truth
        root/ ## root Application + five ApplicationSets
        infrastructure/ ## wave 0 - base platform
        operators/ ## wave 5 - operators and their CRDs
        security/ ## wave 10 - detection and scanning
        services/ ## wave 15 - empty today, so not in git
        apps/ ## wave 100 - workloads
        experimental/ ## parked, nothing here runs
    manifests/ ## one-shot manifests, applied by hand
    scripts/ ## validate.sh and cluster.sh, behind the mise tasks
    network/
        netboot/ ## notes for the planned provisioning host
    renovate.json5 ## version bumps, every 4h
    .mise.toml ## pinned CLIs and tasks
```

Start at [`cluster/README.md`](cluster/README.md) for the cluster itself, [`cluster/docs/argocd.md`](cluster/docs/argocd.md) for how [`gitops/`](gitops/) is delivered, [`gitops/security/README.md`](gitops/security/README.md) for security and [`network/netboot/`](network/netboot/) for provisioning. [`manifests/`](manifests/) is not reconciled by ArgoCD. [`renovate.json5`](renovate.json5) runs via [`.github/workflows/renovate.yml`](.github/workflows/renovate.yml).

Conventions for agents and humans: [CLAUDE.md](CLAUDE.md).

## Setup

```bash
brew install mise op
mise install   # everything pinned in .mise.toml
```

`op` (1Password CLI) is the only required tool not managed by mise. It backs the `op://homecloud/...` URIs used in `.env` generation and in re-encrypting the bootstrap credential.

Common tasks live in `.mise.toml` - `mise tasks` lists them (`render`, `validate`, `bootstrap`, `talos:upgrade`, `talos:upgrade-k8s`, `restore`, `cluster:shutdown`, `cluster:start`, `argo:sync`). PRs touching `gitops/` run `mise run validate` in [`.github/workflows/validate.yml`](.github/workflows/validate.yml).

## What's running

Versions live next to the manifests - `gitops/*/*/kustomization.yaml` for chart versions, [`cluster/bootstrap/helmfile.yaml`](cluster/bootstrap/helmfile.yaml) for Cilium / Gateway API / ArgoCD.

| Layer | Deployed |
| --- | --- |
| [`infrastructure/`](gitops/infrastructure/) wave 0 | cert-manager, external-dns, external-secrets, gateway, headlamp, infra-app-httproutes, keda, kube-prometheus-stack, loki, longhorn, metrics-server, reloader, runtime-classes, secrets |
| [`operators/`](gitops/operators/) wave 5 | cnpg, falco, tailscale |
| [`security/`](gitops/security/) wave 10 | falco, trivy |
| `services/` wave 15 | nothing while KubeVirt is parked |
| [`apps/`](gitops/apps/) wave 100 | actual-budget, authentik, cloudflared, fitness, gatus, mealie, media-stack, n8n, portfolio |

[`gitops/experimental/`](gitops/experimental/) is a staging area - no ApplicationSet reads it, so nothing in it runs. It mirrors the layers: `apps/` holds homarr, outline, speedtest-tracker, uptime-kuma and the `restore-test` and `pitr-test` drill apps; `infrastructure/` rancher; `operators/` kubevirt, mariadb and seaweedfs; `services/` kubevirt and seaweedfs; `security/` kubescape.

## Roadmap

- [x] Talos cluster - 1 control plane (scheduling on) + 1 worker.
- [x] Infrastructure:
  - [x] [Cilium](https://cilium.io/) CNI with eBPF datapath (no kube-proxy).
  - [x] [Cilium Gateway API](https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/) - `internal` and `external` Gateways, L2-announced on the LAN.
  - [x] [ArgoCD](https://argoproj.github.io/cd/) for GitOps.
  - [x] [External Secrets](https://external-secrets.io/) + 1Password as the runtime secret path.
  - [x] [external-dns](https://github.com/kubernetes-sigs/external-dns) for dynamic DNS records via Cloudflare.
  - [x] [cert-manager](https://cert-manager.io/) for TLS certificates (DNS-01).
  - [x] [Longhorn](https://longhorn.io/) for replicated block storage.
  - [x] [kube-prometheus-stack](https://github.com/prometheus-operator/kube-prometheus) for metrics, alerting and Grafana.
  - [x] [Grafana Loki](https://grafana.com/oss/loki/) + [Alloy](https://grafana.com/docs/alloy/) for log aggregation.
  - [x] [Headlamp](https://headlamp.dev/) in-cluster.
  - [x] [Kata Containers](https://katacontainers.io/) RuntimeClass for untrusted code (n8n runs under it).
  - [ ] [KubeVirt](https://kubevirt.io/) + CDI for VMs on Kubernetes - parked in `gitops/experimental/`.
  - [x] [CNPG](https://cloudnativepg.io/) for Postgres. [mariadb-operator](https://github.com/mariadb-operator/mariadb-operator) is parked in `gitops/experimental/`.
  - [x] [Tailscale operator](https://tailscale.com/kb/1236/kubernetes-operator) for remote access.
  - [x] [Renovate](https://docs.renovatebot.com/) for chart and image versions.
  - [x] [SOPS](https://github.com/getsops/sops) + age for the bootstrap 1Password credential (not wired into ArgoCD). See [cluster/docs/argocd.md](cluster/docs/argocd.md#secrets).
- [x] Applications:
  - [x] Media stack - Jellyfin, Seerr, Radarr, Sonarr, Bazarr, Prowlarr, qBittorrent behind Gluetun.
  - [x] [n8n](https://n8n.io/) for workflow automation.
  - [x] [Authentik](https://goauthentik.io/) for SSO.
  - [x] [Mealie](https://mealie.io/) recipes, [Actual Budget](https://actualbudget.org/), [Gatus](https://gatus.io/) status page on `status.nulcell.com` (replaced Uptime Kuma, parked in `gitops/experimental/`).
  - [x] [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) publishing internal apps to the internet.
  - [x] Portfolio website - Astro + nginx on `nulcell.com`.
- [ ] Serverless and Messaging:
  - [ ] [RabbitMQ Operator](https://github.com/rabbitmq/cluster-operator) for messaging.
  - [ ] [Knative Operators](https://knative.dev/docs/install/operator/knative-with-operators/) for serverless workloads.
    - [ ] [Serving](https://knative.dev/docs/serving/) for request-driven autoscaling.
    - [ ] [Eventing](https://knative.dev/docs/eventing/) for event-driven architecture.
    - [ ] [RabbitMQ plugin](https://knative.dev/docs/install/eventing/rabbitmq-install/) for messaging events.
- [ ] Security tooling:
  - [x] [Falco](https://falco.org/) (modern eBPF) + [Falcosidekick](https://github.com/falcosecurity/falcosidekick) + [Falco Talon](https://docs.falco-talon.org/) for runtime detection and automated response.
  - [x] [Trivy Operator](https://aquasecurity.github.io/trivy-operator/) for continuous vulnerability and config scanning, with the Headlamp plugin.
  - [ ] [Kyverno](https://kyverno.io/) for policy enforcement and configuration validation. See [gitops/security/README.md](gitops/security/README.md).
  - [ ] [Policy Reporter](https://kyverno.github.io/policy-reporter/) for aggregating `PolicyReport` CRDs.
- [ ] Provisioning:
  - [x] [helmfile](https://helmfile.readthedocs.io/) bootstrap ([`cluster/bootstrap/helmfile.yaml`](cluster/bootstrap/helmfile.yaml)).
  - [ ] Terraform + Terragrunt for Talos + bootstrap - plan in [cluster/docs/terraform.md](cluster/docs/terraform.md).
  - [ ] Pi-hole (DNS + DHCP) + netboot + Tailscale on a Raspberry Pi for bare-metal provisioning.
- [ ] Testing:
  - [ ] [Kube-monkey](https://github.com/asobti/kube-monkey) for chaos testing.
- [x] Backups ([runbook](cluster/docs/backup-restore.md)):
  - [x] Longhorn volume backups to [AWS S3](https://aws.amazon.com/s3/) (opt-in per PVC).
  - [x] CNPG barman-cloud backups to S3 for gatus, mealie, n8n and authentik.
  - [x] Point-in-time restore drill, rehearsed with `gitops/experimental/apps/pitr-test` (steps in the runbook).
- [ ] HA home cluster.
  - [ ] 2.5GbE network upgrade for cluster nodes.
  - [ ] Dedicated control-plane nodes with similar mini-pcs (1 -> 3, never 2).
  - [ ] 2-3 additional workers with other hardware.

## Architecture

Top to bottom: who connects, how traffic enters, what runs, where data lives, and the hardware underneath.

```mermaid
flowchart TB
    accTitle: HomeCloud architecture
    accDescr: Users and external services at the top, then ingress and platform, applications, storage, hardware and off-site backups.
    classDef ext fill:#57606a,stroke:#424a53,color:#fff
    classDef sec fill:#cf222e,stroke:#a40e26,color:#fff
    classDef logo fill:#fff,stroke:#8b949e

    users@{ shape: person, label: "Users" }
    cf@{ icon: "logos:cloudflare-icon", form: "rounded", label: "Cloudflare DNS + Tunnel" }
    ts@{ icon: "logos:tailscale", form: "rounded", label: "Tailscale" }
    gh@{ icon: "logos:github-icon", form: "rounded", label: "GitHub - this repo" }
    op@{ icon: "mdi:key-variant", form: "rounded", label: "1Password" }

    mermaid edge["Ingress"] {
        flowchart TB
            classDef net fill:#0969da,stroke:#0550ae,color:#fff
            cfd["cloudflared"]:::net
            gwe["Gateway external"]:::net
            gwi["Gateway internal"]:::net
            cil["Cilium CNI + L2"]:::net
            cfd --> gwe --> cil
            gwi --> cil
    }
    mermaid platform["Platform"] {
        flowchart TB
            classDef plat fill:#8250df,stroke:#6639ba,color:#fff
            classDef logo fill:#fff,stroke:#8b949e
            argo@{ icon: "logos:argo-icon", form: "rounded", label: "ArgoCD" }
            eso["External Secrets"]:::plat
            certs@{ icon: "logos:letsencrypt", form: "rounded", label: "cert-manager + external-dns" }
            cnpg["CloudNativePG operator"]:::plat
            argo --> eso -->|API token| certs
            argo --> cnpg
            class argo,certs logo
    }
    mermaid apps["Applications"] {
        flowchart TB
            classDef app fill:#bf3989,stroke:#99286e,color:#fff
            auth["authentik SSO"]:::app
            web["portfolio, gatus, opengym"]:::app
            n8n@{ icon: "logos:n8n-icon", form: "rounded", label: "n8n in Kata microVMs" }
            sso["mealie, actual-budget"]:::app
            media["media-stack"]:::app
            auth -->|OIDC| sso
            web ~~~ media
            classDef logo fill:#fff,stroke:#8b949e
            class n8n logo
    }
    mermaid storage["Data"] {
        flowchart TB
            classDef data fill:#1a7f37,stroke:#116329,color:#fff
            pg@{ icon: "logos:postgresql", form: "rounded", label: "Postgres" }
            redis@{ icon: "logos:redis", form: "rounded", label: "Redis" }
            files[("App files")]:::data
            lh["Longhorn, 2 replicas"]:::data
            pg & redis & files --> lh
            classDef logo fill:#fff,stroke:#8b949e
            class pg,redis logo
    }
    mermaid hw["Hardware - Talos Linux"] {
        architecture
            group lan(cloud)[Home LAN]
            service router(internet)[Router] in lan
            service cp(server)[Control plane] in lan
            service worker(server)[Worker] in lan
            service d1(disk)[NVMe] in lan
            service d2(disk)[NVMe] in lan
            junction sw in lan
            router:B -- T:sw
            cp:R -- L:sw
            sw:R -- L:worker
            cp:B -- T:d1
            worker:B -- T:d2
            align row cp sw worker
            align column cp d1
            align column worker d2
    }
    s3@{ icon: "logos:aws-s3", form: "rounded", label: "S3 backups" }
    secure["Security - Falco, Trivy"]:::sec
    prom@{ icon: "logos:prometheus", form: "rounded", label: "Prometheus + Loki" }
    graf@{ icon: "logos:grafana", form: "rounded", label: "Grafana" }

    users --> cf
    users --> ts
    users ~~~ gh & op
    cf req@--> edge
    req@{ animate: true }
    ts --> edge
    gh -->|manifests| platform
    op -->|secrets| platform
    edge -->|requests| apps
    platform -->|deploys| apps
    apps --> storage
    apps -->|metrics, logs| prom
    secure -->|alerts| prom
    prom --> graf
    storage -->|volumes| hw
    storage -->|backups, WAL| s3
    class cf,ts,gh,s3,prom,graf logo
```

This diagram and the file trees need Mermaid 13 (embedded diagrams, `treeView`); older renderers show an error. Icons need the `logos` and `mdi` Iconify packs.

The rest of the picture, one flow per diagram:

| Flow | Where |
| --- | --- |
| Network, requests, metrics and logs | below |
| Git to cluster, and secrets | [`cluster/docs/argocd.md`](cluster/docs/argocd.md) |
| Bare node to GitOps | [`cluster/README.md`](cluster/README.md#bootstrap-order) |
| Backups and restores | [`cluster/docs/backup-restore.md`](cluster/docs/backup-restore.md) |
| Threat detection and scanning | [`gitops/security/README.md`](gitops/security/README.md) |

### Network

```mermaid
---
config:
  elk:
    considerModelOrder: NODES_AND_EDGES
    forceNodeModelOrder: true
    layeringStrategy: LONGEST_PATH_SOURCE
---
flowchart TB
    accTitle: Network topology
    accDescr: Public services reach the home router, which connects through the LAN switch to the two-node cluster.
    classDef ext fill:#57606a,stroke:#424a53,color:#fff
    classDef net fill:#0969da,stroke:#0550ae,color:#fff
    classDef plat fill:#8250df,stroke:#6639ba,color:#fff
    classDef planned fill:none,stroke:#8b949e,stroke-dasharray:5 5
    classDef zone fill:none,stroke:#8b949e

    subgraph public ["Public internet"]
        cf["Cloudflare<br/>DNS + Tunnel"]:::ext
        ts["Tailscale<br/>tailnet"]:::ext
    end

    subgraph home ["Home network - 10.10.16.0/20"]
        router["Router and DNS<br/>10.10.31.254"]:::net
        switch["LAN switch"]:::net
        pi["Raspberry Pi<br/>Pi-hole, netboot<br/>planned"]:::planned

        subgraph cluster ["HomeCloud cluster"]
            cp["Control plane<br/>talos-tgu-9aw<br/>10.10.17.5"]:::plat
            worker["Worker<br/>talos-ztk-5fl<br/>10.10.27.254"]:::plat
            vip["API VIP<br/>k8s.nulcell.com<br/>10.10.25.25"]:::plat
            lb["Cilium L2 pool<br/>10.10.20.0-254"]:::net
            gwi["Gateway internal<br/>10.10.20.2"]:::net
            gwe["Gateway external<br/>10.10.20.6"]:::net
        end
    end

    cf <-->|outbound tunnel| home
    ts <-->|WireGuard| home
    router --- switch
    switch --- cp
    switch --- worker
    switch -.- pi
    cp -->|holds| vip
    cp -->|announces| lb
    worker -->|announces| lb
    lb --> gwi
    lb --> gwe

    class public,home,cluster zone
```

### Request paths

Public apps enter through the tunnel. Everything else resolves to a private Gateway IP, so it only works from the LAN or the tailnet.

```mermaid
---
config:
  elk:
    considerModelOrder: NODES_AND_EDGES
    forceNodeModelOrder: true
    layeringStrategy: LONGEST_PATH_SOURCE
---
flowchart TB
    accTitle: Request paths
    accDescr: Internet requests go through Cloudflare and cloudflared. LAN and tailnet requests go straight to a Gateway IP.
    classDef ext fill:#57606a,stroke:#424a53,color:#fff
    classDef net fill:#0969da,stroke:#0550ae,color:#fff
    classDef app fill:#bf3989,stroke:#99286e,color:#fff

    inet(["Internet user"]):::ext
    lan(["LAN device"]):::ext
    tail(["Tailnet device"]):::ext

    cf["Cloudflare edge<br/>public TLS"]:::ext
    sr["Tailscale subnet router<br/>10.10.16.0/20"]:::net
    cfd["cloudflared<br/>DaemonSet"]:::net
    gwe["Gateway external<br/>10.10.20.6"]:::net
    gwi["Gateway internal<br/>10.10.20.2"]:::net

    direct["No Gateway<br/>recipes, gym"]:::app
    pub["Public apps<br/>nulcell.com, auth, budget,<br/>workflow, status"]:::app
    priv["Private apps<br/>jellyfin, seerr, the arr apps,<br/>qbittorrent, budget-api"]:::app
    admin["Admin UIs<br/>argocd, grafana, longhorn,<br/>headlamp, falcosidekick"]:::app

    inet p1@--> cf
    lan -->|private IP from DNS| gwe
    lan --> gwi
    tail --> sr
    cf p2@-->|tunnel| cfd
    sr --> gwe
    sr --> gwi
    cfd -->|ClusterIP| direct
    cfd p3@-->|origin hostname| gwe
    gwe p4@--> pub
    gwe --> priv
    gwi --> admin

    p1@{ animate: true }
    p2@{ animate: true }
    p3@{ animate: true }
    p4@{ animate: true }
```

Both Gateways terminate the same `*.nulcell.com` / `*.external.nulcell.com` certificate. cloudflared only forwards the hostnames it lists, so the private apps on `external` stay unpublished. The subnet router is a Tailscale `Connector` in [`gitops/operators/tailscale/subnet-router.yaml`](gitops/operators/tailscale/subnet-router.yaml).

### Metrics, logs and alerts

```mermaid
---
config:
  elk:
    considerModelOrder: NODES_AND_EDGES
    forceNodeModelOrder: true
    layeringStrategy: LONGEST_PATH_SOURCE
---
flowchart TB
    accTitle: Observability data flow
    accDescr: Metrics flow to Prometheus, application logs through Alloy to Loki, and both end in Grafana. Alerts go to Alertmanager.
    classDef plat fill:#8250df,stroke:#6639ba,color:#fff
    classDef app fill:#bf3989,stroke:#99286e,color:#fff
    classDef obs fill:#9a6700,stroke:#7d4e00,color:#fff
    classDef sec fill:#cf222e,stroke:#a40e26,color:#fff

    gatus["Gatus<br/>probes hosted URLs"]:::app
    targets["Platform and apps<br/>ServiceMonitors, PodMonitors, etcd"]:::plat
    pods["App pods<br/>stdout logs"]:::app
    falco["Falcosidekick<br/>priority >= error"]:::sec

    prom[("Prometheus<br/>30 days")]:::obs
    alloy["Grafana Alloy<br/>skips system namespaces"]:::obs
    loki[("Loki<br/>7 days")]:::obs
    am["Alertmanager"]:::obs
    graf["Grafana<br/>grafana.nulcell.com"]:::obs

    gatus -->|uptime metrics| prom
    targets -->|scraped| prom
    pods -->|Kubernetes API| alloy
    alloy -->|push| loki
    prom -->|firing rules| am
    falco -->|alerts| am
    prom --> graf
    loki --> graf
```
