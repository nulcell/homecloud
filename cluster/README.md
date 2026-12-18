# Cluster

Bring-up artifacts for the Talos Kubernetes cluster: machine configs and the imperative bootstrap of Cilium + ArgoCD. ArgoCD takes over from [`bootstrap/helmfile.yaml`](bootstrap/helmfile.yaml) onward - everything else lives at the repo root under [`/gitops/`](../gitops/) and [`/manifests/`](../manifests/).

## Stack

[Talos Linux](https://www.talos.dev/) and Kubernetes (versions in [`/.mise.toml`](../.mise.toml)), [Cilium](https://cilium.io/) (kube-proxy replacement, Gateway API, L2 announcements) and [Argo CD](https://argo-cd.readthedocs.io/) (versions in [`bootstrap/helmfile.yaml`](bootstrap/helmfile.yaml)). Everything else - storage, virtualization, certificates, secrets, observability, security - is GitOps; the component list is in the [root README](../README.md#whats-running).

## Topology phases

- **Phase 1 (current)** - 1 control plane that also runs workloads (its `NoSchedule` taint is removed in `cluster/talos/patches/controlplane.yaml`), 1 worker, Longhorn replica 2, etcd quorum 1.
- **Phase 2** - 3-node HA control plane. Jump straight from 1 → 3 (2-node etcd is worse than 1-node). Raise Longhorn default replicas to 3.
- **Phase 3** _(optional)_ - dedicated workers; restore the control-plane taint.

## Bootstrap order

Imperative seed, then ArgoCD:

1. Build a custom Talos image at [Image Factory](https://factory.talos.dev/) with `iscsi-tools`, `util-linux-tools`, matching microcode, `kata-containers`, and optional `amdgpu`. Detail in [docs/bootstrap.md §1](docs/bootstrap.md#1-build-a-custom-talos-image).
2. Boot → `mise run talos:render` → `talosctl apply-config` → `talosctl bootstrap`.
3. Apply Gateway API CRDs → install Cilium → seed the 1Password credential for External Secrets → install ArgoCD.
4. `mise run bootstrap` ([`bootstrap/helmfile.yaml`](bootstrap/helmfile.yaml)) finishes by applying [`/gitops/root/root-app.yaml`](../gitops/root/root-app.yaml). ArgoCD then reconciles the five ApplicationSets in [`/gitops/root/`](../gitops/root/).

```mermaid
---
config:
  sequence:
    actorMargin: 20
    width: 120
    mirrorActors: false
---
sequenceDiagram
    accTitle: Bootstrap order
    accDescr: Talos first, then helmfile installs Cilium and ArgoCD, then ArgoCD reconciles everything from Git.
    autonumber
    actor You
    participant H as helmfile
    participant K as Cluster
    participant A as ArgoCD
    participant G as GitHub

    rect rgba(130, 80, 223, 0.15)
        Note over You,K: Talos, by hand
        You->>K: talosctl apply-config, then bootstrap etcd
    end
    rect rgba(9, 105, 218, 0.15)
        Note over You,K: mise run bootstrap
        You->>H: start
        H->>K: Gateway API CRDs
        H->>K: Cilium, nodes go Ready
        H->>K: L2 pool and announcement policy
        H->>K: namespaces, 1Password credential
        H->>K: ArgoCD
        H->>K: root Application
    end
    rect rgba(26, 127, 55, 0.15)
        Note over K,G: GitOps from here on
        A->>G: read gitops/root
        loop waves 0, 5, 10, 15, 100
            A->>K: sync the layer, retry until healthy
        end
    end
```

Cilium and ArgoCD stay on Helm - their values in [`bootstrap/`](bootstrap/) are the source of truth for those two. Everything else (cert-manager, Longhorn, metrics-server, monitoring, gateways, workloads) is GitOps from day one.

## Key decisions

- Cilium replaces kube-proxy and provides Gateway API + L2 announcements. No MetalLB.
- Only Cilium and ArgoCD bootstrap imperatively; ArgoCD has no PV dependency so Longhorn comes up later via GitOps.
- Secrets come from 1Password through External Secrets. The one imperative step is the `onepassword-credentials` Secret, SOPS-encrypted in [`bootstrap/`](bootstrap/) and applied by a helmfile hook, because the `ClusterSecretStore` needs it on ESO's first reconcile. ArgoCD itself decrypts nothing - see [docs/argocd.md](docs/argocd.md#secrets).
- System extensions baked into the Talos image at install time - adding them later needs an OS upgrade.

## Layout

```mermaid
---
config:
  treeView:
    showIcons: true
---
treeView
    cluster/
        docs/
            bootstrap.md ## blank node to working cluster
            argocd.md ## GitOps layout, secrets, operating notes
            backup-restore.md ## S3 backups and restore drills
            shutdown.md ## full power-off and start
            upgrade.md ## Talos and Kubernetes upgrades
            terraform.md ## planned
        talos/
            schematic.yaml ## Image Factory schematic
            patches/ ## common.yaml (every node), controlplane.yaml
            generated/ ## talosctl base configs, gitignored
            secrets/ ## secret.yaml, etcd snapshots, gitignored
        bootstrap/
            helmfile.yaml ## mise run bootstrap, ends with the root Application
            namespaces.yaml
            onepassword-credentials.sops.yaml
            cilium-values.yaml
            cilium-l2.yaml
            argocd-values.yaml
```

## Docs

- [bootstrap.md](docs/bootstrap.md) - step-by-step from a blank node to a working cluster.
- [argocd.md](docs/argocd.md) - app-of-apps layout, secret wiring, operating notes.
- [backup-restore.md](docs/backup-restore.md) - Longhorn and Postgres backups to S3, restore drills.
- [shutdown.md](docs/shutdown.md) - graceful full shutdown and start.
- [upgrade.md](docs/upgrade.md) - Talos and Kubernetes upgrades: rules, pre-flight, steps, notes from past upgrades.
- [terraform.md](docs/terraform.md) - planned Terraform + Terragrunt replacement for Talos config and bootstrap.
- [talos/README.md](talos/README.md) - machine-config layout, render/apply workflow, where each file lives.

## Not here yet

- etcd backup (Longhorn and Postgres backups exist: [docs/backup-restore.md](docs/backup-restore.md)).
- Non-privileged GPU device plugin (Jellyfin currently reaches `/dev/dri` via `privileged: true` as a stopgap - see [`/gitops/apps/media-stack/values.yaml`](../gitops/apps/media-stack/values.yaml)).
- Terraform + Terragrunt for Talos + bootstrap - see [docs/terraform.md](docs/terraform.md).
