## 🧰 Stack

### ☁️ Cloud
AWS · Azure · Google Cloud Platform (GCP)

### ⚙️ DevOps & Infrastructure
Terraform · Ansible · Linux · Git · GitHub

### 🐳 Containers & Orchestration
Docker · Kubernetes · Helm

### 🔄 CI/CD
Jenkins · GitHub Actions · Maven

### 📊 Monitoring & Observability
Prometheus · Grafana

### 🌐 Web & DevOps Tools
Nginx · SonarQube · Nexus

### 🗄️ Databases
MySQL · PostgreSQL · MongoDB

---

## 🎯 Focus

DevOps Engineer with 4+ years of experience designing, automating,
and operating cloud infrastructure and application delivery platforms.

My primary focus is on AWS, Azure, Kubernetes, Docker, Terraform,
CI/CD automation, Linux administration, and monitoring.

I work across the complete application delivery lifecycle — from
infrastructure provisioning and server configuration to containerized
application deployment, CI/CD pipelines, Kubernetes orchestration,
and production monitoring.

Currently focused on building production-style cloud and Kubernetes
environments, automating infrastructure with Terraform and Ansible,
and implementing reliable CI/CD pipelines using Jenkins and GitHub Actions.

---

## 📁 Case Studies

Each project below represents hands-on infrastructure and DevOps work,
covering cloud infrastructure, automation, containerization,
CI/CD, Kubernetes, and monitoring.

### 🏦 Java Fintech — Kubernetes Deployment

Containerized Java fintech application deployed on Kubernetes.

**Problem** — Needed a production-style environment for deploying a
multi-component financial application with reliable application,
database, networking, and monitoring layers.

**Approach** — Containerized frontend and backend services using Docker,
deployed workloads on Kubernetes, configured PostgreSQL, Services,
Deployments, ConfigMaps, Secrets, and application networking.

**Kubernetes** — Deployments, Services, ConfigMaps, Secrets,
Namespaces, NodePort, scheduling, rollouts, and troubleshooting.

**Monitoring** — Prometheus + Grafana with Kubernetes metrics and
application monitoring.

`Kubernetes` `Docker` `PostgreSQL` `Prometheus` `Grafana`

---

### ⚡ Electronix

3-tier e-commerce application with automated DevOps deployment.

**Problem** — Needed a reliable and repeatable way to build, package,
and deploy a full-stack application while maintaining consistent
environments.

**Approach** — Containerized application components using Docker,
configured CI/CD automation with Jenkins, and implemented deployment
workflows for the application.

**Infrastructure** — Cloud-based infrastructure, Linux servers,
networking, application deployment, and reverse-proxy configuration.

**Automation** — Jenkins pipelines with Git-based source control,
build automation, testing, and deployment.

`AWS` `Docker` `Jenkins` `Git` `Nginx`

---

### 🏗️ AWS 2-Tier Infrastructure

Infrastructure-as-Code deployment on AWS using Terraform.

**Problem** — Needed repeatable and maintainable infrastructure instead
of manually creating cloud resources.

**Approach** — Designed VPC-based architecture with public and private
subnets, EC2 application infrastructure, load balancing, and database
components.

**Automation** — Terraform modules used to provision and manage the
infrastructure consistently.

**Architecture** — Public application layer with private database
infrastructure and controlled network communication.

`AWS` `Terraform` `VPC` `EC2` `ALB` `RDS`

---

### ☁️ GCP 3-Tier Infrastructure

Three-tier cloud infrastructure provisioned using Terraform.

**Problem** — Needed a structured cloud architecture with separated
frontend, backend, and database layers.

**Approach** — Designed custom VPC networking, public and private
subnets, firewall rules, and compute infrastructure using Terraform.

**Infrastructure as Code** — Terraform variables, providers,
networking, compute resources, firewall configuration, and outputs.

**Architecture** — Frontend → Backend → Database with controlled
network communication between application tiers.

`GCP` `Terraform` `VPC` `Compute Engine` `Firewall`

---

### 🔧 Kubernetes Monitoring Stack

Production-style Kubernetes monitoring and observability setup.

**Problem** — Kubernetes workloads require centralized visibility into
nodes, pods, deployments, resource utilization, and application health.

**Approach** — Deployed the Prometheus and Grafana monitoring stack
using Helm and configured Kubernetes metrics collection.

**Observability** — Prometheus for metrics collection and Grafana for
visualization and dashboards.

**Operations** — Helm upgrades, PrometheusRule configuration,
pod troubleshooting, scheduling analysis, and monitoring validation.

`Kubernetes` `Helm` `Prometheus` `Grafana`

---

### 🚀 CI/CD Automation with Jenkins

Automated application build and deployment pipelines.

**Problem** — Manual application builds and deployments are slow,
error-prone, and difficult to reproduce.

**Approach** — Created Jenkins pipelines integrating Git repositories,
Maven builds, Docker images, testing, and deployment stages.

**Pipeline**

`Git → Jenkins → Build → Test → Docker → Deploy`

**Practices** — Declarative pipelines, Jenkins agents, credentials
management, automated builds, deployment automation, and troubleshooting.

`Jenkins` `Git` `Maven` `Docker`

---

### 🐳 Dockerized Application Platform

Containerized multi-service applications for consistent deployment.

**Problem** — Application behavior can differ between development,
testing, and production environments.

**Approach** — Created Dockerfiles and Docker Compose configurations
for frontend, backend, and database services.

**Workflow**

`Source Code → Docker Build → Image → Container → Application`

**Operations** — Image management, container health checks,
environment variables, networking, volumes, and troubleshooting.

`Docker` `Docker Compose` `Docker Hub` `Linux`

---

### 🌐 DevOps Infrastructure & Linux Administration

Hands-on Linux administration and production troubleshooting.

Worked with Ubuntu-based cloud servers for:

- Server provisioning
- SSH configuration
- User and permission management
- Package management
- System services
- Nginx configuration
- Log analysis
- Disk and memory troubleshooting
- Network troubleshooting
- Process management
- Security configuration

`Linux` `Ubuntu` `SSH` `Nginx` `Networking`

---

## 🛠️ DevOps Workflow

```text
Developer
    │
    ▼
Git / GitHub
    │
    ▼
Jenkins / GitHub Actions
    │
    ├── Build
    ├── Test
    ├── SonarQube
    └── Docker Build
            │
            ▼
       Docker Registry
            │
            ▼
       Kubernetes
            │
            ├── Application
            ├── Services
            └── Database
            │
            ▼
   Prometheus + Grafana
            │
            ▼
       Monitoring
