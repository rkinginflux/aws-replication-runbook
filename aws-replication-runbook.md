# InfluxDB2 Local Kubernetes Replication Runbook

This runbook walks through the full local workflow:

1. build the Docker image
2. import it into the local Kubernetes runtime
3. deploy the primary and secondary manifests
4. verify pod and control-plane status
5. promote the primary node
6. access the service

## Assumptions

- You are in the repo root: `/home/rick/influxdb2-aws`
- Your cluster runtime uses `containerd`
- Your Kubernetes context points to the target local cluster
- The manifests in `k8s/` are the current ones from this repo

---

## 1. Build the image

Build the local image tag:

```bash
make docker-image-influx
```

Verify the image locally:

```bash
docker run --rm influxdb2:dev influxd version
```

---

## 2. Import the image into the local Kubernetes runtime

Save the image:

```bash
docker save -o influxdb2.tar influxdb2:dev
```

Import it into the Kubernetes containerd namespace:

```bash
sudo ctr -n k8s.io images import influxdb2.tar
```

Optional verification:

```bash
sudo ctr -n k8s.io images ls | grep influxdb2
```

---

## 3. Deploy the primary and secondary manifests

Apply the primary manifest:

```bash
kubectl apply -f k8s/influxdb2-primary.yaml
```

Apply the secondary manifest:

```bash
kubectl apply -f k8s/influxdb2-secondary.yaml
```

Check that namespaces were created:

```bash
kubectl get ns | grep influxdb2
```

Check pods:

```bash
kubectl -n influxdb2-primary get pods
kubectl -n influxdb2-secondary get pods
```

Wait for the pods to become Ready:

```bash
kubectl -n influxdb2-primary wait --for=condition=Ready pod -l app=influxdb2-primary --timeout=300s
kubectl -n influxdb2-secondary wait --for=condition=Ready pod -l app=influxdb2-secondary --timeout=300s
```

Check services:

```bash
kubectl -n influxdb2-primary get svc
kubectl -n influxdb2-secondary get svc
```

---

## 4. Verify the replication control helper is available

Each manifest includes a helper sidecar and script at:

```text
/helper/replication-control.sh
```

Check control-plane readiness on the primary:

```bash
kubectl -n influxdb2-primary exec deploy/influxdb2-primary -c replication-control-helper -- /helper/replication-control.sh status
```

Check current server mode on the primary:

```bash
kubectl -n influxdb2-primary exec deploy/influxdb2-primary -c replication-control-helper -- /helper/replication-control.sh server-mode
```

Check control-plane readiness on the secondary:

```bash
kubectl -n influxdb2-secondary exec deploy/influxdb2-secondary -c replication-control-helper -- /helper/replication-control.sh status
```

Check current server mode on the secondary:

```bash
kubectl -n influxdb2-secondary exec deploy/influxdb2-secondary -c replication-control-helper -- /helper/replication-control.sh server-mode
```

Expected starting state:

- both nodes start in `SECONDARY`
- both nodes are replication-enabled
- neither should be treated as writable until promoted

---

## 5. Promote the primary node

Promote the primary deployment using the required two-step transition (`PRE_PRIMARY` then `PRIMARY`):

```bash
kubectl -n influxdb2-primary exec deploy/influxdb2-primary -c replication-control-helper -- /helper/replication-control.sh promote
```

Verify the primary mode after promotion:

```bash
kubectl -n influxdb2-primary exec deploy/influxdb2-primary -c replication-control-helper -- /helper/replication-control.sh server-mode
```

Optional: check the secondary remains secondary:

```bash
kubectl -n influxdb2-secondary exec deploy/influxdb2-secondary -c replication-control-helper -- /helper/replication-control.sh server-mode
```

You can also issue the steps manually if needed:

```bash
kubectl -n influxdb2-primary exec deploy/influxdb2-primary -c replication-control-helper -- /helper/replication-control.sh pre-primary
kubectl -n influxdb2-primary exec deploy/influxdb2-primary -c replication-control-helper -- /helper/replication-control.sh primary
```

---

## 6. Access the primary HTTP service

Forward the primary service to your workstation:

```bash
kubectl -n influxdb2-primary port-forward svc/influxdb2-primary 8086:8086
```

Then open:

```text
http://localhost:8086
```

If you want to inspect the secondary HTTP endpoint too:

```bash
kubectl -n influxdb2-secondary port-forward svc/influxdb2-secondary 18086:8086
```

Then open:

```text
http://localhost:18086
```

---

## 7. Useful operational commands

View logs from the primary app container:

```bash
kubectl -n influxdb2-primary logs deploy/influxdb2-primary -c influxdb2 --tail=200
```

View logs from the primary helper sidecar:

```bash
kubectl -n influxdb2-primary logs deploy/influxdb2-primary -c replication-control-helper --tail=200
```

View logs from the secondary app container:

```bash
kubectl -n influxdb2-secondary logs deploy/influxdb2-secondary -c influxdb2 --tail=200
```

View PVCs:

```bash
kubectl -n influxdb2-primary get pvc
kubectl -n influxdb2-secondary get pvc
```

Describe pods for troubleshooting:

```bash
kubectl -n influxdb2-primary describe pod -l app=influxdb2-primary
kubectl -n influxdb2-secondary describe pod -l app=influxdb2-secondary
```

Open a shell in the helper container:

```bash
kubectl -n influxdb2-primary exec -it deploy/influxdb2-primary -c replication-control-helper -- /bin/sh
kubectl -n influxdb2-secondary exec -it deploy/influxdb2-secondary -c replication-control-helper -- /bin/sh
```

Run helper commands manually inside the container:

```bash
/helper/replication-control.sh status
/helper/replication-control.sh server-mode
/helper/replication-control.sh promote
```

---

## 8. Cleanup

Delete the deployments and related resources:

```bash
kubectl delete -f k8s/influxdb2-primary.yaml
kubectl delete -f k8s/influxdb2-secondary.yaml
```

Remove the imported image from local disk if desired:

```bash
rm -f influxdb2.tar
```

---

## Important cautions

- Keep both deployments at **exactly one replica**.
- Do **not** share PVCs between primary and secondary.
- Promote the primary only when you are sure it is the node that should become writable.
- This setup is a **manual active/standby workflow**, not automatic HA.
