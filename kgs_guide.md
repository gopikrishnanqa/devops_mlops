# Kubernetes YAML Explained — Line by Line

Kubernetes YAML describes the desired state of objects in the cluster.

---

# 1. Pod YAML (`pod.yaml`)

## YAML Example

```yaml id="bq0m2j"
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

| Line                        | Meaning                    |
| --------------------------- | -------------------------- |
| `1 → apiVersion: v1`        | Kubernetes API version     |
| `2 → kind: Pod`             | Type of Kubernetes object  |
| `3 → metadata:`             | Metadata of the object     |
| `4 → name: nginx-pod`       | Name of the Pod            |
| `5 → labels:`               | Labels are key-value pairs |
| `6 → app: nginx`            | Label value                |
| `7 → spec:`                 | Specification of the Pod   |
| `8 → containers:`           | List of containers         |
| `9 → name: nginx-container` | Container name             |
| `10 → image: nginx:1.25`    | Docker image               |
| `11 → ports:`               | Port configuration         |
| `12 → containerPort: 80`    | Exposed container port     |

## Important Note

Pod is the smallest deployable unit in Kubernetes.

---

# 2. Deployment YAML (`deployment.yaml`)
## Purpose
Deployment manages Pods and ReplicaSets.

## YAML Example

```yaml id="d8e4ph"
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

## Line-by-Line Explanation

| Line | Meaning                    |
| ---- | -------------------------- |
| `1`  | API version for Deployment |
| `2`  | Type: Deployment           |
| `3`  | Metadata                   |
| `4`  | Deployment name            |
| `5`  | Labels for Deployment      |
| `6`  | Label key-value            |
| `7`  | Deployment specification   |
| `8`  | Number of replicas         |
| `9`  | Selector for Pods          |
| `10` | Key to match labels        |
| `11` | Value to match labels      |
| `12` | Pod template               |
| `13` | Pod metadata               |
| `14` | Labels for Pods            |
| `15` | Label assignment           |
| `16` | Pod specification          |
| `17` | Container list             |
| `18` | Container name             |
| `19` | Container image            |
| `20` | Port configuration         |
| `21` | Container port             |

## Important Note

Deployment manages ReplicaSets and Pods.

---

# 3. Service YAML (`service.yaml`)

## YAML Example

```yaml id="e6d2bp"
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

## Line-by-Line Explanation

| Line | Meaning                    |
| ---- | -------------------------- |
| `1`  | API version for Service    |
| `2`  | Type: Service              |
| `3`  | Metadata                   |
| `4`  | Service name               |
| `5`  | Service specification      |
| `6`  | Service type               |
| `7`  | Selects Pods using labels  |
| `8`  | Select Pods with app=nginx |
| `9`  | Port configuration         |
| `10` | Protocol type              |
| `11` | Service port               |
| `12` | Target Pod port            |

## Important Note

Service provides a stable endpoint to access Pods.

| Field        | Description           |
| ------------ | --------------------- |
| `type`       | Service type          |
| `selector`   | Selects matching Pods |
| `port`       | Service port          |
| `targetPort` | Container port        |


| Type           | Description         |
| -------------- | ------------------- |
| `ClusterIP`    | Internal access     |
| `NodePort`     | External via node   |
| `LoadBalancer` | Cloud load balancer |


---

# 4. ConfigMap YAML (`configmap.yaml`)

## YAML Example

```yaml id="k5xjdc"
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config

data:
  APP_NAME: "MyApp"
  APP_ENV: "Production"
  LOG_LEVEL: "INFO"
```

## Line-by-Line Explanation

| Line | Meaning              |
| ---- | -------------------- |
| `1`  | API version          |
| `2`  | Type: ConfigMap      |
| `3`  | Metadata             |
| `4`  | ConfigMap name       |
| `5`  | Key-value data       |
| `6`  | Config key APP_NAME  |
| `7`  | Config key APP_ENV   |
| `8`  | Config key LOG_LEVEL |

## Important Note

ConfigMap stores non-sensitive configuration data.

| Field       | Description              |
| ----------- | ------------------------ |
| `data`      | Configuration key-values |
| `APP_NAME`  | Application name         |
| `APP_ENV`   | Environment              |
| `LOG_LEVEL` | Logging level            |


---

# 5. Secret YAML (`secret.yaml`)

## YAML Example

```yaml id="dfmq7k"
apiVersion: v1
kind: Secret

metadata:
  name: db-secret

type: Opaque

data:
  username: YWRtaW4=
  password: cGFzc3dvcmQ=
```

## Line-by-Line Explanation

| Line | Meaning          |
| ---- | ---------------- |
| `1`  | API version      |
| `2`  | Type: Secret     |
| `3`  | Metadata         |
| `4`  | Secret name      |
| `5`  | Secret type      |
| `6`  | Opaque secret    |
| `7`  | Key-value data   |
| `8`  | Encoded username |
| `9`  | Encoded password |

## Key Concepts

| Field               | Description           |
| ------------------- | --------------------- |
| `type: Opaque`      | Generic secret type   |
| `data`              | Base64 encoded values |
| `username/password` | Sensitive credentials |


## Important Note

Secret stores sensitive data using Base64 encoding.

---

# 6. Namespace YAML (`namespace.yaml`)

## YAML Example

```yaml id="x8r4bz"
apiVersion: v1
kind: Namespace

metadata:
  name: nginx-namespace
```

## Line-by-Line Explanation

| Line | Meaning         |
| ---- | --------------- |
| `1`  | API version     |
| `2`  | Type: Namespace |
| `3`  | Metadata        |
| `4`  | Namespace name  |

## Important Note

Namespaces divide cluster resources logically.

---

# 7. Complete Application Example

## Deployment YAML

```yaml id="b10b2q"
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

## Deployment Explanation

| Line | Meaning                  |
| ---- | ------------------------ |
| `1`  | API version              |
| `2`  | Deployment type          |
| `3`  | Metadata                 |
| `4`  | Deployment name          |
| `5`  | Deployment specification |
| `6`  | Replica count            |
| `7`  | Selector                 |
| `8`  | Match labels             |
| `9`  | Pod template             |
| `10` | Pod metadata             |
| `11` | Labels                   |
| `12` | Pod specification        |
| `13` | Containers               |
| `14` | Container image and port |

---

## Service YAML

```yaml id="p8gqz8"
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

## Service Explanation

| Line | Meaning               |
| ---- | --------------------- |
| `1`  | API version           |
| `2`  | Service type          |
| `3`  | Metadata              |
| `4`  | Service name          |
| `5`  | Service specification |
| `6`  | Service type          |
| `7`  | Selector              |
| `8`  | Label selector        |
| `9`  | Port configuration    |
| `10` | Protocol              |
| `11` | Service port          |
| `12` | Target Pod port       |

## Important Note

Deployment creates and manages Pods.
Service exposes the Pods.

---

# Common Fields in Kubernetes YAML

| Field        | Description            |
| ------------ | ---------------------- |
| `apiVersion` | API group version      |
| `kind`       | Kubernetes object type |
| `metadata`   | Object information     |
| `name`       | Object name            |
| `labels`     | Key-value identifiers  |
| `spec`       | Desired state          |
| `status`     | Current object state   |

---

# Useful Kubectl Commands

## Get All Resources

```bash id="xwx3ur"
kubectl get all
```

## Describe Resource

```bash id="a6pr64"
kubectl describe <object-name>
```

## View Logs

```bash id="u9ru11"
kubectl logs <pod-name>
```

## Delete Resource

```bash id="2j2x2n"
kubectl delete -f file.yaml
```

---

# File Extensions

| Extension | Usage     |
| --------- | --------- |
| `.yaml`   | YAML file |
| `.yml`    | YAML file |

---

# Kubernetes YAML Best Practices

| Best Practice                   | Purpose                |
| ------------------------------- | ---------------------- |
| Use meaningful names            | Better readability     |
| Keep configs in version control | Easy tracking          |
| Use namespaces                  | Resource isolation     |
| Use ConfigMaps                  | External configuration |
| Validate YAML before applying   | Prevent errors         |
| Use comments                    | Better documentation   |

---

# Remember

| Point                      | Meaning                   |
| -------------------------- | ------------------------- |
| YAML is declarative        | Define desired state      |
| Kubernetes is the engine   | Executes configuration    |
| YAML describes state       | Infrastructure definition |
| Kubernetes makes it happen | Automates deployment      |

| Line | Meaning                  |
| ---- | ------------------------ |
| `1`  | API version              |
| `2`  | Deployment type          |
| `3`  | Metadata                 |
| `4`  | Deployment name          |
| `5`  | Deployment specification |
| `6`  | Replica count            |
| `7`  | Selector                 |
| `8`  | Match labels             |
| `9`  | Pod template             |
| `10` | Pod metadata             |
| `11` | Labels                   |
| `12` | Pod specification        |
| `13` | Containers               |
| `14` | Container image and port |
