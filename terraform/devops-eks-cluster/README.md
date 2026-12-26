# EKS Cluster - Terraform

Simple Terraform setup that provisions an EKS cluster with its own VPC. The monitoring stack (Prometheus + Grafana + Loki) is not part of this Terraform code: it is installed with Helm by [`ansible/playbooks/configure-eks.yml`](../../ansible/playbooks/configure-eks.yml).

## Architecture

```
VPC (10.0.0.0/16)
├── Public Subnet 1 (10.0.1.0/24) - il-central-1a
├── Public Subnet 2 (10.0.2.0/24) - il-central-1b
├── Internet Gateway
├── Route Table (0.0.0.0/0 → IGW)
│
├── EKS Cluster (Kubernetes 1.35)
│   └── Managed Node Group (AL2023 x86_64)
│       ├── Instance Type: t3.medium
│       ├── Desired: 2 | Min: 1 | Max: 3
│       └── IAM Roles: EKSWorkerNodePolicy, EKS_CNI_Policy, ECR ReadOnly
│
├── EBS CSI driver add-on (IAM role through the cluster OIDC provider)
└── EKS access entry for the Jenkins IAM role (cluster admin, used by the cd job)
```

## Files

| File | Description |
|------|-------------|
| `main.tf` | Providers, VPC, IAM, EKS cluster, node group, EBS CSI add-on, Jenkins access entry |
| `variables.tf` | All configurable variables with defaults |
| `outputs.tf` | Cluster endpoint, name, VPC ID, region, Grafana access command |
| `terraform.tfvars.example` | Optional overrides (every variable has a default) |

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.0
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) configured with credentials
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed

## Usage

### Deploy

```bash
cd terraform/devops-eks-cluster
terraform init
terraform apply
```

Apply `terraform/jenkins-master` first: this stack gives cluster access to the Jenkins IAM role (`jenkins_cd_role_name`, default `jenkins_master-ec2-role`).

State is local (no remote backend, no locking).

> **Note:** The EKS cluster takes ~10-15 minutes to provision. The node group adds another ~3-5 minutes after that.

### Connect to the Cluster

```bash
aws eks update-kubeconfig \
  --region $(terraform output -raw aws_region) \
  --name $(terraform output -raw cluster_name)
```

### Verify Nodes

```bash
kubectl get nodes
```

### Access Grafana

Available after `ansible/playbooks/configure-eks.yml` has installed the monitoring stack (Helm release `kube-prom`).

```bash
kubectl port-forward svc/kube-prom-grafana 3000:80 -n monitoring
```

Then open **http://localhost:3000** and log in:
- **User:** `admin`
- **Password:** not set in this repo. Read it from the Kubernetes secret:

```bash
kubectl -n monitoring get secret kube-prom-grafana -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

### Access Prometheus

```bash
kubectl port-forward svc/kube-prom-kube-prometheus-prometheus 9090:9090 -n monitoring
```

Then open **http://localhost:9090**

## Variables

| Name | Description | Default |
|------|-------------|---------|
| `aws_region` | AWS region | `il-central-1` |
| `project_name` | Project name for resource tagging | `devops-eks-project` |
| `cluster_name` | Name of the EKS cluster | `devops-eks-cluster` |
| `vpc_cidr` | CIDR block for the VPC | `10.0.0.0/16` |
| `subnet_cidr_1` | CIDR for public subnet 1 | `10.0.1.0/24` |
| `subnet_cidr_2` | CIDR for public subnet 2 | `10.0.2.0/24` |
| `instance_type` | EC2 instance type for nodes | `t3.medium` |
| `desired_size` | Desired number of worker nodes | `2` |
| `max_size` | Max number of worker nodes | `3` |
| `min_size` | Min number of worker nodes | `1` |
| `jenkins_cd_role_name` | IAM role name of the Jenkins EC2 instance (gets cluster access). Empty string skips it | `jenkins_master-ec2-role` |
| `jenkins_cd_role_arn` | Optional full IAM role ARN; if set, `jenkins_cd_role_name` is ignored | `""` |

## Outputs

| Name | Description |
|------|-------------|
| `cluster_endpoint` | EKS API server endpoint |
| `cluster_name` | Name of the EKS cluster |
| `vpc_id` | ID of the created VPC |
| `aws_region` | AWS region used |
| `grafana_access` | kubectl port-forward command for Grafana |

## Tear Down

```bash
terraform destroy
```

If LoadBalancer Services or PVCs still exist in the cluster, `terraform destroy` can fail on the VPC. [`configure-env/destroy-eks.sh`](../../configure-env/destroy-eks.sh) removes them first and then runs `terraform destroy` (see [`configure-env/README.md`](../../configure-env/README.md)).
