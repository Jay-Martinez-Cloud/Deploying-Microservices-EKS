# Deploying Microservices on Amazon EKS

A WordPress microservice deployed on Amazon EKS using Helm, with Horizontal Pod Autoscaling (HPA) configured to scale based on CPU load.

## Stack

- **Amazon EKS** – managed Kubernetes cluster
- **eksctl** – cluster provisioning
- **Helm** – packaging and deployment
- **Kubernetes HPA** – autoscaling based on CPU utilization

## What This Does

1. Provisions an EKS cluster with a managed node group
2. Packages WordPress as a Helm chart
3. Deploys it with a `LoadBalancer` service for public access
4. Configures HPA to scale pods (1–5 replicas) when CPU exceeds 50%
5. Load-tests the deployment to verify autoscaling works

## Project Structure

my-microservice/

├── Chart.yaml

├── values.yaml # WordPress image, LoadBalancer service, resource limits, persistence

├── hpa.yaml # HPA config targeting the deployment

└── templates/ # Helm chart templates

## Key Commands

```bash
# Create the cluster
eksctl create cluster --name enterprise-cluster --region us-east-1 \
  --nodegroup-name standard-workers --node-type t3.medium \
  --nodes 3 --nodes-min 3 --nodes-max 6 --managed

# Deploy with Helm
helm install my-microservice ./my-microservice

# Apply autoscaling
kubectl apply -f hpa.yaml
```

## Result

HPA successfully scaled the deployment from 1 → 3 replicas under load, confirming CPU-based autoscaling was working as configured.

## Cleanup

```bash
kubectl delete all --all
eksctl delete cluster --name enterprise-cluster --region us-east-1
```
