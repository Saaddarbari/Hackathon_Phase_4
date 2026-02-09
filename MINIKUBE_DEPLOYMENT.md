# Todo Chatbot Phase III - Minikube Deployment Guide

## Prerequisites

1. **Minikube** is running:
   ```bash
   minikube status
   ```

2. **Docker images** are built and available:
   ```bash
   docker images | grep phase4
   ```

3. **Helm** is installed:
   ```bash
   helm version
   ```

## Step 1: Load Docker Images into Minikube

Since we're using local Docker images, we need to make them available to Minikube:

```bash
# Load backend image
minikube image load phase4-backend:latest

# Load frontend image
minikube image load phase4-frontend:latest

# Verify images are loaded
minikube image ls | grep phase4
```

## Step 2: Deploy with Helm

Navigate to the project root directory and deploy:

```bash
# Install the Helm chart
helm install todo-chatbot ./todo-chatbot

# Or upgrade if already installed
helm upgrade --install todo-chatbot ./todo-chatbot
```

## Step 3: Check Deployment Status

```bash
# Check all resources
kubectl get all -l app.kubernetes.io/instance=todo-chatbot

# Check pods status
kubectl get pods

# Check services
kubectl get services

# View backend logs
kubectl logs -f deployment/todo-chatbot-backend

# View frontend logs
kubectl logs -f deployment/todo-chatbot-frontend
```

## Step 4: Access the Application

### Option 1: Using Minikube Service (Recommended)

```bash
# Access frontend
minikube service todo-chatbot-frontend

# Access backend
minikube service todo-chatbot-backend
```

### Option 2: Using NodePort

```bash
# Get Minikube IP
minikube ip

# Access URLs:
# Frontend: http://<minikube-ip>:30300
# Backend:  http://<minikube-ip>:30689
```

### Option 3: Port Forwarding

```bash
# Forward frontend port
kubectl port-forward service/todo-chatbot-frontend 3000:3000

# Forward backend port (in another terminal)
kubectl port-forward service/todo-chatbot-backend 7689:7689

# Access:
# Frontend: http://localhost:3000
# Backend:  http://localhost:7689
```

## Step 5: Test the Application

```bash
# Test backend health
curl http://$(minikube ip):30689/health

# Test backend API
curl http://$(minikube ip):30689/

# Open frontend in browser
minikube service todo-chatbot-frontend
```

## Troubleshooting

### Pods not starting

```bash
# Describe pod to see events
kubectl describe pod <pod-name>

# Check logs
kubectl logs <pod-name>

# Common issues:
# - ImagePullBackOff: Images not loaded into Minikube
# - CrashLoopBackOff: Application error, check logs
```

### Images not found

```bash
# Reload images into Minikube
minikube image load phase4-backend:latest
minikube image load phase4-frontend:latest

# Restart deployment
kubectl rollout restart deployment/todo-chatbot-backend
kubectl rollout restart deployment/todo-chatbot-frontend
```

### Backend connection issues

```bash
# Check backend service
kubectl get svc todo-chatbot-backend

# Check backend logs
kubectl logs -f deployment/todo-chatbot-backend

# Verify environment variables
kubectl exec deployment/todo-chatbot-backend -- env | grep -E "DATABASE_URL|PORT|COHERE"
```

### Frontend can't connect to backend

The frontend is configured to connect to `http://todo-chatbot-backend:7689` internally within the cluster. This should work automatically via Kubernetes DNS.

If issues persist:
```bash
# Check if backend service is accessible from frontend pod
kubectl exec deployment/todo-chatbot-frontend -- curl http://todo-chatbot-backend:7689/health
```

## Updating the Deployment

### Update configuration

Edit `todo-chatbot/values.yaml` and upgrade:

```bash
helm upgrade todo-chatbot ./todo-chatbot
```

### Update images

After rebuilding Docker images:

```bash
# Rebuild images
docker build -t phase4-backend:latest ./backend
docker build -t phase4-frontend:latest ./frontend

# Load into Minikube
minikube image load phase4-backend:latest
minikube image load phase4-frontend:latest

# Restart deployments
kubectl rollout restart deployment/todo-chatbot-backend
kubectl rollout restart deployment/todo-chatbot-frontend
```

## Uninstalling

```bash
# Uninstall the Helm release
helm uninstall todo-chatbot

# Verify all resources are removed
kubectl get all -l app.kubernetes.io/instance=todo-chatbot
```

## Useful Commands

```bash
# View Helm release status
helm status todo-chatbot

# View Helm release values
helm get values todo-chatbot

# View all Helm releases
helm list

# Get pod names
kubectl get pods -l app.kubernetes.io/instance=todo-chatbot

# Execute command in pod
kubectl exec -it deployment/todo-chatbot-backend -- /bin/bash

# View all events
kubectl get events --sort-by='.lastTimestamp'
```

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│           Minikube Cluster                  │
│                                             │
│  ┌──────────────────────────────────────┐  │
│  │  Frontend Pod (NodePort: 30300)      │  │
│  │  - Next.js 14                        │  │
│  │  - Port: 3000                        │  │
│  └──────────────┬───────────────────────┘  │
│                 │                           │
│                 │ HTTP                      │
│                 ▼                           │
│  ┌──────────────────────────────────────┐  │
│  │  Backend Pod (NodePort: 30689)       │  │
│  │  - FastAPI + Cohere                  │  │
│  │  - Port: 7689                        │  │
│  │  - MCP Tools                         │  │
│  └──────────────┬───────────────────────┘  │
│                 │                           │
└─────────────────┼───────────────────────────┘
                  │
                  │ PostgreSQL
                  ▼
         ┌────────────────┐
         │  Neon Database │
         │  (External)    │
         └────────────────┘
```

## Next Steps

1. Access the frontend at the URL provided by `minikube service todo-chatbot-frontend`
2. Create an account and sign in
3. Start chatting with your AI todo assistant!
4. Test the natural language task management features

## Support

For issues or questions:
- Check pod logs: `kubectl logs -f deployment/todo-chatbot-<backend|frontend>`
- View events: `kubectl get events`
- Describe resources: `kubectl describe <resource-type> <resource-name>`
