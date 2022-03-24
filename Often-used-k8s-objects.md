# Often used k8s objects

## Workload Resources

- Pod
- Deployment
- StatefulSet
 KeyCloak, Zookeeper, Kafka (something with quorum for HA)
- DaemonSet
 Logging
- Job
- Cronjob
 Cleaner Jobs very common, i.e. Elasticsearch Index Cleaner

## Service Resources

- Service
- Ingress
- IngressClasses (do once never touch again)

## Config and Storage Resources

- ConfigMap
- Secret
- Volume (mainly with Containers)
- PVC
- PV
- StorageClass (do once never touch again)

## Authentication Resources

- ServiceAccount

## Authorization Resources

- Role
- RoleBinding
- ClusterRole
- ClusterRoleBinding

## Policy Resources

- LimitRange
- ResourceQuota
- NetworkPolicy
- PodDisruptionBudget

## Extend Resources

- CustomResourceDefinition
- MutatingWebhookConfiguration (a lot with operator framework, maybe only really relevant for operator devs)
- ValidatingWebhookConfiguration (same as above)

## Cluster Resources

- Namespaces

## Common Definitions

- All of them. We would expect them from a library like cdk8s as they seem to be the main reason for using variables in your code.
