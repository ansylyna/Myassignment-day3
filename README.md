# Kubernetes Configuration, Resources & Probes Assignment

This repository contains the configuration files for managing Kubernetes workloads using resource limits, ConfigMaps, Secrets, and Health Probes.

## 📂 Project Structure
* `deployment.yaml`: The main deployment containing resource limits and health probes.
* `configmap.yaml`: Configuration data injected as environment variables and volumes.
* `secret.yaml`: Sensitive data (base64 encoded) for the application.

## 🚀 Tasks Completed

### Task 1: Resource Management
- Configured **CPU/Memory requests and limits** to ensure predictable pod scheduling.
- **Observation:** If requests are set higher than available node capacity, the pod will stay in `Pending` status with an `Insufficient resources` event.

### Task 2: ConfigMaps & Secrets
- **ConfigMap:** Injected as environment variables (`APP_COLOR`, `APP_MODE`) and mounted as a volume at `/etc/config`.
- **Secret:** Secured credentials injected as both env vars and mounted volumes.
- Verified using: `kubectl exec -it <pod-name> -- printenv`.

### Task 3: Health Probes
Implemented three types of probes to ensure application reliability:
1. **Startup Probe:** Handles slow-starting apps by delaying other probes.
2. **Readiness Probe:** Checks if the app is ready to serve traffic.
3. **Liveness Probe:** Restarts the container if it becomes unresponsive.

---

## 🛠 How to Run
1. Apply the configurations:
   ```bash
   kubectl apply -f configmap.yaml
   kubectl apply -f secret.yaml
   kubectl apply -f deployment.yaml
2. Verify the pods:
   ```bash
   kubectl get pods
3. Check the logs/description:
   ```bash
   kubectl describe pod <pod-name>
   
   
