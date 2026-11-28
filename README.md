# Kubernetes Deployment and Scaling

## Project Overview
This project deploys a Python Flask application using Docker
and Kubernetes.

## Technologies Used
- Python
- Flask
- Docker
- Kubernetes
- YAML

## Features
- Containerized Python application
- Kubernetes Deployment
- Service configuration
- Application scaling
- Rolling updates

## Deployment Commands

kubectl apply -f Kubernetes/deployment.yaml

kubectl apply -f Kubernetes/service.yaml

## Check Pods

kubectl get pods

## Scale Application

kubectl scale deployment my-python-deployment --replicas=5