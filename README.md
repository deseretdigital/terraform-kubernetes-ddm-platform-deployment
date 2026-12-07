# Kubernetes Deployment

Creates a Kubernetes Deployment, Service, Secrets Store, Service Account, and Horizontal Pod Autoscaler in a Google Kubernetes Engine cluster.

## Usage

### Basic Configuration 

```hcl
module "ddm-platform-deployment" {
  source  = "deseretdigital/ddm-platform-deployment/kubernetes"
  version = "~> 2.0.0"

  # Required
  application_name    = {YOUR_APP_NAME}
  application_version = {YOUR_APP_VERSION}
  container_image     = {CONTAINER_IMAGE}
  gke_cluster_name    = {YOUR_CLUSTER_NAME}
  project             = {YOUR_GCP_PROJECT}

  
}
```
### Slow-starting services

For a service that takes a long time to start, set `startup_probe`. Kubernetes waits for it to succeed before running the liveness and readiness probes, so you can give startup plenty of time without delaying later health checks.

```hcl
module "ddm-platform-deployment" {
  # ...

  # Allow up to ~10 minutes (60 * 10s) to start. Omitted fields use the
  # defaults: path "/livez", port = container_port, period 10s, timeout 2s.
  startup_probe = {
    failure_threshold = 60
  }
}
```

Why not just raise `initial_delay_seconds`?

- **Liveness `initial_delay_seconds`** gives the process time to start before Kubernetes can restart it for failing liveness, but it also delays liveness checks on every pod start.
- **Readiness `initial_delay_seconds`** keeps the pod out of Service traffic while it starts, but won't stop liveness from restarting it.
- **`startup_probe`** covers startup on its own; readiness should then only indicate when the service can accept traffic.
