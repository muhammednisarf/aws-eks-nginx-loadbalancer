# Installation Guide — AWS EKS NGINX Deployment

This guide explains how to prepare an Ubuntu EC2 administration host, install the required AWS and Kubernetes tools, create an Amazon EKS cluster, and deploy an NGINX application exposed through a Kubernetes `LoadBalancer` Service.

> **Project environment:** Ubuntu Server 24.04 LTS, AWS Region `eu-north-1`, EKS cluster name `my-cluster`, and worker node type `c7i-flex.large`. Change these values if your AWS environment uses different settings.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Launch an Ubuntu EC2 Instance](#2-launch-an-ubuntu-ec2-instance)
3. [Connect to EC2](#3-connect-to-ec2)
4. [Update Ubuntu](#4-update-ubuntu)
5. [Install AWS CLI](#5-install-aws-cli)
6. [Configure AWS Authentication](#6-configure-aws-authentication)
7. [Install kubectl](#7-install-kubectl)
8. [Install eksctl](#8-install-eksctl)
9. [Verify the Tools](#9-verify-the-tools)
10. [Create the EKS Cluster](#10-create-the-eks-cluster)
11. [Configure kubectl for EKS](#11-configure-kubectl-for-eks)
12. [Verify the Cluster](#12-verify-the-cluster)
13. [Deploy NGINX](#13-deploy-nginx)
14. [Expose NGINX with a LoadBalancer Service](#14-expose-nginx-with-a-loadbalancer-service)
15. [Verify and Test the Application](#15-verify-and-test-the-application)
16. [Troubleshooting](#16-troubleshooting)
17. [Cleanup AWS Resources](#17-cleanup-aws-resources)

---

## 1. Prerequisites

Before starting, prepare:

- An AWS account.
- An IAM identity with permissions to create and manage the EKS cluster and its required EC2, VPC, IAM, and load-balancing resources.
- An Ubuntu Server 24.04 LTS EC2 instance.
- An EC2 key pair.
- SSH access to the EC2 instance.
- Internet connectivity from the EC2 instance.

**Security recommendation:** If possible, attach an appropriately scoped IAM role to the EC2 instance and use its temporary credentials. Avoid storing long-lived AWS access keys on the instance. Never commit credentials, private keys, or kubeconfig files containing sensitive information to GitHub.

## 2. Launch an Ubuntu EC2 Instance

1. Sign in to the AWS Management Console.
2. Open **EC2 → Instances → Launch instances**.
3. Configure the instance:

| Setting | Example value |
|---|---|
| Name | `eks-admin-server` |
| AMI | Ubuntu Server 24.04 LTS |
| Instance type | Select an instance suitable for administration |
| Key pair | Select or create your EC2 key pair |
| Storage | 20 GiB (adjust as needed) |
| Security group | Allow SSH from your own IP address |

For the EC2 security group, allow SSH only from a trusted source:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Your public IP `/32` |

4. Launch the instance.
5. Wait until the instance state is **Running** and its status checks pass.
6. Copy its public IPv4 address or public DNS name.

The EC2 instance is an administration host. The EKS worker nodes are separate resources created as part of the EKS cluster.

## 3. Connect to EC2

From a terminal on your local computer, move to the directory containing your private key and connect:

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Replace `your-key.pem` and `<EC2-PUBLIC-IP>` with your actual key filename and EC2 public IP.

After connecting, confirm the operating system:

```bash
lsb_release -a
```

## 4. Update Ubuntu

Refresh the package index and install available updates:

```bash
sudo apt update
sudo apt upgrade -y
```

Install the utilities needed by the following steps:

```bash
sudo apt install -y curl unzip tar gzip
```

## 5. Install AWS CLI

Download the AWS CLI v2 installer for 64-bit x86 Linux:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

Unzip and install it:

```bash
unzip awscliv2.zip
sudo ./aws/install
```

Verify the installation:

```bash
aws --version
```

The output should begin with `aws-cli/2`.

Remove the downloaded installer files if they are no longer needed:

```bash
rm -rf aws awscliv2.zip
```

> If your EC2 instance uses an ARM processor, use the AWS CLI installer for the appropriate architecture instead of the x86_64 package.

## 6. Configure AWS Authentication

If you are using an attached EC2 IAM role, verify that AWS CLI can obtain credentials:

```bash
aws sts get-caller-identity
```

If you are using access keys for a lab environment, run:

```bash
aws configure
```

Enter the requested values:

```text
AWS Access Key ID: <YOUR-ACCESS-KEY>
AWS Secret Access Key: <YOUR-SECRET-KEY>
Default region name: eu-north-1
Default output format: json
```

Verify the identity:

```bash
aws sts get-caller-identity
```

The command should return the AWS account and caller identity. Do not paste real credentials into documentation, screenshots, shell scripts, or GitHub.

## 7. Install kubectl

`kubectl` is the command-line client used to communicate with Kubernetes clusters.

First, identify the Kubernetes version used by the EKS cluster you plan to create. Install a `kubectl` version within the Kubernetes-supported version-skew range for that cluster. The following commands download the latest stable client; for a controlled environment, pin a compatible version instead.

```bash
KUBECTL_VERSION="$(curl -L -s https://dl.k8s.io/release/stable.txt)"

curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
```

Download and verify the checksum:

```bash
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

Install the binary:

```bash
chmod +x kubectl
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify:

```bash
kubectl version --client
```

Remove the downloaded files:

```bash
rm -f kubectl kubectl.sha256
```

## 8. Install eksctl

`eksctl` is a command-line tool for creating and managing Amazon EKS clusters.

Download the latest Linux AMD64 release:

```bash
ARCH=amd64
PLATFORM="$(uname -s)_${ARCH}"

curl --silent --location \
  "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz" \
  --output /tmp/eksctl.tar.gz
```

Extract and install:

```bash
tar -xzf /tmp/eksctl.tar.gz -C /tmp
sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl
```

Verify:

```bash
eksctl version
```

Remove the temporary download:

```bash
rm -f /tmp/eksctl /tmp/eksctl.tar.gz
```

> For ARM-based EC2 instances, select the matching architecture rather than `amd64`.

## 9. Verify the Tools

Run:

```bash
aws --version
kubectl version --client
eksctl version
```

Confirm that AWS authentication works:

```bash
aws sts get-caller-identity
```

Check that the selected Region is correct:

```bash
aws configure get region
```

The example project uses `eu-north-1`.

## 10. Create the EKS Cluster

Before creating the cluster, check that the selected instance type is available in the chosen Region and Availability Zones. Confirm that the EKS version and instance type are supported in your target Region. Cluster creation provisions billable AWS resources.

Create the cluster:

```bash
eksctl create cluster \
  --name my-cluster \
  --region eu-north-1 \
  --node-type c7i-flex.large \
  --zones eu-north-1a,eu-north-1b
```

This command asks `eksctl` to create the EKS cluster and its managed supporting infrastructure, including worker nodes and networking resources.

Cluster creation can take several minutes. Wait for the command to finish successfully before continuing.

If the specified instance type is unavailable in the selected Availability Zones, choose a supported instance type or suitable Availability Zones and update the command.

## 11. Configure kubectl for EKS

Update the kubeconfig file so `kubectl` can connect to the new cluster:

```bash
aws eks update-kubeconfig \
  --region eu-north-1 \
  --name my-cluster
```

Check the active context:

```bash
kubectl config current-context
```

## 12. Verify the Cluster

List the worker nodes:

```bash
kubectl get nodes
```

The nodes should eventually show `Ready`.

Check the system Pods:

```bash
kubectl get pods -n kube-system
```

If nodes are not ready, inspect the node and cluster status before deploying the application.

## 13. Deploy NGINX

Move into your cloned project directory:

```bash
cd aws-eks-nginx-loadbalancer
```

Review the Deployment manifest at `kubernetes/deployment.yaml`. It should define a Deployment named `nginx-deployment`, request two replicas, and apply the label `app: nginx` to its Pods.

Example manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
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
          image: nginx:latest
          ports:
            - containerPort: 80
```

Apply the manifest:

```bash
kubectl apply -f kubernetes/deployment.yaml
```

Check the Deployment and Pods:

```bash
kubectl get deployments
kubectl get pods -o wide
```

Wait until both replicas are ready.

## 14. Expose NGINX with a LoadBalancer Service

Review `kubernetes/service.yaml`. Its selector must match the Deployment Pod label (`app: nginx`).

Example manifest:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

Apply the Service:

```bash
kubectl apply -f kubernetes/service.yaml
```

Check its status:

```bash
kubectl get svc nginx-service
```

The external address may take several minutes to appear.

> **Important:** A Kubernetes Service of type `LoadBalancer` requests an external load balancer. The actual AWS load balancer type depends on the cluster's cloud integration and configuration. Verify whether your environment provisions a Classic Load Balancer, Network Load Balancer, or another supported implementation. Do not assume the resource type from the Service type alone.

## 15. Verify and Test the Application

Check all key resources:

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get svc
kubectl get endpoints nginx-service
```

Inspect Service events if the external address is not assigned:

```bash
kubectl describe svc nginx-service
```

When `kubectl get svc nginx-service` displays an external DNS name, copy it and open it in a browser:

```text
http://<LOAD-BALANCER-DNS>
```

Expected page:

```text
Welcome to nginx!
```

You can also test the endpoint from the EC2 administration host:

```bash
curl -I http://<LOAD-BALANCER-DNS>
```

A successful HTTP response confirms that the endpoint is responding. If the page does not load, use the troubleshooting section below.

## 16. Troubleshooting

### LoadBalancer remains Pending

Inspect the Service and its events:

```bash
kubectl get svc nginx-service
kubectl describe svc nginx-service
```

Check the AWS permissions, cluster networking, and load-balancer controller or cloud integration used by the cluster.

### Browser reports a timeout

Check the Service, Pods, and endpoints:

```bash
kubectl get svc nginx-service
kubectl get pods -o wide
kubectl get endpoints nginx-service
```

Also check the load balancer's listener and target health, security group rules, network ACLs, and routing configuration.

### Service has no endpoints

Confirm that the Pods are ready and that their labels match the Service selector:

```bash
kubectl get pods --show-labels
kubectl describe svc nginx-service
```

The Deployment and Service in this guide both use `app: nginx`.

### Pods are not running

Inspect the Pod events and logs:

```bash
kubectl describe pod <POD-NAME>
kubectl logs <POD-NAME>
```

### kubectl cannot connect to the cluster

Refresh kubeconfig and check the AWS identity:

```bash
aws sts get-caller-identity

aws eks update-kubeconfig \
  --region eu-north-1 \
  --name my-cluster

kubectl get nodes
```

For more troubleshooting guidance, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## 17. Cleanup AWS Resources

Delete the Kubernetes Service first:

```bash
kubectl delete -f kubernetes/service.yaml
```

Delete the Deployment:

```bash
kubectl delete -f kubernetes/deployment.yaml
```

Delete the EKS cluster created by `eksctl`:

```bash
eksctl delete cluster \
  --name my-cluster \
  --region eu-north-1
```

Wait for deletion to complete. Review the AWS Console to check for any separately created or retained resources that may continue to incur charges.

The EC2 administration instance is separate from the EKS cluster. Stop or terminate it if it is no longer required.

---

## Installation and Deployment Complete

You have completed the main workflow:

- Prepared an Ubuntu EC2 administration host.
- Installed AWS CLI, `kubectl`, and `eksctl`.
- Configured AWS authentication.
- Created an Amazon EKS cluster.
- Connected `kubectl` to the cluster.
- Deployed two NGINX replicas.
- Exposed the application using a Kubernetes `LoadBalancer` Service.
- Verified the Kubernetes resources and tested the application endpoint.

For project background and repository details, return to the [main README](README.md).
