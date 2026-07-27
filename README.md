# Calculator DevOps Project

A full-stack Calculator application built with **Java Spring Boot** and shipped through a complete **CI/CD pipeline** — from source control to cloud deployment. The project demonstrates a production-style DevOps workflow: automated builds, static code analysis, containerization, orchestration, and cloud hosting.

**Live Demo:** [calculator-app-02zk.onrender.com](https://calculator-app-02zk.onrender.com/)

[![Java](https://img.shields.io/badge/Java-17-orange)]()
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-brightgreen)]()
[![Docker](https://img.shields.io/badge/Docker-Containerized-blue)]()
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployed-326CE5)]()
[![Build](https://img.shields.io/badge/Build-Passing-success)]()

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [CI/CD Pipeline](#cicd-pipeline)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Docker](#docker)
- [Kubernetes](#kubernetes)
- [Deployment](#deployment)
- [Screenshots](#screenshots)
- [Learning Outcomes](#learning-outcomes)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Overview

This project pairs a lightweight Spring Boot calculator service with an end-to-end DevOps pipeline, covering everything from version control to a publicly accessible deployment. It was built to demonstrate practical, hands-on proficiency with the tools that make up a modern software delivery lifecycle.

## Features

- Addition, subtraction, multiplication, and division via REST endpoints
- Clean, responsive, modern UI
- Client-side and server-side input validation
- Stateless REST API backend

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Java 17, Spring Boot 3, Maven |
| **Frontend** | HTML, CSS, JavaScript |
| **CI/CD** | Jenkins |
| **Code Quality** | SonarQube |
| **Containerization** | Docker, Docker Hub |
| **Orchestration** | Kubernetes (Docker Desktop) |
| **Cloud Hosting** | Render |
| **Version Control** | Git, GitHub |

## Architecture

```
User
  │
  ▼
Frontend (HTML / CSS / JavaScript)
  │
  ▼
Spring Boot REST API
  │
  ▼
Calculator Service
```

## CI/CD Pipeline

Every commit triggers a Jenkins pipeline that runs the following stages:

1. **Clone** — Pull the latest source from GitHub
2. **Build** — Compile and package the application with Maven
3. **Test** — Execute the unit test suite
4. **Analyze** — Run static code analysis with SonarQube
5. **Containerize** — Build the Docker image
6. **Publish** — Push the image to Docker Hub
7. **Deploy** — Roll out the new version to Kubernetes

## Project Structure

```
calculator/
├── src/
│   ├── main/
│   └── test/
├── Dockerfile
├── deployment.yaml
├── service.yaml
├── pom.xml
└── README.md
```

## Getting Started

### Prerequisites

- Java 17+
- Maven
- Docker (optional, for containerized runs)
- kubectl + a local Kubernetes cluster (optional, for orchestration)

### Clone the Repository

```bash
git clone https://github.com/zoya-riyan-hussain/calculator-devops-project.git
cd calculator
```

### Build

```bash
mvn clean package
```

### Run Locally

```bash
java -jar target/calculator-0.0.1-SNAPSHOT.jar
```

The application will be available at `http://localhost:8080`.

## Docker

**Build the image**

```bash
docker build -t calculator-app .
```

**Run the container**

```bash
docker run -p 8081:8080 calculator-app
```

Access the app at `http://localhost:8081`.

**Docker Hub image**

```
zoyariyan03/calculator-app
```

```bash
docker pull zoyariyan03/calculator-app:latest
```

## Kubernetes

Deploy the application and expose it as a service:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Verify the rollout:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

## Deployment

| | |
|---|---|
| **Platform** | Render |
| **Live URL** | https://calculator-app-02zk.onrender.com/ |

## Screenshots

**Application UI**
![Calculator UI](./screenshots/calculator-ui.png)

**Jenkins Pipeline — Build Status**
![Jenkins Pipeline Status](./screenshots/jenkins-pipeline-status.png)

**Jenkins Pipeline — Build Log**
![Jenkins Build Log](./screenshots/jenkins-build-log.png)

**SonarQube Quality Dashboard**
![SonarQube Dashboard](./screenshots/sonarqube-dashboard.png)

**Docker Image Build**
![Docker Desktop Build](./screenshots/docker-desktop-build.png)

**Docker & Kubernetes CLI Output**
![Docker and Kubernetes CLI](./screenshots/docker-kubernetes-cli.png)

## Learning Outcomes

- Building REST APIs with Spring Boot
- Dependency and build management with Maven
- Version control workflows with Git and GitHub
- CI/CD pipeline design and automation with Jenkins
- Static code analysis with SonarQube
- Containerization with Docker and image distribution via Docker Hub
- Application orchestration with Kubernetes
- Cloud deployment with Render

## Roadmap

- [ ] Scientific calculator mode
- [ ] Calculation history
- [ ] User authentication
- [ ] Dark mode
- [ ] Persistent calculation logs
- [ ] Advanced mathematical functions

## Author

**Zoya Riyan Hussain**

- GitHub: [github.com/zoya-riyan-hussain](https://github.com/zoya-riyan-hussain)
- LinkedIn: [linkedin.com/in/zoya-riyan-hussain](https://www.linkedin.com/in/zoya-riyan-hussain/)
