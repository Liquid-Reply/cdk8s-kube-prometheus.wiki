## [Workload Resources](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/)

- [Pod](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/)
  - PodSpec
    - Containers
      - containers
      - initContainers
      - imagePullSecrets
    - Volumes
    - Scheduling
      - nodeSelector
      - affinity
      - tolerations
    - Lifecycle
      - restartPolicy
    - Service account
    - Security context
      - runAsUser
      - runAsGroup
      - runAsNonRoot
      - fsGroup
  - Container
    - Image
    - Entrypoint
    - Ports
    - Environment variables
    - Volumes
      - volumeMounts
    - Resources
    - Lifecycle
      - livenessProbe
      - readinessProbe
      - startupProbe
    - Security context
      - runAsUser
      - runAsNonRoot
      - runAsGroup
      - readOnlyRootFilesystem
    - Probe
- [Deployment](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/deployment-v1/)
  - DeploymentSpec
    - selector
    - replicas
    - strategy
- [StatefulSet](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/stateful-set-v1/)
  - _Examples:_ KeyCloak, Zookeeper, Kafka, literally everything where you need a Quorum for HA
  - StatefulSetSpec
    - serviceName
    - selector
    - template
    - replicas
    - updateStrategy
- [DaemonSet](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/daemon-set-v1/)
  - _Examples:_ Logging
  - DaemonSetSpec
    - selector
    - template
    - updateStrategy
- [Job](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/job-v1/)
  - JobSpec
    - Replicas
      - template
      - parallelism
    - Lifecycle
      - completions
      - backoffLimit
- Cronjob
  - Examples: Cleaner Jobs very common, i.e. Elasticsearch Index Cleaner
  - jobTemplate
  - schedule

## [Service Resources](https://kubernetes.io/docs/reference/kubernetes-api/service-resources/)

- Service
  - selector
  - ports
  - type
  - loadBalancerIP
  - loadBalancerClass
  - externalName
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
