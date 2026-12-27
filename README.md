# Helm Kubernetes Deployments

Examples for packaging and deploying Kubernetes workloads with Helm.

## Chart
The `charts/sample-app` chart demonstrates:
- Configurable Deployment replicas and container image
- Service exposure
- Resource requests and limits
- Health probes
- Helm values for environment-specific configuration

## Prerequisites
- Kubernetes cluster and kubectl
- Helm 3

## Install and validate
```bash
helm lint charts/sample-app
helm template sample-app charts/sample-app
helm upgrade --install sample-app charts/sample-app --namespace demo --create-namespace
kubectl rollout status deployment/sample-app -n demo
```

Review values and security settings before deploying to a production cluster.

## Author
Kedar Kulkarni · [GitHub](https://github.com/kedarkulkarni01)
