# *jspolicy-for-autoscaler*

JsPolicy definitions that install and configure cluster-autoscaler for
Rancher-managed clusters.

## Source of truth

`main` in this repository is the only source of truth for the policies.
The Rancher Fleet GitRepo `fleet-local/jspolicy-for-autoscaler` tracks `main`
and applies `policy/*.yaml` to the management cluster.

Do **not** edit JsPolicy objects in the cluster by hand
(`kubectl edit jspolicy ...`) and do not patch them ad hoc: Fleet reconciles
the cluster from `main`, so a manual change is reported as drift and is lost
when the policy is re-created or the bundle is re-applied. Change
`policy/*.yaml` in a commit (or a pull request) to `main` instead; Fleet picks
the commit up on the next poll, or the sync can be forced by bumping
`spec.forceSyncGeneration` on the GitRepo.

Policies in this repository:

| File | JsPolicy | Purpose |
| --- | --- | --- |
| `policy/jspolicy_create_app.yaml` | `create.autoscaler.helmchart.user` | Installs cluster-autoscaler when Rancher creates a cluster user. RKE2 clusters with `spec.rkeConfig.machinePools` use the `rancher` provider; Turtles/CAPI clusters use the `clusterapi` provider. Clusters labelled `bastion.io/caph-autoscaler: enabled` are skipped. |
| `policy/jspolicy_delete_app.yaml` | `delete.autoscaler.helmchart` | Removes the autoscaler Helm chart when the cluster user is deleted. |
| `policy/jspolicy-for-insert-cloudcredential.yaml` | `insert.cloudcredential.policy` | Fills cloud-credential placeholders in `rkeConfig.additionalManifest`. |

Verify that the cluster runs exactly what `main` contains:

```bash
kubectl -n fleet-local get gitrepo jspolicy-for-autoscaler \
  -o jsonpath='{.status.commit}{"\n"}'
kubectl get jspolicy create.autoscaler.helmchart.user \
  -o jsonpath='{.spec.javascript}' | sha256sum
```

## Setup

Before you start create an __API-key__ and a default type __Secret__
`env-for-jspolicy` in the `kube-system` namespace with the key-value pair:

- key `values.yaml`, in value:

```
env:
  RANCHER_AUTH: "your API-key"
  RANCHER_URL: "rancher url without https://"
```

After that you can add this repository to your GitOps in Rancher.
