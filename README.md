# MongoDB on Kubernetes

This repository contains a small set of manifests for deploying a single-node MongoDB replica set on Kubernetes. Everything runs inside the `database` namespace and relies on your cluster’s default `StorageClass` for persistence.

## TL;DR

```bash
# 1. Drop in your own credentials
$EDITOR k8s/mongodb-secrets.yaml        # update username/password/keyfile

# 2. Apply the kustomization
kubectl apply -k k8s

# 3. Watch the rollout
kubectl get pods -n database
```

## Repository layout

```
k8s/
  kustomization.yaml       # entry point for kubectl apply -k
  namespace.yaml           # defines the database namespace
  mongodb-configmap.yaml   # bootstrap script for replica-set init
  mongodb-secrets.yaml     # root user + keyfile (stringData placeholders)
  mongodb-services.yaml    # ClusterIP service + headless service
  mongodb-statefulset.yaml # MongoDB StatefulSet with PVC template
  pvc-mongodb.yaml         # optional standalone PVC example (not applied)
```

## Preparing the secrets

`k8s/mongodb-secrets.yaml` ships with placeholder values so nothing sensitive ends up in git. Before you deploy, replace:

- `stringData.username`: root account name.
- `stringData.password`: strong password for that account.
- `stringData.keyfile`: output of `openssl rand -base64 756` (single line).

If you prefer to manage secrets outside of source control, delete the file and create the same secret with `kubectl create secret ...` instead—the StatefulSet expects a secret named `mongodb-root-credentials` and another named `mongodb-keyfile` in the `database` namespace.

## Deploying

```bash
kubectl apply -k k8s
kubectl get pods -n database
```

When `mongodb-0` shows `1/1 Running`, the postStart hook will have initiated the replica set and aligned the member host with the StatefulSet DNS entry.

## Verifying the replica set

```bash
kubectl exec -n database -it mongodb-0 -- \
  mongosh -u <USERNAME> -p <PASSWORD> --authenticationDatabase admin \
  --eval 'rs.status().members.map(m => ({ host: m.host, state: m.stateStr }))'
```

For a quick collection listing:

```bash
kubectl exec -n database mongodb-0 -- \
  mongosh "mongodb://<USERNAME>:<PASSWORD>@localhost:27017/tradingprozess?replicaSet=rs0&authSource=admin" \
  --eval 'db.getCollectionNames()'
```

## Connection string format

```text
mongodb://<USERNAME>:<PASSWORD>@mongodb.database.svc.cluster.local:27017/tradingprozess?replicaSet=rs0&authSource=admin
```

Adjust the database name if you seed something different, but keep the `replicaSet` and `authSource` parameters so the driver authenticates correctly.

## Backup & restore quick reference

```bash
# Forward the service to localhost
kubectl port-forward -n database svc/mongodb 27017:27017

# Dump (replace $SRC if pulling from another Mongo instance)
mongodump --uri="$SRC" --db=tradingprozess \
  --archive=/tmp/tradingprozess.archive.gz --gzip

# Restore into the cluster
mongorestore --uri="mongodb://<USERNAME>:<PASSWORD>@localhost:27017/tradingprozess?authSource=admin&replicaSet=rs0" \
  --archive=/tmp/tradingprozess.archive.gz --gzip --drop
```

## Tear-down

```bash
kubectl delete -k k8s
```

If you want to reclaim storage entirely, delete the PersistentVolumeClaim created by the StatefulSet once you are sure the data is no longer needed.
