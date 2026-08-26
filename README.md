# Kubernetes Storage Assignment — Bookstore Application

A hands-on practical demonstrating Kubernetes storage concepts — `emptyDir`, `hostPath`, PersistentVolumes, PersistentVolumeClaims, access modes, reclaim policies, and StorageClasses/dynamic provisioning — using a simple Bookstore application as the working example.

## Environment
```bash
docker --version
minikube version
kubectl version --client
minikube start
kubectl get nodes
```

## Repository Structure
kubernetes-storage-assignment/
├── 01-emptydir/ — emptyDir volume
├── 02-hostpath/ — hostPath volume
├── 03-persistent-volume/ — PV, PVC, Pod, persistence proof
├── 04-access-modes/ — access modes (RWO/ROX/RWX)
├── 05-reclaim-policy/ — Retain vs Delete reclaim policy
├── 06-storageclass/ — StorageClass & dynamic provisioning
├── final-project/ Final Challenge — complete standalone demo
└── screenshots/ Terminal output evidence for every task
Each task folder contains its own manifests (`pod.yaml`, `pv.yaml`, `pvc.yaml`) and a `README.md` explaining the concept, the exact steps run, and the observed results.

## Overall Storage Architecture

Kubernetes Cluster
│
▼
Pod
│
▼
PVC
│
▼
PV
│
▼
Storage Backend


## Concept Summary

| Kubernetes concept | Analogy | Survives Pod deletion? | Survives Node change? |
|---|---|---|---|
| `emptyDir` | Scratch notepad taped to the container | ❌ No | ❌ No |
| `hostPath` | Filing cabinet bolted to one warehouse floor | ✅ Yes | ❌ No |
| PersistentVolume + PersistentVolumeClaim | Rented storage unit, independent of any truck/warehouse | ✅ Yes | ✅ Yes |
| StorageClass | On-demand storage rental service | ✅ Yes | ✅ Yes |

## Required Questions — Answered

**1. Difference between `emptyDir` and `hostPath`?**
`emptyDir` creates a fresh, empty folder tied to the Pod — it's gone the instant the Pod is deleted. `hostPath` points at a real folder on the Node's own disk — it survives Pod deletion, but only sticks around on that one specific machine.

**2. What happens to `emptyDir` data when a Pod is deleted?**
It's permanently deleted along with the Pod, since it was never stored anywhere outside the Pod's own allocated space. Verified in [`01-emptydir/README.md`](./01-emptydir/README.md).

**3. Difference between a PV and a PVC?**
A PV is the actual storage resource at the cluster level. A PVC is a *request* for a piece of that storage — applications mount the PVC, not the PV directly.

**4. Describe the PV/PVC binding process.**
A PVC specifies the storage size and access mode it needs. Kubernetes looks for a PV that meets or exceeds those requirements and links the two together in a strict 1:1 relationship. If no PV qualifies and no StorageClass provisions one dynamically, the PVC stays `Pending`.

**5. What does `ReadWriteOnce` mean?**
Only a single Node can mount the volume read-write at a time.

**6. What does `ReadOnlyMany` mean?**
Multiple Nodes can mount the same volume simultaneously, but strictly read-only.

**7. What does `ReadWriteMany` mean?**
Multiple Nodes can mount the same volume simultaneously, and all can read and write.

**8. Why might `hostPath` be unsuitable for a multi-node production app?**
Because the data lives on one specific machine's disk. If the Pod is rescheduled to a different Node — which happens constantly in production — the new Node has no access to that data, so the app appears to have "lost" it. It's also a security risk, since it gives a container direct access to the host's filesystem.

**9. What is a StorageClass?**
A template describing how to automatically create storage on demand — which provisioner to use, what parameters, and what reclaim policy — so PVCs can get storage created for them without an admin pre-provisioning a PV. Verified in [`06-storageclass/README.md`](./06-storageclass/README.md).

**10. What is dynamic provisioning?**
The process where a PVC referencing a StorageClass automatically triggers creation of a matching PV (and real underlying storage) the moment it's needed, instead of requiring a pre-made PV.

**11. Difference between `Retain` and `Delete` reclaim policies?**
`Retain` keeps the PV and its data after the PVC is deleted, requiring manual cleanup before reuse. `Delete` automatically destroys both the PV and its underlying storage as soon as the PVC is deleted. Both behaviors were directly observed in [`05-reclaim-policy/README.md`](./05-reclaim-policy/README.md).

**12. Why is `Recycle` generally not recommended anymore?**
It's deprecated — it only performed a basic scrub (`rm -rf`) of the volume's contents, a crude and unsafe cleanup mechanism compared to modern StorageClass-based dynamic provisioning.

**13. What happens to a PV when its PVC is deleted under `Retain`?**
The PV isn't deleted — its status changes to `Released`, and the data remains intact. It isn't automatically available to a new PVC until an administrator manually clears its old claim reference (demonstrated with `kubectl patch ... claimRef: null` in Task 8).

**14. Why is persistent storage important for databases?**
Databases hold state that must never be casually lost — records, transactions, inventory — and are frequently restarted (upgrades, crashes, rescheduling). Persistent storage decouples the data's lifetime from the database Pod's lifetime, so restarts don't mean data loss.

**15. What is the role of a CSI driver?**
CSI (Container Storage Interface) is a standard plugin interface letting Kubernetes talk to many different storage backends (AWS EBS, Azure Disk, NFS, Ceph, etc.) consistently. The CSI driver implements the actual operations — create, attach, mount, resize, delete — for a specific storage system, so Kubernetes doesn't need built-in code for every vendor.

## Key Lessons Learned

1. Kubernetes does **not** persist data by default — containers, Pods, and even Nodes are all ephemeral.

2. **Volumes** (`emptyDir`) solve the problem only at the Pod level; they die with the Pod.

3. **PersistentVolumes** are cluster-scoped and outlive individual Pods.

4. **PersistentVolumeClaims** are how workloads request a share of a PV — a claim's requested size is a *minimum*, and its access mode must be a *subset* of what the PV offers.

5. A PV binds to exactly **one** PVC at a time.

6. **StorageClasses** enable dynamic provisioning — a PVC without an explicit `storageClassName: ""` will be picked up by the cluster's default StorageClass and get a brand-new PV automatically, even if a matching manually-created PV already exists. This was encountered firsthand multiple times while building this project (see Tasks 4, 7, and 8).
7. **Reclaim policy** (`Retain` vs `Delete`) controls what happens to the underlying storage after a PVC is deleted.
