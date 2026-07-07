# margo-lab — Harvester-ready 3-node Rancher + Ignition edge image

A 3-node SUSE Linux Micro 6.2 image (x86_64) built with [Edge Image Builder](https://github.com/suse-edge/edge-image-builder). Boots into a k3s cluster running Rancher, Ignition (Inductive Automation), Longhorn, and CloudNativePG, fronted by MetalLB + Traefik and terminated with a wildcard Let's Encrypt cert for `*.nublarranch.com`.

Targeted at **SUSE Harvester** (x86_64 HCI). Sibling variant of the aarch64 UTM-flavored `rancher-3node` lab.

---

## Address plan

| Role | DNS | IP |
|---|---|---|
| Rancher UI (ingress) | `margo-rancher.nublarranch.com` | 172.22.254.201 |
| Ignition UI (ingress) | `ignition.nublarranch.com` | 172.22.254.201 |
| Kubernetes API VIP | `margo-rancher-api.nublarranch.com` | 172.22.254.200 |
| CNPG external LB | *(no DNS)* | 172.22.254.202 |
| node1 | `node1.nublarranch.com` | 172.22.254.150 |
| node2 | `node2.nublarranch.com` | 172.22.254.151 |
| node3 | `node3.nublarranch.com` | 172.22.254.152 |
| Gateway + DNS | | 172.22.254.253 |
| Subnet mask | | 255.255.0.0 (/16) |

**DNS is out of scope for the image.** Your DNS server must resolve the four hostnames above to their listed IPs before Rancher/Ignition are usable via HTTPS. Rancher and Ignition share the ingress VIP; Traefik dispatches by `Host:` header.

---

## Prerequisites

- **SL Micro x86_64 base ISO** — download `SL-Micro.x86_64-6.2-Default-SelfInstall-GM.install.iso` from https://www.suse.com/download/sle-micro/. Create `base-images/` and drop it there (the directory is gitignored at the repo root, so it will not exist in a fresh checkout: `mkdir base-images && mv ~/Downloads/SL-Micro.x86_64-6.2-Default-SelfInstall-GM.install.iso base-images/`).
- **Wildcard cert** — Let's Encrypt-style layout at `~/workspace/certs/live/nublarranch.com/` with `fullchain.pem` and `privkey.pem`. Override with `CERT_DIR=/some/path` if elsewhere.
- **Podman** on the build host.
- **Harvester** cluster to receive the ISO.

---

## Build

```bash
cd margo-lab

# 1. Generate the TLS secret manifest (writes 99-tls-secrets.yaml, gitignored)
./scripts/generate-tls-secrets.sh

# 2. Build the ISO
podman run --privileged --rm -it \
  -v $(pwd):/eib \
  registry.suse.com/edge/3.5/edge-image-builder:1.3.2 \
  build --definition-file eib-config.yaml
```

Output: `margo-lab-x86_64-6.2.iso`.

Rebuild the secret whenever the cert rotates: `./scripts/generate-tls-secrets.sh --force`.

---

## Deploy to Harvester

1. Upload `margo-lab-x86_64-6.2.iso` as an **image** in Harvester (Images → Create → File).
2. Create **3 VMs**, one per node. Recommended per VM: 4 vCPU / 8 GB RAM / 60 GB disk.
3. In each VM's *Advanced Options → Network*, ensure the interface presents as `eth0` on the target VLAN — the network config binds by interface name, not MAC, so MAC pinning is not required.
4. Attach the ISO as boot media. Power on.
5. Combustion self-installs to `/dev/sda`, reboots, then k3s + Helm charts converge over the next 10–20 minutes.

On first boot the initializer (`node1`) writes the k3s kubeconfig. Once up:

```bash
ssh root@172.22.254.150
kubectl get nodes                       # 3 Ready
kubectl -n cattle-system get pods       # Rancher
kubectl -n ia-igntion get pods          # Ignition
kubectl -n metallb-system get ipaddresspools
```

Rancher: https://margo-rancher.nublarranch.com — bootstrap password `foobar`.

---

## What's in the image

| Layer | What it is |
|---|---|
| OS | SL Micro 6.2 (immutable, transactional) |
| Kubernetes | k3s v1.34.8+k3s1 (3 servers, HA via `apiVIP`) |
| Ingress | Traefik (k3s default) + MetalLB L2 |
| Storage | Longhorn (2 replicas via `longhorn-replicated-2` StorageClass) |
| DB | CloudNativePG operator + a `suse-psql` 3-instance cluster in `db-production` |
| Cluster mgmt | Rancher 2.13.2 |
| MES/SCADA lab | Inductive Automation Ignition |
| Rancher AI | rancher-ai + rancher-ai-ui *(placeholder ollama URL — will not converge until fixed)* |

---

## TLS wiring

- `scripts/generate-tls-secrets.sh` reads the wildcard cert and emits `kubernetes/manifests/99-tls-secrets.yaml` with two `kubernetes.io/tls` Secrets:
  - `cattle-system/tls-rancher-ingress` — consumed by Rancher because `rancher.yaml` sets `ingress.tls.source: secret`.
  - `ia-igntion/tls-ignition-ingress` — referenced in `ia-ignition.yaml` under `ingress.tls.secretName`.
- Both namespaces are pre-created via `00-namespaces.yaml` so the secret manifest applies cleanly before the Helm releases install.
- The generated file is in `.gitignore` — the private key never lands in git.

---

## Caveats

- **Rancher bootstrap password stays `"foobar"`.** Rotate immediately after first login in real deployments.
- **k3s token stays `foobar`.** Same story.
- **`rancheragentai.yaml` references `<ip-ollama-api>`.** The AI agent Deployment will not become Ready until you point it at a real Ollama endpoint (edit the ConfigMap or re-render the chart).
- **Ignition chart TLS key names are best-effort.** If the chart schema uses different keys under `ingress.tls`, `helm install` will surface it — adjust and rebuild.
- **`installDevice: /dev/sda`.** Correct for Harvester's default SCSI presentation. If a specific VM uses virtio-blk (`/dev/vda`), tweak `eib-config.yaml` for that build.
- **No secondary DNS.** Only `172.22.254.253` is listed; if that resolver is down, the nodes cannot resolve anything, including registries needed to pull images that aren't in the embedded artifact registry.
