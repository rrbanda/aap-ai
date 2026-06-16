# Deployment Files

These manifests install and configure OpenShift Dev Spaces on your cluster.

## Prerequisites

- OpenShift 4.12+ cluster with cluster-admin access
- `oc` CLI authenticated as cluster-admin

## Installation

```bash
# Login to the cluster
oc login https://api.cluster-4l6x6.4l6x6.sandbox1213.opentlc.com:6443 -u admin -p <CLUSTER_ADMIN_PASSWORD>

# Install the Dev Spaces operator
oc apply -f deploy/devspaces-subscription.yaml

# Wait for the operator to be ready (takes 2-3 minutes)
oc get csv -n openshift-devspaces -w

# Once the operator CSV shows "Succeeded", create the CheCluster
oc apply -f deploy/devspaces-checluster.yaml

# Wait for Dev Spaces to become ready (takes 3-5 minutes)
oc get checluster devspaces -n openshift-devspaces -w
```

## Launching a Workspace

Once Dev Spaces is ready, get the dashboard URL:

```bash
oc get route -n openshift-devspaces che -o jsonpath='{.spec.host}'
```

Then open a workspace from this repository using the factory URL:

```
https://<devspaces-dashboard-route>/f?url=https://github.com/rrbanda/aap-ai
```

## What Gets Deployed

| Resource | Purpose |
|----------|---------|
| `devspaces-subscription.yaml` | Installs the Dev Spaces operator from OperatorHub |
| `devspaces-checluster.yaml` | Creates the Dev Spaces instance with workspace defaults |
