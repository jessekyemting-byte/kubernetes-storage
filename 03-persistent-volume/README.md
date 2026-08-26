# PersistentVolume, PersistentVolumeClaim, and Persistence Proof

## What is a PersistentVolume (PV)?
A PersistentVolume is a piece of storage provisioned at the **cluster level** — its lifecycle is independent of any single Pod. It exists whether or not anything is currently using it.

## What is a PersistentVolumeClaim (PVC)?
A PVC is a **request** for a slice of that storage. Applications don't mount a PV directly — they mount a PVC, and Kubernetes binds the PVC to a PV that satisfies its size and access mode requirements.

## Manifests
- [`pv.yaml`](./pv.yaml) — creates `bookstore-pv` (1Gi, `ReadWriteOnce`, `Retain` reclaim policy, `hostPath`-backed).
- [`pvc.yaml`](./pvc.yaml) — requests 500Mi from `bookstore-pv`, explicitly bound via `storageClassName: ""` and `volumeName: bookstore-pv` (see note below).
- [`pod.yaml`](./pod.yaml) — mounts `bookstore-pvc` at `/data`.

> **Note on `storageClassName`/`volumeName`:** Minikube has a *default* StorageClass (`standard`). A PVC without these two fields set gets **dynamically provisioned** a brand-new PV instead of binding to `bookstore-pv`. Setting `storageClassName: ""` disables dynamic provisioning for this claim, and `volumeName: bookstore-pv` pins it to the exact PV created above.

## Steps Performed

**Create the PV**
1. `kubectl apply -f pv.yaml`
2. `kubectl get pv` → confirmed `bookstore-pv` with `STATUS: Available`

**Create the PVC**
1. `kubectl apply -f pvc.yaml`
2. `kubectl get pvc` and `kubectl get pv` → confirmed `bookstore-pvc` bound to `bookstore-pv`

**Mount the PVC in a Pod**
1. `kubectl apply -f pod.yaml`
2. `kubectl get pod bookstore` → confirmed running with the PVC mounted at `/data`

**Prove persistence across Pod deletion**

kubectl exec bookstore -c app -- sh -c "echo Kubernetes Storage > /data/storage-test.txt"
kubectl exec bookstore -c app -- cat /data/storage-test.txt
kubectl delete pod bookstore
kubectl apply -f pod.yaml
kubectl get pod bookstore            # wait for STATUS: Running
kubectl exec bookstore -c app -- cat /data/storage-test.txt

Result: `Kubernetes Storage` was still readable after the Pod was fully deleted and recreated.

## Result

| Step | Screenshot |
|---|---|
| PV created, `STATUS: Available` | `../screenshots/03-pv-created.png` |
| PVC bound to `bookstore-pv` | `../screenshots/04-pvc-bound.png` |
| Pod running with PVC mounted | `../screenshots/05-pod-mounted.png` |
| File written before Pod deletion | `../screenshots/06-storage-test-write.png` |
| File still present after Pod delete + recreate | `../screenshots/06-storage-test-persisted.png` |

## Why the data survived
Unlike `emptyDir`, the storage chain here is `Pod → PVC → PV → hostPath disk`. Deleting the Pod only removes the compute part (the container); the PVC and PV are untouched. When a new Pod mounts the same PVC, it reconnects to the exact same underlying storage — nothing was ever tied to the Pod's own lifecycle.