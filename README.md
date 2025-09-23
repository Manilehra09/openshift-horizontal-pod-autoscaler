# Horizontal-Pod-Autoscaling {HPA}

---

**Definition:** Scales the number of pods in a Deployment, StatefulSet, or ReplicaSet horizontally (adding/removing replicas).
**When used:** If CPU, memory, or custom metrics usage is too high or too low.

**How it works:**

1. Continuously checks pod resource usage (via Metrics Server/Prometheus).
2. If load exceeds a threshold → increases replicas.
3. If load drops → decreases replicas.

*Example:*
If each pod is using >80% CPU, HPA might scale from 3 pods → 6 pods.

---

## Practical Part 

## HPA in Openshift

1. Create a test deployment.yaml file
```bash
vim deployment.yaml
```

```yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: app1  # name of the deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app1
  template:
    metadata:
      labels:
        app: app1
    spec:
      containers:
      - name: myapp
        image: httpd
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "200m"
            memory: "256Mi"

```

2. Create the Deployment
   ```bash
   oc apply -f deployment.yaml
   ```

3. Expose the deployment at 80 Port
   ```bash
   oc expose deployment myapp --port=80
   ```

4. Configure HPA
   ```bash
   oc autoscale deployment myapp \
   --cpu-percent=50 \
   --min=1 \
   --max=5
   ```

5. Verify
   ```bash
   oc get hpa
   oc describe hpa myapp
   oc get pods
   ```
---

# Generate CPU load
First find the pod name.
```bash
podname=$(oc get pods -l app=app1 --no-headers|awk '{print $1}')
```

You can exec into the pod and run a CPU-intensive loop:
```bash
oc exec -it $podname -- /bin/sh
# Inside the pod:
while true; do md5sum /dev/urandom; done
```
