# new-api Helm Chart

A Helm chart for Kubernetes deployment of new-api.

## Requirements

- Kubernetes 1.19+
- Helm 3.2.0+

## Installing the Chart

To install the chart with the release name `new-api`:

```console
$ helm dependency update ./new-api-helm
$ helm install new-api ./new-api-helm
```

### Production Deployment with LoadBalancer

To deploy for production using a LoadBalancer and custom values:

```console
$ helm install new-api ./new-api-helm -f values-prod-lb.yaml
```

## Uninstalling the Chart

To uninstall/delete the `new-api` deployment:

```console
$ helm delete new-api
```

## Configuration

The default configuration uses a LoadBalancer service type. You can override values using `--set key=value` or by providing a custom `values.yaml` file.

### Key Configuration Options

- `service.type`: Service type (default: `LoadBalancer`)
- `database.type`: Database type, either `postgresql` or `mysql` (default: `postgresql`)
- `redis.enabled`: Whether to enable Redis (default: `true`)
- `ingress.enabled`: Whether to enable Ingress (default: `false`, as LoadBalancer is used by default)

For full configuration options, please refer to the `values.yaml` file.