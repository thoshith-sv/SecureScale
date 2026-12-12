# 🛡️ SecureScale
### AI-Optimized & Security-Hardened Microservices Platform on Kubernetes

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-IBM%20Turbonomic-052FAD?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Security-Falco-00A98F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Scanning-Trivy-1904DA?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Monitoring-Prometheus%20%7C%20Grafana-E6522C?style=for-the-badge" />
</p>

<p align="center">
  <b>Optimize infrastructure resources. Strengthen container security. Monitor everything.</b>
</p>

---

## 📌 Overview

**SecureScale** is an AI-optimized and security-hardened microservices platform built using Kubernetes. It combines intelligent resource optimization with multiple layers of container and infrastructure security.

The platform uses **IBM Turbonomic** to analyze resource utilization and optimize CPU and memory allocation while maintaining application performance and Service Level Objectives (SLOs).

It also integrates **Trivy** for vulnerability scanning, **Falco** for runtime threat detection, and **Prometheus & Grafana** for real-time monitoring and visualization.

SecureScale aims to solve two major challenges in modern cloud infrastructure:

- Infrastructure resource wastage caused by over-provisioning.
- Security vulnerabilities and suspicious activities in containerized applications.

## 🎯 Problem Statement

Modern microservices environments face two important challenges:

1. **Resource Inefficiency:** Traditional Kubernetes autoscaling often relies on individual resource thresholds, which can lead to unnecessary CPU and memory allocation.

2. **Security Risks:** Container vulnerabilities, unauthorized access, privilege escalation, and suspicious network activities can expose applications to security threats.

SecureScale addresses these challenges through intelligent resource management and a defense-in-depth security architecture.

## ✨ Key Features

### 🤖 AI-Driven Resource Optimization
- IBM Turbonomic-based economic market model.
- Intelligent CPU and memory right-sizing.
- Resource allocation based on workload demand.
- SLO-aware optimization targeting p95 latency below 150ms.
- Reduced infrastructure over-provisioning.

### 🔐 Multi-Layer Security
- Role-Based Access Control (RBAC).
- Default-deny Kubernetes NetworkPolicies.
- Kubernetes Pod Security Standards (Restricted).
- Non-root container execution.
- Trivy image vulnerability scanning.
- Falco runtime threat detection using eBPF.

### 📊 Real-Time Monitoring
- Prometheus-based metrics collection.
- Grafana dashboards.
- CPU and memory utilization monitoring.
- Application latency and request-rate monitoring.
- Runtime security event visualization.

### 🧪 Performance Benchmarking
- Baseline HPA versus AI-optimized comparison.
- k6-based load testing.
- Automated Python benchmark runner.
- Resource utilization and latency analysis.
- Runtime threat simulation.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn, HTTPX |
| Containerization | Docker, Docker Compose |
| Orchestration | Kubernetes |
| AI Optimization | IBM Turbonomic |
| Vulnerability Scanning | Trivy |
| Runtime Security | Falco, eBPF |
| Monitoring | Prometheus, Grafana |
| Load Testing | k6 |
| Automation | Python |
| Configuration | YAML, Kubernetes Manifests |

## 🏗️ System Architecture

SecureScale follows a microservices architecture with centralized monitoring, intelligent optimization, and layered security controls.

### Architecture Overview

```text
                  User / Load Generator
                           |
                           v
                    API Gateway
                    Port: 8000
                           |
                -----------------------
                |                     |
                v                     v
          Order Service         Analytics Service
           Port: 8001              Port: 8002
                |                     |
                -----------------------
                           |
                           v
                  Kubernetes Cluster
                           |
             ---------------------------
             |            |            |
             v            v            v
           Trivy        Falco         RBAC
          Scanning     Runtime      Network
                       Security     Policies
                           |
                           v
                      Prometheus
                      Port: 9090
                           |
               -----------------------
               |                     |
               v                     v
          Turbonomic AI            Grafana
          Port: 8003               Port: 5050
               |                     |
               v                     v
         Resource Optimization   Monitoring
```

### Main Components

| Component | Responsibility |
|---|---|
| API Gateway | Handles incoming requests, authentication, rate limiting, and routing. |
| Order Service | Processes transactions and simulates CPU workloads. |
| Analytics Service | Performs statistical aggregation and memory-intensive workloads. |
| Turbonomic Engine | Optimizes CPU and memory resource allocation. |
| Trivy | Scans container images for known vulnerabilities. |
| Falco | Detects suspicious runtime activities. |
| Prometheus | Collects application and infrastructure metrics. |
| Grafana | Visualizes performance and security metrics. |

## 🔄 Project Workflow

1. The user sends requests through the API Gateway.
2. The gateway forwards requests to the appropriate microservice.
3. Kubernetes manages service deployment and execution.
4. Trivy scans container images before deployment.
5. RBAC and NetworkPolicies enforce access restrictions.
6. Falco monitors runtime activities and detects suspicious behavior.
7. Prometheus collects performance and security metrics.
8. IBM Turbonomic evaluates resource utilization and optimization opportunities.
9. Grafana displays system health, performance, and security information.
10. Benchmark scripts compare baseline and optimized configurations.

## 📈 Benchmark Results

The project includes an automated benchmark comparing traditional Kubernetes HPA-based resource allocation with IBM Turbonomic-based optimization.

| Metric | Baseline HPA | AI Optimized |
|---|---:|---:|
| CPU Requests | 2400m | 950m |
| Memory Requests | 3072 MiB | 1150 MiB |
| CPU Utilization | 28.5% | 74.2% |
| Memory Utilization | 34.0% | 79.5% |
| p95 Latency | 28.6 ms | 37.3 ms |
| Critical / High CVEs | 0 | 0 |
| Runtime Threats Intercepted | 5/5 | 5/5 |

### Key Improvements

- **60.4% reduction** in allocated CPU requests.
- **62.6% reduction** in allocated memory requests.
- **50.5% reduction** in over-provisioning waste.
- Maintained p95 latency below the 150ms target.
- All 5 simulated runtime threat scenarios intercepted in the reported benchmark.

*Note: These are the benchmark results documented for this project. Actual results depend on the test environment and workload.*

## 🔒 Security Implementation

SecureScale follows a defense-in-depth security approach.

| Security Layer | Implementation |
|---|---|
| Identity | Kubernetes RBAC with least privilege |
| Network | Default-deny NetworkPolicies |
| Workload | Restricted Pod Security Standards |
| Container | Non-root execution and read-only root filesystem |
| Vulnerability | Trivy CVE scanning |
| Runtime | Falco eBPF threat detection |

### Runtime Threat Detection

Falco monitors suspicious activities, including:

- Unauthorized shell execution.
- Access to sensitive system files.
- Suspicious outbound network connections.
- Privilege escalation attempts.
- Attempts to modify protected system binaries.

## 📊 Monitoring & Observability

SecureScale uses Prometheus and Grafana to provide centralized observability.

### Available Dashboards

1. **AI Optimization & SLO Dashboard**
   - CPU and memory utilization.
   - Resource optimization metrics.
   - p50, p95, and p99 latency.
   - Turbonomic optimization actions.

2. **Security Dashboard**
   - Falco security events.
   - Trivy vulnerability scan results.
   - RBAC compliance.
   - NetworkPolicy status.

3. **Microservices Health Dashboard**
   - HTTP request rates.
   - Error rates.
   - Service health.
   - Inter-service latency.

## 🚀 Installation & Setup

### Prerequisites

Make sure the following tools are installed:

- Python 3.10+
- Docker
- Docker Compose
- Kubernetes
- kubectl

### 1. Clone the Repository

```bash
git clone https://github.com/Vachanbs/securescale.git
cd secureScale
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run in Native Mode

```bash
python securescale.py start --native
```

Open the application:

```text
http://localhost:8000
```

### 4. Run Using Docker Compose

```bash
docker compose up -d --build
```

### 5. Access the Services

| Service | URL |
|---|---|
| SecureScale Dashboard | http://localhost:8000 |
| Grafana | http://localhost:5050 |
| Prometheus | http://localhost:9090 |
| Turbonomic Controller | http://localhost:8003/actions |
| Falco Events | http://localhost:8765/events |

### 6. Stop the Application

```bash
docker compose down
```

## 💻 CLI Commands

SecureScale provides a centralized CLI orchestrator.

```bash
# Start all services
python securescale.py start --native

# Check service status
python securescale.py status

# Run performance benchmarks
python securescale.py benchmark

# Scan container vulnerabilities
python securescale.py scan

# Audit security configurations
python securescale.py audit-security

# Run runtime threat simulations
python securescale.py threat-test

# Open the dashboard
python securescale.py ui

# Stop all services
python securescale.py stop
```

## 📁 Repository Structure

```text
secureScale/
│
├── services/
│   ├── api-gateway/
│   ├── order-service/
│   └── analytics-service/
│
├── ai-engine/
│   ├── market_model.py
│   ├── slo_manager.py
│   ├── k8s_client.py
│   └── turbonomic_controller.py
│
├── security/
│   ├── trivy/
│   ├── falco/
│   ├── rbac/
│   └── network/
│
├── k8s/
│   ├── namespaces.yaml
│   ├── rbac/
│   ├── network-policies/
│   ├── deployments/
│   ├── services/
│   ├── hpa/
│   ├── turbonomic/
│   └── falco/
│
├── monitoring/
│   ├── prometheus/
│   └── grafana/
│
├── benchmarks/
│   ├── k6/
│   ├── benchmark_runner.py
│   └── results/
│
├── ui/
│   ├── index.html
│   ├── styles.css
│   └── app.js
│
├── docs/
│
├── .github/
│   └── workflows/
│
├── docker-compose.yml
├── requirements.txt
├── securescale.py
└── README.md
```

## 🔮 Future Enhancements

- Multi-cluster Kubernetes deployment.
- GitOps-based security policy enforcement.
- OPA / Kyverno admission control integration.
- SIEM and SOAR integration.
- Continuous container vulnerability scanning.
- Cloud cost optimization with AWS, Azure, and GCP pricing APIs.

## 🎯 Project Objectives

- Build a scalable microservices platform using Kubernetes.
- Optimize infrastructure resource utilization using AI-driven recommendations.
- Implement multiple layers of container and network security.
- Detect runtime threats through Falco.
- Monitor system performance using Prometheus and Grafana.
- Validate optimization and security through automated benchmarking.

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Vachan B S**

- GitHub: [@Vachanbs](https://github.com/Vachanbs)
- Repository: [SecureScale](https://github.com/Vachanbs/securescale)

---

<p align="center">
  <b>Secure Infrastructure. Intelligent Scaling. Reliable Performance.</b>
  <br/>
  ⭐ If you find this project interesting, consider giving it a star!
</p>
