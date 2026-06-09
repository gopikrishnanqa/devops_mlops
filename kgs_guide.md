# Kubernetes YAML Explained — Structured Notes

---

# 1. Pod YAML (`pod.yaml`)

## Purpose

A Pod is the smallest deployable unit in Kubernetes.

## Example Structure

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod
  labels:
    app: nginx

spec:
  containers:
    - name: nginx-container
      image: nginx:1.25
      ports:
        - containerPort: 80
```

## Line-by-Line Explanation

| Field            | Description                   |
| ---------------- | ----------------------------- |
| `apiVersion: v1` | Kubernetes API version        |
| `kind: Pod`      | Creates a Pod object          |
| `metadata`       | Information about the object  |
| `name`           | Pod name                      |
| `labels`         | Key-value identifiers         |
| `spec`           | Pod specification             |
| `containers`     | List of containers            |
| `image`          | Docker image used             |
| `containerPort`  | Port exposed inside container |

---

# 2. Deployment YAML (`deployment.yaml`)

## Purpose

Deployment manages Pods and ReplicaSets.

## Example Structure

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment
  labels:
    app: nginx

spec:
  replicas: 3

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
          image: nginx:1.25
          ports:
            - containerPort: 80
```

## Key Concepts

| Field         | Description            |
| ------------- | ---------------------- |
| `replicas`    | Number of Pod replicas |
| `selector`    | Matches labels         |
| `template`    | Pod template           |
| `matchLabels` | Selects Pods           |
| `containers`  | Container definitions  |

---

# 3. Service YAML (`service.yaml`)

## Purpose

Exposes Pods through a stable network endpoint.

## Example Structure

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

## Key Concepts

| Field        | Description           |
| ------------ | --------------------- |
| `type`       | Service type          |
| `selector`   | Selects matching Pods |
| `port`       | Service port          |
| `targetPort` | Container port        |

## Service Types

| Type           | Description         |
| -------------- | ------------------- |
| `ClusterIP`    | Internal access     |
| `NodePort`     | External via node   |
| `LoadBalancer` | Cloud load balancer |

---

# 4. ConfigMap YAML (`configmap.yaml`)

## Purpose

Stores non-sensitive configuration data.

## Example Structure

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config

data:
  APP_NAME: "MyApp"
  APP_ENV: "Production"
  LOG_LEVEL: "INFO"
```

## Key Concepts

| Field       | Description              |
| ----------- | ------------------------ |
| `data`      | Configuration key-values |
| `APP_NAME`  | Application name         |
| `APP_ENV`   | Environment              |
| `LOG_LEVEL` | Logging level            |

---

# 5. Secret YAML (`secret.yaml`)

## Purpose

Stores sensitive information.

## Example Structure

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: db-secret

type: Opaque

data:
  username: YWRtaW4=
  password: cGFzc3dvcmQ=
```

## Key Concepts

| Field               | Description           |
| ------------------- | --------------------- |
| `type: Opaque`      | Generic secret type   |
| `data`              | Base64 encoded values |
| `username/password` | Sensitive credentials |

## Important Note

Secrets are Base64 encoded, not encrypted.

---

# 6. Namespace YAML (`namespace.yaml`)

## Purpose

Divides cluster resources logically.

## Example Structure

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: nginx-namespace
```

## Key Concepts

| Field             | Description       |
| ----------------- | ----------------- |
| `kind: Namespace` | Creates namespace |
| `name`            | Namespace name    |

---

# 7. Complete Application Example

## Deployment

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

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
          image: nginx:1.25
          ports:
            - containerPort: 80
```

## Service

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

## Workflow

| Component  | Role                     |
| ---------- | ------------------------ |
| Deployment | Creates and manages Pods |
| Service    | Exposes Pods             |
| Labels     | Connect Pods to Services |

---

# Common Kubernetes YAML Fields

| Field        | Purpose                |
| ------------ | ---------------------- |
| `apiVersion` | API group version      |
| `kind`       | Kubernetes object type |
| `metadata`   | Object information     |
| `name`       | Resource name          |
| `labels`     | Identifiers            |
| `spec`       | Desired configuration  |
| `status`     | Current object state   |

---

# Useful Kubectl Commands

## Get Resources

```bash
kubectl get all
```

## Describe Resource

```bash
kubectl describe <object-name>
```

## View Logs

```bash
kubectl logs <pod-name>
```

## Delete Resource

```bash
kubectl delete -f file.yaml
```

---

# YAML File Extensions

| Extension | Usage     |
| --------- | --------- |
| `.yaml`   | YAML file |
| `.yml`    | YAML file |

---

# Kubernetes YAML Best Practices

| Best Practice                   | Description         |
| ------------------------------- | ------------------- |
| Use meaningful names            | Easier management   |
| Keep configs in version control | Better tracking     |
| Use namespaces                  | Resource isolation  |
| Use ConfigMaps                  | External configs    |
| Validate YAML                   | Prevent errors      |
| Add labels                      | Better organization |

---

# Important Reminders

| Reminder                   | Meaning                |
| -------------------------- | ---------------------- |
| YAML is declarative        | Define desired state   |
| Kubernetes is the engine   | Executes configuration |
| YAML defines state         | Infrastructure as code |
| Kubernetes makes it happen | Automates deployment   |
