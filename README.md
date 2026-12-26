# Voting App on Kubernetes

Kubernetes manifests for a small multi-service voting app (cats vs dogs), built to practice Deployments, Services, scaling and rollbacks on a local minikube cluster.

The container images are the prebuilt ones from Docker's [example-voting-app](https://github.com/dockersamples/example-voting-app), plus the official Redis and Postgres images. This repo contains only the Kubernetes configuration.

## Architecture

```mermaid
flowchart LR
    B1([Browser]) -->|NodePort 31000| vote
    vote -->|queues vote| redis[(redis)]
    worker -->|takes vote| redis
    worker -->|saves vote| db[(postgres)]
    result -->|reads totals| db
    B2([Browser]) -->|NodePort 31001| result
```

| Component | Role | Service |
|---|---|---|
| `vote` | Python web app for casting a vote | NodePort 31000 |
| `redis` | Queue of votes waiting to be processed | ClusterIP 6379 |
| `worker` | .NET process that moves votes from Redis to Postgres | None, nothing connects to it |
| `db` | Postgres, stores one vote per browser on a PersistentVolumeClaim | ClusterIP 5432 |
| `result` | Node.js web app that shows the totals | NodePort 31001 |

## Run it

Requires [minikube](https://minikube.sigs.k8s.io/docs/start/) and `kubectl`.

```bash
minikube start
minikube addons enable metrics-server   # CPU readings for autoscaling
kubectl apply -f deployments/
kubectl get pods
```

Once the pods are running, get the URLs:

```bash
minikube service vote --url
minikube service result --url
```

To remove everything:

```bash
kubectl delete -f deployments/
```

This also deletes the PersistentVolumeClaim, and the stored votes with it.

## Health checks

| Component | Readiness | Liveness |
|---|---|---|
| `vote`, `result` | HTTP `GET /` | HTTP `GET /` |
| `db` | `pg_isready` over TCP | None |
| `redis` | `redis-cli ping` must answer `PONG` | None |

- A failed readiness probe stops traffic to the pod. A failed liveness probe restarts the container.
- `db` has no liveness probe on purpose: restarting Postgres while it is slow or recovering could make things worse.
- `worker` has no probes because it has no port and nothing connects to it.

## Things to try

Generate load and watch `vote` scale out. A HorizontalPodAutoscaler keeps it between 1 and 5 pods, aiming for an average of 50% of the requested CPU:

```bash
kubectl run load --image=busybox --restart=Never -- sh -c "while true; do wget -q -O- http://vote:8080 > /dev/null; done"
kubectl get hpa vote -w
```

The vote page shows which pod served it, so repeated requests show the load being spread. Stop the load, and the extra pods are removed after about five minutes:

```bash
kubectl delete pod load
```

Release a broken image, then roll back. The site stays up throughout:

```bash
kubectl set image deployment/vote vote=dockersamples/examplevotingapp_vote:nope
kubectl rollout undo deployment/vote
```

Change a probe path in `vote-deployment.yaml` to `/nope` and apply it. A bad readiness path stalls the rollout and the old pod keeps serving. A bad liveness path gets through the rollout, then keeps restarting a healthy app.

Stop the worker and keep voting. Votes wait in Redis until it returns:

```bash
kubectl scale deployment worker --replicas=0
kubectl exec deploy/redis -- redis-cli LLEN votes
kubectl scale deployment worker --replicas=1
```

## Layout

- `deployments/`: the version to use
- `pods/`: an earlier version using bare Pods, kept for comparison. Don't apply both, because they share labels and the Services would send traffic to both.

## Known limitations

- The database password is a plain-text demo value.
