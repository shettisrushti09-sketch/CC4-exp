# Kubernetes Resource Allocation, Scheduling & Load Balancing

## 1. Introduction

This experiment analyzes resource allocation, pod scheduling, and load balancing in an existing three-node Kubernetes cluster. It demonstrates how Kubernetes manages CPU and memory resources, distributes application pods across nodes, and uses Services to route traffic to application pods.

The experiment uses an NGINX deployment to observe resource requests and limits, pod distribution, scaling, and Service-based load balancing.

## 2. Aim

To analyze resource allocation, pod scheduling, and load balancing in a three-node Kubernetes cluster by deploying applications, configuring CPU and memory requests and limits, observing pod distribution, and testing Service load balancing.

## 3. Objectives

- Verify the status of all three Kubernetes nodes.
- Monitor CPU and memory utilization of nodes and pods.
- Deploy an NGINX application with CPU and memory requests and limits.
- Observe how Kubernetes schedules pods across the cluster.
- Scale the deployment from 6 to 12 replicas.
- Create a NodePort Service for load balancing.
- Verify Service endpoints and test application access.

## 4. Technologies Used

- Kubernetes
- kubectl
- Docker
- NGINX
- YAML
- PowerShell / Windows Terminal

## 5. Cluster Architecture

The experiment uses an existing three-node Kubernetes cluster consisting of one control-plane node and two worker nodes.

The Kubernetes scheduler places application pods across available nodes based on resource requests, node conditions, and scheduling constraints.

## 6. Experimental Procedure

### Step 1: Verify the Kubernetes Cluster

Execute:

```bash
kubectl get nodes -o wide
```

This command displays all available nodes and their status.

**Observation:** Verify that all three nodes are in the `Ready` state and note their names.

![Cluster Nodes](Kubernetes-Resource-Allocation/screenshots/01-cluster-nodes.png)

### Step 2: Analyze Available Resources

Execute:

```bash
kubectl top nodes
```

This command displays CPU and memory utilization for each node.

If metrics are unavailable, check whether Metrics Server is installed:

```bash
kubectl get deployment metrics-server -n kube-system
```

![Node Metrics](Kubernetes-Resource-Allocation/screenshots/02-node-metrics.png)

### Step 3: Create a Deployment

Create a file named `deployment.yaml` with the following configuration:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: resource-demo
spec:
  replicas: 6
  selector:
    matchLabels:
      app: resource-demo
  template:
    metadata:
      labels:
        app: resource-demo
    spec:
      containers:
      - name: nginx
        image: nginx
        resources:
          requests:
            cpu: "100m"
            memory: "64Mi"
          limits:
            cpu: "200m"
            memory: "128Mi"
```

Apply the configuration:

```bash
kubectl apply -f deployment.yaml
```

This creates a Deployment with six NGINX replicas.

- CPU request: 100m (0.1 CPU core).
- Memory request: 64 MiB.
- CPU limit: 200m.
- Memory limit: 128 MiB.

The scheduler uses resource requests when deciding where to place pods.

![Deployment Configuration](Kubernetes-Resource-Allocation/screenshots/03-deployment-config.png)

### Step 4: Analyze Pod Scheduling

Execute:

```bash
kubectl get pods -o wide
kubectl get events --sort-by=.metadata.creationTimestamp
```

Observe the `NODE` column to identify where each pod is running.

The six pods are scheduled across the available cluster nodes according to available resources, node conditions, and scheduling constraints.

![Initial Deployment](Kubernetes-Resource-Allocation/screenshots/04-initial-deployment.png)

### Step 5: Analyze Resource Allocation

Execute:

```bash
kubectl describe nodes
kubectl top pods
```

These commands help analyze:

- CPU and memory capacity of each node.
- Allocated resource requests on each node.
- Current CPU and memory consumption of application pods.

#### Pod Distribution

![Pod Distribution](Kubernetes-Resource-Allocation/screenshots/06-pod-distribution.png)

#### Control Plane Resource Allocation

![Control Plane Allocation](Kubernetes-Resource-Allocation/screenshots/07a-control-plane-allocation.png)

#### Worker Node 1 Resource Allocation

![Worker Node 1 Allocation](Kubernetes-Resource-Allocation/screenshots/07b-worker-allocation.png)

#### Worker Node 2 Resource Allocation

![Worker Node 2 Allocation](Kubernetes-Resource-Allocation/screenshots/07c-worker2-allocation.png)

#### Pod Resource Details

![Pod Resource Details](Kubernetes-Resource-Allocation/screenshots/08-pod-resource-details.png)

### Step 6: Scale the Deployment to 12 Replicas

Execute:

```bash
kubectl scale deployment resource-demo --replicas=12
kubectl get pods -o wide
```

This increases the number of NGINX replicas from six to twelve.

Observe how Kubernetes schedules the additional pods according to available resources and scheduling constraints.

![Scaled Deployment](Kubernetes-Resource-Allocation/screenshots/05-scaled-deployment.png)

### Step 7: Create a Kubernetes Service for Load Balancing

Create a file named `service.yaml` with the following configuration:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: resource-demo
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

Apply the configuration:

```bash
kubectl apply -f service.yaml
```

This creates a NodePort Service that selects pods with the label `app: resource-demo`.

- Service port: 80
- Target port: 80
- NodePort: 30080

The Service forwards connections to eligible backend pod endpoints. Kubernetes Service load balancing distributes connections across available endpoints; it does not guarantee equal request counts per pod.

![Kubernetes Service Creation and Verification](Kubernetes-Resource-Allocation/screenshots/Kubernetes%20Service%20Creation%20and%20Verification.png)

### Step 8: Verify Load-Balancing Endpoints

Execute:

```bash
kubectl get services
kubectl get endpoints nginx-service
kubectl get endpointslices
```

These commands display the Service details and the pod IP addresses registered as backend endpoints.

### Step 9: Test the Application

Open a browser and enter:

```text
http://NODE-IP:30080
```

Replace `NODE-IP` with an IP address of a cluster node reachable from your computer.

A successful NGINX page response confirms that the application can be accessed through the NodePort Service.

![Load Balancing Test](Kubernetes-Resource-Allocation/screenshots/09-load-balancing-test.png)

### Step 10: Observe Resource Utilization Again

Execute:

```bash
kubectl top nodes
kubectl top pods
```

Observe CPU and memory utilization after increasing the number of replicas.

Compare resource consumption before and after scaling and identify which nodes host the workloads.

### Step 11: Clean Up Resources

Execute:

```bash
kubectl delete service nginx-service
kubectl delete deployment resource-demo
```

This removes the Service, Deployment, and associated pods created for the experiment. The existing three-node Kubernetes cluster remains intact.

## 7. Observation Table

| Experiment | Observation |
|---|---|
| Cluster verification | Status of all three nodes |
| Initial resource utilization | CPU and memory usage of each node |
| Six replicas | Number of pods scheduled on each node |
| Twelve replicas | Updated pod distribution across nodes |
| Resource allocation | CPU and memory requests and limits |
| Load balancing | Service backend endpoints and application response |
| Final utilization | CPU and memory usage after scaling |

*Fill in the actual observations from your experiment results.*

## 8. Expected Learning Outcomes

- Understand how Kubernetes allocates CPU and memory resources.
- Understand resource requests and limits.
- Observe how the Kubernetes scheduler assigns pods to nodes.
- Analyze how scaling affects pod distribution.
- Understand how Kubernetes Services distribute connections across backend pods.
- Monitor node and pod resource utilization.

## 9. Result

Resource allocation, pod scheduling, and Service-based load balancing were analyzed using the existing three-node Kubernetes cluster.

## 10. Suggested Practical Extension

Increase the CPU request in the Deployment and observe what happens when the cluster does not have enough allocatable CPU to schedule a pod.

Use:

```bash
kubectl get pods -o wide
kubectl describe pod POD-NAME
```

Inspect a Pending pod and its scheduling events to understand resource-based scheduling constraints.

## 11. Repository Structure

```text
CC4-exp/
│
├── README.md
│
└── Kubernetes-Resource-Allocation/
    │
    ├── README.md
    ├── deployment.yaml
    ├── service.yaml
    │
    └── screenshots/
        ├── 01-cluster-nodes.png
        ├── 02-node-metrics.png
        ├── 03-deployment-config.png
        ├── 04-initial-deployment.png
        ├── 05-scaled-deployment.png
        ├── 06-pod-distribution.png
        ├── 07a-control-plane-allocation.png
        ├── 07b-worker-allocation.png
        ├── 07c-worker2-allocation.png
        ├── 08-pod-resource-details.png
        ├── 09-load-balancing-test.png
        └── Kubernetes Service Creation and Verification.png
```
