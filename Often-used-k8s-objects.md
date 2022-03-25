# Often used k8s objects

## [Workload Resources](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/)

- Pod
- Deployment
- StatefulSet
  - Examples: KeyCloak, Zookeeper, Kafka, literally everything where you need a Quorum for HA
- DaemonSet
  - Examples: Logging
- Job
- Cronjob
  - Examples: Cleaner Jobs very common, i.e. Elasticsearch Index Cleaner

## [Service Resources](https://kubernetes.io/docs/reference/kubernetes-api/service-resources/)

- Service
- Ingress
- IngressClasses
  - These occasionally happen but it's more a "do once, never touch again"

## [Config and Storage Resources](https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/)

- ConfigMap
- Secret
- Volume (mainly with Containers)
- PVC
- PV
- StorageClass
  - Like with the IngressClasses "do once, never touch again"

## [Authentication Resources](https://kubernetes.io/docs/reference/kubernetes-api/authentication-resources/)

- ServiceAccount

## [Authorization Resources](https://kubernetes.io/docs/reference/kubernetes-api/authorization-resources/)

- Role
- RoleBinding
- ClusterRole
- ClusterRoleBinding

## [Policy Resources](https://kubernetes.io/docs/reference/kubernetes-api/policy-resources/)

- LimitRange
- ResourceQuota
- NetworkPolicy
- PodDisruptionBudget

## [Extend Resources](https://kubernetes.io/docs/reference/kubernetes-api/extend-resources/)

- CustomResourceDefinition

## [Cluster Resources](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/)

- Namespaces

## [Common Definitions](https://kubernetes.io/docs/reference/kubernetes-api/common-definitions/)

- All of them. We would expect them from a library like cdk8s as they seem to be the main reason for using variables in your code.
