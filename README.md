# Week 9 Lab 7 - Kubernetes Report

## 1. Screenshot 1: Preparation
- Cluster is running (minikube status).
- Deployment and Service are created.
- `/health` endpoint returns 200 OK.

**<img width="957" height="429" alt="image" src="https://github.com/user-attachments/assets/04af01ba-6b17-4c98-9d4e-3b163b0411ba" />
<img width="661" height="344" alt="image" src="https://github.com/user-attachments/assets/c9f62ef6-0303-4827-a937-76cf6e7252a6" />

**

## 2. Screenshot 2: ConfigMap and Secret
- ConfigMap `todo-config` created with DB settings.
- Secret `todo-secret` created. Password decoded using base64.

**<img width="731" height="527" alt="image" src="https://github.com/user-attachments/assets/c428686c-08e4-4d5e-8618-6b7940c75498" />
<img width="959" height="106" alt="image" src="https://github.com/user-attachments/assets/751715db-dc48-4055-a219-4a85cfb24dec" />

**

## 3. Screenshot 3: envFrom
- Environment variables from ConfigMap and Secret are visible inside the container.
- After `rollout restart`, `LOG_LEVEL` changed from `info` to `debug`.

**<img width="959" height="281" alt="image" src="https://github.com/user-attachments/assets/7c15eef1-b834-4c7b-8139-6b5f449dd519" />
<img width="959" height="410" alt="image" src="https://github.com/user-attachments/assets/be96b3c5-24dd-41ef-a789-d57f1e86f509" />

**

## 4. Screenshot 4: Probes
- Liveness and Readiness probes configured.
- Broken probe (`/wrong`) shows `Readiness probe failed` and Pod stays at `0/1`.

**<img width="952" height="248" alt="image" src="https://github.com/user-attachments/assets/8c56df7b-e197-4760-95d5-8d32579af433" />
<img width="894" height="215" alt="image" src="https://github.com/user-attachments/assets/7f5f17c4-c8bb-4117-b555-28bf8510e9e5" />

**

## 5. Screenshot 5: Scaling
- Scaled to 3 replicas.
- Three Pods are `Running 1/1`.
- EndpointSlice shows three addresses.

**<img width="956" height="470" alt="image" src="https://github.com/user-attachments/assets/55546216-c191-4485-88d9-2a19367906d3" />
**

## 6. Screenshot 6: Rolling Update
- Updated to version 1.1.
- Failed update to 9.9 (`ErrImagePull`).
- Rollback successful.

**<img width="838" height="488" alt="image" src="https://github.com/user-attachments/assets/b7857188-8363-4d67-bf24-1b72ea4cbbe0" />
**
