# Kubernetes — Configure and Operate

Install steps (minikube, kubeadm, and the managed-cluster overview) stay in [README.md](./README.md). This file is what you configure after the nodes are Ready. Scenario answers are in [interview-questions.md](./interview-questions.md).

---

## 1. Context

```bash
kubectl config get-contexts
kubectl config use-context <EKS_OR_LAB_CONTEXT>
kubectl get nodes
kubectl get pods -A
```

On EKS:

```bash
aws eks update-kubeconfig --name <cluster> --region <region>
```

If this fails, the caller IAM principal is missing an access entry (or the older `aws-auth` mapping). Fix access before you debug workloads.

---

## 2. Baseline workload

Put this shape in Git (Helm or plain YAML). Argo CD or CI applies it. Do not keep it only in a laptop.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments
  namespace: payments
spec:
  replicas: 2
  selector:
    matchLabels:
      app: payments
  template:
    metadata:
      labels:
        app: payments
    spec:
      serviceAccountName: payments
      securityContext:
        runAsNonRoot: true
      containers:
        - name: app
          image: <account>.dkr.ecr.<region>.amazonaws.com/payments:<tag>
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
          livenessProbe:
            httpGet:
              path: /live
              port: 8080
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              memory: 512Mi
```

Pin the image tag. Keep a memory limit. Add a CPU limit only when you have measured throttle and still need it. Readiness is what joins the Service.

Expose it:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments
  namespace: payments
spec:
  selector:
    app: payments
  ports:
    - port: 80
      targetPort: 8080
```

Check the path that actually matters:

```bash
kubectl -n payments get pods,svc,endpoints
kubectl -n payments describe pod -l app=payments
kubectl -n payments logs deploy/payments --tail=50
```

Empty endpoints mean the selector or the readiness probe is wrong. A running pod is not enough.

---

## 3. Namespace guardrails

```bash
kubectl create namespace payments
```

Add a ResourceQuota and a LimitRange so a pod without requests cannot land as BestEffort and so one team cannot schedule unbounded CPU. Add a RoleBinding for the human group and a ServiceAccount for the app. The interview bank covers the failure modes; the objects themselves belong in Git next to the Deployment.

---

## 4. IRSA (app calling AWS)

1. Cluster has an IAM OIDC provider.
2. IAM role trust policy allows `system:serviceaccount:payments:payments`.
3. Role policy allows only the API calls the app needs (one bucket, one queue).
4. Annotate the ServiceAccount:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payments
  namespace: payments
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<account>:role/payments
```

5. Redeploy so the pod mounts a new projected token. The app uses the default AWS SDK chain. No static keys in a Secret.

If calls return AccessDenied, check the trust policy subject and the audience `sts.amazonaws.com` before you widen the node role. Keep the instance metadata hop limit at 1 so pods cannot inherit the node role.

EKS Pod Identity is the alternative: an association from the namespace and ServiceAccount to the role, plus the Pod Identity agent. Do not stack both on the same ServiceAccount and hope the SDK picks the one you meant.

---

## 5. Ingress on EKS

Install the AWS Load Balancer Controller (Helm, IRSA, and the IAM policy from the controller docs). Then an Ingress with `ingressClassName: alb` and the scheme you want (`internal` or internet-facing).

Health checks on the ALB are separate from kubelet probes. The target group stays unhealthy until the security group path from the ALB subnets to the pod (IP target type) or node (instance type) is open and the HTTP path returns a success code.

---

## 6. Autoscaling

```bash
kubectl -n payments autoscale deploy payments --cpu-percent=70 --min=2 --max=10
```

HPA needs requests on the pod and a working metrics-server. It adds pods. It does not add nodes. Cluster Autoscaler or Karpenter adds nodes when pods stay Pending for CPU or memory. A pod that cannot fit any instance type stays Pending and no autoscaler can help.

Do not let GitOps keep applying `spec.replicas` on a Deployment that an HPA owns. Ignore that field (see the Argo CD guide) or stop setting replicas in the manifest.

---

## 7. Upgrade order

1. Read upgrade insights and remove deprecated APIs.
2. Upgrade the EKS control plane one minor.
3. Upgrade vpc-cni, kube-proxy, CoreDNS, and the EBS CSI driver to versions that match.
4. Roll node groups or let Karpenter drift replace nodes, one disruption at a time.
5. Confirm CoreDNS and the workload endpoints before you end the window.

PodDisruptionBudgets must allow one voluntary eviction or the node roll never finishes.

---

## 8. Where to go next

| Task | Doc |
|------|-----|
| minikube / kubeadm commands | [README.md](./README.md) |
| Package the baseline | [../helm/guide.md](../helm/guide.md) |
| Stop applying from laptops | [../argocd/guide.md](../argocd/guide.md) |
| Any failure mode in an interview | [interview-questions.md](./interview-questions.md) |
