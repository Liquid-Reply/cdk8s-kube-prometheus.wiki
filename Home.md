# Feedback

## How do I test if my manifest is correct?

How can I check if my manifest is correct when I have different input parameters for the chart?

## How do you log in i.e. `addDeployment()`?

console.log() gives no output when called inside an `addDeployment()` function.  
How do you log? Is there a right way?

**Answer:** `ts-node src/main.ts`

## Source Mappings

Can we get the source mappings from somewhere to look up implementation?

**Answer:** actual source code is not available but exceptions and errors should be linked to source

## Unclear usage of constructors

we were looking at the definition of the constructor to find out how to use it:

```ts
export class KubeDaemonSet extends ApiObject {
  // some stuff
  public constructor(scope: Construct, id: string, props: KubeDaemonSetProps = {}) {
    super(scope, id, {
      ...KubeDaemonSet.GVK,
      ...props,
    });
  }
  // some more stuff
}
```

but we tried this:

```ts
private addDaemonset() {
  // doing some stuff here
  new KubeDaemonSet(this.scope, 'node-exporter', {
    // specs and template
    });
  }
```

but we needed this:

```ts
private addDaemonset() {
  // doing some stuff here
  new KubeDaemonSet(this, 'node-exporter', {
    // specs and template
    });
  }
```

tl;dr: we passed an object to the constructor that we thought it expected but it didn't and it didn't tell us.

## **cdk8s+** Missing attributes

* SecurityContexts
* Resources / Limits


-----

Update 2022-02-23

`targetPort` does not support Strings but Strings are valid according to K8s docs.

> Port definitions in Pods have names, and you can reference these names in the `targetPort` attribute of a Service. 

https://kubernetes.io/docs/concepts/services-networking/service/#defining-a-service

Problem encountered in this manifest: https://github.com/prometheus-operator/kube-prometheus/blob/main/manifests/kubeStateMetrics-service.yaml

Same Manifest has another unexpected behaviour. `type:` defaults to `ClusterIP` and therefore is not written in the original manifest file. cdk8s does generate it though. How is cdk8s handling defaults? When do they get generated and when not?

-----

Update 2022-03-03

Can't seem to be able to add `automountServiceAccountToken: false` to a service account in cdk8s plus, encountered in https://github.com/prometheus-operator/kube-prometheus/blob/main/manifests/nodeExporter-serviceAccount.yaml

-----

Update 2022-03-11 

`cdk8s import` for multiple files with the same group does not seem to work properly or only "inconvenient".  
I tried to import `*CustomResourceDefinition.yaml` files from [https://github.com/prometheus-operator/kube-prometheus/tree/main/manifests/setup](https://github.com/prometheus-operator/kube-prometheus/tree/main/manifests/setup).

```
❯ cdk8s import --language typescript ../../../prometheus-operator/kube-prometheus/manifests/setup/*CustomResourceDefinition.yaml
Importing resources, this may take a few moments...
monitoring.coreos.com
  monitoring.coreos.com/alertmanagerconfig
```

Also importing the YAML files one by one always overwrote the generated `monitoring.coreos.com.ts` file.

I had to make a multi manifest file first:

```
~/src/github.com/prometheus-operator/kube-prometheus/manifests/setup on main                                                                                                                                                                                                                                
❯ for f in `ls -1 *CustomRe*`; do cat $f >> all.yaml; echo "---" >> all.yaml; done

~/src/github.com/prometheus-operator/kube-prometheus/manifests/setup on main ?1                                                                                                                                                                                                                             
❯ -                                                              
~/src/github.com/Liquid-Reply/cdk8s-kube-prometheus/src

~/src/github.com/Liquid-Reply/cdk8s-kube-prometheus/src on main ?1                                                                                                                                                                                                                                          
❯ cdk8s import --language typescript ../../../prometheus-operator/kube-prometheus/manifests/setup/all.yaml
Importing resources, this may take a few moments...
monitoring.coreos.com
  monitoring.coreos.com/alertmanager
  monitoring.coreos.com/alertmanagerconfig
  monitoring.coreos.com/podmonitor
  monitoring.coreos.com/probe
  monitoring.coreos.com/prometheus
  monitoring.coreos.com/prometheusrule
  monitoring.coreos.com/servicemonitor
  monitoring.coreos.com/thanosruler
```