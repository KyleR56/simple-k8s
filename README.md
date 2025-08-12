# Simple Kubernetes (K8s)

## Description

This is a simple Kubernetes app that deploys an nginx server on an EKS cluster created using AWS CloudFormation.

---

## Prerequisites

- AWS CLI installed and configured with sufficient permissions
- kubectl installed
- AWS IAM permissions to create EKS, EC2, VPC, and related resources
- CloudFormation template file: `simple-k8s-stack.yaml`

---

## Creating AWS Stack using CloudFormation

Run the following command to create the CloudFormation stack, which provisions the EKS cluster, VPC, IAM roles, and node group:

```bash
aws cloudformation create-stack \
  --stack-name simple-k8s-stack \
  --template-body file://simple-k8s-stack.yaml \
  --capabilities CAPABILITY_NAMED_IAM
```

**Note:** Stack creation can take 10-15 minutes to complete.

To check the status of your stack:

```bash
aws cloudformation describe-stacks --stack-name simple-k8s-stack --query 'Stacks[0].StackStatus'
```

## Configure kubectl to connect to the EKS Cluster

Once the stack is created, update your kubeconfig to point to the new EKS cluster:

```bash
aws eks update-kubeconfig --name simple-k8s-eks
```

## Deploy NGINX to the Cluster

Create an nginx deployment using the official nginx build on Docker Hub:

```bash
kubectl create deployment nginx --image=nginx
```

Expose the nginx deployment with a LoadBalancer service:

```bash
kubectl expose deployment nginx --port=80 --target-port=80 --type=LoadBalancer
```

## Accessing the NGINX Service

Get the external load balancer DNS name:

```bash
kubectl get svc nginx
```

Look for the EXTERNAL-IP or DNS name under the EXTERNAL-IP column. It might take a few minutes for the load balancer to be provisioned and DNS to propagate. Then, open your browser and navigate to to the URL using HTTP.

## Cleanup

To delete all resources created by the stack:

```bash
aws cloudformation delete-stack --stack-name simple-k8s-stack
```
