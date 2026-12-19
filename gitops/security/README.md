# Security Stack

Wave 10. Two Applications: `sec-falco` (runtime detection, from [`falco/`](falco/)) and `sec-trivy` (posture scanning, from [`trivy/`](trivy/)).

```mermaid
---
config:
  elk:
    considerModelOrder: NODES_AND_EDGES
    forceNodeModelOrder: true
    layeringStrategy: LONGEST_PATH_SOURCE
---
flowchart TB
    accTitle: Security data flow
    accDescr: Syscalls and audit events reach Falco, whose alerts fan out through Falcosidekick. Trivy scans workloads and writes report resources.
    classDef ext fill:#57606a,stroke:#424a53,color:#fff
    classDef sec fill:#cf222e,stroke:#a40e26,color:#fff
    classDef obs fill:#9a6700,stroke:#7d4e00,color:#fff
    classDef plat fill:#8250df,stroke:#6639ba,color:#fff
    classDef planned fill:none,stroke:#8b949e,stroke-dasharray:5 5
    classDef zone fill:none,stroke:#8b949e

    subgraph detect ["Runtime detection - Falco"]
        sys["Syscalls<br/>modern eBPF"]:::ext
        meta["metacollector<br/>Kubernetes metadata"]:::ext
        audit["kube-apiserver<br/>audit log"]:::ext
        fb["Fluent Bit"]:::plat
        falco["Falco DaemonSet<br/>rules + plugins"]:::sec
        kick["Falcosidekick"]:::sec
        ui["Falcosidekick UI<br/>1 day"]:::obs
        talon["Falco Talon"]:::sec
        am["Alertmanager"]:::obs
        ev["Kubernetes Events"]:::obs

        sys --> falco
        meta -->|":45000"| falco
        audit -->|tail| fb
        fb -->|":9765/k8s-audit"| falco
        falco -->|"JSON :2801"| kick
        kick -->|">= warning"| ui
        kick -->|">= error"| talon
        kick -->|">= error"| am
        talon --> ev
    end

    subgraph posture ["Posture scanning - Trivy"]
        wl["Workloads, RBAC, nodes"]:::ext
        trivy["Trivy Operator<br/>scan jobs"]:::sec
        db["Trivy server<br/>vulnerability DB"]:::plat
        rep["Report CRDs"]:::sec
        head["Headlamp plugin"]:::obs
        prom["Prometheus"]:::obs

        wl --> trivy
        db -->|looked up by| trivy
        trivy --> rep
        trivy -->|ServiceMonitor| prom
        rep --> head
    end

    kyv["Kyverno<br/>planned"]:::planned

    detect ~~~ posture
    posture ~~~ kyv
    class detect,posture zone
```

## Falco

Runtime threat detection and automated response, split across two directories:

- [`gitops/operators/falco/`](../operators/falco/) (wave 5) installs the `falco-operator` chart and its CRDs into the `falco-operator` namespace.
- [`falco/`](falco/) (wave 10) holds the CRs the operator reconciles, plus the two components it does not manage.

### Detection

| Piece     | Where                                           | Notes                                                                                                                              |
| --------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Engine    | `Falco` CR in [`falco.yaml`](falco/falco.yaml)  | Operator defaults: modern eBPF driver, Prometheus metrics on `:8765`.                                                              |
| Config    | `Config` CR in [`falco.yaml`](falco/falco.yaml) | Merged into `/etc/falco/config.d`. JSON output, `http_output` to `falcosidekick:2801`, rule-mode captures.                         |
| Rules     | [`rules.yaml`](falco/rules.yaml)                | Upstream OCI rulesets, load order by priority: `falco-rules` (10), `falco-incubating-rules` (20), k8saudit.                        |
| Overrides | [`custom-rules.yaml`](falco/custom-rules.yaml)  | Priority 90, so it loads last. Appends `not` clauses that suppress known-good Talos/Cilium/containerd behaviour.                   |
| Plugins   | [`plugins.yaml`](falco/plugins.yaml)            | `container` and `k8smeta` for metadata, `k8saudit` for the audit stream, `json`. Pulled from OCI and auto-added to `load_plugins`. |

### Audit-log path

Talos writes the kube-apiserver audit log to `/var/log/audit/kube/kube-apiserver.log`. Falco cannot tail it directly, so a `fluent-bit` DaemonSet ([`fluentbit-values.yaml`](falco/fluentbit-values.yaml)) tails it and POSTs to the `falco-k8saudit-webhook` Service on `:9765/k8s-audit`, where the `k8saudit` plugin listens inside each Falco pod. fluent-bit is installed from its own chart in [`kustomization.yaml`](falco/kustomization.yaml) - the operator does not manage it.

### Routing and response

`Component` CRs in [`components.yaml`](falco/components.yaml):

- **falcosidekick** - fan-out. Forwards `priority >= error` to Alertmanager (`kps-alertmanager.monitoring:9093`, alerts expire after 48h) and to Falco Talon (`falco-talon:2803`).
- **falcosidekick-ui** - event browser at `falcosidekick.nulcell.com` ([`httproutes.yaml`](falco/httproutes.yaml), `internal` Gateway), 1-day TTL. Needs RediSearch, so the backing `redis-stack` StatefulSet is hand-rolled in `components.yaml` rather than left to the operator.
- **metacollector** - feeds Kubernetes metadata to the `k8smeta` plugin on `:45000`.

**Falco Talon** ([`talon-values.yaml`](falco/talon-values.yaml)) is installed from its own chart, again outside the operator. It currently runs the chart's default ruleset with `k8sevents` as the only notifier, so responses land as Kubernetes Events rather than mutating workloads.

Both Falco and falcosidekick are scraped via ServiceMonitors in [`monitoring.yaml`](falco/monitoring.yaml).

## Trivy Operator

[`trivy/`](trivy/) scans what is running and records the results as CRDs in each workload's namespace: vulnerability, config-audit, exposed-secret, RBAC and infra-assessment reports, plus cluster compliance reports (CIS, NSA, Pod Security baseline/restricted). It detects nothing at runtime and blocks nothing; Falco does the former, Kyverno will do the latter.

- **Server**: one built-in Trivy server (`trivy-server`, 5Gi Longhorn volume, not backed up) keeps the vulnerability DB; scan jobs are its clients, so they never race to initialise a local DB.
- **Scope**: every namespace except `kube-system`, `kube-public`, `kube-node-lease` and `trivy` itself.
- **Viewing**: the Trivy plugin in Headlamp, and Prometheus metrics through a ServiceMonitor (per-CVE metrics are off to keep cardinality down).
- **No SBOM reports**: `sbomGenerationEnabled` is off. They were ~100MB of etcd objects re-listed about every 10 minutes, a suspected cause of kube-apiserver memory swings.
- **Falco noise**: scan jobs pull images and the node collector mounts host paths, which trips Falco rules. Suppress the known-good ones in [`falco/custom-rules.yaml`](falco/custom-rules.yaml).

## Planned: Kyverno

Not deployed. Kyverno is the intended policy engine over OPA Gatekeeper - policies are Kubernetes YAML rather than Rego, it emits `PolicyReport` CRDs natively for a future Policy Reporter, and its mutate/generate rules can inject repo-wide defaults (imagePullSecrets, baseline network policies) instead of every chart repeating them.

When it lands it becomes a second directory here, `gitops/security/kyverno/`, picked up automatically by the `security` ApplicationSet at wave 10.
