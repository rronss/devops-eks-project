# CI/CD Platform on AWS EKS

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=flat-square&logo=jenkins&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-EKS_%7C_ECR_%7C_EC2-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-configuration-EE0000?style=flat-square&logo=ansible&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-Kustomize-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-images-2496ED?style=flat-square&logo=docker&logoColor=white) ![Prometheus and Grafana](https://img.shields.io/badge/Prometheus_%2B_Grafana-monitoring-E6522C?style=flat-square&logo=prometheus&logoColor=white)

The full delivery pipeline around **SeyoAWE**, an existing workflow automation engine, and its CLI: Docker images, Jenkins CI/CD, AWS infrastructure with Terraform and Ansible, deployment to Amazon EKS with Kustomize, and monitoring with Prometheus and Grafana.

**What is mine and what is not.** SeyoAWE (the workflow engine in `engine/` and its CLI `sawectl` in `cli/`) is an existing application written by Yuri Bernstein ([yuribernstein/seyoawe-community](https://github.com/yuribernstein/seyoawe-community)). I did not write it. It is used here under the SeyoAWE Community Edition License (see [`LICENSE/`](LICENSE) and [`cli/LICENSE/`](cli/LICENSE)), which allows use for "internal automation and non-commercial purposes". The engine is a compiled binary, and its EULA states that the binary is proprietary.

My work in this repository is everything around the application: `docker/`, `jenkins/`, `terraform/`, `ansible/`, `k8s/`, `monitoring/`, `configure-env/` and the READMEs.

[Architecture](#architecture) · [Quick start](#quick-start) · [Pipelines](#cicd-pipelines) · [Access points](#access-points) · [Known limitations](#known-limitations) · [Documentation](#documentation)

- **Current version:** see [`VERSION`](VERSION)
- **ECR repositories:** `sawe-engine` · `sawe-cli`
- **Docker Hub:** `ronsss/sawe-engine` · `ronsss/sawe-cli`
- **App docs (upstream SeyoAWE documentation):** [`docs/seyoawe.md`](docs/seyoawe.md)

---

## Architecture

```mermaid
flowchart LR
    dev(["Developer"]) -- "git push" --> gh["GitHub"]
    gh -- "webhook" --> ci

    subgraph jenkins["Jenkins on EC2 (Terraform + Ansible)"]
        ci["cli-ci / engine-ci<br/>lint, unit, integration, E2E<br/>docker build"]
        cd["cd<br/>kustomize, kubectl apply<br/>rollout restart + status"]
        ci -- "on success" --> cd
    end

    ci -- "push images" --> reg[("Docker Hub + Amazon ECR")]
    sm[("AWS Secrets Manager")] -. "Docker Hub login, GitHub PAT,<br/>Slack webhook" .-> ci

    subgraph eks["Amazon EKS (Terraform)"]
        engine["sawe-engine<br/>StatefulSet + EBS volume"]
        cli["sawe-cli<br/>Deployment"]
        mon["Prometheus, Grafana, Loki"]
    end

    cd -- "deploy" --> engine
    cd -- "deploy" --> cli
    reg -. "image pull" .-> engine
    reg -. "image pull" .-> cli
```

**CI phase** (`cli-ci`, `engine-ci`): Developer pushes code → Jenkins checks out → lint → unit / integration / E2E tests → Docker build → push to **Docker Hub + AWS ECR**. `cli-ci` also packages a tarball and tags the release on GitHub (via PAT from Secrets Manager).

**CD phase** (`cd`): Triggered on CI success → `aws eks update-kubeconfig` → detect new ECR image digest vs running pods → Kustomize overlay → `kubectl apply -k` → `kubectl rollout restart` + `kubectl rollout status` for `sawe-engine` (StatefulSet) and `sawe-cli` (Deployment) in namespace `seyoawe`. **Prometheus + Grafana** run in-cluster and collect cluster metrics (nodes, pods, kube-state-metrics). There is no ServiceMonitor for the SeyoAWE app, so the app's own metrics are not scraped.

**Provisioning**: **Terraform** (Jenkins EC2 + EKS cluster + IAM) · **Ansible** (Jenkins container, Docker, AWS CLI, seed jobs) · **AWS Secrets Manager** (Docker Hub creds + GitHub PAT, read by Jenkins via EC2 instance profile — no Jenkins credentials UI).

---

## Repository Structure

```
devops-eks-project/
├── engine/              # SeyoAWE engine (binary + config + modules + tests + run.sh)
├── cli/                 # sawectl CLI (Python) + tests
├── modules/, workflows/ # SeyoAWE dummy module and sample workflows (application content)
├── docker/              # Dockerfiles: engine, cli (+ *_test variants)
├── k8s/                 # Kubernetes manifests
│   ├── base/            # namespace, sawe-engine StatefulSet + Service, sawe-cli Deployment
│   └── overlays/cd/     # base + ECR image names (committed; the cd job rewrites it in its workspace)
├── terraform/
│   ├── jenkins-master/      # Jenkins EC2, IAM (ECR + EKS access), SG, EIP, ECR repos
│   └── devops-eks-cluster/  # VPC, EKS cluster, node groups, EBS CSI
├── ansible/
│   ├── playbooks/configure-jenkins.yml   # Jenkins container, Docker, AWS CLI, plugins, seed jobs
│   └── playbooks/configure-eks.yml       # monitoring stack (Helm) + app manifests
├── jenkins/             # CI/CD pipeline definitions
│   ├── Jenkinsfile.cli
│   ├── Jenkinsfile.engine
│   └── Jenkinsfile.cd
├── monitoring/          # kube-prometheus-stack + loki-stack values
├── configure-env/       # .env template + export-env.sh (sync secrets to AWS) + destroy-eks.sh
├── docs/                # architecture diagram + upstream SeyoAWE documentation
└── VERSION
```

`ansible/`, `configure-env/`, `docker/`, `jenkins/`, `monitoring/` and `terraform/devops-eks-cluster/` each have their own `README.md`.

---

## Quick Start

### 1. Environment Setup (one-time)

Required globally: **Python 3.10+**, **Docker**, **Terraform**, **Ansible**, **AWS CLI**, **kubectl**, **Helm**.

```bash
git clone <this-repo> devops-eks-project
cd devops-eks-project
cp configure-env/.env.example configure-env/.env   # filled in at step 4
```

### 2. AWS Credentials (one-time)

```bash
aws configure
aws sts get-caller-identity
```

### 3. Provision Infrastructure

```bash
# Jenkins master (EC2 + IAM + SG + EIP + ECR repos + empty Secrets Manager secrets)
cd terraform/jenkins-master
cp terraform.tfvars.example terraform.tfvars   # set ami_id, key_name, admin_cidr
terraform init && terraform apply
terraform output instance_public_ip            # this is JENKINS_EIP for step 4

# EKS cluster (~15 min)
cd ../devops-eks-cluster
terraform init && terraform apply
cd ../..

# Configure kubectl
aws eks update-kubeconfig --name devops-eks-cluster --region il-central-1

# Monitoring only (Prometheus, Grafana, Loki). The app is deployed by the cd job in step 6.
ansible-playbook ansible/playbooks/configure-eks.yml --skip-tags app
```

- Apply the Jenkins stack first. The EKS stack gives cluster access to the Jenkins IAM role by name (`jenkins_master-ec2-role`), so `project_name` must stay `jenkins_master`.
- Port 8080 on the Jenkins host is open to everyone by default, because the GitHub webhook has to reach it. Narrow it with `jenkins_ui_cidrs` in `terraform.tfvars` (see the example file).
- Without `--skip-tags app` the playbook also applies `k8s/overlays/cd`. Before the images are in ECR the pods cannot pull them, and the playbook fails at the rollout wait (5 minutes).

### 4. Fill `.env` and Sync Secrets to AWS Secrets Manager

Edit `configure-env/.env`: `AWS_REGION`, `JENKINS_EIP`, `JENKINS_ADMIN_PASSWORD` (12+ characters), Docker Hub + GitHub PAT + Slack webhook. The secret IDs must be `DockerHubCredentials`, `RonGitUser` and `SlackWebhookUrl`: these are the names Terraform creates and the Jenkinsfiles read.

```bash
./configure-env/export-env.sh   # pushes Docker Hub + GitHub PAT + Slack webhook
```

Run it after step 3. The Docker Hub and GitHub secrets are created by `terraform/jenkins-master`; the script only writes their values.

### 5. Configure Jenkins

```bash
ansible-playbook -i ansible/inventory.sh ansible/playbooks/configure-jenkins.yml
```

Jenkins reachable at `http://$JENKINS_EIP:8080` with three seeded jobs: `cli-ci`, `engine-ci`, `cd`.

- `ansible/inventory.sh` expects the SSH key at `~/aws_pems/awsFE.pem`. Change the path there if yours is different.
- Nothing in this repo creates the GitHub webhook. Add it by hand in the GitHub repository settings: `http://$JENKINS_EIP:8080/github-webhook/`, push events.

### 6. Start the App

On Jenkins: run `engine-ci` and then `cli-ci` once (the `cli-ci` E2E stage pulls `ronsss/sawe-engine:latest`). They build and push the images. Then run `cd` once by hand to deploy to EKS. The `cd` job is seeded without a trigger; its upstream trigger is declared in `Jenkinsfile.cd` and Jenkins only registers it after the first run. From then on `cd` starts after every successful `cli-ci` or `engine-ci`.

```bash
kubectl -n seyoawe get pods
# sawe-engine-0   1/1   Running
# sawe-cli-...    1/1   Running
```

Local dev alternative:

```bash
cd engine
./run.sh macos   # or: ./run.sh linux
```

---

## Access Points

| Service        | Command                                                                            | URL                                                           |
| -------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Engine API** | `kubectl port-forward svc/sawe-engine 8090:80 -n seyoawe`                        | `POST http://localhost:8090/api/...`                          |
| **Grafana**    | `kubectl port-forward svc/kube-prom-grafana 3000:80 -n monitoring`                | `http://localhost:3000` (see `monitoring/README.md` for creds) |
| **Prometheus** | `kubectl port-forward svc/kube-prom-kube-prometheus-prometheus 9090:9090 -n monitoring` | `http://localhost:9090/targets`                         |
| **Jenkins**    | direct                                                                             | `http://$JENKINS_EIP:8080`                                    |
| **SSH Jenkins**| `ssh ubuntu@$JENKINS_EIP -i ~/.ssh/<your-key>.pem`                                 | —                                                             |

Grafana is also exposed through a public LoadBalancer over HTTP (see [Known limitations](#known-limitations)).

---

## CI/CD Pipelines

Three Jenkins Declarative Pipelines. CI runs on GitHub push; CD runs downstream on CI success.

| Pipeline      | Trigger                                                 | Stages                                                                                                                   |
| ------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **cli-ci**    | GitHub push webhook (job path filter `^cli/.*`)         | Checkout → Detect Changes → Lint (pylint) → Unit + Integration + E2E tests → Package Artifact → Docker Build → Push Docker Hub + ECR → Git Tag |
| **engine-ci** | GitHub push webhook (job path filter `^engine/.*`)      | Checkout → Detect Changes → Lint (flake8) → Unit + Integration tests → Docker Build → E2E tests → Push Docker Hub + ECR  |
| **cd**        | Upstream success of `cli-ci` or `engine-ci` (after the first manual run) | Kubeconfig → Detect new ECR digest vs running pods → Kustomize overlay → `kubectl apply -k` → `kubectl rollout restart` → `kubectl rollout status` |

- **Path filters** are set on the seeded jobs in `ansible/playbooks/configure-jenkins.yml`. Inside each pipeline, the Detect Changes stage skips the build stages when no relevant path changed since the last successful build (the path list is in each Jenkinsfile).
- **AWS auth** uses the Jenkins EC2 instance profile — no Jenkins-managed AWS credentials.
- **Docker Hub + GitHub PAT** are read from AWS Secrets Manager at runtime.
- **Slack** post-failure notifications via webhook stored in Secrets Manager.

---

## Known limitations

- **Jenkins has wide permissions.** The Docker socket is mounted into the Jenkins container with mode `0666`, and the Jenkins IAM role has cluster-admin on EKS (`AmazonEKSClusterAdminPolicy`). Next step: a narrower EKS access policy and a tighter socket setup.
- **Jenkins is reachable from the internet over HTTP.** Port 8080 is open to `0.0.0.0/0` by default so the GitHub webhook works. Next step: limit `jenkins_ui_cidrs` to my IP and the GitHub webhook ranges.
- **CD deploys `latest`.** `Jenkinsfile.cd` sets `DEPLOY_TAG = 'latest'`, so it deploys whatever `latest` points to in ECR, not the exact image the CI run built. Next step: pass the build tag from CI to CD.
- **Terraform state is local.** No remote backend and no state locking. Next step: an S3 backend with locking.
- **Monitoring chart versions are not pinned.** `helm upgrade --install` takes the newest `kube-prometheus-stack` and `loki-stack`. Next step: pin tested versions.
- **`k8s/overlays/cd` contains my ECR registry.** The committed file has a fixed AWS account ID. The `cd` job rewrites the file with the account it runs in; `configure-eks.yml` applies the committed file as it is.
- **Alerts are not delivered yet.** The Slack `api_url` for Alertmanager in `monitoring/kube-prom-values.yaml` is a placeholder. It needs a real webhook.
- **Grafana is public over HTTP.** It is exposed by a LoadBalancer Service without TLS. Next step: keep it internal (port-forward) or put TLS in front.
- **The Loki chart is deprecated.** `grafana/loki-stack` still installs and runs, but Helm reports the chart as deprecated. Next step: move to the current Loki chart.
- **The app is not scraped.** There is no ServiceMonitor for SeyoAWE; Prometheus only has the cluster-level metrics.

---

## Documentation

| Document                  | Location                                            |
| ------------------------- | --------------------------------------------------- |
| Earlier architecture drawing (PNG, older than the code in a few details) | [`docs/assets/cicd-architecture.png`](docs/assets/cicd-architecture.png) |
| Jenkins Pipelines         | [`jenkins/README.md`](jenkins/README.md)            |
| Terraform (EKS)           | [`terraform/devops-eks-cluster/README.md`](terraform/devops-eks-cluster/README.md) |
| Ansible                   | [`ansible/README.md`](ansible/README.md)            |
| Docker Images             | [`docker/README.md`](docker/README.md)              |
| Monitoring                | [`monitoring/README.md`](monitoring/README.md)      |
| Environment Config        | [`configure-env/README.md`](configure-env/README.md) |

Upstream SeyoAWE documentation (written by the application's author, not by me):

| Document                  | Location                                            |
| ------------------------- | --------------------------------------------------- |
| SeyoAWE App Guide         | [`docs/seyoawe.md`](docs/seyoawe.md)                |
| Modules Guide             | [`docs/modules.md`](docs/modules.md)                |
| Workflow DSL Guide        | [`docs/workflows.md`](docs/workflows.md)            |
| Contributing (upstream project) | [`docs/contributing.md`](docs/contributing.md) |
| sawectl CLI               | [`cli/README.md`](cli/README.md)                    |

These documents describe the upstream project layout. In this repository the engine is in `engine/` and the CLI is in `cli/`.

---

## License

Application content under `engine/` and `cli/` retains upstream **SeyoAWE** licensing (see [`LICENSE`](LICENSE) and [`cli/LICENSE`](cli/LICENSE)). This repository adds infrastructure and automation around that application.
