# Kubernetes Practice Manifests

A set of numbered YAML manifests for learning core Kubernetes concepts step by step, using a sample `roboshop` project. Each file builds on the last, starting from a namespace and ending with a Deployment.

## Prerequisites

- A running Kubernetes cluster (minikube, kind, k3s, or similar)
- `kubectl` configured to talk to your cluster

## Files

| File | Concept | What it does |
|---|---|---|
| `01-namespace.yaml` | Namespace | Creates the `roboshop` namespace with `project`/`environment` labels |
| `02-pod.yaml` | Pod basics | Runs a single `nginx` pod inside the `roboshop` namespace |
| `03-multi-container.yaml` | Multi-container pods | Runs `nginx` and `almalinux` (sleeping) in the same pod, sharing network/storage |
| `04-labels.yaml` | Labels | Adds `project`, `component`, `environment` labels to a pod for grouping/selection |
| `05-annotations.yaml` | Annotations | Adds non-identifying metadata (registry URL, Jenkins build link) alongside labels |
| `06-resources.yaml` | Resource requests/limits | Sets soft (`requests`) and hard (`limits`) CPU/memory bounds on a container |
| `07-env.yaml` | Environment variables | Injects plain key/value env vars directly into a container |
| `08-configmap.yaml` | ConfigMap | Defines reusable config data (`course`, `duration`, `trainer`) |
| `09-pod-configmap.yaml` | Consuming a ConfigMap | Loads all keys from `nginx-configmap` into a pod via `envFrom` |
| `10-secrets.yaml` | Secret | Stores base64-encoded `username`/`password` values |
| `11-pod-secrets.yaml` | Consuming a Secret | Loads all keys from `nginx-secret` into a pod via `envFrom` |
| `12-service.yaml` | Service (ClusterIP) | Exposes pods matching the frontend labels on port 80 inside the cluster |
| `13-service-test.yaml` | Test pod | A throwaway `almalinux` pod for `curl`-ing services from inside the cluster |
| `14-service-np.yaml` | Service (NodePort) | Exposes the same pods externally on node port `30771` |
| `15-svc-lb.yaml` | Service (LoadBalancer) | Same as above, but requests a cloud load balancer (falls back to NodePort behavior without one) |
| `16-replicaset.yaml` | ReplicaSet | Keeps 3 replicas of an `nginx` pod running, matched by labels |
| `17-deployment.yaml` | Deployment | Manages a ReplicaSet for you; demonstrates rolling image updates with `kubernetes.io/change-cause` |

## Usage

Apply files individually, in order:

```bash
kubectl apply -f 01-namespace.yaml
kubectl apply -f 02-pod.yaml
# ...and so on
```

Or apply everything at once (note: numeric prefixes keep them in the right order):

```bash
kubectl apply -f .
```

Check what got created:

```bash
kubectl get all -n roboshop
kubectl get pods,svc,rs,deploy
```

Clean up:

```bash
kubectl delete -f .
```

## Notes

- `12-service.yaml`, `14-service-np.yaml`, and `15-svc-lb.yaml` all select pods using the same labels (`project=roboshop, component=frontend, environment=dev`) — apply `04-labels.yaml` or `05-annotations.yaml` first so a matching pod exists.
- `10-secrets.yaml` uses plain base64 encoding for demo purposes only. **Do not commit real credentials** — use `kubectl create secret` or a secrets manager for anything beyond practice.
- `17-deployment.yaml` shows how to bump an image version (`nginx:1.29.7`) and track the change with the `kubernetes.io/change-cause` annotation, visible via:
  ```bash
  kubectl rollout history deployment/nginx
  ```# k8s
