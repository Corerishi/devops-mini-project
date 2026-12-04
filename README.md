# End-to-End DevOps Mini Project

## Overview

This project demonstrates an end-to-end DevOps pipeline integrating CI/CD, Docker, Kubernetes and application monitoring. A simple Flask web application is developed, tested, containerized, deployed and monitored using various DevOps tools.

## Technologies Used

- Python Flask – Web application development
- GitHub Actions – CI/CD automation
- Pytest – Automated testing
- Docker – Application containerization
- Docker Hub – Container image registry
- Kubernetes – Container orchestration
- Prometheus – Metrics collection
- Grafana – Monitoring and visualization
- Killercoda – Kubernetes environment

## Project Workflow

1. Develop a Flask web application.
2. Push the source code to GitHub.
3. Execute automated tests using GitHub Actions.
4. Build and push the Docker image to Docker Hub.
5. Automatically deploy and verify the application in a Kubernetes test cluster.
6. Deploy the application in Killercoda for live demonstration.
7. Collect application metrics using Prometheus.
8. Visualize application performance using Grafana.
9. Demonstrate Kubernetes self-healing and application version updates.

## Project Structure

- `app.py` – Flask application
- `test_app.py` – Automated test cases
- `requirements.txt` – Python dependencies
- `Dockerfile` – Docker image configuration
- `.github/workflows/cicd.yaml` – CI/CD pipeline
- `k8s/deployment.yaml` – Kubernetes Deployment
- `k8s/service.yaml` – Kubernetes Service
- `monitoring/prometheus.yaml` – Prometheus configuration
- `monitoring/grafana.yaml` – Grafana configuration

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Application home page |
| `/health` | Application health status |
| `/metrics` | Prometheus application metrics |

## Monitoring Dashboard

The Grafana dashboard visualizes the following application metrics:

- Total application requests
- Requests per second
- Application availability
- Application memory usage

## Key Features

- Automated testing and deployment using GitHub Actions
- Docker-based application containerization
- Kubernetes deployment and service management
- Kubernetes self-healing
- Real-time application monitoring
- Application version updates

## Conclusion

This project demonstrates the integration of CI/CD, containerization, Kubernetes and monitoring in a single DevOps workflow. It provides practical experience in automating software delivery, managing containerized applications and monitoring application performance.
