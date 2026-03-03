# Production-Ready NGINX Deployment on AWS EKS

This project demonstrates a production-style Kubernetes deployment of an NGINX application on AWS EKS with proper namespace isolation, resource controls, health monitoring, and external exposure.

---

## 📌 Architecture Overview

* Dedicated Namespace: `prod-app`
* NGINX Deployment with 2 replicas
* CPU & Memory Requests/Limits defined
* Liveness Probe for self-healing
* LoadBalancer Service for external access

---

## 🧱 Kubernetes Components

### 1️⃣ Namespace

Isolates production workload inside `prod-app`.

### 2️⃣ Deployment

* 2 replicas for high availability
* Resource requests and limits defined
* Liveness probe configured to detect container failures
* Uses `nginx:latest` image
* Auto-restarts container if health check fails 3 times

### 3️⃣ Service (LoadBalancer)

* Type: LoadBalancer
* Exposes application externally via AWS ELB
* Port: 80

---

## 🚀 Deployment Steps

Apply in this order:

kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

---

## 🔎 Verification Commands

kubectl get ns
kubectl get pods -n prod-app
kubectl get svc -n prod-app
kubectl describe pod <pod-name> -n prod-app

---

## ⚙️ Resource Configuration

CPU Request: 200m
CPU Limit: 200m
Memory Request: 128Mi
Memory Limit: 256Mi

Ensures:

* Controlled resource consumption
* Stable cluster performance
* No noisy neighbor issues

---

## ❤️ Health Monitoring

Liveness Probe:

* HTTP GET `/`
* Runs every 10 seconds
* Failure threshold: 3
* Automatically restarts unhealthy containers

---

## 🌍 Production Benefits

* Namespace isolation for environment separation
* Self-healing container behavior
* Defined resource boundaries
* External load-balanced access
* Fault-tolerant architecture

---

## 🛠 Tested On

AWS Elastic Kubernetes Service (EKS)

---

## 👨‍💻 Author

Sujal Shaha
DevOps | Kubernetes Practice Project
