# hostPath Volume

## What is `hostPath`?
`hostPath` mounts a real directory from the underlying **Node's** filesystem directly into the Pod. Because the data lives on the Node's disk rather than inside the Pod, it survives Pod deletion — but only as long as the Pod stays on that same Node. If the Pod gets rescheduled elsewhere, the data is effectively invisible to it, because it never left the original machine.

## Manifest
See [`pod.yaml`](./pod.yaml).

## Steps Performed
1. Deployed the Pod: `kubectl apply -f pod.yaml`
2. Wrote a file into `/data`:
```bash
   kubectl exec hostpath-demo -c app -- sh -c "echo Jesse is in cloud track > /data/book.txt"
```
3. Verified from inside the Pod:
```bash
   kubectl exec hostpath-demo -c app -- cat /data/book.txt
```
4. Confirmed the file exists on the actual Node disk:
```bash
   minikube ssh
   ls /data/bookstore
   cat /data/bookstore/book.txt
   exit
```
5. **Persistence validation test:**
   - Deleted the Pod: `kubectl delete pod hostpath-demo`
   - Recreated it: `kubectl apply -f pod.yaml`
   - Read the file again *without* rewriting it:

     kubectl exec hostpath-demo -c app -- cat /data/book.txt

   - Result: file content (`Jesse is in cloud track`) was still there, proving `hostPath` data survives Pod deletion.

## Result

| Step | Screenshot |
|---|---|
| File written and confirmed inside the Pod | `../screenshots/02-hostpath-write-confirm.png` |
| File confirmed on the Node's disk via `minikube ssh` | `../screenshots/02-hostpath-node-disk.png` |
| Pod deleted, recreated, file still present | `../screenshots/02-hostpath-persistence-proof.png` |

## Why this is risky in production

1. Data physically lives on **one specific Node's disk** — in this case, inside the Minikube VM at `/data/bookstore`.

2. If the Pod is rescheduled to a different Node, the new Node has no knowledge of that folder or its contents — the data effectively "disappears" from the application's point of view.

3. In a real multi-node cluster, this makes `hostPath` unreliable: pods get rescheduled constantly (node failures, maintenance, autoscaling).

4. It also gives the container direct access to part of the host machine's filesystem, which is a security risk.

5. `hostPath` is still appropriate for: single-node dev/test clusters, or Node-level agents (log collectors, monitoring daemons) that are *specifically supposed* to read that Node's own files.