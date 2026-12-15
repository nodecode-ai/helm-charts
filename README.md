# Nodecode Helm chart

The Helm chart for [Nodecode](https://nodecode.ai), a coding agent that runs in one process and keeps what it learns.

## Install

```sh
helm repo add nodecode https://nodecode-ai.github.io/helm-charts
helm install nodecode nodecode/nodecode --namespace nodecode --create-namespace
```

The chart runs the `foresightlabs/nodecode` container with `nodecode serve` (headless) and keeps `/home/nodecode` on a PersistentVolumeClaim, so setup, sessions, cells and memory survive restarts.

Open a shell on the organism:

```sh
kubectl exec -it deploy/nodecode -n nodecode -- nodecode
```

The first shell opens setup: sign in to nodecode.ai, or pick a provider and add its key. See [Install](https://nodecode.ai/docs/install) for the other ways to run Nodecode.

## Values

| Key | Default | Description |
| --- | --- | --- |
| image.repository | foresightlabs/nodecode | Container image |
| image.tag | 0.1.20 | Image tag |
| image.pullPolicy | IfNotPresent | Image pull policy |
| env | {} | Environment variables, as name: value pairs |
| envFrom | [] | Environment variables from ConfigMaps and Secrets |
| persistence.enabled | true | Mount a PersistentVolumeClaim at /home/nodecode |
| persistence.storageClass | "" | StorageClass of the claim; the cluster default when empty |
| persistence.accessModes | [ReadWriteOnce] | Access modes of the claim |
| persistence.size | 1Gi | Size of the claim |
| resources | {} | Pod resources |
| nodeSelector, tolerations, affinity | {} | Scheduling constraints |
