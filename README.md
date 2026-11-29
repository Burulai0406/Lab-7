# Week 9 Lab 7 - Kubernetes Report

## 1. Screenshot 1: Preparation
- Cluster is running (minikube status).
- Deployment and Service are created.
- `/health` endpoint returns 200 OK.

**[Insert Screenshot 1 here]**

## 2. Screenshot 2: ConfigMap and Secret
- ConfigMap `todo-config` created with DB settings.
- Secret `todo-secret` created. Password decoded using base64.

**[Insert Screenshot 2 here]**

## 3. Screenshot 3: envFrom
- Environment variables from ConfigMap and Secret are visible inside the container.
- After `rollout restart`, `LOG_LEVEL` changed from `info` to `debug`.

**[Insert Screenshot 3 here]**

## 4. Screenshot 4: Probes
- Liveness and Readiness probes configured.
- Broken probe (`/wrong`) shows `Readiness probe failed` and Pod stays at `0/1`.

**[Insert Screenshot 4 here]**

## 5. Screenshot 5: Scaling
- Scaled to 3 replicas.
- Three Pods are `Running 1/1`.
- EndpointSlice shows three addresses.

**[Insert Screenshot 5 here]**

## 6. Screenshot 6: Rolling Update
- Updated to version 1.1.
- Failed update to 9.9 (`ErrImagePull`).
- Rollback successful.

**[Insert Screenshot 6 here]**
