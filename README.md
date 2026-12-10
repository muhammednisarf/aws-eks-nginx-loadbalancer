# README
🚀 AWS EKS NGINX Deployment using Kubernetes LoadBalancer
Deploy an NGINX web server on Amazon EKS and expose it to external internet traffic using an AWS Load Balancer (ALB/NLB) and Kubernetes manifests.
# 🚀 AWS EKS NGINX Deployment Using Kubernetes LoadBalancer

**Deploying a Highly Available NGINX Application on Amazon EKS with Kubernetes and AWS Load Balancer Integration.**

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-blue)
![EKS](https://img.shields.io/badge/Service-Amazon%20EKS-purple)
![NGINX](https://img.shields.io/badge/Web%20Server-NGINX-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Project Overview

This project demonstrates the end-to-end deployment of a highly available NGINX web application on **Amazon Elastic Kubernetes Service (EKS)**.

The application runs inside Kubernetes Pods and is exposed to the internet using a Kubernetes Service of type `LoadBalancer`, integrating Kubernetes networking with AWS load-balancing infrastructure.

The project covers infrastructure preparation, AWS CLI configuration, Kubernetes tool installation, EKS cluster creation, application deployment, service exposure, and troubleshooting.

It is designed as a practical DevOps project to demonstrate hands-on experience with AWS, Kubernetes, and container orchestration.

## 🎯 Project Objectives

- Launch and configure an Ubuntu EC2 instance.
- Install and configure AWS CLI.
- Install kubectl and eksctl.
- Configure AWS credentials and permissions.
- Create an Amazon EKS cluster.
- Connect to the EKS cluster using kubectl.
- Deploy an NGINX application using Kubernetes Deployment.
- Configure multiple NGINX replicas for availability.
- Expose the application using a LoadBalancer Service.
- Access NGINX through the AWS Load Balancer DNS.
- Verify Kubernetes resources and application connectivity.
- Troubleshoot common deployment and networking issues.

---

## 🏗️ Architecture

The following architecture represents the application deployment and traffic flow.

```text
                       INTERNET
                           |
                           |
                           v
              AWS CLASSIC LOAD BALANCER
                           |
                           |
                           v
             KUBERNETES LOADBALANCER SERVICE
                           |
                  +--------+--------+
                  |                 |
                  v                 v
             NGINX POD 1       NGINX POD 2
                  |                 |
                  +--------+--------+
                           |
                           v
                 EKS WORKER NODES
                           |
                           v
                 AMAZON EKS CLUSTER
                           |
                           v
                  EKS CONTROL PLANE
```

### Architecture Explanation

1. **Internet:** External users send HTTP requests to access the NGINX application.
2. **AWS Load Balancer:** Receives incoming traffic and forwards requests to the Kubernetes service.
3. **Kubernetes LoadBalancer Service:** Provides an external entry point and distributes traffic to healthy application endpoints.
4. **NGINX Pods:** Run multiple instances of the NGINX web server.
5. **EKS Worker Nodes:** Host and manage the application Pods.
6. **Amazon EKS Control Plane:** Manages the Kubernetes cluster, including scheduling and resource orchestration.

> **Note:** The exact AWS load balancer provisioned depends on the EKS networking configuration and cloud provider integration. This project targets Classic Load Balancer behavior; verify the provisioned resource in your AWS account rather than assuming every EKS LoadBalancer Service creates a Classic Load Balancer.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Ubuntu server for cluster administration |
| Amazon EKS | Managed Kubernetes service |
| Kubernetes | Container orchestration |
| AWS CLI | AWS resource management |
| kubectl | Kubernetes cluster management |
| eksctl | EKS cluster provisioning |
| Docker | Container technology |
| NGINX | Web server application |
| AWS Load Balancer | External application access |
| YAML | Kubernetes configuration files |
| Git & GitHub | Version control and project hosting |

---

## 📁 Repository Structure

```text
aws-eks-nginx-loadbalancer/
│
├── README.md
├── INSTALLATION.md
├── ARCHITECTURE.md
├── TROUBLESHOOTING.md
├── INTERVIEW-QUESTIONS.md
├── LICENSE
├── .gitignore
│
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
│
├── diagrams/
│   └── architecture.png
│
└── screenshots/
    ├── 01-launch-ec2.png
    ├── 02-install-awscli.png
    ├── 03-install-kubectl.png
    ├── 04-install-eksctl.png
    ├── 05-create-cluster.png
    ├── 06-get-nodes.png
    ├── 07-get-pods.png
    ├── 08-get-service.png
    ├── 09-load-balancer.png
    └── 10-nginx-homepage.png
```

---

## ⚙️ Prerequisites

Before starting the deployment, ensure you have:

- An active AWS account.
- An IAM identity with the necessary AWS permissions.
- An Ubuntu EC2 instance.
- SSH access to the EC2 instance.
- An SSH key pair.
- Internet connectivity.
- Basic knowledge of Linux and Kubernetes.
- Basic understanding of AWS networking.

---

## 🚀 Project Implementation

### Step 1: Launch Ubuntu EC2 Instance

Launch an Ubuntu EC2 instance that will be used to manage the EKS cluster.

### Step 2: Install AWS CLI

Install AWS CLI and configure authentication to access AWS services.

### Step 3: Install kubectl

Install kubectl to communicate with the Kubernetes cluster.

### Step 4: Install eksctl

Install eksctl to create and manage Amazon EKS clusters.

### Step 5: Configure AWS Credentials

Configure your AWS authentication:

```bash
aws configure
```

Verify AWS connectivity:

```bash
aws sts get-caller-identity
```

### Step 6: Create Amazon EKS Cluster

Use eksctl to provision the EKS cluster.

Example:

```bash
eksctl create cluster \
  --name nginx-eks-cluster \
  --region ap-south-1 \
  --nodegroup-name nginx-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 3
```

Adjust the region and instance type according to your requirements.

### Step 7: Connect to EKS Cluster

Update kubeconfig:

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name nginx-eks-cluster
```

Verify the connection:

```bash
kubectl get nodes
```

### Step 8: Deploy NGINX Application

Apply the Kubernetes Deployment manifest:

```bash
kubectl apply -f kubernetes/deployment.yaml
```

### Step 9: Expose NGINX Using LoadBalancer

Apply the Kubernetes Service manifest:

```bash
kubectl apply -f kubernetes/service.yaml
```

### Step 10: Verify Deployment

Check the application Pods and Service:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
```

### Step 11: Access NGINX Application

Retrieve the external LoadBalancer DNS:

```bash
kubectl get svc nginx-service
```

Open the external DNS name in your browser:

```text
http://<LOADBALANCER-DNS>
```

Expected output:

```text
Welcome to nginx!
```

---

## 📋 Kubernetes Verification Commands

| Command | Description |
|---|---|
| `kubectl get nodes` | View EKS worker nodes |
| `kubectl get pods` | View running Pods |
| `kubectl get deployments` | View Deployments |
| `kubectl get services` | View Kubernetes Services |
| `kubectl get replicasets` | View ReplicaSets |
| `kubectl get endpoints nginx-service` | Check service endpoints |
| `kubectl describe svc nginx-service` | Inspect Service configuration |
| `kubectl logs <pod-name>` | View application logs |
| `kubectl get all` | View common Kubernetes resources |

---

## 🌐 Application Access

Once the AWS Load Balancer has been provisioned, Kubernetes will display its external DNS name.

Example:

```text
NAME            TYPE           CLUSTER-IP       EXTERNAL-IP
nginx-service   LoadBalancer   10.xxx.xxx.xxx   xxxxx.elb.amazonaws.com
```

Access the application:

```text
http://xxxxx.elb.amazonaws.com
```

**Expected Result:**

```text
Welcome to nginx!
```

The NGINX application should be accessible through the external AWS Load Balancer DNS.

---

## 📸 Project Screenshots

Screenshots are included to demonstrate the actual implementation and deployment process.

| Screenshot | Description |
|---|---|
| 01 | Ubuntu EC2 Instance |
| 02 | AWS CLI Installation |
| 03 | kubectl Installation |
| 04 | eksctl Installation |
| 05 | EKS Cluster Creation |
| 06 | Kubernetes Worker Nodes |
| 07 | NGINX Pods |
| 08 | Kubernetes Service |
| 09 | AWS Load Balancer |
| 10 | NGINX Welcome Page |

---

## 🛠️ Troubleshooting

The following common issues are covered:

| Issue | Possible Solution |
|---|---|
| LoadBalancer stuck in Pending | Check AWS permissions and load balancer provisioning events |
| ERR_TIMED_OUT | Verify security groups, listeners, and network connectivity |
| No Kubernetes Endpoints | Check Pod labels and Service selectors |
| Pods stuck in Pending | Check worker node capacity and scheduling events |
| AWS CLI authentication failure | Verify AWS credentials and IAM permissions |
| kubectl connection failure | Update kubeconfig and verify cluster access |
| NGINX application inaccessible | Check Pod status, Service ports, and target health |

For detailed troubleshooting instructions, refer to **TROUBLESHOOTING.md**.

---

## 🔐 Security and Cost Considerations

- Follow the principle of least privilege when assigning IAM permissions.
- Avoid storing AWS access keys in GitHub repositories.
- Never commit private SSH keys or credentials.
- Restrict inbound security group rules to required ports and trusted sources.
- Use HTTPS for production applications.
- Monitor AWS Load Balancer and EC2 resource usage.
- Delete unused resources after completing the project to avoid unnecessary AWS charges.

**Cleanup:** When the project is no longer needed, delete the Kubernetes resources and EKS cluster:

```bash
kubectl delete -f kubernetes/service.yaml
kubectl delete -f kubernetes/deployment.yaml

eksctl delete cluster \
  --name nginx-eks-cluster \
  --region ap-south-1
```

Verify that associated AWS resources have also been removed.

---

## 📚 Learning Outcomes

After completing this project, you will gain practical knowledge of:

- Amazon EKS architecture.
- Kubernetes cluster provisioning.
- AWS CLI
