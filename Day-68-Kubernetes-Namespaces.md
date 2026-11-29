# Day 68/100 — Kubernetes Namespaces

Namespace notes: logical organization of Kubernetes resources by team/environment; Namespace is not itself a complete security boundary. Use RBAC, NetworkPolicies (if enforced), ResourceQuota, LimitRange and Pod Security controls.

## Create and inspect
```bash
kubectl create namespace dev
kubectl get ns
kubectl get pods -A
```

YAML:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

```bash
kubectl apply -f dev-namespace.yaml
```

## Deploy in Namespace
```bash
kubectl create deployment nginx --image=nginx --replicas=2 -n dev
kubectl get pods -n dev
kubectl get deployments -n dev
```

Deployment manifest:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

## Commands across Namespaces
```bash
kubectl get pods -n dev
kubectl get pods -A
kubectl get deployments -A
kubectl describe pod <pod-name> -n dev
kubectl logs <pod-name> -n dev
```

Set the current kubectl context's default Namespace:
```bash
kubectl config set-context --current --namespace=dev
kubectl get pods
kubectl config set-context --current --namespace=default
```

## ResourceQuota — aggregate resource limits
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "4"
    limits.memory: 4Gi
```
```bash
kubectl apply -f dev-quota.yaml
kubectl describe resourcequota dev-quota -n dev
```

## LimitRange — defaults and individual constraints
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limit-range
  namespace: dev
spec:
  limits:
    - type: Container
      default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
```
```bash
kubectl apply -f dev-limits.yaml
kubectl describe limitrange dev-limit-range -n dev
```

**ResourceQuota** controls aggregate usage; **LimitRange** can set defaults and constraints on individual containers.

## NetworkPolicy example
Restrict ingress to `app=nginx` Pods in `dev` to frontend Pods in the same Namespace (requires an enforcing network plugin):
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-nginx
  namespace: dev
spec:
  podSelector:
    matchLabels:
      app: nginx
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
```
```bash
kubectl apply -f dev-network-policy.yaml
kubectl get networkpolicy -n dev
```

## Lab
1. Create `dev`, `test`, and `prod` Namespaces.
2. Deploy NGINX in each; use 2 replicas in dev, 1 in test, and 3 in prod.
3. Add a ResourceQuota and LimitRange to dev.
4. Compare workloads with `kubectl get pods -A`.
5. Set your default Namespace to dev.
6. Clean up safely.

Expose a Service:
```bash
kubectl expose deployment nginx --port=80 --target-port=80 --type=ClusterIP -n dev
kubectl get svc -n dev
```

Cleanup:
```bash
kubectl delete namespace dev
```
Deleting a Namespace deletes namespaced resources within it—use caution in shared/production clusters.

## Troubleshooting
```bash
kubectl get ns
kubectl get pods -n dev
kubectl get events -n dev --sort-by=.metadata.creationTimestamp
kubectl get resourcequota -n dev
kubectl get limitrange -n dev
kubectl get networkpolicy -n dev
```

## Interview questions
1. What is a Namespace?
2. Why use Namespaces?
3. What are the default Namespaces?
4. How do you deploy to a specific Namespace?
5. How do you list Pods across all Namespaces?
6. Does a Namespace provide network isolation by default?
7. ResourceQuota vs LimitRange?
8. How do RBAC and Namespaces work together?
9. Can namespaced resources share names across Namespaces?
10. What happens when a Namespace is deleted?

## Official documentation
- [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
- [LimitRange](https://kubernetes.io/docs/concepts/policy/limit-range/)
- [NetworkPolicies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

---
**Day 68/100 complete — Kubernetes Namespaces 🚀**