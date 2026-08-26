# Reclaim Policy

## What is a reclaim policy?
The reclaim policy on a PV determines what happens to the underlying storage and its data once the PVC bound to it is deleted.

| Policy | Behavior when PVC is deleted |
|---|---|
| **Retain** | PV and its data are kept; PV status becomes `Released`, but it is **not** automatically reusable — an admin must manually clear the old claim reference before a new PVC can bind |
| **Delete** | PV object and its underlying storage are automatically deleted along with the PVC |
| **Recycle** *(deprecated)* | Used to wipe (`rm -rf`) the volume for reuse; removed in modern Kubernetes in favor of StorageClasses/dynamic provisioning |

## Manifests
- [`pv.yaml`](./pv.yaml) — creates `bookstore-retain-pv` (1Gi, `ReadWriteOnce`, `persistentVolumeReclaimPolicy: Retain`).
- [`pvc.yaml`](./pvc.yaml) — binds explicitly to `bookstore-retain-pv` via `storageClassName: ""` + `volumeName`.

## Steps Performed
1. `kubectl apply -f pv.yaml`

2. `kubectl apply -f pvc.yaml`

3. Confirmed binding: `kubectl get pv` / `kubectl get pvc` → `bookstore-retain-pvc` bound to `bookstore-retain-pv`

4. Deleted the PVC: `kubectl delete pvc bookstore-retain-pvc`

5. Checked the PV again: `kubectl get pv`
   - Result: `bookstore-retain-pv` did **not** disappear or become instantly reusable — its `STATUS` changed to `Released`, with `CLAIM` still showing the old (now-deleted) `default/bookstore-retain-pvc` reference.

6. **Bonus — manually released the PV for reuse:**

   kubectl patch pv bookstore-retain-pv -p '{"spec":{"claimRef": null}}'
   kubectl get pv

   Result: `bookstore-retain-pv` flipped from `Released` back to `Available`, `CLAIM` cleared — proving the manual admin step required under a `Retain` policy.

## Result

| Step | Screenshot |
|---|---|
| PV and PVC bound | `../screenshots/08-retain-bound.png` |
| PVC deleted, PV shows `Released` | `../screenshots/08-retain-released.png` |
| PV manually patched back to `Available` | `../screenshots/08-retain-available.png` |

## Why is `Retain` useful?
It's a safety net. If a PVC pointing at critical data (customer records, database files) is accidentally deleted, `Retain` means the actual data isn't destroyed — it's just temporarily orphaned, and an administrator can recover it by clearing the stale `claimRef`.

## Why `Recycle` is no longer used
It only performed a basic, unsafe wipe of the volume's contents. StorageClasses and dynamic provisioning now offer a far more controlled and flexible way to handle the same lifecycle.