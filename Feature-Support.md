Welcome to the Go Clouddriver wiki!

<img src="https://github.com/homedepot/go-clouddriver/blob/media/clouddriver.png" width="125">


#### Feature Support  

##### [Kubernetes Operation Support](https://spinnaker.io/reference/providers/kubernetes-v2/#resource-management-policies)
| Operation |      Options |  Supported | Notes |
|----------|:-------------:|------:|-----------:|
| Deploy | | ✔️ | |
| Delete | `mode:dynamic` | ✔️ ||
| Delete | `mode:static` | ✔️ ||
| Delete | `mode:label` | ✔️ ||
| Disable| | ✔️ ||
| Enable| | ✔️ ||
| Scale| | ✔️ ||
| Undo Rollout | `mode:` | ✔️ | This operation is ran from the infrastructure page |
| Undo Rollout | `mode:static` | ✔️ | This is the *Undo Rollout* stage |
| Pause Rollout| | ❌ ||
| Resume Rollout| | ❌ ||
| Patch | `strategy:strategic` | ✔️ ||
| Patch | `strategy:json` | ✔️ ||
| Patch | `strategy:merge` | ✔️ ||
| Rolling Restart | | ✔️ ||

##### [Annotation Support](https://spinnaker.io/reference/providers/kubernetes-v2/#reserved-annotations)
| Annotation | Supported |
|----------|------:|
| `moniker.spinnaker.io/application`| ✔️ |
| `moniker.spinnaker.io/cluster`| ✔️ |
| `moniker.spinnaker.io/stack`| ❌ |
| `moniker.spinnaker.io/detail`| ❌ |
| `caching.spinnaker.io/ignore`| ❌ |
| `strategy.spinnaker.io/versioned`| ✔️ |
| `strategy.spinnaker.io/use-source-capacity`| ✔️ |
| `strategy.spinnaker.io/max-version-history`| ✔️ |
| `strategy.spinnaker.io/recreate`| ✔️ |
| `strategy.spinnaker.io/replace`|  ✔️ |
| `strategy.spinnaker.io/server-side-apply`|  ✔️ |
| `traffic.spinnaker.io/load-balancers`| ✔️ |

##### [Label Support](https://spinnaker.io/reference/providers/kubernetes-v2/#reserved-labels)
| Label | Supported |
|----------|------:|
| `app.kubernetes.io/name`| ✔️ |
| `app.kubernetes.io/managed-by`| ✔️ |

##### [Artifact Support](https://spinnaker.io/reference/artifacts/types/overview/)
| Artifact | Supported |
|----------|------:|
| `docker/image`| ✔️ |
| `embedded/base64`| ✔️ |
| `helm/chart`| ✔️ |
| `gcs/object`| ✔️ |
| `s3/object`| ❌ |
| `git/repo`| ✔️ |
| `github/file`| ✔️ |
| `gitlab/file`| ❌ |
| `bitbucket/file`| ❌ |
| `http/file`| ✔️ |
| `kubernetes/configMap`| ✔️ |
| `kubernetes/deployment`| ✔️ |
| `kubernetes/replicaSet`| ✔️ |
| `kubernetes/secret`| ✔️ |
| `oracle/object`| ❌ |