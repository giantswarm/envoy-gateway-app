[![CircleCI](https://dl.circleci.com/status-badge/img/gh/giantswarm/envoy-gateway-app/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/gh/giantswarm/envoy-gateway-app/tree/main) 

# Envoy Gateway chart

Giant Swarm offers an envoy-gateway app that can be installed in workload clusters. Here, we define the envoy-gateway chart using its templates and default configuration.

**What is this app?**

This app is a gateway that routes traffic to services in the workload cluster. It is fully compliant with the [Gateway API](https://gateway-api.sigs.k8s.io/). It deploys an Envoy proxy configured to listen to new `Gateway` and `HTTPRoute` resources and route traffic accordingly.

By default, the app has no `Gateway` or `GatewayClass` resources. We have created a [default configuration app](https://github.com/giantswarm/envoy-gateway-default-configuration) to offer you a quick start in Giant Swarm clusters.

**Why did we add it?**

Our security baseline is higher than usual so we need to add configuration, policies and network rules to make sure the app is secure and compliant with our standards. We extend it using `git` patches over the original app templates.

**Who can use it?**

It is ready to use for any platform team.

## Installing

Before installing this app, you need to configure the cert-manager application in your workload cluster to work with Gateway API. That way cert-manager will watch for Gateway resources and create certificates based on the Listener information hostname filed. Adapt the configmap `*****-user-values` to contain the following configuration:

```yaml
apiVersion: v1
data:
  values: |
    ...
    featureGates: "ExperimentalGatewayAPISupport=true"
kind: ConfigMap
metadata:
  name: <cluster_name>-cert-manager-user-values
  namespace: <org_namespace>
```

Then, you can install the App using the following manifest:

```
apiVersion: application.giantswarm.io/v1alpha1
kind: App
metadata:
  labels:
    giantswarm.io/cluster: <cluster_name>
  name: <cluster_name>-envoy-gateway
  namespace: <org_namespace>
spec:
  catalog: giantswarm-playground-test
  kubeConfig:
    inCluster: false
  name: envoy-gateway
  namespace: envoy-gateway-system
  version: 0.1.0
```

## Configuring

This app only provides the Envoy Gateway controller and doesn't include any GatewayClass or Gateway resource definition.

## Compatibility

| Envoy Gateway App | Envoy Gateway | Gateway API CRDs |
| --- | --- | --- |
| 1.11.x | 1.10.x | v1.6.1 |
| 1.10.x | 1.9.x | v1.6.1 |
| 1.9.x | 1.8.x | v1.5.1 |
| 1.8.x | 1.8.x | v1.5.1 |
| 1.7.x | 1.8.x | v1.5.1 |
| 1.6.x | 1.7.x | v1.4.1 |
| 1.5.x | 1.6.x | v1.4.0 |
| 1.4.x | 1.6.x | v1.4.0 |
| 1.3.x | 1.5.x | v1.3.0 |
| 1.2.x | 1.5.x | v1.3.0 |
| 1.1.x | 1.5.x | v1.3.0 |
| 1.0.x | 1.4.x | v1.3.0 |
| 0.3.x | 1.3.x | v1.2.1 |


## Limitations

Some of the features of the app are not yet stable and are subject to change. The app is not yet ready for production use.

## Development

Information about chart and version development can be found in [sync/README.md](https://github.com/giantswarm/envoy-gateway-app/blob/main/sync/README.md).

## Credit

- https://github.com/envoyproxy/gateway
