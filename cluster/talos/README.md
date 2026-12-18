# Talos

Machine-config patches for the Talos cluster. First install: [../docs/bootstrap.md](../docs/bootstrap.md). Talos and Kubernetes upgrades: [../docs/upgrade.md](../docs/upgrade.md).

## Layout

```mermaid
---
config:
  treeView:
    showIcons: true
---
treeView
    cluster/
        talos/
            schematic.yaml ## Image Factory schematic, gives SCHEMATIC_ID
            patches/
                common.yaml ## every node
                controlplane.yaml ## control plane only
            generated/ ## talosctl gen config base + talosconfig, gitignored
            secrets/ ## secret.yaml, etcd snapshots, gitignored
            controlplane-final.yaml ## rendered, gitignored
            worker-final.yaml ## rendered, gitignored
```

- `common.yaml`: DNS, NTP, kubelet, node IP, Longhorn user volume, iSCSI module, workload isolation.
- `controlplane.yaml`: certSANs, etcd, apiserver, controller-manager/scheduler, VIP, CNI/proxy off.

## From git to node

```mermaid
---
config:
  elk:
    considerModelOrder: NODES_AND_EDGES
    forceNodeModelOrder: true
    layeringStrategy: LONGEST_PATH_SOURCE
---
flowchart TB
    accTitle: Talos config flow
    accDescr: Patches, versions and the secrets bundle are rendered into node configs, dry-run, then applied worker first. Schematic changes need an upgrade.
    classDef ext fill:#57606a,stroke:#424a53,color:#fff
    classDef net fill:#0969da,stroke:#0550ae,color:#fff
    classDef plat fill:#8250df,stroke:#6639ba,color:#fff
    classDef data fill:#1a7f37,stroke:#116329,color:#fff

    op["1Password<br/>secret.yaml bundle"]:::ext
    patches["patches/*.yaml"]:::plat
    vers[".mise.toml<br/>Talos, Kubernetes versions"]:::plat
    schem["schematic.yaml<br/>extensions, kernel args"]:::plat

    render["talos:render<br/>generate, patch, validate"]:::net
    id["talos:schematic<br/>SCHEMATIC_ID"]:::net
    dry["apply-config dry run<br/>read the diff"]:::net
    up["talos:upgrade<br/>one node at a time"]:::net

    worker["Worker"]:::data
    cp["Control plane"]:::data

    op -->|talos:secrets| render
    patches --> render
    vers --> render
    schem --> id
    render --> dry
    id --> up
    dry -->|first| worker
    up -->|first| worker
    worker -->|healthy, then| cp
```

## What lives where

| What | Where |
| --- | --- |
| `patches/*.yaml`, versions + schematic (`.mise.toml`) | Git |
| `secrets/secret.yaml` - the bundle every cert and token derives from | 1Password (item `r4a42ogc32yp5gbtub476vxw6e`, section `secret`); `mise run talos:secrets` pulls it |
| `generated/`, `*-final.yaml` | Neither - `mise run talos:render` regenerates them; they embed secrets |
| `generated/talosconfig`, kubeconfig | Regenerate from the bundle (below) / `talosctl kubeconfig`; optionally keep talosconfig in 1Password |
| etcd snapshots | Off the laptop (e.g. the S3 backup bucket); with the bundle they hold every cluster secret |

## Image schematic

[`schematic.yaml`](schematic.yaml) defines the image (extensions, kernel args). Its Image Factory ID is `SCHEMATIC_ID` in `.mise.toml`, used by `talos:upgrade` and `talos:render`. After editing it:

```bash
mise run talos:schematic      # prints the ID - put it in SCHEMATIC_ID
mise run talos:render
mise run talos:upgrade $WORKER_IP && mise run talos:upgrade $CONTROLPLANE_IP   # extensions and kernel args only land through an upgrade
```

## Changing machine config

`$CONTROLPLANE_IP` / `$WORKER_IP` come from `.mise.toml`. Worker first, then the control plane.

1. **Render** after editing `patches/` (or bumping `TALOS_VERSION` / `KUBERNETES_VERSION`):

   ```bash
   mise run talos:render
   ```

2. **Save a rollback copy** of the live config (holds secrets - delete once settled):

   ```bash
   talosctl -n $WORKER_IP get mc v1alpha1 -o jsonpath='{.spec}' > cluster/talos/secrets/worker-rollback.yaml
   ```

3. **Dry run** and read the diff - only the intended changes should show:

   ```bash
   talosctl -n $WORKER_IP apply-config --file cluster/talos/worker-final.yaml --dry-run
   ```

4. **Apply** and check:

   ```bash
   talosctl -n $WORKER_IP apply-config --file cluster/talos/worker-final.yaml
   kubectl get nodes
   talosctl -n $WORKER_IP service kubelet
   ```

5. **Control plane**: steps 2-4 with `$CONTROLPLANE_IP` and `controlplane-final.yaml`. The API drops for a minute when kube-apiserver, controller-manager, scheduler or etcd restart.

Rollback: `talosctl -n <ip> apply-config --file cluster/talos/secrets/<role>-rollback.yaml`. Most changes apply without a reboot.

## talosctl client

```bash
talosctl gen config homecloud https://k8s.nulcell.com:6443 --with-secrets cluster/talos/secrets/secret.yaml \
  --output-types talosconfig --output-dir cluster/talos/generated --force
talosctl config merge cluster/talos/generated/talosconfig
talosctl config endpoints $CONTROLPLANE_IP --context homecloud   # Talos API is per node, not behind the VIP
talosctl config nodes $CONTROLPLANE_IP $WORKER_IP --context homecloud
talosctl kubeconfig --merge --force --nodes $CONTROLPLANE_IP
```

## Day-2

```bash
talosctl health --nodes $CONTROLPLANE_IP
talosctl dashboard -n <ip>
talosctl -n <ip> get links                  # NIC names
talosctl -n <ip> dmesg -f
mise run cluster:shutdown                   # full power-off, see ../docs/shutdown.md
mise run cluster:start
talosctl reset --nodes <ip> --graceful=false --reboot=true   # wipes the node
```
