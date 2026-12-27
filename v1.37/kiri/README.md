# Kiri Kubernetes Conformance (`v1.37`)

Reproducible instructions to deploy a two-node Kubernetes `v1.37.1+k3s1` cluster on **Kiri (`v0.3.4`)** and run the official CNCF Certified Kubernetes Conformance suite.

## Prerequisites

- macOS (Apple silicon or Intel), Linux, or Windows with **Kiri `v0.3.4`** installed from [https://runkiri.com/](https://runkiri.com/) (or `brew install --cask libracoder/kiri/kiri` on macOS).
- `kubectl` installed and on `PATH`.
- `sonobuoy` `v0.57.5` installed from [https://github.com/vmware-tanzu/sonobuoy/releases/tag/v0.57.5](https://github.com/vmware-tanzu/sonobuoy/releases/tag/v0.57.5).

## 1. Start the Kiri Kubernetes control-plane node (embedded etcd)

Enable embedded etcd (`--cluster-init`) so Kubernetes API chunking compaction semantics (`410 Gone` on expired continue tokens) match upstream etcd, then start Kiri's built-in Kubernetes cluster (`rancher/k3s:v1.37.1-k3s1`) and switch `kubectl` to the `kiri` context:

```sh
kiri k8s set --k3s-arg=--cluster-init
kiri k8s start --use
kubectl --context kiri get nodes -o wide
```

## 2. Join a second Kiri worker node

Official CNCF conformance requires at least two schedulable nodes. Join a second `rancher/k3s:v1.37.1-k3s1` agent node on Kiri's container network using the control plane's IP and node token:

```sh
SERVER_IP=$(kiri inspect kiri-k8s --format '{{.NetworkSettings.IPAddress}}')
TOKEN=$(kiri exec kiri-k8s cat /var/lib/rancher/k3s/server/node-token)

kiri run -d --name kiri-k8s-worker-1 --hostname kiri-worker-1 \
  --privileged \
  --tmpfs /run --tmpfs /var/run \
  -e "K3S_URL=https://${SERVER_IP}:6443" \
  -e "K3S_TOKEN=${TOKEN}" \
  rancher/k3s:v1.37.1-k3s1 agent
```

Wait until both nodes report `Ready`:

```sh
kubectl --context kiri get nodes -o wide
```

Expected output:

```text
NAME            STATUS   ROLES           AGE   VERSION        INTERNAL-IP   OS-IMAGE           CONTAINER-RUNTIME
kiri            Ready    control-plane   47s   v1.37.1+k3s1   172.17.0.3    K3s v1.37.1+k3s1   containerd://2.3.4-k3s1
kiri-worker-1   Ready    <none>          10s   v1.37.1+k3s1   172.17.0.4    K3s v1.37.1+k3s1   containerd://2.3.4-k3s1
```

## 3. Run the CNCF Certified Conformance suite

Run Sonobuoy in `certified-conformance` mode (executes all `[Conformance]` tests with no skips):

```sh
sonobuoy run \
  --context kiri \
  --plugin e2e \
  --plugin-env=e2e.E2E_EXTRA_ARGS="--ginkgo.v" \
  --mode=certified-conformance \
  --kubernetes-version=v1.37.1 \
  --wait
```

Check status and retrieve the unmodified results tarball:

```sh
sonobuoy status --context kiri
outfile=$(sonobuoy retrieve --context kiri)
mkdir -p ./results
tar -xzf "$outfile" -C ./results
sonobuoy results "$outfile"
```

The required submission artifacts are located at:

- `results/plugins/e2e/results/global/e2e.log`
- `results/plugins/e2e/results/global/junit_01.xml`

## 4. Clean up

```sh
sonobuoy delete --context kiri --wait
kiri rm -f kiri-k8s-worker-1
kiri k8s delete
```
