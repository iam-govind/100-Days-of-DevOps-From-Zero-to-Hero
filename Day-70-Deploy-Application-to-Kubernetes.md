# Day 70/100 — Deploy an Application to Kubernetes

## Learning objectives
Deploy a containerized application with a Deployment, expose it using a Service and Ingress, verify health, scale replicas, perform a rolling update, roll back and troubleshoot common failures.

## 1. What is application deployment?
Application deployment makes software available to users in a repeatable and reliable way. In Kubernetes, you declare the desired state in YAML. Controllers continuously reconcile the actual cluster state with that desired state. This lab uses NGINX; the same workflow applies to Java, Python, Node.js, Go and other containerized applications.

## 2. Application architecture

![Kubernetes application architecture](images/architecture.svg)

Traffic flows from the browser to the Ingress Controller, then to a Service, and finally to ready Pods. A Deployment manages the ReplicaSet that maintains the Pod count.

## 3. Prerequisites and cluster setup

You need Docker, Minikube and kubectl.

```bash
docker --version
kubectl version --client
minikube version
minikube start --driver=docker
kubectl get nodes
kubectl cluster-info
```

Confirm the Minikube node is `Ready`.

## 4. Create a namespace

```bash
kubectl create namespace day70
kubectl get namespaces
```

Optionally set it as the current namespace:

```bash
kubectl config set-context --current --namespace=day70
```

Switch back when required:

```bash
kubectl config set-context --current --namespace=default
```

## 5. Deploy the application

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: day70
  labels:
    app: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - name: http
              containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
```

Apply and inspect:

```bash
kubectl apply -f deployment.yaml
kubectl get deployments -n day70
kubectl get replicasets -n day70
kubectl get pods -n day70 -o wide
kubectl rollout status deployment/web-app -n day70
```

Expected state: three desired, current and ready replicas. Pod names are generated and will differ.

### How the Deployment works

![Deployment lifecycle](images/deployment-lifecycle.svg)

- The API server accepts the manifest.
- The Deployment controller creates or updates a ReplicaSet.
- The ReplicaSet creates Pods to satisfy the replica count.
- The scheduler assigns unscheduled Pods to nodes.
- Kubelet and the container runtime start containers.
- Readiness checks determine whether Pods should receive Service traffic.

### Important YAML fields

| Field | Purpose |
|---|---|
| `apiVersion` | API group and version |
| `kind` | Resource type |
| `metadata.name` | Resource name |
| `metadata.namespace` | Namespace |
| `spec.replicas` | Desired Pod count |
| `selector.matchLabels` | Selects the Deployment's Pods |
| `template` | Pod template |
| `containers.image` | Container image |
| `containerPort` | Port the application listens on |
| `resources.requests` | Resources used for scheduling |
| `resources.limits` | Resource ceilings |
| `readinessProbe` | Determines readiness for traffic |
| `livenessProbe` | Detects containers that should be restarted |

The Deployment selector must match the Pod template labels.

## 6. Expose the application with a Service

Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: day70
spec:
  type: ClusterIP
  selector:
    app: web-app
  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

Apply and inspect:

```bash
kubectl apply -f service.yaml
kubectl get service -n day70
kubectl get endpointslice -n day70
```

The Service selector must match the Pod label `app: web-app`.

![Service routes traffic to ready Pods](images/service-routing.svg)

Test using port-forward:

```bash
kubectl port-forward -n day70 service/web-service 8080:80
```

Keep that terminal open. In another terminal:

```bash
curl -I http://127.0.0.1:8080
```

You should receive an HTTP response, commonly `200 OK`.

## 7. Expose the application with Ingress

Ingress needs an Ingress Controller. Enable the Minikube addon:

```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx
```

Wait for the controller Pod to become Ready.

Create `ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  namespace: day70
spec:
  ingressClassName: nginx
  rules:
    - host: day70.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

Apply and inspect:

```bash
kubectl apply -f ingress.yaml
kubectl get ingress -n day70
kubectl describe ingress web-ingress -n day70
```

Find the Minikube IP:

```bash
minikube ip
```

On macOS/Linux, edit `/etc/hosts`:

```bash
sudo vi /etc/hosts
```

Add a line using your actual Minikube IP:

```text
<MINIKUBE_IP> day70.local
```

Test:

```bash
curl -i http://day70.local/
```

If the host cannot reach the Ingress endpoint with your Minikube driver, inspect the controller Service and follow the Minikube networking instructions for that driver.

## 8. Scale the application

```bash
kubectl scale deployment/web-app --replicas=5 -n day70
kubectl get pods -n day70
kubectl get deployment web-app -n day70
```

Scale back:

```bash
kubectl scale deployment/web-app --replicas=3 -n day70
```

For repeatable environments, update `spec.replicas` in the YAML and apply it rather than relying only on imperative commands.

## 9. Perform a rolling update and rollback

Update the image:

```bash
kubectl set image deployment/web-app nginx=nginx:1.28 -n day70
kubectl rollout status deployment/web-app -n day70
kubectl describe deployment web-app -n day70
```

Inspect history and undo if needed:

```bash
kubectl rollout history deployment/web-app -n day70
kubectl rollout undo deployment/web-app -n day70
kubectl rollout status deployment/web-app -n day70
```

Pin approved image versions and, for stronger supply-chain reproducibility, use immutable image digests in production. Test releases before promoting them.

## 10. Configuration with ConfigMap

Create a non-sensitive setting:

```bash
kubectl create configmap web-settings --from-literal=APP_ENV=dev -n day70
kubectl get configmap web-settings -n day70 -o yaml
```

Inject it into a container by adding this under the container definition in the Deployment:

```yaml
env:
  - name: APP_ENV
    valueFrom:
      configMapKeyRef:
        name: web-settings
        key: APP_ENV
```

Do not store passwords, tokens or API keys in ConfigMaps. Use Kubernetes Secrets or an external secrets manager.

## 11. Verify health and inspect resources

```bash
kubectl get all -n day70
kubectl get pods -n day70 -o wide
kubectl describe pod <POD_NAME> -n day70
kubectl logs <POD_NAME> -n day70
kubectl logs <POD_NAME> -n day70 --previous
kubectl exec -it <POD_NAME> -n day70 -- sh
kubectl get events -n day70 --sort-by=.metadata.creationTimestamp
```

Replace `<POD_NAME>` with a real Pod name. If metrics-server is available:

```bash
kubectl top pods -n day70
```

Check desired/current/ready replicas, restart counts, Pod readiness, Service selectors, EndpointSlices, Ingress rules, controller logs and application logs.

## 12. Troubleshooting

### ImagePullBackOff / ErrImagePull
Possible causes: wrong image name or tag, registry authentication failure, or network/registry outage.

```bash
kubectl describe pod <POD_NAME> -n day70
```

Verify the image and registry access. For private registries, configure an image pull Secret.

### CrashLoopBackOff
The container repeatedly exits. Inspect current and previous logs and Pod events:

```bash
kubectl logs <POD_NAME> -n day70
kubectl logs <POD_NAME> -n day70 --previous
kubectl describe pod <POD_NAME> -n day70
```

Look for startup errors, bad arguments, missing configuration, permissions and resource constraints.

### Service has no endpoints
Check Pod labels, readiness and Service selector:

```bash
kubectl get pods -n day70 --show-labels
kubectl describe service web-service -n day70
kubectl get endpointslice -n day70
```

### Ingress returns 404
Check hostname, request path, Ingress class, rules and controller health:

```bash
kubectl describe ingress web-ingress -n day70
kubectl get ingressclass
kubectl get pods -n ingress-nginx
```

### Ingress returns 503
Inspect the backend Service and EndpointSlices. A Service without ready endpoints has no healthy Pod destination.

## 13. Production best practices

1. Use the correct workload controller for the application (Deployment for typical stateless workloads).
2. Set resource requests and sensible limits based on measured usage.
3. Configure readiness, liveness and, where appropriate, startup probes.
4. Run multiple replicas; consider node and zone failure domains.
5. Use rolling updates and verify rollout status.
6. Pin image versions; avoid `latest` in production.
7. Keep credentials out of container images and source control.
8. Apply least-privilege RBAC and suitable network policies.
9. Define ResourceQuotas and LimitRanges for shared namespaces.
10. Monitor application metrics, logs, events and cluster capacity.
11. Use persistent storage for data that must survive Pod replacement.
12. Store manifests in version control and use reviewed deployment pipelines.
13. Define autoscaling based on suitable metrics and capacity limits.
14. Patch Kubernetes nodes, cluster components and application dependencies.

## 14. Interview questions and answers

**1. What is a Deployment?**  
A Kubernetes controller that manages ReplicaSets and supports declarative updates and rollbacks for application Pods.

**2. What happens if a Deployment-managed Pod is deleted?**  
The ReplicaSet detects the replica count is below the desired state and creates a replacement Pod.

**3. Deployment vs Service?**  
A Deployment manages Pod replicas and rollout. A Service provides a stable network endpoint for selected Pods.

**4. What is a rolling update?**  
A controlled replacement of old Pods with new Pods while aiming to keep the application available.

**5. How do you roll back?**  
Use `kubectl rollout undo deployment/<name>` and verify with `kubectl rollout status`.

**6. What is a readiness probe?**  
It determines whether a container is ready to receive traffic.

**7. What is a liveness probe?**  
It detects a container that is unhealthy and should be restarted.

**8. Why might a Service have no endpoints?**  
Its selector may not match Pod labels, or matching Pods may not be ready.

**9. How can you expose an application externally?**  
Use an appropriate LoadBalancer Service or an Ingress Controller with Ingress rules. NodePort is another option in some environments.

**10. How do you troubleshoot a Pod that won't start?**  
Use `kubectl describe pod`, `kubectl logs`, previous logs and namespace events.

**11. Why use namespaces?**  
They organize resources and provide scopes for names, policies and quotas.

**12. What is a ReplicaSet?**  
A controller that maintains the requested number of matching Pods. Deployments manage ReplicaSets to support rollout behavior.

## 15. Hands-on challenge

Complete without copying the lab manifests:

1. Create namespace `production-lab`.
2. Deploy an application with three replicas.
3. Configure resource requests and limits.
4. Add readiness and liveness probes.
5. Expose it with a ClusterIP Service.
6. Verify the Service has endpoints.
7. Expose it with Ingress.
8. Scale to five replicas.
9. Update the image.
10. Inspect rollout history and roll back.
11. Delete one Pod and observe self-healing.
12. Break the Service selector intentionally, diagnose the issue and fix it.

## 16. Cleanup

```bash
kubectl delete namespace day70
```

Remove the `day70.local` hosts-file entry if you added it. You can leave the Minikube Ingress addon enabled for future labs.

## 17. Key takeaways

- Deployments maintain the desired number of application Pods.
- Services provide stable access to matching Pods.
- Ingress provides HTTP/S routing when a controller is installed.
- Probes help Kubernetes evaluate health and readiness.
- Kubernetes supports scaling, rolling updates, rollback and self-healing.
- Production deployments also require security, resource planning, monitoring and tested releases.

## 18. Official documentation

- Deployments: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Services: https://kubernetes.io/docs/concepts/services-networking/service/
- Ingress: https://kubernetes.io/docs/concepts/services-networking/ingress/
- Probes: https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/
- kubectl cheat sheet: https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- Minikube: https://minikube.sigs.k8s.io/docs/

---

**100 Days of DevOps — Day 70/100**

Next: **Day 71 — Introduction to Infrastructure as Code.**
