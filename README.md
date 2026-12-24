# Kubernetes Metrics Server — Legacy Manifest Archive

**Kubernetes · YAML · Metrics API · RBAC**

Historical manifests for Kubernetes 1.7 and 1.8+ and a Docker build reference. Useful for studying the resource types involved in the metrics-server API aggregation architecture.

| Path | Purpose |
| --- | --- |
| [deploy/1.7](deploy/1.7) | Legacy APIService, RBAC and deployment examples |
| [deploy/1.8+](deploy/1.8+) | Historical later-generation APIService, RBAC and service examples |
| [deploy/docker](deploy/docker) | Historical container definition |

## Status

These are old manifests, not a current supported metrics-server installation. API versions, images and permissions need review; do not apply to a modern cluster as-is. Use the official [metrics-server project](https://github.com/kubernetes-sigs/metrics-server) for version-compatible installation guidance. No cluster resources have been created or runtime-tested.

## Attribution

Restored public fork of [metrics-server](https://github.com/shivarajkonnur45/metrics-server). Historical upstream contributors and commit history are retained. No independent authorship or production deployment is claimed.

[Engineering profile and project directory](https://github.com/shivarajknr1997-hub)
