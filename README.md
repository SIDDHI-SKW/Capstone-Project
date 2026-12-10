# 🚀 End-to-End MLOps Project | Machine Learning Deployment on AWS EKS

## 📌 Project Overview

This project demonstrates an **end-to-end Machine Learning Operations (MLOps) workflow**, covering the complete lifecycle of a machine learning application, from data ingestion and model development to automated deployment and monitoring.

The primary objective is to build a reproducible, scalable, and automated ML pipeline by integrating modern MLOps tools and cloud technologies.

The project combines **DVC, MLflow, DagsHub, Docker, GitHub Actions, AWS ECR, Amazon EKS, Prometheus, and Grafana** to establish an automated ML deployment and monitoring workflow.

### 🎯 Key Objectives

- Build a modular and maintainable ML project structure.
- Implement experiment tracking using MLflow and DagsHub.
- Manage data and model versioning using DVC.
- Automate ML pipeline execution through DVC.
- Implement CI/CD using GitHub Actions.
- Containerize the ML application using Docker.
- Store and manage Docker images using AWS ECR.
- Deploy the application on Amazon EKS.
- Monitor application availability and metrics using Prometheus and Grafana.

---

## 🛠️ Technology Stack

| Category | Technologies | Purpose |
|---|---|---|
| Programming | Python 3.10 | ML development |
| ML Libraries | Pandas, NumPy, Scikit-learn, XGBoost | Data processing and model development |
| Experiment Tracking | MLflow, DagsHub | Experiment tracking and model metrics |
| Data Versioning | DVC | Data and pipeline versioning |
| Project Structure | Cookiecutter | Standardized project structure |
| Version Control | Git, GitHub | Source code management |
| CI/CD | GitHub Actions | Automated testing and deployment |
| Containerization | Docker | Application packaging |
| Container Registry | AWS ECR | Docker image storage |
| Orchestration | Amazon EKS, Kubernetes | Application deployment and management |
| Cloud Platform | AWS | Cloud infrastructure |
| Monitoring | Prometheus | Metrics collection |
| Visualization | Grafana | Monitoring dashboards |

---

## ⚙️ Project Workflow

### 1. Project Initialization & Structure

Created a standardized and modular project structure using Cookiecutter Data Science.

**Implementation:**
- Created a GitHub repository.
- Configured a Python 3.10 Conda environment.
- Used Cookiecutter to generate the project structure.
- Organized source code into modular components.
- Configured Git for version control.

**Environment setup:**

```bash
conda create -n atlas python=3.10
conda activate atlas

pip install cookiecutter

cookiecutter -c v1 https://github.com/drivendata/cookiecutter-data-science
```

### 2. Experiment Tracking with MLflow & DagsHub

Integrated MLflow with DagsHub to track machine learning experiments.

**Implemented features:**
- Experiment tracking.
- Parameter logging.
- Model performance metric logging.
- Centralized experiment management.
- Remote MLflow tracking through DagsHub.

**Installation:**

```bash
pip install dagshub mlflow
```

**Implementation:**

```python
import dagshub
import mlflow

dagshub.init(
    repo_owner="YOUR_DAGSHUB_USERNAME",
    repo_name="YOUR_REPOSITORY",
    mlflow=True
)

with mlflow.start_run():
    mlflow.log_param("parameter_name", "value")
    mlflow.log_metric("metric_name", 1)
```

### 3. Data & Pipeline Versioning with DVC

Integrated DVC to maintain data versioning and reproducibility of the machine learning pipeline.

**Implemented features:**
- Initialized DVC in the project.
- Configured local storage for initial testing.
- Integrated Amazon S3 as remote storage.
- Defined pipeline stages using `dvc.yaml`.
- Configured pipeline parameters through `params.yaml`.
- Tracked pipeline dependencies and outputs.

**Initialize DVC:**

```bash
dvc init
```

**Configure local remote:**

```bash
mkdir local_s3

dvc remote add -d mylocal local_s3
```

**Configure AWS S3 remote:**

```bash
pip install "dvc[s3]"
```

Configure AWS credentials securely, then:

```bash
dvc remote add -d myremote s3://YOUR_BUCKET_NAME
```

**Execute the pipeline:**

```bash
dvc repro
dvc status
```

### 4. Modular Machine Learning Pipeline

Designed a modular pipeline by separating individual ML tasks into independent Python modules.

**Pipeline stages:**

| Module | Responsibility |
|---|---|
| `data_ingestion.py` | Loads and prepares raw data |
| `data_preprocessing.py` | Cleans and preprocesses data |
| `feature_engineering.py` | Transforms data into model-ready features |
| `model_building.py` | Trains machine learning models |
| `model_evaluation.py` | Evaluates model performance |
| `register_model.py` | Handles model registration |
| `logger/` | Centralized logging functionality |

**Configuration files:**

- `dvc.yaml` – Defines pipeline stages and dependencies.
- `params.yaml` – Stores configurable ML parameters.

The pipeline is executed using:

```bash
dvc repro
```

This helps maintain reproducibility and simplifies pipeline execution.

### 5. CI/CD Automation with GitHub Actions

Implemented a CI/CD workflow using GitHub Actions to automate the application build and deployment process.

**Workflow responsibilities:**

- Checkout source code.
- Configure Python environment.
- Install project dependencies.
- Execute DVC pipeline and automated tests.
- Build Docker image.
- Authenticate with AWS.
- Push Docker image to Amazon ECR.
- Deploy the updated application to Amazon EKS.

**Workflow configuration:**

```text
.github/
    workflows/
        ci.yaml
```

GitHub repository secrets are used to securely manage AWS credentials and other sensitive configuration values.

### 6. Containerization with Docker

Containerized the Flask-based ML application to ensure consistent execution across environments.

**Key implementation:**

- Created a Dockerfile.
- Configured application dependencies.
- Built the Docker image.
- Exposed the application port.
- Prepared the image for deployment to AWS ECR.

**Typical Docker commands:**

```bash
docker build -t flask-app .
docker images
```

### 7. AWS ECR – Container Image Registry

Integrated Amazon Elastic Container Registry (ECR) to store and manage Docker images.

**Implementation:**

- Created an ECR repository named `flask-app`.
- Configured AWS authentication.
- Built and tagged the Docker image.
- Pushed the image to ECR.
- Used the ECR image URI in the Kubernetes deployment configuration.

ECR acts as the container image registry for the Amazon EKS deployment.

### 8. Amazon EKS – Kubernetes Deployment

Deployed the containerized Flask application on Amazon Elastic Kubernetes Service (EKS).

**Infrastructure configuration:**

| Component | Configuration |
|---|---|
| Cluster Name | `flask-app-cluster` |
| AWS Region | `us-east-1` |
| Node Group | `flask-app-nodes` |
| Instance Type | `t3.small` |
| Desired Nodes | 1 |
| Minimum Nodes | 1 |
| Maximum Nodes | 1 |
| Cluster Type | Managed Node Group |

**Important implementation detail:**

The EKS cluster provisioning and Kubernetes administration were performed through **AWS CloudShell**.

**Cluster creation:**

```bash
eksctl create cluster \
  --name flask-app-cluster \
  --region us-east-1 \
  --nodegroup-name flask-app-nodes \
  --node-type t3.small \
  --nodes 1 \
  --nodes-min 1 \
  --nodes-max 1 \
  --managed
```

**Configure kubectl:**

```bash
aws eks --region us-east-1 update-kubeconfig \
  --name flask-app-cluster
```

**Verify cluster connectivity:**

```bash
aws eks list-clusters --region us-east-1

kubectl get nodes
kubectl get namespaces
kubectl get pods
kubectl get services
```

**Kubernetes deployment:**

The deployment configuration defines the container image, replicas, container port, and application labels.

The Kubernetes Service exposes the application through an AWS LoadBalancer.

```bash
kubectl get pods
kubectl get svc
kubectl describe pod POD_NAME
```

**Application access:**

Once the LoadBalancer is provisioned, the application can be accessed through its external DNS endpoint.

```bash
kubectl get svc flask-app-service
```

```bash
curl http://YOUR_LOADBALANCER_DNS:5000
```

---

## 📊 Monitoring & Observability

Monitoring infrastructure was configured using Prometheus and Grafana on separate Ubuntu EC2 instances.

### 9. Prometheus Setup

Deployed Prometheus on an Ubuntu EC2 instance to collect and monitor application metrics.

**EC2 configuration:**

- Instance: `t3.medium`
- Operating System: Ubuntu
- Storage: 20 GB
- Port: 9090 (Prometheus UI)
- Port: 22 (SSH)

**Installation:**

```bash
sudo apt update && sudo apt upgrade -y

wget https://github.com/prometheus/prometheus/releases/download/v2.46.0/prometheus-2.46.0.linux-amd64.tar.gz

tar -xvzf prometheus-2.46.0.linux-amd64.tar.gz

mv prometheus-2.46.0.linux-amd64 prometheus
```

**Prometheus configuration:**

File: `/etc/prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "flask-app"
    static_configs:
      - targets: ["YOUR_LOADBALANCER_DNS:5000"]
```

**Start Prometheus:**

```bash
/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml
```

Access the Prometheus web interface:

```text
http://YOUR_PROMETHEUS_PUBLIC_IP:9090
```

### 10. Grafana Setup

Deployed Grafana on a separate Ubuntu EC2 instance to visualize monitoring data.

**EC2 configuration:**

- Instance: `t3.medium`
- Operating System: Ubuntu
- Storage: 20 GB
- Port: 3000 (Grafana UI)
- Port: 22 (SSH)

**Installation:**

```bash
sudo apt update && sudo apt upgrade -y

wget https://dl.grafana.com/oss/release/grafana_10.1.5_amd64.deb

sudo apt install ./grafana_10.1.5_amd64.deb -y
```

**Start Grafana:**

```bash
sudo systemctl start grafana-server

sudo systemctl enable grafana-server

sudo systemctl status grafana-server
```

**Access Grafana:**

```text
http://YOUR_GRAFANA_PUBLIC_IP:3000
```

---

## 📁 Project Structure

The project follows a modular structure to maintain separation of concerns and improve maintainability.

```text
Capstone-Project/
│
├── .github/
│   └── workflows/
│       └── ci.yaml
│
├── data/
│
├── local_s3/
│
├── models/
│
├── notebooks/
│   └── data.csv
│
├── src/
│   ├── logger/
│   │
│   ├── data_ingestion.py
│   ├── data_preprocessing.py
│   ├── feature_engineering.py
│   ├── model_building.py
│   ├── model_evaluation.py
│   └── register_model.py
│
├── tests/
│   └── test_model.py
│
├── Dockerfile
├── dvc.yaml
├── params.yaml
├── deployment.yaml
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🔐 Security & Configuration

Sensitive credentials are not stored in the source code.

The project uses secure configuration practices:

- AWS IAM credentials for authorized AWS access.
- GitHub Actions Secrets for CI/CD authentication.
- DagsHub tokens for experiment tracking authentication.
- AWS IAM access entries and EKS access policies for cluster access.
- Kubernetes Secrets for application configuration.

Never commit AWS access keys, secret keys, API tokens, or other credentials to GitHub.

---

## 💡 Key Skills Demonstrated

This project demonstrates practical experience in:

- End-to-end MLOps pipeline development.
- Machine learning model development and evaluation.
- Experiment tracking with MLflow.
- Data and model versioning with DVC.
- Remote artifact storage using Amazon S3.
- CI/CD pipeline automation.
- Docker image creation and management.
- AWS cloud infrastructure provisioning.
- Kubernetes orchestration using Amazon EKS.
- Container registry management using Amazon ECR.
- Cloud-based application deployment.
- Monitoring and observability using Prometheus and Grafana.
- Troubleshooting AWS IAM, EKS authentication, and Kubernetes deployment issues.

---

## 👩‍💻 Author

**Siddhi Sirkirwar**

B.Tech – Computer Engineering

Interested in Machine Learning, MLOps, Cloud Computing, DevOps, and AI-driven applications.

- GitHub: [SIDDHI-SKW](https://github.com/SIDDHI-SKW)
- LinkedIn: [Add Your LinkedIn Profile](https://www.linkedin.com/in/siddhi-sirkirwar-322660264/)
- Project Repository: [Capstone-Project](https://github.com/SIDDHI-SKW/Capstone-Project)

---
