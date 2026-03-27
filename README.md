# devops-pipeline-assignment

## Overview

This project demonstrates a basic DevOps pipeline using Jenkins, Docker, Terraform, and monitoring tools.

## CI/CD (Jenkins)

Pipeline stages:

* Checkout
* Lint
* Test
* Build
* Docker Build
* Deploy

## Docker

The application is containerized using Docker.

Run commands:

```
docker build -t devops-app .
docker run -p 3000:3000 devops-app
```

## Terraform

Used to create AWS EC2 instance and security group.

Commands:

```
cd terraform
terraform init
terraform apply
```

## Monitoring

Prometheus and Grafana are used for monitoring.

## Project Structure

* app/
* terraform/
* monitoring/
* Jenkinsfile
* Dockerfile
* docker-compose.yml
* package.json
* README.md
