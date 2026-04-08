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

### High Availability (HA)

The chart includes several features for high availability, which are enabled by default in the `values-prod-lb.yaml` example:

- **PodDisruptionBudget (PDB)**: Ensures a minimum number of pods are always available during voluntary disruptions.
- **Pod Anti-Affinity**: Forces pods to be scheduled on different nodes to prevent a single node failure from taking down the entire application.
- **Rolling Updates**: Configured to ensure zero-downtime deployments.

### Persistence

Data persistence is enabled by default for the application data, logs, PostgreSQL, and Redis. For production environments, it is highly recommended to specify a `storageClass` optimized for your cloud provider (e.g., `gp3` on AWS, `pd-ssd` on GCP) in your custom values file.

### Node Scheduling

If you want to deploy all services (new-api, PostgreSQL, Redis) to specific nodes, you can use the `nodeSelector` configuration.

1. First, label your target nodes:
   ```console
   $ kubectl label nodes <your-node-name> role=new-api-node
   ```
2. Then, uncomment and configure the `nodeSelector` sections in `values-prod-lb.yaml`.

### CI/CD

This repository includes a GitHub Actions workflow (`.github/workflows/release.yaml`) that automatically packages and releases the Helm chart whenever changes are pushed to the `main` branch within the `new-api-helm/` directory.

The workflow uses `chart-releaser` to:
1. Package the Helm chart.
2. Create a GitHub Release with the package.
3. Update the `index.yaml` for the Helm repository (typically hosted on GitHub Pages).

For full configuration options, please refer to the `values.yaml` file.