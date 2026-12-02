# RabbitMQ Helm Chart

A Helm chart for deploying RabbitMQ on Kubernetes with high availability and clustering support.

## Overview

RabbitMQ is an open source general-purpose message broker that is designed for consistent, highly-available messaging scenarios (both synchronous and asynchronous).

This chart deploys a RabbitMQ StatefulSet with:
- **Clustering enabled** for high availability
- **Persistent storage** for data durability
- **Management UI** for administrative tasks
- **Security** with non-root containers and pod security context
- **Kubernetes service discovery** for peer discovery

## Prerequisites

- Kubernetes 1.19+
- Helm 3.0+
- Persistent Volume provisioner (for data persistence)

## Installation

Add the Enfegra charts repository:

```bash
helm repo add enfegra https://github.com/enfegra/charts
helm repo update
```

Install the chart:

```bash
helm install my-rabbitmq enfegra/rabbitmq
```

Or with custom values:

```bash
helm install my-rabbitmq enfegra/rabbitmq -f values.yaml
```

## Configuration

The chart is configured via the `values.yaml` file. Below is a summary of the main configurable parameters:

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of RabbitMQ replicas | `3` |
| `image.repository` | RabbitMQ image repository | `enfegra/rabbitmq` |
| `image.tag` | RabbitMQ image tag | `4.4.1` |
| `auth.username` | RabbitMQ default username | `user` |
| `auth.password` | RabbitMQ default password | `""` (auto-generated) |
| `persistence.enabled` | Enable persistent storage | `true` |
| `persistence.size` | Size of persistent volume | `8Gi` |
| `persistence.storageClass` | Storage class name | `""` (default) |
| `resources.requests.cpu` | CPU request | `250m` |
| `resources.requests.memory` | Memory request | `256Mi` |
| `resources.limits.cpu` | CPU limit | `1000m` |
| `resources.limits.memory` | Memory limit | `512Mi` |
| `containerPorts.amqp` | AMQP port | `5672` |
| `containerPorts.manager` | Management UI port | `15672` |
| `clustering.enabled` | Enable clustering | `true` |
| `clustering.addressType` | Address type for clustering | `hostname` |

## Usage Examples

### Set a custom RabbitMQ password:

```bash
helm install my-rabbitmq enfegra/rabbitmq \
  --set auth.password=mypassword
```

### Use a different storage class:

```bash
helm install my-rabbitmq enfegra/rabbitmq \
  --set persistence.storageClass=fast-ssd
```

### Disable clustering:

```bash
helm install my-rabbitmq enfegra/rabbitmq \
  --set clustering.enabled=false \
  --set replicaCount=1
```

### Access the Management UI:

```bash
kubectl port-forward svc/my-rabbitmq 15672:15672
# Open http://localhost:15672
```

## Upgrading

To upgrade an existing release:

```bash
helm upgrade my-rabbitmq enfegra/rabbitmq -f values.yaml
```

## Uninstalling

To uninstall and delete the chart:

```bash
helm uninstall my-rabbitmq
```

## Notes

- RabbitMQ pods run as a non-root user (UID 1001)
- Termination grace period is set to 120 seconds to allow graceful shutdown
- The chart includes liveness and readiness probes for pod health checks
- Default authentication credentials should be changed in production

## Support

For issues and feature requests, please visit the [Enfegra charts repository](https://github.com/enfegra/charts).
