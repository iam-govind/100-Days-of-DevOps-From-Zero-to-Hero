# Day 65/100 — Kubernetes Services

**Series:** 100 Days of DevOps — From Zero to Hero

## Learning objectives
- Explain why Services are needed.
- Understand ClusterIP, NodePort and LoadBalancer.
- Understand labels, selectors, ports and EndpointSlices.
- Create and test Services using commands and YAML.
- Troubleshoot common Service connectivity issues.

## 1. Why Services?
Pod IP addresses can change when Pods are replaced. A Service gives clients a stable network endpoint to reach a group of matching Pods.

```text
Client
  |
  v
+------------------+
| Kubernetes       |
| Service          |
+------------------+
   |          |
   v          v
 Pod 1       Pod 2
```

Services select Pods using labels and selectors. Kubernetes tracks eligible backend endpoints through EndpointSlices.

## 2. Service types

| Type | Purpose |
|---|---|
| ClusterIP | Internal cluster access; default |
| NodePort | Exposes the Service on a port on each node |
| LoadBalancer | Requests an external load balancer when supported by infrastructure |

NodePort ports are typically allocated from 30000–32767 by default. A LoadBalancer Service in a local Minikube cluster may need `minikube tunnel`.

## 3. Important fields

| Field | Meaning |
|---|---|
| `type` | Service exposure type |
| `selector` | Matches Pod labels |
| `port` | Service port |
| `targetPort` | Backend Pod/container port |
| `nodePort` | Node port for NodePort Services |
| `protocol` | TCP by default; can also be UDP |

Example: `port: 80` and `targetPort: 8080` means clients connect to Service port 80, and traffic is directed to the backend port 8080.

## 4. Hands-on: Minikube

Start the cluster:

```bash
minikube start --driver=docker
kubectl get nodes
```

Create a Deployment:

```bash
kubectl create deployment nginx --image=nginx:1.27 --replicas=3
kubectl get deployments
kubectl get pods -o wide
kubectl get pods --show-labels
```

## 5. Create a ClusterIP Service

```bash
kubectl expose deployment nginx --type=ClusterIP --port=80 --target-port=80
kubectl get services
kubectl describe service nginx
```

Check backend endpoints:

```bash
kubectl get endpoints nginx
kubectl get endpointslices
```

## 6. Test the Service

```bash
kubectl port-forward service/nginx 8080:80
```

In another terminal:

```bash
curl http://localhost:8080
```

Keep the port-forward process running while testing; stop it with Ctrl+C.

## 7. Service YAML

Create `nginx-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

Apply and inspect:

```bash
kubectl apply -f nginx-service.yaml
kubectl get service nginx-service
kubectl describe service nginx-service
```

The selector `app: nginx` must match the Pod labels.

## 8. NodePort

```bash
kubectl expose deployment nginx --type=NodePort --port=80 --target-port=80
kubectl get services
minikube service nginx --url
```

Use the URL returned by Minikube. The exact URL and access method depend on the Minikube environment.

## 9. LoadBalancer

Example manifest `nginx-lb.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-lb
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f nginx-lb.yaml
kubectl get services
```

On cloud infrastructure with a supported integration, an external load balancer may be provisioned. For Minikube, additional setup such as `minikube tunnel` may be required.

## 10. Troubleshooting

| Symptom | Possible cause | Check |
|---|---|---|
| No endpoints | Selector mismatch or Pods not ready | `kubectl get pods --show-labels`, `kubectl get endpoints` |
| Wrong backend port | `targetPort` mismatch | `kubectl describe service` |
| Pods not ready | Application or probe issue | `kubectl get pods`, `kubectl describe pod` |
| NodePort unreachable | Local networking setup | `minikube service <name> --url` |
| App errors | Application issue | `kubectl logs <pod-name>` |

Useful commands:

```bash
kubectl get services
kubectl describe service <service-name>
kubectl get pods --show-labels
kubectl get endpoints <service-name>
kubectl get endpointslices
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 11. Production best practices
- Use ClusterIP for internal communication by default.
- Consider Ingress or Gateway API for HTTP/HTTPS routing.
- Use consistent labels and selectors.
- Configure readiness probes to help prevent traffic being routed to unready Pods.
- Avoid unnecessary NodePort exposure.
- Monitor Service traffic and backend health.
- Consider NetworkPolicies to restrict traffic, where supported.
- Be aware of cloud LoadBalancer costs and provisioning behavior.

## 12. Interview questions
1. What is a Kubernetes Service?
2. Why do Pods need Services?
3. What are the Service types?
4. What is ClusterIP?
5. What is NodePort?
6. What is LoadBalancer?
7. Difference between `port` and `targetPort`?
8. How does a selector match Pods?
9. What happens if a selector matches no Pods?
10. What are EndpointSlices?
11. How do you troubleshoot a Service with no endpoints?
12. What is the difference between a Service and Ingress?

## 13. Practical challenge
- [ ] Create a Deployment with three NGINX replicas.
- [ ] Check its labels.
- [ ] Create a ClusterIP Service using YAML.
- [ ] Inspect the Service and its endpoints.
- [ ] Test using port-forward and `curl`.
- [ ] Create a NodePort Service and access it through Minikube.
- [ ] Scale the Deployment to five replicas and verify endpoints.
- [ ] Clean up your resources.

## 14. Key takeaway
Pods are temporary; Services provide a stable way to reach matching application Pods.

## Official documentation
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Debugging Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Minikube](https://minikube.sigs.k8s.io/docs/)

**Next:** Day 66/100 — Kubernetes ConfigMaps.
