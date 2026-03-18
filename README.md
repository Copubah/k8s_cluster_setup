# Kubernetes Cluster Setup with kubeadm

> Production-ready single/multi-node Kubernetes cluster on Debian/Ubuntu/Kali or RHEL-based systems.
> Container runtime: containerd | CNI: Calico | Version: v1.32 (latest stable)

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [System Preparation](#1-system-preparation)
3. [Install containerd](#2-install-and-configure-containerd)
4. [Install Kubernetes Components](#3-install-kubernetes-components)
5. [Initialize Control Plane](#4-initialize-the-control-plane)
6. [Configure kubectl](#5-configure-kubectl)
7. [Install Calico CNI](#6-install-calico-pod-network)
8. [Add Worker Nodes](#7-add-worker-nodes)
9. [Verification](#8-verification)
10. [Troubleshooting](#9-troubleshooting)

---

## Prerequisites

- Linux: Ubuntu 20.04+, Debian 11+, Kali 2022+, or RHEL/CentOS/Rocky 8+
- RAM: 2GB minimum per node (4GB recommended)
- CPU: 2 vCPUs minimum
- Full network connectivity between nodes
- Unique hostname, MAC address, and product_uuid per node
- Root or sudo access

---

## 1. System Preparation

> Run on ALL nodes (control plane + workers)

### 1a. Disable Swap

Kubernetes requires swap to be disabled. The kubelet will refuse to start if swap is active.

```bash
# Disable swap immediately
sudo swapoff -a

# Permanently disable swap by commenting out swap entries
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# Verify swap is off
free -h
# Swap line should show: 0B 0B 0B
```

### 1b. Load Required Kernel Modules

`overlay` is needed by containerd for layered filesystems.
`br_netfilter` enables iptables to see bridged traffic (required for pod networking).

```bash
# Load modules now
sudo modprobe overlay
sudo modprobe br_netfilter

# Persist modules across reboots
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# Verify modules are loaded
lsmod | grep -E 'overlay|br_netfilter'
```

### 1c. Configure sysctl Networking

These settings allow iptables to process bridged IPv4/IPv6 traffic and enable IP forwarding.

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Apply settings immediately
sudo sysctl --system

# Verify
sysctl net.ipv4.ip_forward
# Expected: net.ipv4.ip_forward = 1
```

---

## 2. Install and Configure containerd

> Run on ALL nodes

### 2a. Install containerd

**Debian/Ubuntu/Kali:**
```bash
sudo apt-get update
sudo apt-get install -y containerd
```

**RHEL/CentOS/Rocky:**
```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y containerd.io
```

### 2b. Generate Default Config and Set SystemdCgroup

By default, containerd uses cgroupfs. Kubernetes (kubelet) uses systemd cgroups. They must match — mismatch causes kubelet to crash.

```bash
# Create config directory
sudo mkdir -p /etc/containerd

# Generate default config
sudo containerd config default | sudo tee /etc/containerd/config.toml

# Set SystemdCgroup = true
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Verify the change
grep 'SystemdCgroup' /etc/containerd/config.toml
# Expected: SystemdCgroup = true
```

### 2c. Set Correct Pause Image

The pause container is the "sandbox" container that holds the network namespace for each pod.

```bash
# Verify pause image is set to registry.k8s.io/pause:3.9
grep 'sandbox_image' /etc/containerd/config.toml
# Expected: sandbox_image = "registry.k8s.io/pause:3.9"

# If it shows a different version, update it:
sudo sed -i 's|sandbox_image = ".*"|sandbox_image = "registry.k8s.io/pause:3.9"|' /etc/containerd/config.toml
```

### 2d. Restart and Enable containerd

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd

# Verify it's running
sudo systemctl status containerd
```

---

## 3. Install Kubernetes Components

> Run on ALL nodes

### 3a. Debian/Ubuntu/Kali

```bash
# Install dependencies
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# Add Kubernetes apt repository (pkgs.k8s.io — official, not deprecated)
# Replace 1.32 with your target minor version
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

# Install kubeadm, kubelet, kubectl
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl

# Hold versions to prevent accidental upgrades
sudo apt-mark hold kubelet kubeadm kubectl
```

### 3b. RHEL/CentOS/Rocky

```bash
# Add Kubernetes yum repository
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/repodata/repomd.xml.key
EOF

# Install components
sudo dnf install -y kubelet kubeadm kubectl

# Hold versions
sudo dnf versionlock add kubelet kubeadm kubectl

# Enable kubelet
sudo systemctl enable --now kubelet
```

### 3c. Verify Installation

```bash
kubeadm version
kubectl version --client
kubelet --version
```

---

## 4. Initialize the Control Plane

> Run ONLY on the control plane node

### 4a. Pull Images First (optional but recommended)

```bash
# Pre-pull control plane images to avoid timeout during init
sudo kubeadm config images pull
```

### 4b. Run kubeadm init

```bash
sudo kubeadm init \
  --pod-network-cidr=192.168.0.0/16 \
  --apiserver-advertise-address=<CONTROL_PLANE_IP> \
  --kubernetes-version=v1.32.0
```

**Flag explanations:**

| Flag | Purpose |
|------|---------|
| `--pod-network-cidr=192.168.0.0/16` | IP range for pods. Must match your CNI plugin. Calico uses `192.168.0.0/16` by default. |
| `--apiserver-advertise-address` | IP the API server listens on. Use the node's primary IP, not 127.0.0.1. |
| `--kubernetes-version` | Pin to a specific version to avoid version mismatch warnings. |

> Replace `<CONTROL_PLANE_IP>` with your actual IP, e.g. `192.168.1.100`

### 4c. Save the Join Command

At the end of `kubeadm init`, you'll see output like:

```
Your Kubernetes control-plane has initialized successfully!
...
kubeadm join 192.168.1.100:6443 --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash sha256:abc123...
```

**Save this command** — you'll need it to join worker nodes.

---

## 5. Configure kubectl

> Run on the control plane node as your regular (non-root) user

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Verify kubectl works
kubectl get nodes
# Node will show NotReady until CNI is installed — that's expected
```

---

## 6. Install Calico Pod Network

> Run on the control plane node

### Why a CNI plugin is required

Kubernetes doesn't ship with a built-in network implementation. Without a CNI plugin:
- Pods can't communicate with each other
- DNS won't work
- Nodes stay in `NotReady` state

Calico is chosen here because it's production-grade, supports NetworkPolicy, and works well with kubeadm.

### 6a. Install Calico

```bash
# Install Calico operator
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.0/manifests/tigera-operator.yaml

# Install Calico custom resources
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.0/manifests/custom-resources.yaml
```

> If you used a different `--pod-network-cidr`, edit the `custom-resources.yaml` before applying:
> Change `cidr: 192.168.0.0/16` to match your chosen CIDR.

### 6b. Wait for Calico to be Ready

```bash
# Watch pods come up in calico-system namespace
watch kubectl get pods -n calico-system

# Wait until all pods show Running
# This can take 2-5 minutes

# Then check node status
kubectl get nodes
# Control plane should now show Ready
```

---

## 7. Add Worker Nodes

> Run on each worker node

### 7a. Run the Join Command

Use the join command saved from step 4c:

```bash
sudo kubeadm join 192.168.1.100:6443 \
  --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash sha256:abc123...
```

**What these flags mean:**

| Part | Meaning |
|------|---------|
| `192.168.1.100:6443` | Control plane API server address and port |
| `--token` | Bootstrap token (valid for 24 hours by default) |
| `--discovery-token-ca-cert-hash` | SHA256 hash of the CA cert — prevents MITM attacks during join |

### 7b. Token Expired? Generate a New One

```bash
# On the control plane node:
kubeadm token create --print-join-command
```

### 7c. Verify Worker Joined

```bash
# On control plane:
kubectl get nodes
# New worker should appear, initially NotReady, then Ready within ~1 minute
```

---

## 8. Verification

> Run on the control plane node

### 8a. Check Node Status

```bash
kubectl get nodes -o wide
# All nodes should show: Ready
```

### 8b. Check System Pods

```bash
kubectl get pods -n kube-system
# All pods should be Running or Completed
```

### 8c. Check Calico Pods

```bash
kubectl get pods -n calico-system
kubectl get pods -n calico-apiserver
```

### 8d. Full Cluster Health Check

```bash
# Check component status
kubectl get componentstatuses

# Check all pods across all namespaces
kubectl get pods -A

# Run a test pod
kubectl run test-pod --image=nginx --restart=Never
kubectl get pod test-pod
kubectl delete pod test-pod
```

### 8e. Test Pod-to-Pod Networking

```bash
# Deploy two pods and test connectivity
kubectl run pod1 --image=busybox --restart=Never -- sleep 3600
kubectl run pod2 --image=busybox --restart=Never -- sleep 3600

# Get pod1's IP
kubectl get pod pod1 -o wide

# Exec into pod2 and ping pod1
kubectl exec pod2 -- ping -c 3 <POD1_IP>

# Cleanup
kubectl delete pod pod1 pod2
```

---

## 9. Troubleshooting

### kubelet not starting

```bash
# Check kubelet logs
sudo journalctl -xeu kubelet -n 50

# Common fix: cgroup driver mismatch
# Verify containerd uses systemd cgroups
grep 'SystemdCgroup' /etc/containerd/config.toml
# Must be: SystemdCgroup = true

sudo systemctl restart containerd kubelet
```

### Node stuck in NotReady

```bash
# Check node conditions
kubectl describe node <node-name>

# Usually means CNI not installed or not ready
kubectl get pods -n calico-system

# Check kubelet on the affected node
sudo journalctl -u kubelet -f
```

### Container runtime not found

```bash
# Verify containerd socket exists
ls -la /run/containerd/containerd.sock

# Check containerd is running
sudo systemctl status containerd

# If socket is missing, restart containerd
sudo systemctl restart containerd
```

### Version mismatch warning

```bash
# Check versions
kubeadm version
kubelet --version
kubectl version --client

# If kubelet version doesn't match kubeadm, reinstall with pinned version:
sudo apt-get install -y kubelet=1.32.0-1.1 kubeadm=1.32.0-1.1 kubectl=1.32.0-1.1
sudo apt-mark hold kubelet kubeadm kubectl
```

### Cgroup driver mismatch

Symptom: kubelet crashes with `failed to run Kubelet: misconfiguration: kubelet cgroup driver: "cgroupfs" is different from docker cgroup driver: "systemd"`

```bash
# Fix: ensure containerd uses systemd cgroups
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl restart kubelet
```

### Reset and start over

```bash
# On worker node:
sudo kubeadm reset
sudo rm -rf /etc/cni/net.d
sudo ipvsadm --clear  # if ipvs is used

# On control plane:
sudo kubeadm reset
sudo rm -rf $HOME/.kube
sudo rm -rf /etc/cni/net.d
```

### Useful diagnostic commands

```bash
# Check all events in a namespace
kubectl get events -n kube-system --sort-by='.lastTimestamp'

# Describe a failing pod
kubectl describe pod <pod-name> -n kube-system

# Check logs of a failing pod
kubectl logs <pod-name> -n kube-system

# Check API server connectivity
curl -k https://<CONTROL_PLANE_IP>:6443/healthz
```

---

## Quick Reference: Command Order Summary

```
ALL NODES:
  1. swapoff -a + fstab edit
  2. modprobe overlay + br_netfilter
  3. sysctl k8s.conf
  4. install containerd + config (SystemdCgroup=true, pause:3.9)
  5. install kubelet kubeadm kubectl + hold

CONTROL PLANE ONLY:
  6. kubeadm config images pull
  7. kubeadm init --pod-network-cidr=192.168.0.0/16 ...
  8. setup kubeconfig
  9. install Calico

WORKER NODES:
  10. kubeadm join ...

VERIFY:
  11. kubectl get nodes
  12. kubectl get pods -A
```
