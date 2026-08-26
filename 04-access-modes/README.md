# Access Modes

## What are access modes?
Access modes define the "house rules" for how many Nodes can mount a volume at once, and whether they can write to it or only read from it.

| Access Mode | Meaning | Example Use Case |
|---|---|---|
| **ReadWriteOnce (RWO)** | Only one Node can mount the volume read-write at a time | A single-instance database (MySQL, PostgreSQL) |
| **ReadOnlyMany (ROX)** | Many Nodes can mount the volume simultaneously, read-only | Distributing a shared config bundle or static dataset to many replicas |
| **ReadWriteMany (RWX)** | Many Nodes can mount the volume simultaneously, read-write | A shared uploads/media folder used by multiple web server replicas |

## Manifest
See [`pvc-rwo.yaml`](./pvc-rwo.yaml) — requests 500Mi with `ReadWriteOnce`.


## Steps Performed
1. `kubectl apply -f pvc-rwo.yaml`
2. `kubectl get pvc` → confirmed `bookstore-rwo-pvc` bound, `ACCESS MODES: RWO`

## Result

| Step | Screenshot |
|---|---|
| PVC created and bound with RWO access mode | `../screenshots/07-access-mode-rwo.png` |

## Does every storage backend support every access mode?
No. Support depends entirely on the underlying storage technology:
- **Block storage** (AWS EBS, or a plain `hostPath` disk) can only be attached to one Node at a time → only supports `ReadWriteOnce`.
- **Network/file-based storage** (NFS, AWS EFS, CephFS) can be mounted by many Nodes simultaneously → can support `ReadWriteMany` and `ReadOnlyMany`.

The access mode you *request* in a PVC is only a promise Kubernetes can keep if the backing storage technology is physically capable of it.