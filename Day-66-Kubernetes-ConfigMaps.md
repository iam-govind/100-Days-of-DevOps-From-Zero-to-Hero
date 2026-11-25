# Day 66/100 — Kubernetes ConfigMaps

**Series:** 100 Days of DevOps — From Zero to Hero

## Learning objectives
- Understand why configuration should be externalized.
- Create ConfigMaps with commands and YAML.
- Inject ConfigMap values as environment variables.
- Use `envFrom`.
- Mount ConfigMaps as files.
- Understand update behavior and troubleshooting.

## 1. Why ConfigMaps?
Applications often need different configuration in Development, QA and Production. Keeping configuration separate from the container image means the same image can be deployed into multiple environments with different settings.

A **ConfigMap** is a Kubernetes API object for storing non-sensitive configuration as key-value data or files.

```text
ConfigMap (configuration)
        |
        | inject as environment
        | or mount as files
        v
       Pod
   Application
```

ConfigMaps are intended for non-sensitive data, not passwords or tokens.

## 2. Create a ConfigMap using kubectl

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=dev \
  --from-literal=LOG_LEVEL=INFO \
  --from-literal=APP_PORT=8080
```

Inspect it:

```bash
kubectl get configmaps
kubectl describe configmap app-config
kubectl get configmap app-config -o yaml
```

## 3. Create a ConfigMap using YAML

Create `app-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "dev"
  LOG_LEVEL: "INFO"
  APP_PORT: "8080"
  APP_MESSAGE: "Welcome to Kubernetes"
```

```bash
kubectl apply -f app-config.yaml
kubectl get configmap app-config
```

## 4. Inject selected keys as environment variables

Create `configmap-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-demo
spec:
  containers:
    - name: app
      image: nginx:1.27
      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LOG_LEVEL
        - name: APP_PORT
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_PORT
```

```bash
kubectl apply -f configmap-pod.yaml
kubectl get pods
```

Verify:

```bash
kubectl exec -it configmap-demo -- /bin/sh
```

Inside the container:

```sh
echo $APP_ENV
echo $LOG_LEVEL
echo $APP_PORT
exit
```

Expected values:

```text
dev
INFO
8080
```

## 5. Inject all keys using envFrom

Create `configmap-envfrom-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-envfrom-demo
spec:
  containers:
    - name: app
      image: nginx:1.27
      envFrom:
        - configMapRef:
            name: app-config
```

```bash
kubectl apply -f configmap-envfrom-pod.yaml
kubectl exec -it configmap-envfrom-demo -- /bin/sh
```

Inside:

```sh
env
exit
```

`envFrom` imports all suitable keys from the referenced ConfigMap as environment variables.

## 6. Mount a ConfigMap as files

Create a file called `application.properties`:

```properties
APP_ENV=dev
LOG_LEVEL=INFO
APP_PORT=8080
```

Create a ConfigMap from the file:

```bash
kubectl create configmap file-config \
  --from-file=application.properties
kubectl get configmap file-config
```

Create `configmap-volume-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-volume-demo
spec:
  containers:
    - name: app
      image: nginx:1.27
      volumeMounts:
        - name: config-volume
          mountPath: /etc/app-config
  volumes:
    - name: config-volume
      configMap:
        name: file-config
```

Apply and inspect:

```bash
kubectl apply -f configmap-volume-pod.yaml
kubectl exec -it configmap-volume-demo -- /bin/sh
```

Inside:

```sh
ls -l /etc/app-config
cat /etc/app-config/application.properties
exit
```

## 7. What happens when a ConfigMap changes?

| ConfigMap usage | Update behavior |
|---|---|
| Environment variables | Existing container environment does not automatically change |
| Mounted ConfigMap volume | Files generally update eventually |
| Mounted with `subPath` | Updates are not propagated through that `subPath` mount |
| Application configuration | Application may need to reload or restart to use the new values |

For a Deployment, a controlled restart can be initiated when appropriate:

```bash
kubectl rollout restart deployment/<deployment-name>
```

## 8. ConfigMap vs Secret

| ConfigMap | Secret |
|---|---|
| Non-sensitive configuration | Sensitive configuration |
| Feature flags, URLs, settings | Passwords, tokens, credentials |
| Not intended for confidential data | Requires appropriate security controls |

Secrets are not automatically secure just because they are named Secrets. Consider RBAC, encryption at rest, secure handling and external secret management.

## 9. Troubleshooting

| Problem | Possible cause | Check |
|---|---|---|
| Pod fails to start | ConfigMap missing | `kubectl get configmap` |
| Environment variable missing | Key or reference incorrect | `kubectl describe pod` |
| Config doesn't appear updated | Environment variables don't refresh | Restart workload if appropriate |
| Mounted file missing | Volume or mount path misconfigured | `kubectl describe pod` |
| Wrong values | ConfigMap content incorrect | `kubectl get configmap -o yaml` |

Useful commands:

```bash
kubectl get configmaps
kubectl describe configmap <configmap-name>
kubectl get configmap <configmap-name> -o yaml
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- /bin/sh
```

## 10. Production best practices
- Separate configuration from application code and images.
- Use ConfigMaps only for non-sensitive data.
- Version-control declarative configuration.
- Validate configuration before deployment.
- Understand environment variable vs mounted-file update behavior.
- Plan application reloads or rollout restarts.
- Use Secrets or an external secrets management solution for sensitive values.
- Organize environment-specific configuration carefully.

## 11. Interview questions
1. What is a ConfigMap?
2. Why use ConfigMaps?
3. How do you create a ConfigMap?
4. How can ConfigMap values be injected into a Pod?
5. What is the difference between `env` and `envFrom`?
6. Can ConfigMaps be mounted as files?
7. What happens when a mounted ConfigMap changes?
8. Do environment variables update automatically?
9. ConfigMap vs Secret?
10. Can passwords be stored in ConfigMaps?
11. How do you troubleshoot a missing ConfigMap?
12. How would you manage configuration across Dev, QA and Production?

## 12. Practical challenge
- [ ] Create `web-config` with `ENVIRONMENT=dev`, `LOG_LEVEL=DEBUG`, `APP_VERSION=1.0`.
- [ ] Create an NGINX Pod using `envFrom`.
- [ ] Verify values inside the container.
- [ ] Create a ConfigMap from a file.
- [ ] Mount it into a Pod.
- [ ] Read the file from inside the container.
- [ ] Change the ConfigMap and observe the update behavior.
- [ ] Clean up all resources.

## 13. Key takeaway

ConfigMaps externalize non-sensitive application configuration, helping you deploy the same image into different environments without rebuilding it for every configuration change.

## Official documentation
- [Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)
- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)

**Next:** Day 67/100 — Kubernetes Secrets.
