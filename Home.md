Welcome to the go-clouddriver wiki!

<img src="https://github.com/homedepot/go-clouddriver/blob/media/clouddriver.png" width="125">


#### Feature Support  

##### [Operation Support](https://spinnaker.io/reference/providers/kubernetes-v2/#resource-management-policies)
| Operation |      Options |  Supported |
|----------|:-------------:|------:|
| Deploy | | ✔️ |
| Delete | `mode:dynamic` | ✔️ |
| Delete | `mode:static` | ✔️ |
| Delete | `mode:label` | ❌ |
| Scale| | ✔️ |
| Undo Rollout | | ✔️ |
| Pause Rollout| | ❌ |
| Resume Rollout| | ❌ |
| Patch | `strategy:strategic` | ✔️ |
| Patch | `strategy:json` | ✔️ |
| Patch | `strategy:merge` | ✔️ |
| Rolling Restart | | ✔️ |

##### [Annotation Support](https://spinnaker.io/reference/providers/kubernetes-v2/#reserved-annotations)
| Annotation | Supported |
|----------|------:|
| `moniker.spinnaker.io/application`| ✔️ |
| `moniker.spinnaker.io/cluster`| ✔️ |
| `moniker.spinnaker.io/stack`| ❌ |
| `moniker.spinnaker.io/detail`| ❌ |
| `caching.spinnaker.io/ignore`| ✔️ |
| `strategy.spinnaker.io/versioned`| ❌ |
| `strategy.spinnaker.io/use-source-capacity`| ❌ |
| `strategy.spinnaker.io/max-version-history`| ❌ |
| `strategy.spinnaker.io/recreate`| ❌ |
| `strategy.spinnaker.io/replace`| ❌ |
| `traffic.spinnaker.io/load-balancers`| ❌ |

##### [Label Support](https://spinnaker.io/reference/providers/kubernetes-v2/#reserved-labels)
| Label | Supported |
|----------|------:|
| `app.kubernetes.io/name`| ✔️ |
| `app.kubernetes.io/managed-by`| ✔️ |