# Kubernetes Installation Guide

Configure and operate: [guide.md](./guide.md). Scenario questions: [interview-questions.md](./interview-questions.md).

**Latest stable:** **v1.37.3** (released 25 Nov 2026)  
**Supported minors:** 1.37 / 1.36 / 1.35  
**Official releases:** https://kubernetes.io/releases/  
**minikube:** v1.39.0 (defaults to Kubernetes 1.37.x)

---

## Choose your path

| Goal | Tool | Guide section |
|------|------|---------------|
| Laptop / interview lab | **minikube** | Option A |
| Multi-node / closer to prod | **kubeadm** | Option B |
| Managed cloud | EKS / AKS / GKE | Option C (overview) |

---

## Prerequisites (all paths)

- Linux (Ubuntu 22.04/24.04/26.04) or Windows + WSL2
- 2+ CPU, 4+ GB RAM (8 GB recommended)
- Swap disabled for kubeadm nodes
- Container runtime: **containerd** (preferred)

---

## Option A — minikube (recommended for learning)

### 1. Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/v1.37.3/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

### 2. Install minikube

```bash
curl -LO https://github.com/kubernetes/minikube/releases/download/v1.39.0/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube version
```

### 3. Start cluster on Kubernetes 1.37.3

```bash
# Requires Docker or another supported driver
minikube start --kubernetes-version=v1.37.3 --driver=docker --cpus=2 --memory=4096
kubectl get nodes
kubectl cluster-info
```

### 4. Sample workload

```bash
kubectl create deployment nginx --image=nginx:1.27
kubectl expose deployment nginx --type=NodePort --port=80
minikube service nginx --url
kubectl get pods,svc
```

### 5. Useful addons

```bash
minikube addons enable metrics-server
minikube addons enable ingress
minikube dashboard
```

### Stop / delete

```bash
minikube stop
minikube delete
```

---

## Option B — kubeadm single control-plane (Ubuntu)

> Match **kubeadm / kubelet / kubectl** versions (here: **1.37.3**).

### 1. System prep

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

### 2. Install containerd

```bash
sudo apt update
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl enable --now containerd
```

### 3. Install kubeadm, kubelet, kubectl (v1.37)

```bash
sudo apt install -y apt-transport-https ca-certificates curl gpg

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet=1.37.3-* kubeadm=1.37.3-* kubectl=1.37.3-*
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

### 4. Init control plane

```bash
sudo kubeadm init --kubernetes-version=v1.37.3 --pod-network-cidr=192.168.0.0/16
```

Configure kubectl for your user:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 5. Install CNI (Calico example)

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/calico.yaml
kubectl get nodes
# wait until Ready
```

### 6. Join workers (from init output)

```bash
sudo kubeadm join <CONTROL_PLANE_IP>:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
```

Regenerate join command if needed:

```bash
kubeadm token create --print-join-command
```

---

## Option C — Managed Kubernetes (overview)

| Cloud | Service | Typical CLI |
|-------|---------|-------------|
| AWS | **EKS** | `eksctl` / AWS Console / Terraform |
| Azure | **AKS** | `az aks create` / Bicep / Terraform |
| GCP | **GKE** | `gcloud container clusters create` |

Interview tip: know **control plane ownership**, node groups/node pools, IAM mapping (IRSA / Workload Identity), and CNI differences.

---

## Post-install checklist

- [ ] `kubectl get nodes` → `Ready`
- [ ] CoreDNS pods running in `kube-system`
- [ ] Deploy + expose a test app
- [ ] `kubectl logs` / `exec` / `port-forward` work
- [ ] Resource requests/limits set on sample Deployment

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Node `NotReady` | CNI not installed / containerd Cgroup driver mismatch |
| `kubeadm init` hangs | Check swap off, ports 6443/10250 free, containerd running |
| ImagePullBackOff | Registry/network/DNS; try public image first |
| minikube driver errors | Install Docker; `minikube start --driver=docker` |

---

## Interview talking points

- **Control plane:** API server, etcd, scheduler, controller-manager.
- **Data plane:** kubelet, kube-proxy (or eBPF dataplane), container runtime.
- **Workload objects:** Pod → Deployment/ReplicaSet → Service → Ingress.
- **Scheduling:** requests/limits, taints/tolerations, affinity, topology spread.
- **Config & secrets:** ConfigMap / Secret; prefer external secret managers in prod.
- **GitOps:** Argo CD / Flux applying declarative manifests.
- **Version skew:** kubelet can lag API by limited minors; keep components aligned.
