# Feedback

## How do I test if my manifest is correct?

How can I check if my manifest is correct when I have different input parameters for the chart?

## How do you log in i.e. `addDeployment()`?

console.log() gives no output when called inside an `addDeployment()` function.  
How do you log? Is there a right way?

## Source Mappings

Can we get the source mappings from somewhere to look up implementation?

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