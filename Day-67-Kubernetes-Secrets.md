# Day 67/100 — Kubernetes Secrets

## 🎯 Objective
Learn how Kubernetes Secrets store and deliver sensitive information to applications without hardcoding credentials into application code or container images.

> **Important security note:** Kubernetes Secrets are Base64-encoded by default, not automatically encrypted. Protect them with RBAC, encryption at rest, and secure workflows.

## 1. Why Secrets?
Applications often need sensitive values such as database credentials, API tokens, SSH keys, TLS certificates, and registry credentials. Hardcoding them in application code, Dockerfiles, or repositories creates risk.

## 2. What is a Kubernetes Secret?
A Secret is a Kubernetes API object designed to hold small amounts of sensitive data.

Common types:
- `Opaque` — generic key/value data
- `kubernetes.io/tls` — TLS certificate and private key
- `kubernetes.io/dockerconfigjson` — container registry credentials
- `kubernetes.io/service-account-token` — legacy token Secret; modern workloads generally use projected, short-lived tokens instead

## 3. Create a Secret using the CLI
Use illustrative credentials only in this lab.

```bash
kubectl create secret generic app-secret \
  --from-literal=username=demo-user \
  --from-literal=password='ChangeMe-123!'
```

Inspect it:
```bash
kubectl get secrets
kubectl describe secret app-secret
kubectl get secret app-secret -o yaml
```

YAML output contains encoded data. Avoid exposing real credentials in terminal logs or shared screens.

## 4. Create a Secret using YAML
Base64-encode lab values:
```bash
echo -n 'demo-user' | base64
echo -n 'ChangeMe-123!' | base64
```

Example manifest:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  username: ZGVtby11c2Vy
  password: Q2hhbmdlTWUtMTIzIQ==
```

Apply:
```bash
kubectl apply -f secret.yaml
kubectl get secret app-secret
```

Decode a value:
```bash
kubectl get secret app-secret -o jsonpath='{.data.password}' | base64 --decode
```

> Base64 is encoding—not encryption. Do not commit real Secret manifests or encoded credentials to Git.

## 5. Inject Secret values as environment variables
Example Pod:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo App started; sleep 3600"]
      env:
        - name: APP_USERNAME
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: username
        - name: APP_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: password
```

Deploy and verify (avoid printing passwords):
```bash
kubectl apply -f secret-pod.yaml
kubectl get pod secret-demo
kubectl exec secret-demo -- printenv APP_USERNAME
```

Load all keys using `envFrom`:
```yaml
envFrom:
  - secretRef:
      name: app-secret
```
Prefer explicit references if you want to limit which values a workload receives.

## 6. Mount Secrets as files
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-volume-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: app-secret-volume
          mountPath: /etc/app-secrets
          readOnly: true
  volumes:
    - name: app-secret-volume
      secret:
        secretName: app-secret
```

Check mounted filenames:
```bash
kubectl exec secret-volume-demo -- ls /etc/app-secrets
```

Secret volume updates can propagate eventually, although applications may need to reload files. Secret mounts using `subPath` do not receive automatic updates.

## 7. Docker registry Secret
```bash
kubectl create secret docker-registry regcred \
  --docker-server=<registry-server> \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email>
```

Use it in a Pod:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-image-demo
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: app
      image: <private-image>
```
Protect credentials entered in command-line arguments, shell history, process listings, and automation logs. Use a secure workflow for your environment.

## 8. Simplified Secret delivery
```text
Pod manifest references Secret
          |
          v
Kubernetes API and authorization
          |
          v
Secret available to authorized workload
          |
          +--> Environment variable
          |
          +--> Mounted file
```
The security controls depend on cluster configuration. Secrets are not magically protected simply because they are Secret objects.

## 9. Secret vs ConfigMap

| Feature | ConfigMap | Secret |
|---|---|---|
| Intended use | Non-sensitive configuration | Sensitive configuration |
| Example | App settings, feature flags | Passwords, tokens |
| Data representation | Plain values | Base64 in API representation by default |
| Encryption | Not intended for sensitive data | Encryption at rest must be configured/verified |
| Access | RBAC applies | RBAC applies; restrict more carefully |

## 10. Production security practices
- Enable and verify encryption at rest for Secret data in etcd.
- Apply least-privilege RBAC; restrict `get`, `list`, and `watch` permissions on Secrets.
- Never commit real Secret values to Git—even Base64-encoded values.
- Consider external Secret managers such as Azure Key Vault, AWS Secrets Manager, or HashiCorp Vault, with appropriate integration tooling.
- Rotate credentials and establish a rotation/revocation process.
- Avoid exposing Secret values through logs, shell history, command-line arguments, CI/CD output, or screenshots.
- Use read-only mounts where appropriate.
- Use short-lived credentials when possible.
- Audit access and review cluster security configuration.

## 11. Troubleshooting
```bash
kubectl get secrets
kubectl describe secret app-secret
kubectl describe pod secret-demo
kubectl get pod secret-demo -o yaml
kubectl logs secret-demo
```

Common issues:
- **Secret not found:** check name and namespace.
- **Key not found:** ensure the referenced key exists.
- **Pod not starting:** inspect events with `kubectl describe pod`.
- **Private image cannot be pulled:** verify registry Secret, registry URL, and `imagePullSecrets`.
- **Application uses an old value:** investigate delivery method and whether the app reloads it.

## 12. Hands-on challenge
1. Create an `app-secret` with username and password.
2. Create a Pod consuming them through explicit `secretKeyRef` references.
3. Create another Pod mounting the Secret as files.
4. Verify file presence without displaying sensitive values.
5. Update the Secret and investigate each delivery method.
6. Delete lab resources.

Cleanup:
```bash
kubectl delete pod secret-demo secret-volume-demo --ignore-not-found
kubectl delete secret app-secret --ignore-not-found
```

## 13. Interview questions
1. What is a Kubernetes Secret?
2. Is Base64 encryption?
3. How can a Pod consume a Secret?
4. ConfigMap vs Secret?
5. How do Secret volume updates behave?
6. Why restrict RBAC for Secrets?
7. How can Secrets be secured in production?
8. What are external Secret-management solutions?

## 📚 Official documentation
- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Secret good practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Configure a Pod to use a Secret](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-secret/)

---
**Day 67/100 complete — Kubernetes Secrets 🔐**
