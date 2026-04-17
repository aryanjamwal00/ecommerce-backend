# Kubernetes deployment

1. Build and push your image:
   - `docker build -t your-dockerhub-username/ecommerce-backend:latest .`
   - `docker push your-dockerhub-username/ecommerce-backend:latest`
2. Update `backend-deployment.yaml` with your real image name.
3. Apply the manifests:
   - `kubectl apply -f k8s/mysql-secret.yaml`
   - `kubectl apply -f k8s/mysql-configmap.yaml`
   - `kubectl apply -f k8s/mysql-pvc.yaml`
   - `kubectl apply -f k8s/mysql-deployment.yaml`
   - `kubectl apply -f k8s/mysql-service.yaml`
   - `kubectl apply -f k8s/backend-deployment.yaml`
   - `kubectl apply -f k8s/backend-service.yaml`

For a real always-on deployment, run these manifests on a cloud Kubernetes cluster such as AWS EKS, Google GKE, Azure AKS, or DigitalOcean Kubernetes.
