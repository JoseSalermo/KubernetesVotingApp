# Voting App on Kubernetes

Kubernetes manifests for a small multi-service voting app (cats vs dogs), built to practice Kubernetes on a local minikube cluster. It covers:

- Deployments, Services, rolling updates and rollbacks
- Horizontal autoscaling on CPU usage
- Persistent storage for Postgres
- Readiness and liveness probes

The container images are the prebuilt ones from Docker's [example-voting-app](https://github.com/dockersamples/example-voting-app), plus the official Redis and Postgres images. This repo contains only the Kubernetes configuration.

## Architecture

```mermaid
flowchart LR
    B1([Browser]) -->|port 31000| VS[vote Service]
    B2([Browser]) -->|port 31001| RS[result Service]

    subgraph cluster [minikube cluster]
        VS -->|spreads requests| V1[vote pod]
        VS --> V2[vote pod]
        VS --> V3[up to 5 pods]
        V1 -->|queue votes| R[(redis)]
        V2 --> R
        V3 --> R
        W[worker] -->|takes votes| R
        W -->|saves votes| D[(postgres)]
        RS --> RP[result pod]
        RP -->|reads totals| D
        D --- P[/db-data volume/]
        M[metrics-server] -.->|CPU usage| H[autoscaler]
        H -.->|adds or removes vote pods| V3
    end
```

- **The `vote` Service is the load balancer.** It spreads requests across the `vote` pods that are ready.
- **The HorizontalPodAutoscaler sets how many `vote` pods there are**, from 1 to 5, based on their CPU usage.
- **Redis is a buffer.** Votes are still accepted while the worker or Postgres is down.
- **Postgres data is on a PersistentVolumeClaim**, so votes survive when its pod is replaced.

`redis` and `db` also have Services, left out of the diagram to keep it readable.

| Component | Role | Pods | Service |
|---|---|---|---|
| `vote` | Python web app for casting a vote | 1 to 5, autoscaled | NodePort 31000 |
| `redis` | Queue of votes waiting to be processed | 1 | ClusterIP 6379 |
| `worker` | .NET process that moves votes from Redis to Postgres | 1 | None, nothing connects to it |
| `db` | Postgres, stores one vote per browser | 1 | ClusterIP 5432 |
| `result` | Node.js web app that shows the totals | 1 | NodePort 31001 |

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

With the Docker driver on WSL2, you can publish the ports when you create the cluster instead. The apps are then at http://localhost:31000 and http://localhost:31001, including from a Windows browser:

```bash
minikube start --driver=docker --ports=127.0.0.1:31000:31000,127.0.0.1:31001:31001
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

Delete the database pod. The votes are still there when it comes back:

```bash
kubectl delete pod -l app=db
kubectl rollout status deployment/db
kubectl exec deploy/db -- psql -U postgres -c "SELECT vote, COUNT(id) FROM votes GROUP BY vote"
```

Stop the worker and keep voting. Votes wait in Redis until it returns:

```bash
kubectl scale deployment worker --replicas=0
kubectl exec deploy/redis -- redis-cli LLEN votes
kubectl scale deployment worker --replicas=1
```

## Layout

- `deployments/`: the version to use
- `pods/`: an earlier version using bare Pods, kept for comparison. It has no storage, autoscaling or probes. Don't apply both, because they share labels and the Services would send traffic to both.

## Known limitations

- The database password is a plain-text demo value. The prebuilt `result` image has it hardcoded, so changing it needs a custom image.
- Redis has no persistent storage, so votes still in the queue are lost if its pod is replaced.
- Redis and Postgres each run as a single pod, so there is no failover.
