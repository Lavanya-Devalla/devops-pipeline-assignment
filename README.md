# devops-pipeline-assignment

## Overview
This project demonstrates a minimal DevOps pipeline using Jenkins, Docker, Terraform, and monitoring tools.

## CI/CD
- Implemented using Jenkins
- Stages: Checkout, Build, Test, Docker Build, Deploy

## Docker
- Containerized Node.js application

## Terraform
- Provisioned AWS EC2 instance

## Monitoring
- Prometheus and Grafana setup

## Run Application
docker build -t devops-app .
docker run -p 3000:3000 devops-app