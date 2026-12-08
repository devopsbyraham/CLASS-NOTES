# Kubernetes — Complete DevOps Notes

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-Learning%20Notes-blue)
![Platform](https://img.shields.io/badge/Platform-Cloud%20%26%20Self--Managed-success)

A structured, beginner-friendly and interview-focused guide to Kubernetes, based on the Kubernetes portion of the class notes. This README starts with **Kubernetes** and intentionally excludes the earlier Docker, Docker Compose, Docker Swarm, ECS, and ECR lessons.

## Table of Contents

1. [Kubernetes Introduction](#1-kubernetes-introduction)
2. [Kubernetes Architecture](#2-kubernetes-architecture)
3. [Kubernetes Cluster Types](#3-kubernetes-cluster-types)
4. [Minikube and kubectl](#4-minikube-and-kubectl)
5. [Pods](#5-pods)
6. [Labels and Selectors](#6-labels-and-selectors)
7. [ReplicaSets](#7-replicasets)
8. [Deployments and Rollouts](#8-deployments-and-rollouts)
9. [Init Containers and Sidecars](#9-init-containers-and-sidecars)
10. [Jobs and CronJobs](#10-jobs-and-cronjobs)
11. [kOps](#11-kops)
12. [Services](#12-services)
13. [Namespaces](#13-namespaces)
14. [Metrics Server and Autoscaling](#14-metrics-server-and-autoscaling)
15. [DaemonSets](#15-daemonsets)
16. [Storage, PV, PVC and CSI](#16-storage-pv-pvc-and-csi)
17. [Environment Variables, ConfigMaps and Secrets](#17-environment-variables-configmaps-and-secrets)
18. [Multi-Container Pods](#18-multi-container-pods)
19. [Building a Cluster with kubeadm](#19-building-a-cluster-with-kubeadm)
20. [Kubernetes Cluster Upgrades](#20-kubernetes-cluster-upgrades)
21. [Scheduling, Taints and Affinity](#21-scheduling-taints-and-affinity)
22. [Resource Requests, Limits and Quotas](#22-resource-requests-limits-and-quotas)
23. [Static Pods](#23-static-pods)
24. [Priority Classes and Preemption](#24-priority-classes-and-preemption)
25. [RBAC](#25-rbac)
26. [Service Accounts](#26-service-accounts)
27. [Private Image Registry Credentials](#27-private-image-registry-credentials)
28. [etcd Backup and Restore](#28-etcd-backup-and-restore)
29. [Helm](#29-helm)
30. [Metrics and Monitoring with Prometheus and Grafana](#30-metrics-and-monitoring-with-prometheus-and-grafana)
31. [Ingress](#31-ingress)
32. [CNI Networking](#32-cni-networking)
33. [Kubernetes AI Tools](#33-kubernetes-ai-tools)
34. [Deployment Strategies](#34-deployment-strategies)
35. [Argo CD and GitOps](#35-argo-cd-and-gitops)
36. [Microservices Project Explanation](#36-microservices-project-explanation)
37. [Kustomize](#37-kustomize)
38. [Custom Resource Definitions](#38-custom-resource-definitions)
39. [Admission Controllers](#39-admission-controllers)
40. [StatefulSets](#40-statefulsets)
41. [Network Policies](#41-network-policies)
42. [Security Context](#42-security-context)
43. [Interview Quick Revision](#43-interview-quick-revision)

---

## 1. Kubernetes Introduction

**Simple meaning: Kubernetes manages containerized applications across a cluster of machines.**

Kubernetes (K8s) is an open-source container orchestration platform. It automates many tasks involved in deploying, managing, scaling, and maintaining containerized applications.

### Why Kubernetes?

- Deploy applications across multiple nodes.
- Maintain the desired number of application replicas.
- Restart or replace failed Pods.
- Expose applications through Services and Ingress.
- Scale workloads based on demand.
- Manage application configuration and storage.
- Control access to cluster resources.

### Brief history

- Google developed an internal cluster-management system called Borg.
- Kubernetes was announced as an open-source project in 2014.
- Kubernetes 1.0 was released in 2015.
- Kubernetes is now an open-source project hosted by the Cloud Native Computing Foundation (CNCF).

### Basic hierarchy

```text
Cluster
  |
  +-- Node
        |
        +-- Pod
              |
              +-- Container
                    |
                    +-- Application
```

**Interview definition:** Kubernetes is an open-source container orchestration platform used to automate deployment, scaling, networking, and management of containerized applications.

## 2. Kubernetes Architecture

A Kubernetes cluster has two major parts:

- **Control plane:** Makes cluster-level decisions and manages cluster state.
- **Worker nodes:** Run application Pods.

### Control plane components

| Component | Simple meaning | Responsibility |
|---|---|---|
| kube-apiserver | Entry point | Exposes the Kubernetes API and processes API requests. |
| etcd | Cluster database | Stores Kubernetes cluster state as key-value data. |
| kube-scheduler | Placement decision-maker | Selects a suitable node for newly created Pods. |
| kube-controller-manager | Desired-state manager | Runs controllers that reconcile actual state with desired state. |
| cloud-controller-manager | Cloud integration | Integrates Kubernetes with supported cloud-provider APIs. |

### Worker node components

| Component | Simple meaning | Responsibility |
|---|---|---|
| kubelet | Node agent | Ensures Pods assigned to the node are running as specified. |
| kube-proxy | Network rules manager | Implements Service networking where the selected network implementation uses kube-proxy. |
| Container runtime | Runs containers | Starts and manages containers for Pods. |
| Pod | Workload unit | Smallest deployable Kubernetes object; contains one or more containers. |

### Request flow

```text
User / kubectl
      |
      v
kube-apiserver
      |
      +------> etcd (stores cluster state)
      |
      +------> scheduler (selects a node)
      |
      +------> controllers (reconcile desired state)
                       |
                       v
                  Worker node
                       |
                     kubelet
                       |
                       v
                      Pod
```

**Easy memory:**
- API Server = Communicates with the cluster.
- etcd = Stores cluster information.
- Scheduler = Chooses where a Pod runs.
- Controllers = Keep actual state aligned with desired state.
- kubelet = Ensures Pods run on a node.
- kube-proxy = Helps implement Service networking.

## 3. Kubernetes Cluster Types

### Self-managed clusters

The team is responsible for provisioning and operating the cluster.

| Tool | Typical use |
|---|---|
| Minikube | Local learning and development cluster |
| kubeadm | Bootstrap and manage Kubernetes clusters |
| kOps | Provision and manage production-style clusters, especially on supported cloud platforms |
| kind | Run Kubernetes clusters using nodes hosted in containers |
| Kubespray | Deploy Kubernetes using Ansible automation |

### Managed Kubernetes services

The cloud provider manages much of the control-plane infrastructure.

| Cloud provider | Service |
|---|---|
| AWS | Amazon EKS — Elastic Kubernetes Service |
| Microsoft Azure | AKS — Azure Kubernetes Service |
| Google Cloud | GKE — Google Kubernetes Engine |

## 4. Minikube and kubectl

### Minikube

**Simple meaning: A convenient local Kubernetes cluster.**

Minikube creates a Kubernetes cluster for learning, development, testing, and experimentation. A common setup uses a single node where control-plane and workload components run together.

Typical learning-machine requirements from the class notes:

- 2 CPUs or more.
- 2 GB free memory or more.
- Around 20 GB free disk space.
- Internet connectivity.
- A supported VM or container driver.

Minikube is useful for learning. Production environments normally use an architecture designed for high availability and operational requirements.

### kubectl

`kubectl` is the command-line tool used to communicate with a Kubernetes API server.

Common commands:

```bash
kubectl version --client
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
kubectl get pods --all-namespaces
```

### Example Minikube installation on Ubuntu

Check the current installation instructions for your operating system and chosen Minikube driver before running installation commands.

```bash
sudo apt-get update
sudo apt-get install -y curl wget

# Install Minikube using the official installation instructions.
# Install kubectl using the official Kubernetes instructions.

minikube version
kubectl version --client

# Start the local cluster using a driver installed on your machine.
minikube start

kubectl get nodes
kubectl get pods -A
```

Useful Minikube commands:

```bash
minikube status
minikube stop
minikube start
minikube delete
minikube addons list
minikube addons enable metrics-server
```

## 5. Pods

**Simple meaning: A Pod is the smallest deployable unit in Kubernetes.**

A Pod contains one or more containers. Containers inside the same Pod share the Pod network namespace and can share mounted volumes.

Important points:

- Most Pods contain one application container.
- Multi-container Pods are used when containers need to work closely together.
- Containers in a Pod share the same Pod IP and can communicate through `localhost`.
- Pods are ephemeral; a Pod may be replaced.
- Controllers such as Deployments create replacement Pods when needed.

### Create a Pod imperatively

```bash
kubectl run pod1 --image=nginx
kubectl get pods
kubectl get pods -o wide
kubectl describe pod pod1
kubectl delete pod pod1
```

### Create a Pod declaratively

Create `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod1
  labels:
    app: demo
spec:
  containers:
    - name: nginx
      image: nginx:stable
      ports:
        - containerPort: 80
```

Apply and inspect:

```bash
kubectl apply -f pod.yaml
kubectl get pods
kubectl get pod pod1 -o wide
kubectl describe pod pod1
kubectl logs pod1
kubectl delete -f pod.yaml
```

### Mandatory manifest structure

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example
spec:
  containers:
    - name: app
      image: nginx
```

### Generate YAML from an existing object

```bash
kubectl get pod pod1 -o yaml
kubectl get pod pod1 -o yaml > pod-export.yaml
```

### Common troubleshooting

| Status or error | What to check |
|---|---|
| `ErrImagePull` / `ImagePullBackOff` | Image name, tag, registry access, image pull secret, and network access |
| `Pending` | Node capacity, scheduling rules, taints, PVC binding, and events |
| `CrashLoopBackOff` | Container logs, command, configuration, probes, and resource limits |

Useful commands:

```bash
kubectl describe pod pod1
kubectl logs pod1
kubectl logs pod1 --previous
kubectl get events --sort-by='.lastTimestamp'
```

## 6. Labels and Selectors

**Labels:** Key-value pairs attached to Kubernetes objects.

Labels help organize and identify Pods and other resources.

Example:

```bash
kubectl run pod1 --image=nginx --labels="env=dev,app=swiggy"
kubectl get pods --show-labels
```

**Selectors:** Queries that select objects based on labels.

Common selector styles:

- Equality-based: `app=swiggy`
- Set-based: `app in (swiggy,paytm)`

Examples:

```bash
kubectl get pods -l app=swiggy
kubectl get pods -l 'env in (dev,test)'
kubectl get pods -l app!=payments
```

Controllers and Services use selectors to identify the Pods they manage or route traffic to.

## 7. ReplicaSets

**Simple meaning: Maintain the required number of identical Pods.**

A ReplicaSet ensures that the desired number of matching Pods are running. If a managed Pod is deleted or becomes unavailable, the ReplicaSet creates a replacement.

Important points:

- Uses a Pod template.
- Uses labels and selectors to identify Pods.
- Maintains the configured replica count.
- A Deployment normally manages ReplicaSets for application rollouts.

### ReplicaSet manifest

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: movies
spec:
  replicas: 3
  selector:
    matchLabels:
      app: movies
  template:
    metadata:
      labels:
        app: movies
    spec:
      containers:
        - name: nginx
          image: nginx:stable
```

Commands:

```bash
kubectl apply -f replicaset.yaml
kubectl get rs
kubectl get pods -o wide
kubectl describe rs movies
kubectl edit rs movies
kubectl scale rs/movies --replicas=5
kubectl delete rs movies
kubectl get pods -l app=movies
```

A ReplicaSet maintains replicas, but a Deployment is the preferred higher-level resource for managing application updates and rollbacks.

## 8. Deployments and Rollouts

**Simple meaning: Manage application releases and updates.**

A Deployment manages ReplicaSets and provides declarative updates for Pods.

It supports:

- Scaling replicas.
- Rolling updates.
- Rollback to a previous revision.
- Pausing and resuming rollouts.
- Maintaining the desired number of Pods.

Relationship:

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
```

### Deployment manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: movies
  labels:
    app: movies
spec:
  replicas: 3
  selector:
    matchLabels:
      app: movies
  template:
    metadata:
      labels:
        app: movies
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Commands:

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get rs
kubectl get pods -o wide
kubectl describe deployment movies
kubectl edit deployment movies
kubectl scale deployment/movies --replicas=5
```

Generate a manifest without creating the object:

```bash
kubectl create deployment movies \
  --image=nginx:stable \
  --replicas=4 \
  --dry-run=client \
  -o yaml > movies-deployment.yaml
```

### Rollout commands

```bash
kubectl rollout status deployment/movies
kubectl rollout history deployment/movies
kubectl rollout history deployment/movies --revision=2
kubectl rollout undo deployment/movies
kubectl rollout undo deployment/movies --to-revision=1
kubectl rollout pause deployment/movies
kubectl rollout resume deployment/movies
```

A rolling update gradually replaces old Pods with new Pods according to the Deployment strategy and its availability settings.

## 9. Init Containers and Sidecars

### Init containers

**Simple meaning: Run setup tasks before the main application starts.**

Init containers run before application containers. They normally complete successfully and exit before the main application containers start.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-example
spec:
  initContainers:
    - name: wait
      image: busybox:1.36
      command: ["sh", "-c", "echo Initializing; sleep 2"]
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo Application started; sleep 3600"]
```

### Sidecar containers

**Simple meaning: A helper container that supports the main application.**

A sidecar runs alongside the main application container in the same Pod. It can provide logging, proxying, monitoring, or other supporting functions.

Example: a main container writes a log file to a shared volume while a sidecar tails that file.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-example
spec:
  containers:
    - name: app
      image: busybox:1.36
      command:
        - sh
        - -c
        - "while true; do date >> /shared/app.log; sleep 5; done"
      volumeMounts:
        - name: shared-logs
          mountPath: /shared

    - name: log-reader
      image: busybox:1.36
      command: ["sh", "-c", "tail -F /shared/app.log"]
      volumeMounts:
        - name: shared-logs
          mountPath: /shared

  volumes:
    - name: shared-logs
      emptyDir: {}
```

Read logs from a specific container:

```bash
kubectl logs sidecar-example -c app
kubectl logs sidecar-example -c log-reader
```

### Multi-container design patterns

| Pattern | Simple explanation |
|---|---|
| Sidecar | A helper container supports the main application. |
| Init container | Performs initialization before the main containers start. |
| Ambassador | A helper proxy container handles communication to external services. |
| Adapter | A helper container transforms or standardizes output for another system. |

## 10. Jobs and CronJobs

### Job

**Simple meaning: Run a task until it completes successfully.**

Jobs are useful for finite tasks such as database backups, batch processing, or one-time maintenance.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: sample-job
spec:
  backoffLimit: 4
  template:
    spec:
      containers:
        - name: task
          image: busybox:1.36
          command: ["sh", "-c", "echo Backup task completed"]
      restartPolicy: Never
```

Commands:

```bash
kubectl apply -f job.yaml
kubectl get jobs
kubectl get pods
kubectl logs job/sample-job
```

### CronJob

**Simple meaning: Run a task on a schedule.**

CronJobs create Jobs according to a cron schedule.

Example: run a task every minute.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello
spec:
  schedule: "*/1 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: hello
              image: busybox:1.36
              command:
                - /bin/sh
                - -c
                - date; echo "Hello from Kubernetes"
          restartPolicy: OnFailure
```

Commands:

```bash
kubectl apply -f cronjob.yaml
kubectl get cronjobs
kubectl get jobs
kubectl get pods
kubectl logs <pod-name>
```

CronJobs are useful for scheduled backups, reports, notifications, and periodic maintenance. For production, also consider concurrency policy, missed schedules, job history limits, and time zones.

## 11. kOps

**Simple meaning: Automate Kubernetes cluster provisioning and operations.**

kOps (Kubernetes Operations) is an open-source tool used to create, update, and manage Kubernetes clusters on supported infrastructure providers.

Capabilities include:

- Cluster provisioning and configuration.
- Highly available control-plane configurations.
- Cluster upgrades and rolling updates.
- Instance group management.
- Cluster add-on management.
- Generating infrastructure configuration for supported providers.

### Typical AWS kOps workflow

1. Prepare an AWS account and a state-store bucket.
2. Configure AWS permissions using an appropriately scoped IAM role.
3. Install `kubectl` and `kops`.
4. Configure the kOps state store.
5. Create the cluster configuration.
6. Apply the configuration.
7. Validate the cluster.
8. Manage instance groups and cluster lifecycle.

Example commands (replace placeholders):

```bash
# Configure AWS credentials using an approved role/profile.
aws configure

# Set the kOps state store.
export KOPS_STATE_STORE="s3://YOUR-KOPS-STATE-BUCKET"

# Create a cluster configuration.
kops create cluster \
  --name YOUR-CLUSTER-NAME \
  --zones YOUR-AWS-REGION-a \
  --control-plane-count=1 \
  --control-plane-size YOUR-INSTANCE-TYPE \
  --node-count=2 \
  --node-size YOUR-INSTANCE-TYPE

# Apply the desired cluster configuration.
kops update cluster --name YOUR-CLUSTER-NAME --yes

# Validate cluster readiness.
kops validate cluster --wait 10m

# Inspect clusters and instance groups.
kops get cluster
kops get ig --name YOUR-CLUSTER-NAME

# Delete the cluster through kOps when it is no longer required.
kops delete cluster --name YOUR-CLUSTER-NAME --yes
```

**Important:** Do not copy old AMI IDs, access keys, tokens, or state-bucket names from classroom examples. Use current compatible versions and least-privilege IAM permissions. Confirm the cluster name and state store before deleting anything.

## 12. Services

**Simple meaning: Give Pods a stable network endpoint.**

Pods can be replaced and their IP addresses can change. A Service provides a stable endpoint and selects matching Pods using labels.

### Important Service fields

| Field | Meaning |
|---|---|
| `selector` | Selects the target Pods. |
| `port` | Port exposed by the Service. |
| `targetPort` | Port on the selected Pod. |
| `nodePort` | Port opened on nodes for a NodePort Service. |
| `type` | Service exposure type. |

### Service types

| Type | Simple explanation | Common use |
|---|---|---|
| ClusterIP | Internal cluster address | Internal application-to-application communication |
| NodePort | Exposes a port on each node | Basic external access or testing |
| LoadBalancer | Requests an external load balancer from a supported provider | External application access |
| ExternalName | Maps a Service name to an external DNS name | DNS alias to an external service |

### ClusterIP example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: movies
spec:
  replicas: 3
  selector:
    matchLabels:
      app: movies
  template:
    metadata:
      labels:
        app: movies
    spec:
      containers:
        - name: web
          image: nginx:stable
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: movies-service
spec:
  type: ClusterIP
  selector:
    app: movies
  ports:
    - port: 80
      targetPort: 80
```

### NodePort example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: movies-nodeport
spec:
  type: NodePort
  selector:
    app: movies
  ports:
    - port: 80
      targetPort: 80
      nodePort: 31111
```

The default NodePort range is `30000–32767`.

### LoadBalancer example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: movies-public
spec:
  type: LoadBalancer
  selector:
    app: movies
  ports:
    - port: 80
      targetPort: 80
```

A supported cloud integration provisions or configures an external load balancer. Cloud permissions, subnet tags, firewall rules, and provider-specific settings may be required.

Commands:

```bash
kubectl get services
kubectl get svc
kubectl describe svc movies-service
kubectl get endpoints
kubectl get endpointslices
```

## 13. Namespaces

**Simple meaning: Divide one cluster into logical spaces for teams or environments.**

Namespaces organize namespaced Kubernetes objects and help teams separate resources.

Common namespaces:

| Namespace | Purpose |
|---|---|
| `default` | Default namespace when none is specified |
| `kube-system` | Kubernetes system components |
| `kube-public` | Publicly readable cluster information, when used |
| `kube-node-lease` | Node lease objects used for node heartbeats |

Important points:

- Deployments, Pods, and Services are namespaced objects.
- Nodes, PersistentVolumes, and StorageClasses are cluster-scoped objects.
- Namespace separation alone is not a complete security boundary.
- Use RBAC, NetworkPolicies, and resource quotas for stronger controls.

### Commands

```bash
kubectl get namespaces
kubectl get pods -n kube-system
kubectl get pods -n default
kubectl get pods -A

kubectl create namespace dev
kubectl create namespace test

kubectl run dev-pod --image=nginx -n dev
kubectl get pods -n dev
kubectl get pods -n test

kubectl config set-context --current --namespace=dev
kubectl config view --minify
kubectl delete namespace dev
```

**Memory trick:** Cluster = House; Namespace = Room; Teams = People using the rooms.

## 14. Metrics Server and Autoscaling

### Metrics Server

**Simple meaning: Provides recent CPU and memory usage metrics for Kubernetes resources.**

Metrics Server collects resource usage data from nodes and Pods and makes it available through the Kubernetes Metrics API.

It is commonly used by:

- `kubectl top`.
- Horizontal Pod Autoscaler (HPA).
- Other autoscaling components that consume resource metrics.

Install it using the official instructions for your cluster:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

kubectl get pods -n kube-system
kubectl top nodes
kubectl top pods
```

For some self-managed environments, kubelet certificate or network configuration may need attention. Do not disable TLS verification as a default production workaround.

### Resource requests example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: movies
spec:
  replicas: 1
  selector:
    matchLabels:
      app: movies
  template:
    metadata:
      labels:
        app: movies
    spec:
      containers:
        - name: app
          image: nginx:stable
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

### Horizontal Pod Autoscaler (HPA)

**Simple meaning: Increase or decrease Pod replicas based on metrics.**

Example command:

```bash
kubectl autoscale deployment movies \
  --cpu-percent=50 \
  --min=2 \
  --max=10
```

Inspect the HPA:

```bash
kubectl get hpa
kubectl describe hpa movies
kubectl get pods --watch
```

An HPA based on CPU utilization needs CPU resource requests to calculate utilization. Metrics Server must be working for resource-metric-based scaling.

Example HPA manifest:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: movies-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: movies
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

### Vertical Pod Autoscaler (VPA)

**Simple meaning: Recommend or adjust CPU and memory requests for Pods.**

VPA is installed separately and uses its own components and custom resources.

Example VPA resource:

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: movies-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: movies
  updatePolicy:
    updateMode: "Off"
```

Common VPA modes include `Off`, `Initial`, and `Auto` depending on the VPA version and configuration. Understand the operational impact before enabling automatic updates.

## 15. DaemonSets

**Simple meaning: Run a Pod on each eligible node.**

A DaemonSet ensures that a copy of a Pod runs on each node that matches its scheduling rules.

Common use cases:

- Node-level logging agents.
- Monitoring agents.
- Storage or networking agents.
- Node security agents.

Example:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      containers:
        - name: agent
          image: busybox:1.36
          command: ["sh", "-c", "while true; do sleep 3600; done"]
```

Commands:

```bash
kubectl get daemonsets
kubectl get ds -A
kubectl describe daemonset node-agent
```

A DaemonSet normally creates Pods for eligible nodes, subject to node selectors, affinity, taints, and tolerations.

## 16. Storage, PV, PVC and CSI

### CSI — Container Storage Interface

CSI is a standard interface that allows storage providers to integrate storage systems with Kubernetes through CSI drivers.

### Common volume types

| Volume type | Meaning | Lifetime |
|---|---|---|
| `emptyDir` | Temporary shared directory for containers in a Pod | Exists while the Pod is assigned to the node |
| `hostPath` | Mounts a path from the node filesystem | Data is tied to that node path |
| PersistentVolume | Represents provisioned cluster storage | Managed independently from an individual Pod |
| PersistentVolumeClaim | A request for storage | Bound to a suitable PV or dynamically provisioned storage |

### PV and PVC relationship

```text
Storage provider / administrator
              |
              v
     PersistentVolume (PV)
              |
       PersistentVolumeClaim
              |
              v
             Pod
```

- **PV:** Represents storage available to the cluster.
- **PVC:** Requests storage with required capacity and access modes.
- Kubernetes binds a PVC to a matching PV or provisions storage dynamically through a StorageClass.
- A PVC can remain `Pending` when no suitable storage is available.

### Example PersistentVolume

The following is a conceptual example. The storage backend and volume identifier must exist and be valid for your environment.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data/my-pv
```

### Example PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 10Gi
```

### Mount a PVC in a Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: storage-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: storage-demo
  template:
    metadata:
      labels:
        app: storage-demo
    spec:
      containers:
        - name: app
          image: busybox:1.36
          command: ["sh", "-c", "while true; do sleep 3600; done"]
          volumeMounts:
            - name: app-storage
              mountPath: /data
      volumes:
        - name: app-storage
          persistentVolumeClaim:
            claimName: my-pvc
```

### Reclaim policies

| Policy | Meaning |
|---|---|
| `Retain` | Keep the underlying storage after the claim is released; manual cleanup or recovery may be needed. |
| `Delete` | Delete the PV and, where supported by the provisioner, the backing storage. |
| `Recycle` | Deprecated; do not use for new configurations. |

### Access modes

| Mode | Meaning |
|---|---|
| `ReadWriteOnce` (RWO) | Read-write mounting by one node at a time. |
| `ReadOnlyMany` (ROX) | Read-only mounting by many nodes. |
| `ReadWriteMany` (RWX) | Read-write mounting by many nodes. |
| `ReadWriteOncePod` (RWOP) | Read-write mounting by a single Pod, when supported. |

Actual support depends on the storage driver and backend.

### StorageClass and dynamic provisioning

**Simple meaning: Automatically create storage when a PVC requests it.**

Example for an AWS EBS CSI driver installation:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
```

Commands:

```bash
kubectl get pv
kubectl get pvc
kubectl describe pvc my-pvc
kubectl get storageclass
kubectl describe storageclass ebs-sc
```

For EBS-backed volumes, account for Availability Zone placement and the storage driver's access-mode limitations.

## 17. Environment Variables, ConfigMaps and Secrets

### Environment variables

Environment variables pass configuration into containers.

### ConfigMaps

**Simple meaning: Store non-sensitive application configuration.**

ConfigMaps store key-value configuration data. They can be injected into Pods as environment variables or mounted as files.

Create from literals:

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=dev \
  --from-literal=APP_NAME=movies

kubectl get configmaps
kubectl describe configmap app-config
```

Manifest:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "dev"
  APP_NAME: "movies"
```

Use the ConfigMap in a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-demo
spec:
  containers:
    - name: app
      image: nginx:stable
      envFrom:
        - configMapRef:
            name: app-config
```

### Secrets

**Simple meaning: Store sensitive configuration separately from application manifests.**

Kubernetes Secrets hold sensitive values such as passwords, tokens, or keys. Secret data in YAML is commonly Base64-encoded; Base64 is not encryption.

Create a Secret:

```bash
kubectl create secret generic app-secret \
  --from-literal=username='REPLACE_ME' \
  --from-literal=password='REPLACE_ME'
```

Manifest example (values are placeholders):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:
  username: "REPLACE_ME"
  password: "REPLACE_ME"
```

Use it in a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
    - name: app
      image: nginx:stable
      envFrom:
        - secretRef:
            name: app-secret
```

Commands:

```bash
kubectl get configmaps
kubectl get secrets
kubectl describe secret app-secret
kubectl delete secret app-secret
```

**Security best practices:**

- Do not commit real Secret values to Git.
- Enable encryption at rest for Secrets in etcd.
- Restrict access using RBAC.
- Use an external secret manager where appropriate.
- Avoid printing secret values in logs.
- Prefer short-lived credentials for service-to-service authentication.

## 18. Multi-Container Pods

A multi-container Pod has more than one container. The containers are scheduled together and share the Pod network namespace. They can share storage through volumes.

Common patterns:

- Sidecar: helper process alongside the main application.
- Init container: initialization before application containers start.
- Ambassador: proxy/helper for communication.
- Adapter: transforms or standardizes information for another component.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-demo
spec:
  containers:
    - name: web
      image: nginx:stable
    - name: helper
      image: busybox:1.36
      command: ["sh", "-c", "while true; do sleep 3600; done"]
```

Check logs:

```bash
kubectl logs multi-container-demo -c web
kubectl logs multi-container-demo -c helper
```

## 19. Building a Cluster with kubeadm

**Simple meaning: Bootstrap a Kubernetes cluster manually.**

Typical kubeadm setup includes:

1. Prepare the control-plane and worker machines.
2. Configure networking and host prerequisites.
3. Install a supported container runtime.
4. Install `kubeadm`, `kubelet`, and `kubectl`.
5. Initialize the control plane.
6. Configure kubeconfig for the administrator.
7. Install a compatible CNI network plugin.
8. Join worker nodes.
9. Validate cluster health.

### Install Kubernetes packages on Ubuntu

Use the official Kubernetes package repository for the Kubernetes minor version you intend to install. Example below uses a versioned repository path; adjust it to the supported version in your environment.

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

sudo mkdir -p /etc/apt/keyrings

# Configure the official Kubernetes apt repository for the chosen minor version.
# Follow the current instructions at https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### Container runtime and system prerequisites

Kubernetes requires a CRI-compatible container runtime. Configure the runtime and its cgroup driver according to the current Kubernetes and runtime documentation.

For Linux networking, enable IPv4 forwarding when required by the cluster network design:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Persist the setting using an appropriate file under `/etc/sysctl.d/`.

### Initialize the control plane

Run on the control-plane node. Choose a Pod CIDR compatible with your selected CNI plugin and existing network ranges.

```bash
sudo kubeadm init \
  --apiserver-advertise-address=CONTROL_PLANE_PRIVATE_IP \
  --pod-network-cidr=POD_NETWORK_CIDR
```

Configure kubectl for the current user:

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"

kubectl get nodes
```

### Install a CNI plugin

Install a CNI plugin compatible with the Kubernetes version and Pod CIDR. Examples include Calico, Flannel, and Cilium. Follow the selected plugin's official installation guide.

### Join worker nodes

Use the join command printed by `kubeadm init`. If it is no longer available, generate a fresh command on the control-plane node:

```bash
kubeadm token create --print-join-command
```

Run the generated `kubeadm join` command on each worker node.

### Validate the cluster

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get componentstatuses
kubectl run test-pod --image=nginx --restart=Never
kubectl get pods -o wide
```

`kubectl get componentstatuses` is deprecated in modern Kubernetes releases; use node status, system Pods, events, and control-plane health checks appropriate to your version.

## 20. Kubernetes Cluster Upgrades

**Simple meaning: Upgrade cluster components in a controlled sequence.**

Reasons to upgrade:

- Security fixes.
- Bug fixes.
- Performance improvements.
- New features.
- Support for current platform integrations.

A kubeadm upgrade generally follows a version-aware sequence:

1. Review the Kubernetes version-skew policy and release notes.
2. Back up etcd and important configuration.
3. Upgrade the control-plane node using the documented kubeadm procedure.
4. Drain a worker node.
5. Upgrade kubelet and kubectl on that node.
6. Restart kubelet.
7. Uncordon the node.
8. Repeat for other worker nodes.
9. Validate workloads and cluster health.

### Drain and uncordon

```bash
kubectl drain NODE_NAME --ignore-daemonsets
```

Upgrade the node's packages using the official version-specific instructions, then restart kubelet:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

Return the node to scheduling:

```bash
kubectl uncordon NODE_NAME
```

- **Drain:** Marks a node unschedulable and evicts eligible Pods so workloads can move elsewhere.
- **Uncordon:** Allows new Pods to be scheduled on the node again.

Kubernetes version upgrades must follow the supported version-skew and upgrade policy. Do not skip minor versions unless the official upgrade documentation explicitly permits it.

## 21. Scheduling, Taints and Affinity

### Scheduler

**Simple meaning: Selects a suitable node for a Pod.**

The scheduler evaluates resource requests, node conditions, affinity, taints and tolerations, topology, and other scheduling constraints.

If no node satisfies the requirements, the Pod remains `Pending`.

### Taints and tolerations

**Simple meaning: Taints repel Pods; tolerations allow Pods to be considered for those nodes.**

- A taint is applied to a node.
- A toleration is declared on a Pod.
- A toleration does not guarantee that the Pod will be scheduled on that node.

Add a taint:

```bash
kubectl taint nodes NODE_NAME dedicated=payments:NoSchedule
```

Pod toleration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payments-pod
spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: payments
      effect: NoSchedule
  containers:
    - name: app
      image: nginx:stable
```

Remove a taint:

```bash
kubectl taint nodes NODE_NAME dedicated=payments:NoSchedule-
```

Common taint effects:

- `NoSchedule`
- `PreferNoSchedule`
- `NoExecute`

### Node selector

**Simple meaning: Place a Pod on a node with matching labels.**

Label a node:

```bash
kubectl label nodes NODE_NAME workload=payments
```

Pod specification:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-selector-pod
spec:
  nodeSelector:
    workload: payments
  containers:
    - name: app
      image: nginx:stable
```

### Node affinity

Node affinity supports more expressive scheduling rules using operators such as `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, and `Lt`.

Two common types:

- `requiredDuringSchedulingIgnoredDuringExecution`: Rule must match when scheduling.
- `preferredDuringSchedulingIgnoredDuringExecution`: Rule is a preference, not a hard requirement.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: affinity-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: affinity-demo
  template:
    metadata:
      labels:
        app: affinity-demo
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: workload
                    operator: In
                    values:
                      - payments
                      - frontend
      containers:
        - name: app
          image: nginx:stable
```

### Pod affinity and anti-affinity

- **Pod affinity:** Prefer or require placement near Pods matching specified labels.
- **Pod anti-affinity:** Prefer or require placement away from Pods matching specified labels.

These rules are useful for availability and workload placement across nodes or zones.

## 22. Resource Requests, Limits and Quotas

### Requests and limits

- **Request:** Amount of CPU or memory Kubernetes uses for scheduling decisions.
- **Limit:** Maximum resource amount a container is allowed to use, subject to resource type and runtime behavior.

Example:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "100Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

CPU is throttled when a container exceeds its CPU limit. A container that exceeds its memory limit may be terminated with an out-of-memory (OOM) condition.

### LimitRange

A LimitRange can set default, minimum, and maximum resource requests or limits for Pods and containers in a namespace.

### ResourceQuota

A ResourceQuota limits aggregate resource consumption in a namespace.

Example:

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

Commands:

```bash
kubectl create namespace dev
kubectl apply -f resource-quota.yaml
kubectl describe resourcequota -n dev
kubectl get events --field-selector type=Warning --sort-by='.lastTimestamp'
```

## 23. Static Pods

**Simple meaning: Pods managed directly by kubelet from local manifest files.**

A static Pod is created and managed by the kubelet on a node, without a workload controller such as a Deployment.

Important points:

- The kubelet watches a configured static Pod manifest directory.
- Adding or changing a manifest causes kubelet to create or update the Pod.
- Removing the manifest causes kubelet to remove the static Pod.
- The API server may show a mirror Pod, but the mirror Pod is not used to manage the static Pod.
- Static Pods are commonly used for control-plane components in kubeadm clusters.

The static Pod path is configured through kubelet configuration, often `/etc/kubernetes/manifests` in kubeadm-based installations.

Inspect the configuration and static Pods:

```bash
kubectl get pods -n kube-system
sudo ls -l /etc/kubernetes/manifests
```

Do not edit control-plane static Pod manifests on a production cluster without understanding the impact.

## 24. Priority Classes and Preemption

**Simple meaning: Tell Kubernetes which Pods are more important.**

Pod priority influences scheduling order. If resources are insufficient, preemption may allow a higher-priority Pod to evict lower-priority Pods, subject to scheduling rules and policy.

Example:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 100000
globalDefault: false
description: "Priority for critical application Pods."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 100
globalDefault: false
description: "Priority for lower-priority application Pods."
```

Use a PriorityClass in a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: critical-pod
spec:
  priorityClassName: high-priority
  containers:
    - name: app
      image: nginx:stable
```

Priority is not a substitute for capacity planning, resource requests, disruption budgets, or high availability.

## 25. RBAC

**Simple meaning: Control who can do what in Kubernetes.**

RBAC stands for Role-Based Access Control.

| Resource | Scope | Purpose |
|---|---|---|
| Role | One namespace | Defines permissions within a namespace |
| RoleBinding | One namespace | Grants a Role to a user, group, or ServiceAccount in that namespace |
| ClusterRole | Cluster-wide definition | Defines permissions that can apply across the cluster or to cluster-scoped resources |
| ClusterRoleBinding | Cluster-wide | Grants a ClusterRole across the cluster |

### Example: Role and RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-manager
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch", "create", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-manager-binding
  namespace: dev
subjects:
  - kind: User
    name: dev1
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-manager
  apiGroup: rbac.authorization.k8s.io
```

Apply:

```bash
kubectl create namespace dev
kubectl apply -f role.yaml
```

### Example: ClusterRole and ClusterRoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: pod-reader-binding
subjects:
  - kind: User
    name: dev1
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Verify permissions

```bash
kubectl auth can-i get pods --as=dev1 -n dev
kubectl auth can-i create deployments --as=dev1 -n dev
kubectl auth can-i get nodes --as=dev1
```

### User certificate authentication lab

The class notes demonstrate client-certificate authentication. The broad steps are:

1. Generate a private key.
2. Generate a certificate signing request (CSR).
3. Have the cluster CA or an approved certificate authority sign the CSR.
4. Configure a kubeconfig user and context.
5. Grant the user permissions through RBAC.
6. Verify access with `kubectl auth can-i`.

Protect private keys and CA material. Do not copy a cluster CA private key to an untrusted machine or use it to issue arbitrary user certificates in production.

## 26. Service Accounts

**Simple meaning: An identity used by applications and automation inside the cluster.**

ServiceAccounts are used by Pods and automation to authenticate to the Kubernetes API.

Common uses:

- Application-to-API access.
- CI/CD deployment permissions.
- Automation jobs.
- Monitoring integrations.

Create a ServiceAccount:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins
  namespace: prod
```

Create a Role and RoleBinding for it:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jenkins-pod-manager
  namespace: prod
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch", "create", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jenkins-pod-manager-binding
  namespace: prod
subjects:
  - kind: ServiceAccount
    name: jenkins
    namespace: prod
roleRef:
  kind: Role
  name: jenkins-pod-manager
  apiGroup: rbac.authorization.k8s.io
```

Use the ServiceAccount in a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: jenkins-agent
  namespace: prod
spec:
  serviceAccountName: jenkins
  containers:
    - name: agent
      image: nginx:stable
```

Verify permissions:

```bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:prod:jenkins \
  -n prod
```

Modern Kubernetes versions commonly use short-lived, automatically projected ServiceAccount tokens. Avoid manually creating long-lived token Secrets unless a specific integration requires them.

## 27. Private Image Registry Credentials

Kubernetes can use an image pull Secret to authenticate to a private image registry.

Create a Secret:

```bash
kubectl create secret docker-registry registry-credentials \
  --docker-server=REGISTRY_SERVER \
  --docker-username=REGISTRY_USERNAME \
  --docker-password='REGISTRY_PASSWORD' \
  --namespace=default
```

Use it in a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-image-pod
spec:
  imagePullSecrets:
    - name: registry-credentials
  containers:
    - name: app
      image: REGISTRY_SERVER/PROJECT/IMAGE:TAG
```

Security notes:

- Do not put registry passwords in source control.
- Prefer cloud workload identity or short-lived registry credentials where supported.
- Restrict access to the Secret with RBAC.
- Rotate credentials when they are exposed.

## 28. etcd Backup and Restore

**Simple meaning: Back up the Kubernetes cluster's state database.**

etcd stores Kubernetes API state. Backups are important for disaster recovery in clusters where you manage etcd.

Typical workflow:

1. Identify the etcd endpoint and TLS certificate paths.
2. Take a snapshot using `etcdctl`.
3. Store the snapshot securely outside the cluster.
4. Test restore procedures in a controlled environment.
5. Follow the Kubernetes distribution's recovery instructions.

Example snapshot command for a kubeadm-style etcd endpoint (adjust certificate paths and endpoint to match the cluster):

```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /secure-backup/etcd-snapshot.db
```

Inspect snapshot status:

```bash
etcdutl snapshot status /secure-backup/etcd-snapshot.db
```

Restore procedures vary by etcd and Kubernetes version. Use the official etcd and Kubernetes documentation and restore only with a planned maintenance procedure.

## 29. Helm

**Simple meaning: A package manager for Kubernetes applications.**

Helm helps install, configure, upgrade, and remove Kubernetes applications using charts.

### Important terms

- **Chart:** A package containing Kubernetes templates and related files.
- **Release:** An installed instance of a chart with a specific configuration.
- **values.yaml:** Default configuration values.
- **templates/:** Kubernetes manifest templates.
- **Chart.yaml:** Chart metadata.

### Typical chart structure

```text
my-chart/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── serviceaccount.yaml
    └── _helpers.tpl
```

### Common Helm commands

```bash
helm version
helm create my-chart
cd my-chart

helm lint .
helm template my-release .
helm install my-release .
helm list
helm upgrade my-release .
helm history my-release
helm rollback my-release 1
helm uninstall my-release
```

### Add a chart repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community
```

Use `values.yaml` to customize chart configuration instead of repeatedly editing generated manifests.

## 30. Metrics and Monitoring with Prometheus and Grafana

The class notes demonstrate installing a Kubernetes monitoring stack using Helm.

### Install Metrics Server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl top nodes
kubectl top pods -A
```

### Install kube-prometheus-stack

```bash
kubectl create namespace monitoring

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install kube-prom-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring
```

Check Pods and Services:

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

Access Grafana using an approved method such as port-forwarding:

```bash
kubectl port-forward -n monitoring svc/kube-prom-stack-grafana 3000:80
```

Retrieve the initial Grafana admin password if the chart uses the default Secret name:

```bash
kubectl get secret -n monitoring kube-prom-stack-grafana \
  -o jsonpath='{.data.admin-password}' | base64 --decode
```

Import a dashboard in Grafana using its dashboard ID or JSON. Confirm that the dashboard is compatible with the installed data sources and chart version.

### What can be monitored?

- Cluster CPU usage.
- Cluster memory usage.
- Node resource usage.
- Pod CPU and memory.
- Filesystem usage.
- Network I/O.
- Deployment and replica status.
- Persistent volume and claim metrics.

Use dashboards and exporters that match your Prometheus installation. Dashboard IDs and metric names can change or depend on the installed chart and exporter versions.

## 31. Ingress

**Simple meaning: Route external HTTP/HTTPS traffic to Kubernetes Services.**

Ingress provides HTTP and HTTPS routing into a cluster. It can support:

- Host-based routing.
- Path-based routing.
- TLS termination.
- Routing to multiple Services.

Ingress resources require an Ingress controller to implement the rules. The controller is not automatically installed in every Kubernetes cluster.

### Example use case

```text
https://example.com/app1  ---> Service 1
https://example.com/app2  ---> Service 2
```

### Example Ingress resource

This example assumes an Ingress controller is already installed and the referenced Services exist.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: example.com
      http:
        paths:
          - path: /app1
            pathType: Prefix
            backend:
              service:
                name: app1-service
                port:
                  number: 80
          - path: /app2
            pathType: Prefix
            backend:
              service:
                name: app2-service
                port:
                  number: 80
```

Commands:

```bash
kubectl get ingress
kubectl describe ingress app-ingress
```

Install and configure an Ingress controller using the official documentation for the controller and Kubernetes version you are using.

## 32. CNI Networking

**CNI means Container Network Interface.**

CNI is a specification and plugin model used to configure networking for containers and Pods.

A Kubernetes CNI implementation typically handles:

- Pod IP address allocation.
- Pod-to-Pod connectivity.
- Connectivity between Pods and nodes.
- Routing and, depending on the plugin, NetworkPolicy enforcement.

Common CNI projects include:

- Calico.
- Flannel.
- Cilium.
- Canal.
- Weave Net (legacy deployments may still use it).

Common configuration locations on Linux nodes:

```text
/etc/cni/net.d/
/opt/cni/bin/
```

The chosen CNI must be compatible with the cluster's Kubernetes version and network design.

## 33. Kubernetes AI Tools

### CAST AI

The class notes describe CAST AI as a platform for Kubernetes cost visibility and optimization.

Typical learning flow:

1. Create or select a Kubernetes cluster.
2. Create a CAST AI account.
3. Connect the cluster using the vendor's current onboarding instructions.
4. Review cost and resource recommendations.
5. Evaluate recommendations before applying changes.

### K8sGPT

K8sGPT analyzes Kubernetes resources and can explain detected issues using configured AI providers.

Example commands from the class notes:

```bash
k8sgpt version
k8sgpt auth add
k8sgpt analyze
k8sgpt analyze -o json
k8sgpt analyze --explain --filter=Pod --namespace=default
```

Use the current official installation and provider-authentication instructions. Treat AI-generated diagnoses as suggestions and validate them against cluster events, logs, manifests, and documentation.

**Security note:** Do not paste production credentials, private keys, tokens, or sensitive application data into AI tools.

## 34. Deployment Strategies

### 1. Rolling Update

**Simple meaning: Replace old Pods gradually with new Pods.**

A Deployment's rolling update strategy gradually replaces old replicas with new replicas while maintaining the configured availability constraints.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: netflix
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: netflix
  template:
    metadata:
      labels:
        app: netflix
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Update the image:

```bash
kubectl set image deployment/netflix web=nginx:1.28
kubectl rollout status deployment/netflix
kubectl rollout history deployment/netflix
```

### 2. Recreate

**Simple meaning: Stop old Pods, then create new Pods.**

The Recreate strategy terminates existing Pods before creating the new version. It can cause downtime.

```yaml
spec:
  strategy:
    type: Recreate
```

Use it when simultaneous old and new versions are not safe or supported.

### 3. Blue-Green

**Simple meaning: Run old and new versions separately, then switch traffic.**

- Blue = current version.
- Green = new version.
- Validate Green before directing production traffic to it.
- Switch the Service selector or traffic routing to Green.
- Roll back by switching traffic to Blue if required.

Concept:

```text
                 External traffic
                        |
                        v
                  Kubernetes Service
                        |
               +--------+--------+
               |                 |
             BLUE              GREEN
           Version 1          Version 2
```

For a safe implementation, use distinct Pod labels for each version and make the Service selector point to only the intended active version.

### 4. Canary

**Simple meaning: Send a small portion of traffic to the new version first.**

A canary release introduces a new version to a subset of users or traffic before expanding the rollout.

Example concept:

```text
                 Incoming traffic
                        |
               +--------+--------+
               |                 |
          Stable version     Canary version
             90%                 10%
```

A basic Service selector does not guarantee weighted traffic splitting. Use a service mesh, Gateway API implementation, Ingress controller feature, or progressive delivery tool that supports traffic weights.

## 35. Argo CD and GitOps

**Simple meaning: Keep Kubernetes deployments aligned with what is stored in Git.**

Argo CD is a declarative continuous delivery tool for Kubernetes. It follows GitOps principles.

### How GitOps works

1. Store Kubernetes manifests or Helm/Kustomize configuration in Git.
2. Configure an Argo CD Application to point to the repository and path.
3. Argo CD compares the desired state in Git with the live cluster state.
4. Argo CD reports differences and health.
5. Depending on sync policy, changes are applied manually or automatically.

```text
Git repository
      |
      v
Kubernetes manifests
      |
      v
    Argo CD
      |
      v
Kubernetes cluster
      |
      v
Application workloads
```

### Install Argo CD using Helm

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

kubectl create namespace argocd

helm install argocd argo/argo-cd \
  --namespace argocd

kubectl get pods -n argocd
kubectl get svc -n argocd
```

### Access Argo CD

For a learning environment, use port-forwarding:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080`.

Retrieve the initial admin password where the chart installation creates the initial Secret:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath='{.data.password}' | base64 --decode
```

Change the initial password and follow the official Argo CD security guidance. Avoid exposing the Argo CD server publicly without TLS, authentication, network restrictions, and appropriate access controls.

### Create an Application

An Application typically needs:

- Application name.
- Project.
- Git repository URL.
- Repository path.
- Destination cluster.
- Destination namespace.
- Sync policy (manual or automated).

Example declarative Application:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: app1
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_ORG/YOUR_REPOSITORY.git
    targetRevision: main
    path: .
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
```

Apply and inspect:

```bash
kubectl apply -f application.yaml
kubectl get applications -n argocd
```

Manual sync is useful when production changes require approval. Automated sync may be suitable for development and test environments when controls are in place.

## 36. Microservices Project Explanation

### Interview question

**“Tell me about the project you are currently working on.”**

Use the following as a structure and replace details with your actual project experience. Do not claim tools or responsibilities you have not used.

### Sample answer structure

“In our project, we use a microservices architecture. As a DevOps engineer, my responsibilities include preparing the Kubernetes platform, enabling application delivery, and monitoring workloads.

1. We provision the cloud infrastructure using Terraform and deploy the Kubernetes platform using a managed or self-managed Kubernetes service.
2. We configure cluster components such as CNI, Ingress, Metrics Server, identity integration, and Helm.
3. We validate cluster health by deploying test workloads.
4. Developers push source code to GitHub.
5. Jenkins runs the CI pipeline, including build, tests, code-quality checks, and security scans.
6. The build output is published to an approved image registry.
7. Kubernetes manifests are maintained in Git.
8. Argo CD synchronizes the desired manifests with the Kubernetes cluster.
9. We promote releases through development, test, UAT, and production environments.
10. After deployment, we validate application health and monitor the platform and workloads.”

### Example delivery flow

```text
Application source code
        |
        v
      GitHub
        |
        v
      Jenkins
        |
        +--> Build and tests
        +--> SonarQube analysis
        +--> Quality gate
        +--> Dependency/security checks
        +--> Image scan
        |
        v
 Publish versioned artifact/image
        |
        v
 Git repository containing manifests
        |
        v
      Argo CD
        |
        v
 Kubernetes cluster
        |
        v
 Application validation and monitoring
```

### Example tool mapping

| Area | Example tools |
|---|---|
| Cloud | AWS |
| Infrastructure | Terraform |
| Kubernetes | EKS or kOps |
| Source control | Git and GitHub |
| CI | Jenkins |
| CD / GitOps | Argo CD |
| Package management | Helm |
| Monitoring | Prometheus and Grafana |
| Notifications | Slack |
| Code quality | SonarQube |
| Security scanning | Trivy and dependency scanning |

## 37. Kustomize

**Simple meaning: Customize the same base manifests for different environments.**

Kustomize is used to customize Kubernetes manifests without requiring templating.

### Main concepts

- **Base:** Common Kubernetes manifests shared by environments.
- **Overlay:** Environment-specific customizations, such as development, test, and production.
- **kustomization.yaml:** Lists resources and customizations to apply.

Example directory structure:

```text
kustomize-app/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── replica-patch.yaml
    └── test/
        ├── kustomization.yaml
        └── replica-patch.yaml
```

Commands:

```bash
kubectl apply -k base
kubectl apply -k overlays/dev
kubectl apply -k overlays/test

kubectl kustomize overlays/dev
kubectl delete -k overlays/dev
```

## 38. Custom Resource Definitions

**Simple meaning: Extend the Kubernetes API with your own resource type.**

A CustomResourceDefinition (CRD) defines a new API resource type. After the CRD is registered, users can create custom resources (CRs) of that type.

Flow:

```text
Create CRD
   |
   v
Kubernetes API recognizes new kind
   |
   v
Create Custom Resource (CR)
```

### Example: Bus CRD

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: buses.example.com
spec:
  group: example.com
  scope: Namespaced
  names:
    plural: buses
    singular: bus
    kind: Bus
    shortNames:
      - bs
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                routeNumber:
                  type: string
                driverName:
                  type: string
                passengers:
                  type: integer
                city:
                  type: string
```

Create a custom resource:

```yaml
apiVersion: example.com/v1
kind: Bus
metadata:
  name: city-bus-101
  namespace: default
spec:
  routeNumber: "101A"
  driverName: "Ravi"
  passengers: 35
  city: "Hyderabad"
```

Commands:

```bash
kubectl apply -f bus-crd.yaml
kubectl get crd
kubectl describe crd buses.example.com

kubectl apply -f bus-instance.yaml
kubectl get buses
kubectl get bus city-bus-101
```

A CRD defines the API shape; a controller or operator is needed if the custom resource should trigger ongoing reconciliation or external actions.

## 39. Admission Controllers

**Simple meaning: Check or modify API requests before an object is stored.**

Admission controllers run after authentication and authorization and before an API request is persisted.

Two broad categories:

- **Mutating admission:** Can modify an incoming object.
- **Validating admission:** Can accept or reject an incoming request.

Examples of admission-control use cases:

- Enforce required labels.
- Apply default values.
- Reject insecure Pod settings.
- Enforce organizational policy.

The class notes demonstrate `NamespaceAutoProvision` on a self-managed control plane. Availability and enablement of admission plugins depend on the Kubernetes version and cluster distribution. Managed Kubernetes services may not allow direct edits to the API server manifest.

Do not edit `/etc/kubernetes/manifests/kube-apiserver.yaml` in a managed cluster. Follow the platform's supported admission-control configuration.

## 40. StatefulSets

**Simple meaning: Manage applications that need stable identity and storage.**

A StatefulSet is designed for workloads that need stable Pod identity, ordered deployment/scaling, and persistent storage.

Characteristics:

- Stable Pod names, such as `mongo-0` and `mongo-1`.
- Stable network identity when used with a headless Service.
- Ordered creation and termination by default.
- Persistent storage through `volumeClaimTemplates`.

### Deployment vs StatefulSet

| Deployment | StatefulSet |
|---|---|
| Commonly used for stateless applications | Used for stateful applications |
| Pods are interchangeable | Pods have stable identities |
| Does not provide stable per-replica storage identity by itself | Can create a separate PVC for each Pod |
| Common for web/API services | Common for databases and distributed systems |

### Common use cases

- Databases such as MySQL, PostgreSQL, and MongoDB.
- Distributed systems such as Kafka and ZooKeeper.
- Search systems that maintain node-specific data.
- Storage systems with stable per-instance identity.

### StatefulSet example

A StatefulSet commonly uses a headless Service for stable network identities. This example shows the StatefulSet and volume claim template; create the matching Service separately.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo
spec:
  clusterIP: None
  selector:
    app: mongo
  ports:
    - name: mongo
      port: 27017
      targetPort: 27017
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongo
spec:
  serviceName: mongo
  replicas: 2
  selector:
    matchLabels:
      app: mongo
  template:
    metadata:
      labels:
        app: mongo
    spec:
      containers:
        - name: mongo
          image: mongo:6
          ports:
            - containerPort: 27017
          volumeMounts:
            - name: mongo-storage
              mountPath: /data/db
  volumeClaimTemplates:
    - metadata:
        name: mongo-storage
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 2Gi
```

Commands:

```bash
kubectl get statefulsets
kubectl get pods
kubectl describe statefulset mongo
kubectl exec -it mongo-0 -- sh
```

Deleting a Pod does not normally delete its PVC. Verify the storage and reclaim policies before deleting a StatefulSet or its claims.

## 41. Network Policies

**Simple meaning: Allow or block network traffic between Pods.**

NetworkPolicies define rules for traffic to and from selected Pods.

They can control:

- Ingress traffic entering selected Pods.
- Egress traffic leaving selected Pods.
- Communication based on Pod labels, namespace selectors, and IP blocks.

NetworkPolicy enforcement requires a CNI plugin that supports NetworkPolicy.

Concept:

```text
Frontend Pods  --->  Backend Pods  --->  Database Pods
       |                    |                  |
   Allowed rule         Allowed rule       Restricted
```

Use labels to select Pods and define the allowed traffic. Start with a clear policy design and test connectivity before enforcing default-deny rules in production.

## 42. Security Context

**Simple meaning: Control the privileges and security settings of a Pod or container.**

A SecurityContext can configure:

- User and group IDs.
- Whether the container must run as non-root.
- Linux capabilities.
- Privilege escalation.
- Filesystem group settings.
- Read-only root filesystem.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-nonroot
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
    - name: nginx
      image: nginx:stable
      securityContext:
        runAsNonRoot: true
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
      ports:
        - containerPort: 8080
```

The example may require an application image and port that support the selected non-root user. Validate filesystem permissions and listening ports before applying it to a real workload.

## 43. Pod Priority, Preemption and Taints — Quick Reminder

- **PriorityClass:** Assigns relative importance to Pods.
- **Preemption:** May evict lower-priority Pods so a higher-priority Pod can be scheduled.
- **Taint:** Repels Pods from a node unless they tolerate it.
- **Toleration:** Allows a Pod to be considered for a tainted node; it does not guarantee placement.

Example taint command:

```bash
kubectl taint nodes NODE_NAME gpu=true:NoSchedule
```

Example PriorityClass and Pods:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000
globalDefault: false
description: "For important application workloads."
---
apiVersion: v1
kind: Pod
metadata:
  name: high-priority-pod
spec:
  priorityClassName: high-priority
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
```

## 44. Interview Quick Revision

| Topic | One-line interview answer |
|---|---|
| Kubernetes | Orchestrates deployment, scaling, and management of containerized applications. |
| Cluster | A group of control-plane and worker-node machines. |
| API Server | Exposes the Kubernetes API and processes requests. |
| etcd | Stores Kubernetes cluster state. |
| Scheduler | Selects a suitable node for a Pod. |
| Controller Manager | Runs controllers that reconcile desired and actual state. |
| kubelet | Ensures Pods assigned to a node are running. |
| Pod | Smallest deployable unit in Kubernetes. |
| Label | Key-value metadata attached to an object. |
| Selector | Finds objects based on labels. |
| ReplicaSet | Maintains the desired number of matching Pods. |
| Deployment | Manages ReplicaSets, updates, scaling, and rollbacks. |
| Init Container | Runs setup tasks before application containers start. |
| Sidecar | Helper container that runs alongside the main application. |
| Job | Runs a finite task to completion. |
| CronJob | Creates Jobs on a schedule. |
| Namespace | Logically separates namespaced resources within a cluster. |
| Service | Provides a stable network endpoint for selected Pods. |
| ClusterIP | Exposes a Service internally within the cluster. |
| NodePort | Exposes a Service on a port on each node. |
| LoadBalancer | Requests an external load balancer through a supported provider. |
| Metrics Server | Provides recent CPU and memory metrics for nodes and Pods. |
| HPA | Scales the number of Pod replicas based on metrics. |
| VPA | Recommends or adjusts Pod resource requests. |
| DaemonSet | Runs a Pod on each eligible node. |
| PV | Represents storage provisioned for the cluster. |
| PVC | Requests storage for a workload. |
| StorageClass | Defines dynamic storage provisioning. |
| ConfigMap | Stores non-sensitive application configuration. |
| Secret | Stores sensitive configuration data. |
| Taint | Repels Pods from a node unless they tolerate it. |
| Toleration | Allows a Pod to be considered for a tainted node. |
| Node Affinity | Constrains or prefers Pod placement based on node labels. |
| ResourceQuota | Limits aggregate resource use in a namespace. |
| LimitRange | Sets resource defaults and constraints for Pods or containers. |
| Static Pod | Pod managed directly by kubelet from a local manifest. |
| PriorityClass | Defines the relative scheduling priority of Pods. |
| RBAC | Controls who can perform which actions on Kubernetes resources. |
| ServiceAccount | Identity used by applications and automation inside a cluster. |
| Helm | Package manager for Kubernetes applications. |
| Ingress | Manages HTTP/HTTPS routing from outside the cluster to Services. |
| CNI | Plugin interface for configuring Pod networking. |
| Argo CD | GitOps-based continuous delivery tool for Kubernetes. |
| Kustomize | Customizes Kubernetes manifests for different environments. |
| CRD | Extends the Kubernetes API with a custom resource type. |
| Admission Controller | Validates or modifies API requests before persistence. |
| StatefulSet | Manages workloads needing stable identity and persistent storage. |
| NetworkPolicy | Controls allowed network traffic to and from selected Pods. |
| SecurityContext | Controls Pod/container user privileges and security settings. |

---

## Important Best Practices

1. Use Deployments for most stateless application workloads.
2. Use StatefulSets only when stable identity or storage is required.
3. Define CPU and memory requests and limits for workloads.
4. Use readiness, liveness, and startup probes for production applications.
5. Use namespaces, RBAC, NetworkPolicies, and quotas to separate teams and workloads.
6. Store sensitive values in Secrets or an external secrets manager; enable encryption at rest.
7. Use least-privilege permissions for users and ServiceAccounts.
8. Back up etcd and test restore procedures for self-managed clusters.
9. Use a supported CNI and CSI implementation.
10. Use rolling updates and health checks to reduce deployment risk.
11. Keep Kubernetes, node components, add-ons, and charts on supported versions.
12. Review manifests before applying them to production.
13. Use GitOps and change review for consistent deployments.
14. Monitor cluster health, workload health, capacity, and application behavior.
15. Validate every example against the Kubernetes version and cloud provider used in your environment.

## Official Learning References

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- [kubectl Reference](https://kubernetes.io/docs/reference/kubectl/)
- [kubeadm Documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
- [Kubernetes Tasks](https://kubernetes.io/docs/tasks/)
- [Helm Documentation](https://helm.sh/docs/)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [Kustomize Documentation](https://kubectl.docs.kubernetes.io/references/kustomize/)
- [Metrics Server](https://github.com/kubernetes-sigs/metrics-server)
- [Prometheus Community Helm Charts](https://github.com/prometheus-community/helm-charts)

---

**Final memory trick**

```text
KUBERNETES = ORCHESTRATE

CLUSTER       = GROUP OF NODES
NODE          = MACHINE
POD           = SMALLEST DEPLOYABLE UNIT
LABEL         = IDENTIFY
SELECTOR      = FILTER
REPLICASET    = MAINTAIN REPLICAS
DEPLOYMENT    = RELEASE AND ROLLBACK
SERVICE       = STABLE NETWORK ACCESS
NAMESPACE     = LOGICAL SEPARATION
HPA           = SCALE POD COUNT
VPA           = ADJUST RESOURCE REQUESTS
DAEMONSET     = POD ON EACH ELIGIBLE NODE
PV/PVC        = PERSISTENT STORAGE
CONFIGMAP     = NON-SENSITIVE CONFIGURATION
SECRET        = SENSITIVE CONFIGURATION
RBAC          = ACCESS CONTROL
HELM          = PACKAGE MANAGER
INGRESS       = HTTP/HTTPS ROUTING
ARGO CD       = GITOPS DELIVERY
KUSTOMIZE     = ENVIRONMENT CUSTOMIZATION
CRD           = CUSTOM API RESOURCE
STATEFULSET   = STABLE IDENTITY AND STORAGE
NETWORK POLICY= TRAFFIC CONTROL
SECURITY CONTEXT = POD/CONTAINER PRIVILEGES
```

*These notes are for learning and interview preparation. Always check the official documentation for version-specific commands, supported features, and production deployment requirements.*
