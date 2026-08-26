# StorageClass & Dynamic Provisioning

## What is a StorageClass?
A StorageClass is a template that describes **how** to automatically create storage on demand — which provisioner/backend to use, what parameters to pass it, and what reclaim policy to apply. PVCs reference a StorageClass by name to get storage created for them automatically, instead of relying on a pre-made PV.

## What is dynamic provisioning?
Instead of an admin manually creating a PV ahead of time, a PVC that references a StorageClass triggers Kubernetes to automatically create a matching PV — and the real underlying storage — the moment it's needed.

## Manifest
See [`pvc.yaml`](./pvc.yaml) — requests 1Gi via `storageClassName: standard`.

## Steps Performed
1. Listed available StorageClasses:

   kubectl get storageclass
   kubectl describe storageclass standard

2. Applied the PVC: `kubectl apply -f pvc.yaml`

3. Confirmed a brand-new PV (named `pvc-<random-id>`) was automatically created and bound — no `pv.yaml` was written for this task.

## Result

| Step | Screenshot |
|---|---|
| `kubectl describe storageclass standard` output | `../screenshots/09-storageclass-describe.png` |
| PVC bound to an auto-generated PV | `../screenshots/10-dynamic-pv-created.png` |

## `standard` StorageClass — Investigated Attributes

| Field | Value | Meaning |
|---|---|---|
| **Name** | `standard` | Minikube's built-in StorageClass |
| **IsDefaultClass** | `Yes` | Any PVC that doesn't specify `storageClassName` automatically uses this one |
| **Provisioner** | `k8s.io/minikube-hostpath` | The plugin that actually creates the storage — effectively automates the manual `hostPath`-backed PV creation from Task 3 |
| **ReclaimPolicy** | `Delete` | Every dynamically-provisioned PV from this class gets destroyed automatically the moment its PVC is deleted (unlike the manually created `Retain`-policy PVs used elsewhere in this project) |
| **VolumeBindingMode** | `Immediate` | The PV is provisioned as soon as the PVC is created, without waiting to see which Node the Pod will land on |
| **AllowVolumeExpansion** | `false` | A PVC created from this class cannot be resized after creation |

## Flow
PVC → StorageClass → Provisioner (k8s.io/minikube-hostpath) → PersistentVolume → hostPath storage

## Where this showed up elsewhere in the project
Any PVC in this repo that didn't set `storageClassName: ""` (e.g. `bookstore-rwo-pvc` , and briefly `bookstore-pvc`/`bookstore-retain-pvc` before being corrected) was automatically picked up by this same `standard` StorageClass and dynamically provisioned — a real, hands-on demonstration of this exact mechanism.