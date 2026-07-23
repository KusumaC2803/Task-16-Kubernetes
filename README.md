# Kubernetes Self-Healing Application

## Task 16 - Kubernetes & Self-Healing

This project demonstrates how Kubernetes can maintain an application using replicas, health probes, resource limits and self-healing.

A simple Flask application is containerized using Docker and deployed on a local Kubernetes cluster using Minikube.

## Tools Used

- Python
- Flask
- Docker
- Kubernetes
- Minikube
- kubectl

## Project Structure

Task16-Kubernetes-Self-Healing/
│
├── app/
│   ├── app.py
│   └── requirements.txt
│
├── k8s/
│   ├── deployment.yml
│   └── service.yaml
│
├── screenshots/
├── .dockerignore
├── .gitignore
├── Dockerfile
└── README.md

## Application Endpoints

The Flask application contains three endpoints:

- `/` - Main application
- `/health` - Used for Kubernetes liveness probe
- `/ready` - Used for Kubernetes readiness probe

## Docker

The Docker image was built using:

docker build -t self-healing-app:v1 .

The image was tested locally before deploying it to Kubernetes.

## Kubernetes Deployment

The application is deployed with 3 replicas.

The deployment contains:

- 3 pod replicas
- Liveness probe
- Readiness probe
- CPU and memory requests
- CPU and memory limits
- RollingUpdate strategy

## Kubernetes Service

A NodePort service is used to expose the application.

The service routes requests to the available application pods.

## Self-Healing Test

To test Kubernetes self-healing, one running pod was manually deleted.

kubectl delete pod 

Kubernetes detected that the number of running replicas was below the desired count of 3 and automatically created a replacement pod.

After recovery, all 3 replicas were running again.

## Rolling Update

A second version of the application was created by changing the application version from v1 to v2.

The v2 Docker image was built and loaded into Minikube.

The deployment image was updated using:

kubectl set image deployment/self-healing-app self-healing-app=self-healing-app:v2

The rollout status was checked using:

kubectl rollout status deployment/self-healing-app

The application was updated while Kubernetes maintained the available replicas using the RollingUpdate strategy.

## Resource Configuration

Resource requests:

- CPU: 100m
- Memory: 64Mi

Resource limits:

- CPU: 250m
- Memory: 128Mi

These limits prevent the application containers from consuming unlimited resources.

## Verification

The deployment was verified using commands such as:

kubectl get deployments
kubectl get pods
kubectl get services
kubectl describe deployment self-healing-app
kubectl rollout history deployment/self-healing-app

The final deployment contained 3 healthy replicas.

## Result

The Flask application was successfully deployed on Kubernetes with health probes, resource limits, multiple replicas, rolling updates and automatic pod recovery.

This demonstrates the basic self-healing behaviour provided by Kubernetes.