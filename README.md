# Cloud-Native Monitoring & Observability Platform

## Overview

This project implements a production-style monitoring stack using Prometheus and Grafana to collect, store, and visualize system metrics in real time.

The platform uses containerized services deployed via Docker Compose to simulate a modern DevOps monitoring environment used in production systems.

Metrics are collected from the host machine using Node Exporter, scraped by Prometheus, and visualized through Grafana dashboards.

---

# Cloud-Native Monitoring & Observability Platform

![Docker](https://img.shields.io/badge/Docker-Containerized-blue)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-orange)
![Grafana](https://img.shields.io/badge/Dashboard-Grafana-yellow)
![DevOps](https://img.shields.io/badge/DevOps-Monitoring-green)

## Architecture

Application / Host Metrics
│
▼
Node Exporter (Metrics Collector)
│
▼
Prometheus (Metrics Storage & Query Engine)
│
▼
Grafana (Visualization & Dashboards)

---

## Tech Stack

* Docker – containerized infrastructure
* Prometheus – metrics collection and monitoring
* Grafana – visualization dashboards
* Node Exporter – host system metrics exporter
* Docker Compose – service orchestration

---

## Features

* Real-time system monitoring
* CPU, memory, disk, and network metrics collection
* Prometheus time-series metrics database
* Grafana dashboards for visualization
* Containerized deployment using Docker
* Lightweight DevOps monitoring setup

---

## Project Structure

devops-monitoring-platform
│
├── docker-compose.yml
├── prometheus.yml
├── README.md

---

## Getting Started

### 1. Clone the Repository

git clone https://github.com/YOUR_USERNAME/devops-monitoring-platform.git

cd devops-monitoring-platform

### 2. Start the Monitoring Stack

docker compose up -d

### 3. Verify Running Containers

docker ps

### 4. Access Services

Prometheus
http://localhost:9090

Grafana
http://localhost:3000

Default Grafana login

username: admin
password: admin

---

## Grafana Dashboard Setup

1. Open Grafana
2. Navigate to **Dashboards → Import**
3. Import Dashboard ID: **1860**
4. Select Prometheus as the data source

This dashboard displays system metrics including CPU usage, memory usage, disk IO, and network activity.

---

## Screenshots

Prometheus Targets Page
Grafana Monitoring Dashboard
Docker Containers Running

(Add screenshots here for better project presentation)

---

## DevOps Concepts Demonstrated

* Infrastructure monitoring
* Metrics collection
* Observability
* Containerized environments
* Monitoring dashboards
* DevOps system visibility

---

## Future Improvements

* Add Alertmanager for automated alerts
* Deploy monitoring stack on Kubernetes
* Integrate CI/CD pipeline
* Deploy to cloud infrastructure

---

## Author

Harina Maveer Kumar
Aspiring DevOps & Cloud Engineer
