# Kubernetes Practical Experiment

## Analyze Resource Allocation, Scheduling, and Load Balancing in a Three-Node Cluster

## 1. Aim

To analyze resource allocation, pod scheduling, and load balancing in an existing three-node Kubernetes cluster by deploying applications, configuring CPU and memory requests and limits, observing pod distribution, and testing Service load balancing.

## 2. Requirements

- Existing three-node Kubernetes cluster
- kubectl configured and connected to the cluster
- Internet connectivity to download container images
- PowerShell or terminal

## 3. Technologies Used

- Kubernetes
- Docker
- Kind
- Nginx
- YAML
- kubectl

## 4. Project Structure

```text
Kubernetes-Resource-Allocation/
│
├── deployment.yaml
├── service.yaml
├── README.md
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
    └── 10-service-creation-verification.png
```

## 5. Experiment Procedure

### Step 1: Verify Kubernetes Cluster

```bash
kubectl get nodes -o wide
```

Verified the availability and status of the three nodes in the Kubernetes cluster.

### Step 2: Analyze Available Resources

```bash
kubectl top nodes
```

Observed CPU and memory utilization across the cluster nodes.

### Step 3: Create Deployment

Created `deployment.yaml` with the following configuration:

| Parameter | Value |
|---|---|
| Deployment name | resource-demo |
| Container image | nginx |
| Initial replicas | 6 |
| CPU request | 100m |
| CPU limit | 200m |
| Memory request | 64Mi |
| Memory limit | 128Mi |

```bash
kubectl apply -f deployment.yaml
```

### Step 4: Analyze Pod Scheduling

```bash
kubectl get pods -o wide
kubectl get events --sort-by=.metadata.creationTimestamp
```

Observed pod placement and scheduling events across the three nodes.

### Step 5: Analyze Resource Allocation

```bash
kubectl describe nodes
kubectl top pods
```

Examined allocated CPU and memory resources and current pod utilization.

### Step 6: Scale Deployment

Increased the number of replicas from six to twelve.

```bash
kubectl scale deployment resource-demo --replicas=12
kubectl get pods -o wide
```

Observed the updated pod distribution across the cluster.

### Step 7: Create Kubernetes Service

Created `service.yaml` with the following configuration:

| Parameter | Value |
|---|---|
| Service name | nginx-service |
| Service type | NodePort |
| Service port | 80 |
| Target port | 80 |
| NodePort | 30080 |

```bash
kubectl apply -f service.yaml
```

### Step 8: Verify Load-Balancing Endpoints

```bash
kubectl get services
kubectl get endpoints nginx-service
kubectl get endpointslices
```

These commands are used to inspect the Service and its registered backend endpoints.

### Step 9: Test the Application

```text
http://NODE-IP:30080
```

Accessed the Nginx application using a reachable node IP address and the configured NodePort.

### Step 10: Observe Resource Utilization Again

```bash
kubectl top nodes
kubectl top pods
```

Compared resource utilization before and after scaling the deployment.

### Step 11: Clean Up Resources

```bash
kubectl delete service nginx-service
kubectl delete deployment resource-demo
```

Removed the resources created for the experiment while retaining the existing Kubernetes cluster.

## 6. Configuration Details

### Deployment Configuration

| Configuration | Value |
|---|---|
| Deployment | resource-demo |
| Image | nginx |
| Initial replicas | 6 |
| Scaled replicas | 12 |
| CPU request | 100m |
| CPU limit | 200m |
| Memory request | 64Mi |
| Memory limit | 128Mi |

### Service Configuration

| Configuration | Value |
|---|---|
| Service | nginx-service |
| Type | NodePort |
| Port | 80 |
| Target port | 80 |
| NodePort | 30080 |

## 7. Experiment Screenshots and Outputs

The following screenshots document the experiment stages and their corresponding outputs.

### 7.1 Three-Node Cluster Verification

![Three Node Cluster](screenshots/01-cluster-nodes.png)

### 7.2 Node Resource Utilization

![Node Metrics](screenshots/02-node-metrics.png)

### 7.3 Deployment Configuration

![Deployment Configuration](screenshots/03-deployment-config.png)

### 7.4 Initial Deployment with Six Replicas

![Initial Deployment](screenshots/04-initial-deployment.png)

### 7.5 Scaled Deployment with Twelve Replicas

![Scaled Deployment](screenshots/05-scaled-deployment.png)

### 7.6 Pod Distribution Across Nodes

![Pod Distribution](screenshots/06-pod-distribution.png)

### 7.7 Resource Allocation on Control Plane

![Control Plane Allocation](screenshots/07a-control-plane-allocation.png)

### 7.8 Resource Allocation on Worker Node

![Worker Allocation](screenshots/07b-worker-allocation.png)

### 7.9 Resource Allocation on Second Worker Node

![Second Worker Allocation](screenshots/07c-worker2-allocation.png)

### 7.10 Pod Resource Details

![Pod Resource Details](screenshots/08-pod-resource-details.png)

### 7.11 Load-Balancing Test

![Load Balancing Test](screenshots/09-load-balancing-test.png)

### 7.12 Service Creation and Verification

![Service Creation Verification](screenshots/10-service-creation-verification.png)

## 8. Observations

1. Verified the availability of the three-node Kubernetes cluster.
2. Observed CPU and memory utilization of the nodes.
3. Created an Nginx Deployment with six replicas.
4. Examined pod scheduling and distribution across nodes.
5. Inspected CPU and memory resource allocation.
6. Scaled the Deployment from six to twelve replicas.
7. Created and verified the NodePort Service.
8. Examined the available load-balancing test output.

Actual experiment outputs are documented in the screenshots above.

## 9. Expected Learning Outcomes

- Understand Kubernetes CPU and memory resource allocation.
- Understand resource requests and limits.
- Observe how the Kubernetes scheduler assigns pods to nodes.
- Analyze how scaling affects pod distribution.
- Understand how Kubernetes Services distribute connections across backend pods.
- Monitor node and pod resource utilization.

## 10. Result

Resource allocation, pod scheduling, deployment scaling, and Service-based load balancing were studied using an existing three-node Kubernetes cluster.

The experiment demonstrated how Kubernetes manages application workloads and exposes applications through Services.

## 11. Conclusion

This experiment provided practical understanding of Kubernetes resource management, pod scheduling, deployment scaling, and Service-based load balancing in a three-node cluster.

