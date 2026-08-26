# emptyDir Volume

## What is `emptyDir`?
`emptyDir` creates a temporary, empty directory that is attached to a Pod. It's tied to the **Pod's lifecycle**, not the container's — so if a container inside the Pod crashes or restarts, the data survives, because the volume itself doesn't go anywhere. However, the moment the **Pod** is deleted, the emptyDir volume (and everything in it) is deleted along with it.

## Manifest
See [`pod.yaml`](./pod.yaml).

## Steps Performed
1. Deployed the Pod: `kubectl apply -f pod.yaml`
2. Wrote a file into the volume:

   kubectl exec emptydir-demo -c app -- sh -c "echo Hello Jesse James Kyemting > /data/test.txt"
3. Verified the file was saved:

   kubectl exec emptydir-demo -c app -- cat /data/test.txt

4. Deleted the Pod: `kubectl delete pod emptydir-demo`
5. Recreated the Pod from the same manifest: `kubectl apply -f pod.yaml`
6. Checked the file again — it was gone, confirming `emptyDir` data does not survive Pod deletion.

## Result

| Step | Screenshot |
|---|---|
| File written and confirmed inside the volume | `../screenshots/01-emptydir-write-confirm.png` |
| Pod deleted and recreated | `../screenshots/01-emptydir-delete-recreate.png` |
| File missing after recreation (proof of data loss) | `../screenshots/01-emptydir-file-gone.png` |

## Use Cases
- **Appropriate for:** scratch space, caches, temporary files shared between multiple containers in the same Pod.
- **Inappropriate for:** anything that must survive a Pod restart — user uploads, database files, session state.

## Why the file disappeared
Once the Pod was deleted, Kubernetes threw away the `emptyDir` volume along with it. Recreating the Pod with `kubectl apply` doesn't "restart" the old Pod — it creates a brand-new Pod object with a brand-new, empty volume from scratch.