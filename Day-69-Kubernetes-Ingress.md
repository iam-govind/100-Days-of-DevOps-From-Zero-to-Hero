# Day 69/100 — Kubernetes Ingress

## Objective
Learn HTTP/HTTPS routing into Kubernetes using hostnames, paths, Services and TLS.

Ingress is a Kubernetes API resource defining HTTP/HTTPS routing rules. An **Ingress Controller** must be installed to implement those rules. Examples include NGINX, Traefik, HAProxy and Kong.

## Why Ingress?
A shared controller/entry point can route external traffic to multiple Services, potentially avoiding a separate external LoadBalancer for every application.

## Traffic flow
1. DNS resolves a hostname to the entry point.
2. Traffic reaches the Ingress Controller.
3. The controller matches host/path rules.
4. Traffic is forwarded to a Kubernetes Service.
5. The Service routes to eligible Pods.

## Routing types
- Host-based: different hostnames route to different Services.
- Path-based: paths on a hostname route to different Services.
- TLS: configure HTTPS and TLS termination.

## Hands-on lab — Minikube

### 1. Enable Ingress addon
```bash
minikube status
kubectl get nodes
minikube addons enable ingress
kubectl get pods -n ingress-nginx
```
Wait for controller readiness:
```bash
kubectl wait --namespace ingress-nginx --for=condition=Ready pod --selector=app.kubernetes.io/component=controller --timeout=180s
```

### 2. Deploy two applications
Save as `ingress-lab.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```
```bash
kubectl apply -f ingress-lab.yaml
kubectl get deployments
kubectl get pods
```

### 3. Create Services
Save as `services.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 80
```
```bash
kubectl apply -f services.yaml
kubectl get services
kubectl get endpoints
```

### 4. Create Ingress
Save as `ingress.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: application-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: demo.local
      http:
        paths:
          - path: /frontend
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
          - path: /backend
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80
```
```bash
kubectl apply -f ingress.yaml
kubectl get ingress
kubectl describe ingress application-ingress
```

### 5. Access the Ingress
```bash
minikube ip
```
Edit `/etc/hosts` on macOS/Linux:
```bash
sudo nano /etc/hosts
```
Add the actual Minikube IP, e.g. (example IP only):
```text
192.168.49.2 demo.local
```
Test:
```bash
curl http://demo.local/frontend
curl http://demo.local/backend
```
Alternative:
```bash
curl -H "Host: demo.local" http://$(minikube ip)/frontend
```

## TLS lab (self-signed certificate)
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/CN=demo.local"
kubectl create secret tls demo-tls --key tls.key --cert tls.crt
```
Add the following TLS block to the Ingress `spec`:
```yaml
tls:
  - hosts:
      - demo.local
    secretName: demo-tls
```
Apply again:
```bash
kubectl apply -f ingress.yaml
```
Self-signed TLS is for lab use only. Use trusted certificates and automation in production.

## Ingress vs Service
| Feature | Service | Ingress |
|---|---|---|
| Purpose | Stable endpoint for Pods | HTTP/HTTPS routing |
| Typical layer | L4 for common Service types | L7 |
| Types | ClusterIP, NodePort, LoadBalancer | Host/path routing |
| Use case | Expose Pod groups | Route web traffic to applications |

## Production practices
- Use a maintained controller.
- Configure TLS and certificate management.
- Monitor traffic, latency and errors.
- Configure controller availability/scaling.
- Restrict unnecessary exposure.
- Validate controller-specific annotations.
- Evaluate Gateway API for new architectures. Ingress is stable but feature-frozen.

## Troubleshooting
```bash
kubectl get ingress
kubectl describe ingress
kubectl get svc
kubectl get pods -o wide
kubectl get endpoints
kubectl get pods -n ingress-nginx
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller
```
| Issue | Possible cause |
|---|---|
| 404 | Host/path mismatch or controller-specific behavior |
| 502 | Backend issue, wrong port, or upstream connectivity |
| 503 | Backend unavailable or no usable endpoints |
| Ingress not working | Controller missing/not processing resource |
| DNS issue | Hostname doesn't resolve |
| TLS error | Certificate/hostname/Secret mismatch |
| No endpoints | Selector mismatch or Pods not ready |

## Interview questions
1. What is Ingress?
2. Ingress vs Ingress Controller?
3. Does Ingress work without a controller?
4. Host-based vs path-based routing?
5. How does TLS work with Ingress?
6. How does Ingress route to Services?
7. What is `ingressClassName`?
8. How do you troubleshoot 502/503?
9. Ingress vs LoadBalancer Service?
10. What is Kubernetes Gateway API?

## Challenge
- [ ] Enable the Minikube Ingress addon.
- [ ] Deploy frontend and backend with two replicas each.
- [ ] Create ClusterIP Services.
- [ ] Configure `/frontend` and `/backend` routing.
- [ ] Configure `demo.local` and test with curl.
- [ ] Configure lab TLS.
- [ ] Inspect controller logs.
- [ ] Break and repair a routing rule.
- [ ] Clean up.

## Official documentation
- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Kubernetes TLS](https://kubernetes.io/docs/tasks/tls/)
- [Gateway API](https://gateway-api.sigs.k8s.io/)

---
**Day 69/100 complete — Kubernetes Ingress 🌐**
