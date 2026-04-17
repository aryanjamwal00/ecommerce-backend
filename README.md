# Ecommerce Backend

This project is a Spring Boot backend for an ecommerce platform with MySQL.

## Important deployment note

If you run Docker or Kubernetes on your own laptop, the website will stop when your laptop is off.

To keep the platform accessible all the time, deploy it to an always-on server such as:

- A cloud VM like AWS EC2, Azure VM, or DigitalOcean Droplet
- A managed container platform like Render, Railway, or Fly.io
- A managed Kubernetes cluster like AWS EKS, Google GKE, Azure AKS, or DigitalOcean Kubernetes

## Local run with Docker

Use Docker Compose for local development:

```bash
docker compose up --build
```

Backend API:

- `http://localhost:8080/products`

## Deploy with Kubernetes

Kubernetes manifests are in [`k8s`](C:\Users\aryan\Downloads\demo\demo\k8s).

Before deploying:

1. Build and push the backend image:

```bash
docker build -t your-dockerhub-username/ecommerce-backend:latest .
docker push your-dockerhub-username/ecommerce-backend:latest
```

2. Update the image name in [`k8s/backend-deployment.yaml`](C:\Users\aryan\Downloads\demo\demo\k8s\backend-deployment.yaml).

3. Apply the manifests:

```bash
kubectl apply -f k8s/mysql-secret.yaml
kubectl apply -f k8s/mysql-configmap.yaml
kubectl apply -f k8s/mysql-pvc.yaml
kubectl apply -f k8s/mysql-deployment.yaml
kubectl apply -f k8s/mysql-service.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
```

## Recommended next step

If you want the simplest always-on deployment, use one of these paths:

- `Simple`: deploy the Spring Boot app and MySQL to Render or Railway
- `More control`: deploy Docker containers to a cloud VM
- `Best for Kubernetes practice`: deploy these manifests to a managed Kubernetes cluster
