# homelab-omni-proxmox

This is the Git repo behind my home Kubernetes cluster: three
[Talos Linux](https://www.talos.dev/) VMs on Proxmox, managed with
[Sidero Omni](https://github.com/siderolabs/omni) and [Flux](https://fluxcd.io/).

I keep it public for two reasons. It's my own documentation, so I can work out what I
did six months later, and it might save you some time if you're building something
similar. Take whatever is useful. If you want to run the whole thing, start with
[Using this for your own cluster](#using-this-for-your-own-cluster).

Talos has no shell, SSH or package manager, so the machines are managed through Omni.
Everything inside the cluster comes from this repo: I push a commit and Flux applies it.

| | |
| --- | --- |
| **Hypervisor** | Proxmox VE 9.3 |
| **OS** | Talos Linux v1.14.1 |
| **Kubernetes** | v1.37.0 |
| **Machine management** | Sidero Omni, self-hosted |
| **GitOps** | Flux |
| **Networking** | Cilium, including load balancing and kube-proxy replacement |
| **Storage** | TrueNAS over iSCSI, using democratic-csi |
| **Secrets** | SOPS and age |
| **Updates** | Renovate |
| **Monitoring** | Uptime Kuma, Gatus, Hubble, and Flux alerts through ntfy |

Versions were last checked in December 2026. Chart and image versions are pinned in the
manifests, so look there for the current ones.

![Sidero Omni home page showing talos-cluster-1 healthy, with three connected machines all allocated to the cluster](docs/images/sidero-omni.png)

## Contents

- [The cluster](#the-cluster)
- [Repository layout](#repository-layout)
- [Apps and addresses](#apps-and-addresses)
- [Networking](#networking)
- [Storage](#storage)
- [Secrets](#secrets)
- [App notes](#app-notes)
- [Updates and alerts](#updates-and-alerts)
- [Using this for your own cluster](#using-this-for-your-own-cluster)
- [Operations](#operations)
- [Still to do](#still-to-do)
- [License](#license)

## The cluster

| Node | IP | Proxmox host | vCPU | RAM | Disk |
| --- | --- | --- | --- | --- | --- |
| talos-3z8-t6d | 192.168.0.77 | pve-lenovo-01 | 4 | 16 GB | 60 GB |
| talos-05t-4cw | 192.168.0.78 | pve-dell-02 | 4 | 16 GB | 60 GB |
| talos-kpw-03n | 192.168.0.79 | pve-dell-01 | 4 | 16 GB | 60 GB |

All three nodes are control planes and also run the apps. There are no separate
workers. etcd needs two of the three nodes up, so I can lose one but not two.

Omni picks the node names and changes them if a machine is reprovisioned, so don't pin
anything to a node by name. Use labels.

The IPs are static. Each one is set by an Omni config patch (`500-static-ip-77`, `-78`
and `-79`) instead of a DHCP reservation:

```yaml
machine:
  network:
    interfaces:
      - interface: eth0
        dhcp: false
        addresses: ["192.168.0.78/24"]
        routes:
          - network: 0.0.0.0/0
            gateway: 192.168.0.1
    nameservers: ["192.168.0.1"]
```

The label `omni.sidero.dev/machine: <machine-uuid>` limits a patch to one machine. Check
where a patch will land with `omnictl get clustermachineconfigpatch <uuid>` before you
apply it. Get the scope wrong and every node ends up with the same address.

### Turn off memory ballooning

Memory ballooning is off for these VMs and needs to stay off. The kubelet reads the
node's memory once, at startup. If the balloon is partly inflated at that moment, the
node reports too little memory until its next reboot. Proxmox can also take back memory
the kubelet thinks it has, and the result is OOM kills with no obvious cause.

After changing a VM's memory, reboot it and check that these two agree:

```sh
kubectl get nodes -o custom-columns=NAME:.metadata.name,CAPACITY:.status.capacity.memory
talosctl -n <ip> memory
```

## Repository layout

```text
clusters/talos-cluster-1/     Where Flux starts; points at the folders below
infrastructure/controllers/   Cilium, democratic-csi, descheduler, local-path-provisioner, metrics-server
infrastructure/configs/       Load balancer address pool and Flux alerts
apps/talos-cluster-1/         The apps, one folder each
scripts/truenas-maintenance/  Stops and restores the apps around a TrueNAS reboot
k9s/                          Optional k9s aliases, not deployed
```

Flux applies `infrastructure/controllers` first. `infrastructure/configs` and `apps`
wait until that succeeds.

## Apps and addresses

| App | What it does | LAN address | Hostname |
| --- | --- | --- | --- |
| [Homepage](https://gethomepage.dev/) | Dashboard | 192.168.0.15:3000 | `k8s` |
| [Hubble UI](https://github.com/cilium/hubble-ui) | Shows network traffic between pods | 192.168.0.16 | none |
| [linkding](https://github.com/sissbruecker/linkding) | Bookmarks | 192.168.0.17:9090 | `links` |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Uptime monitoring | 192.168.0.18:3001 | `uptimecluster` |
| [Termix](https://github.com/Termix-SSH/Termix) | SSH in the browser | 192.168.0.19:8080 | `termix` |
| [SearXNG](https://github.com/searxng/searxng) | Private metasearch | 192.168.0.20:8080 | `search` |
| [ConvertX](https://github.com/C4illin/ConvertX) | File conversion | 192.168.0.21:3000 | `convertx` |
| smart-paywall-proxy | Article reader proxy | 192.168.0.22:3000 | `bypass` |
| [Vaultwarden](https://github.com/dani-garcia/vaultwarden) | Passwords | 192.168.0.23 | `vaultwarden` |
| [BentoPDF](https://github.com/alam00000/bentopdf) | PDF tools | 192.168.0.24:8080 | `bentopdf` |
| [IT-Tools](https://github.com/CorentinTh/it-tools) | Developer utilities | 192.168.0.25:8080 | `it-tools` |
| [Vikunja](https://vikunja.io/) | Tasks and projects | 192.168.0.26:3456 | `vikunja` |
| [Gatus](https://github.com/TwiN/gatus) | Status page | 192.168.0.27:8080 | `gatus` |
| [Excalidraw](https://github.com/excalidraw/excalidraw) | Whiteboard | 192.168.0.28:8080 | `excalidraw` |

Hostnames are under `home.fullstackchef.dev`, so Vikunja is
`vikunja.home.fullstackchef.dev`. They only resolve on my LAN. 192.168.0.29 to .34 are
free for new apps.

`homepage.home.fullstackchef.dev` is an older Homepage that runs outside the cluster.
The one in this repo is `k8s.home.fullstackchef.dev`.

## Networking

```text
  Browser on the LAN
         |
         |  local DNS sends *.home.fullstackchef.dev to Traefik
         v
  Traefik (LXC on Proxmox, handles HTTPS)
         |
         v
  Cilium load balancer IPs, 192.168.0.15 to .34
         |
         v
  Pods on the three Talos nodes
```

Traefik runs outside the cluster and was here first, so there's no ingress controller
inside. Each app gets a fixed LAN IP and Traefik forwards to it.

### Cilium

Cilium replaces both the default Talos CNI and kube-proxy. Talos has to be told not to
install either one, which I do with an Omni config patch:

```yaml
cluster:
  network:
    cni:
      name: none
  proxy:
    disabled: true
```

Cilium talks to the API server at `localhost:7445`. That's KubePrism, a small load
balancer Talos runs on every node. It works before any pod networking exists, so Cilium
can start without needing the network it's about to provide.

### Load balancer IPs

192.168.0.15 to .34 is outside my router's DHCP range and reserved for the cluster. The
pool is defined in [cilium-l2.yaml](infrastructure/configs/cilium-l2.yaml). One node
answers ARP for each address, and another takes over if that node goes down.

To give an app a fixed address, annotate its Service:

```yaml
annotations:
  io.cilium/lb-ipam-ips: "192.168.0.29"
```

Announcements are limited to interfaces matching `^eth[0-9]+$`. That keeps them off
`siderolink`, the WireGuard tunnel Omni uses to manage the nodes.

### Publishing an app through Traefik

Traefik reads every file in `/etc/traefik/conf.d/`. I give each new app its own file.
This is the one for the cluster's Homepage:

```yaml
http:
  routers:
    k8s-homepage:
      rule: "Host(`k8s.home.fullstackchef.dev`)"
      entryPoints: [websecure]
      service: k8s-homepage
      tls:
        certResolver: letsencrypt
  services:
    k8s-homepage:
      loadBalancer:
        servers:
          - url: "http://192.168.0.15:3000"
```

One broken file stops Traefik from loading any of them. If it's already running, it
keeps the last good config, but restart it in that state and every route is gone. Check
the file first:

```sh
python3 -c "import yaml; yaml.safe_load(open('/etc/traefik/conf.d/k8s-homepage.yml'))"
```

Some apps also need to be told their public hostname. Homepage and linkding both do, and
they're covered in [App notes](#app-notes).

## Storage

App data lives on TrueNAS.
[democratic-csi](https://github.com/democratic-csi/democratic-csi) creates an iSCSI
volume for each claim that uses the `truenas-iscsi` storage class. The volumes aren't
tied to a node, so when a pod moves, its data goes with it.

A few things to know before you use it:

- **Deleting a claim deletes the data.** The reclaim policy is `Delete`, so the volume
  on TrueNAS goes too. I declare claims in each app's `storage.yaml` instead of letting
  a Helm chart create them, so reinstalling a chart can't take the data with it.
- **There's no default storage class.** Every claim has to name the one it wants.
- **Only one pod should use a volume at a time.** Most of these apps use SQLite, which
  can be corrupted by two writers. Set the Deployment strategy to `Recreate` so the old
  pod stops before the new one starts. Some charts default to `RollingUpdate`, so check.
- **Stay on TrueNAS 25.10 or older.** The driver version used here needs an API that
  newer releases remove. The details are in the
  [democratic-csi HelmRelease](infrastructure/controllers/democratic-csi/helmrelease.yaml).
- **If TrueNAS goes down, so do most of the apps.** Follow
  [TrueNAS maintenance](#truenas-maintenance) before you reboot it.

The Talos nodes need the `siderolabs/iscsi-tools` extension, which I added in the Omni
UI. democratic-csi also needs a few Talos-specific paths that differ from its own docs.
Those are commented in the HelmRelease too.

### Local storage

There's also a `local-path` storage class from
[local-path-provisioner](https://github.com/rancher/local-path-provisioner). It makes a
folder on one node's disk. No app uses it at the moment, but it's handy for scratch data
you can afford to lose.

- The pod is stuck on the node that holds the folder. If that node is down, the pod
  waits for it.
- Volumes live in `/var/local-path-provisioner`, because most of the Talos filesystem is
  read-only. `/var` survives reboots and upgrades, but not a `talosctl reset` or a
  reprovision from Omni.
- Deleting a claim leaves the folder behind, so you have to clean it up yourself.
- A claim sits in `Pending` until a pod uses it. That's normal.

### Pod Security

Talos enforces the `baseline` Pod Security profile, which blocks `hostPath` volumes.
Both storage provisioners need them, so their namespaces are exempt:

```yaml
metadata:
  name: local-path-storage
  labels:
    pod-security.kubernetes.io/enforce: privileged
```

Apps that use the volumes don't need the exemption.

## Secrets

Secrets are encrypted with [SOPS](https://github.com/getsops/sops) and
[age](https://github.com/FiloSottile/age), then decrypted by Flux inside the cluster.
Only the values are encrypted. Names and keys stay readable, so diffs still make sense.

`.sops.yaml` applies to any file ending in `.sops.yaml`:

```sh
export SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt

sops --encrypt --in-place apps/talos-cluster-1/foo/credentials.sops.yaml   # encrypt a new file
sops apps/talos-cluster-1/foo/credentials.sops.yaml                        # edit it later
```

Encrypt the file before you commit it. If a password ever gets pushed unencrypted, change
it, because deleting the commit isn't enough.

Back up the age private key somewhere safe. If you lose it, nobody can decrypt these
files, including you.

## App notes

### Homepage

The dashboard is configured in its
[HelmRelease](apps/talos-cluster-1/homepage/helmrelease.yaml). I add apps to it by hand.
Homepage can discover them from `Ingress`, `IngressRoute` and `HTTPRoute` objects, but
not from plain Services, and this cluster only has Services.

It also rejects any hostname it doesn't know. When you add or change one, update
`HOMEPAGE_ALLOWED_HOSTS` as well as Traefik.

The Helm chart is well behind the app: chart 2.1.0 is the latest and still installs
Homepage v1.2.0. I pin the image version separately to get a current release.

### linkding

I picked linkding over [karakeep](https://karakeep.app/) because it's one container and
one SQLite file. karakeep also needs a search engine and a headless browser, and I don't
need page archiving enough to run those.

- **Login fails with "CSRF verification failed".** Set `LD_CSRF_TRUSTED_ORIGINS` to the
  full public URL, including `https://`. The page loads fine without it, which makes
  this one annoying to track down.
- **Changing the admin password.** The username and password in `superuser.sops.yaml`
  are only used the first time linkding starts. After that, change the password in the
  web UI and update the file to match.

### Uptime Kuma and Gatus

Both watch the same services. Uptime Kuma's monitors are JSON files in
[monitors](apps/talos-cluster-1/uptime-kuma/monitors), and AutoKuma creates them in Kuma.
A second AutoKuma copies them to another Uptime Kuma outside the cluster, so something
is still watching if the cluster goes down. Gatus reads its checks from
[config.yaml](apps/talos-cluster-1/gatus/config.yaml).

A new monitor file also has to be listed in Uptime Kuma's `kustomization.yaml`.

### metrics-server

It runs with `--kubelet-insecure-tls`, because it can't verify the kubelet certificates
Talos uses by default. I'm fine with that on my own LAN. The proper fix is to turn on
kubelet certificate rotation and run something to approve the certificates.

## Updates and alerts

[Renovate](https://docs.renovatebot.com/) checks for new chart and image versions on
Monday mornings and opens pull requests.

| Update | What happens |
| --- | --- |
| Patch releases | Merged automatically after 3 days |
| Minor and major releases | I review and merge them |
| Cilium and local-path-provisioner | Never merged automatically, and held for 7 days |
| Flux itself | Ignored by Renovate; upgrade it by running `flux bootstrap` again |

Cilium gets extra care because a bad upgrade can take down the whole cluster's network.

Renovate can't see an image version set inside Helm values unless you mark it:

```yaml
image:
  # renovate: image=ghcr.io/gethomepage/homepage
  tag: v2.11.0
```

Flux sends failures and completed changes to my phone through [ntfy](https://ntfy.sh/).
It can't watch every namespace with a wildcard, so add new ones to both alerts in
[alerts.yaml](infrastructure/configs/flux-notifications/alerts.yaml).

## Using this for your own cluster

You can copy a single app folder and adapt it, or use the whole repo as a starting
point. For the whole repo you'll need:

- three Talos machines in Omni, or Talos managed some other way
- a TrueNAS server, or a different storage driver
- a reverse proxy, if you want hostnames and HTTPS
- `kubectl`, `helm`, `flux`, `sops`, `age` and [yq](https://github.com/mikefarah/yq)

### 1. Make it yours

Fork the repo, then change these first:

- **Secrets.** You can't decrypt mine. Create a key with `age-keygen`, put the public
  half in `.sops.yaml`, and replace every file that `git ls-files '*.sops.yaml'` lists.
- **IP addresses.** Pick a range outside your DHCP pool. Find mine with
  `git grep -nF '192.168.0.'`.
- **Hostnames.** Find mine with `git grep -n 'fullstackchef.dev'`.
- **Apps.** Remove any you don't want from
  [kustomization.yaml](apps/talos-cluster-1/kustomization.yaml).
- **Monitors.** Both Uptime Kuma and Gatus are set up to check my hardware. You'll also
  want to remove `autokuma-lenovo1`, which points at my second Uptime Kuma.

### 2. Prepare Talos

Create the cluster with the CNI and kube-proxy patch from [Cilium](#cilium) and the
`siderolabs/iscsi-tools` extension. The nodes will stay `NotReady` until Cilium is
installed.

### 3. Install Cilium by hand

Flux normally manages Cilium, but Flux can't start without a network. Install it once
with the same values, and Flux takes over the release later:

```sh
yq '.spec.values' infrastructure/controllers/cilium/helmrelease.yaml > /tmp/cilium-values.yaml

helm repo add cilium https://helm.cilium.io/
helm install cilium cilium/cilium --namespace kube-system \
  --version "$(yq '.spec.chart.spec.version' infrastructure/controllers/cilium/helmrelease.yaml)" \
  --values /tmp/cilium-values.yaml
```

### 4. Start Flux

```sh
export GITHUB_TOKEN=<token-with-repo-access>

flux bootstrap github \
  --owner=<your-github-user> --repository=<your-repo> \
  --branch=main --path=./clusters/talos-cluster-1 \
  --personal --private=false

# lets Flux decrypt the secrets
kubectl -n flux-system create secret generic sops-age \
  --from-file=age.agekey=$HOME/.config/sops/age/keys.txt
```

Flux will report errors until the second command has run, then retry on its own. Watch
it with `flux get kustomizations --watch`.

Careful with that GitHub token. When I revoked mine, GitHub also removed the deploy key
Flux had created with it, and syncing stopped without any obvious error.

## Operations

### Quick health check

```sh
kubectl get nodes
flux get all -A
kubectl get pods -A
kubectl top nodes
talosctl -n 192.168.0.77,192.168.0.78,192.168.0.79 etcd status
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg status --brief
```

### Node maintenance

Only take one node down at a time. With two down, etcd loses its majority and the
Kubernetes API stops working.

For each node:

```sh
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
talosctl -n <ip> shutdown
# do the work, then power it back on
kubectl uncordon <node>
```

A node can say `Ready` before etcd has caught up. Before you start on the next one, run
`talosctl -n 192.168.0.77,192.168.0.78,192.168.0.79 etcd status` and make sure all three
show about the same `RAFT INDEX` and no errors.

#### Updating Proxmox

I restart the hosts in this order, finishing each one before starting the next:

| Order | Proxmox host | Talos node |
| --- | --- | --- |
| 1 | pve-dell-02 | 192.168.0.78 |
| 2 | pve-dell-01 | 192.168.0.79 |
| 3 | pve-lenovo-01 | 192.168.0.77 |

pve-lenovo-01 goes last because it also runs Omni, and `kubectl` goes through Omni. While
that host is down, I can't check on the cluster. If a VM has moved, go by where it runs
now.

Proxmox has its own quorum too. If too many hosts are down at once, the ones that come
back won't start their VMs.

#### Updating Talos, Kubernetes or Omni

- **Talos and Kubernetes:** start the upgrade in Omni. It handles the nodes one at a
  time, so there's no order to work out. Leave the Proxmox hosts alone until it's done.
- **Omni:** back it up first. The cluster keeps running while Omni is down, but you
  can't use `kubectl`. Don't update it halfway through a Talos or Kubernetes upgrade.

### Keeping apps spread out

Kubernetes chooses a node when a pod starts and never moves it later. After a round of
restarts, most of the apps end up on whichever node came back first.

The [descheduler](https://github.com/kubernetes-sigs/descheduler) runs at 04:30 every
night to fix that. If one node has far more pods than the others, it restarts up to 8 of
them so they can land somewhere else. Each of those apps is briefly down while it moves.

### TrueNAS maintenance

Don't reboot TrueNAS while the apps are running. It takes about three minutes to come
back, but the nodes only wait two for a lost iSCSI connection. After that the volumes
turn read-only. The apps still look healthy but can't save anything until their pods are
deleted. I found this out by rebooting it twice in one day.

These scripts stop the apps first and bring them back afterwards:

```sh
bash scripts/truenas-maintenance/pre-reboot.sh
# reboot TrueNAS, or the Proxmox host it runs on
bash scripts/truenas-maintenance/post-reboot.sh
```

They find the affected apps on their own and pause Flux so it doesn't restart them early.
Use `--dry-run` with either one to see what it would do. The defaults are for my setup,
so set `KUBE_CONTEXT` and `TRUENAS_HOST` for yours.

After an unexpected outage, check the volumes with `post-reboot.sh --check-only`. If one
is `READ-ONLY`, take a snapshot of it in TrueNAS, then delete the pod so it mounts again.

### Changing a node's IP

Edit the node's `500-static-ip-*` patch in Omni and apply it. Talos reboots with the new
address and updates etcd itself. Expect two or three minutes of `NotReady`, and do one
node at a time.

Two things can keep using the old address, so check both afterwards.

**Cilium's node list.** If it's stale, traffic between nodes breaks. Some apps still
work, because their pod happens to be on the node answering for that IP, so it looks like
a problem with one app.

```sh
kubectl get ciliumnodes -o custom-columns=NAME:.metadata.name,ADDRESSES:.spec.addresses[*].ip
kubectl -n kube-system rollout restart ds/cilium   # if an address is wrong
```

**The API server addresses inside the cluster.** If these are stale, some requests from
pods fail and others work. You won't notice from `kubectl`, because it goes through Omni.
They're corrected the next time an API server restarts.

```sh
kubectl get endpointslices -n default -l kubernetes.io/service-name=kubernetes
```

### k9s

[k9s](https://k9scli.io/) is a terminal UI for Kubernetes and a nice way to watch Flux
work. Copy [k9s/aliases.yaml](k9s/aliases.yaml) into its config folder (`k9s info` shows
where that is) to get these shortcuts:

| Alias | Shows |
| --- | --- |
| `:ks` | Flux Kustomizations |
| `:hr`, `:hrepo`, `:hchart` | Helm releases, repositories and charts |
| `:grepo` | Git repositories |
| `:cnode` | Cilium's node list |
| `:lbpool`, `:l2pol` | Load balancer pool and announcement policy |
| `:cep`, `:cnp` | Cilium endpoints and network policies |

If `KUBECONFIG` is set, k9s only sees the clusters in that file.

## Still to do

- [ ] Scheduled etcd backups in Omni
- [ ] Prometheus and Grafana, with Cilium and Hubble metrics
- [ ] Gateway API through Cilium, which would also let Homepage discover apps
- [ ] An NFS storage class, if something ever needs a shared volume

## License

[MIT](LICENSE). Copy, change and reuse anything here. It comes with no warranty, so read
through a manifest before you run it on your own cluster.
