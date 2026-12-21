# SRE Assessment – Part 2: Build and Deploy an Inference Service

Build a simple inference API in Python or Go, containerize it, and run it on a local Kubernetes
cluster with monitoring. No real AI model, GPU or cloud account is needed; inference is simulated.

## Prerequisites

Install before the session: Docker, `kubectl`, Git, one of Minikube / Kind / K3d, and Python or Go.
Recommended: 16 GB RAM and 4 CPU cores. You may use Google and AI tools.

## Tasks

### 1. Local cluster
- Create a reproducible local Kubernetes cluster and a dedicated namespace.
- Configure resource requests, limits and a namespace resource quota.

### 2. Inference API
Implement a REST API:

| Endpoint | Behavior |
|---|---|
| `POST /predict` | Validate input, simulate processing, return a prediction |
| `GET /health` | Liveness check |
| `GET /ready` | Readiness check |
| `GET /metrics` | Prometheus-format metrics |

Requirements:
- Processing delay is configurable.
- The response contains a deterministic prediction, request ID, processing duration and worker
  (pod) identity.
- Handles concurrent requests, validates input, logs in a structured format, and shuts down
  gracefully.

### 3. Container and deployment
- Build a Docker image that runs as a non-root user.
- Deploy with two replicas, a Service, readiness and liveness probes, resource limits, a ConfigMap
  and a sample Secret (no real credentials in Git).

### 4. Monitoring
Install Prometheus (locally or in the cluster) and scrape every pod. Expose these metrics:

| Metric | Type |
|---|---|
| `inference_requests_total` | Counter |
| `inference_request_duration_seconds` | Histogram |
| `inference_active_requests` | Gauge |
| `inference_errors_total` | Counter |
| `inference_rejected_requests_total` | Counter |

Show queries for request rate, error rate and P95 latency.

### 5. Load generator
Provide a repeatable script or tool that sends concurrent requests to the service.

## Expected result

- Valid predictions are returned for valid requests, and invalid input is rejected.
- Metrics are visible in Prometheus while the load generator runs.
- Deleting an inference pod results in a replacement pod and the service recovers.

## Deliverables

- Application source, Dockerfile, Kubernetes manifests and monitoring configuration
- Load generator and tests
- `README` with prerequisites, setup, test and cleanup commands, architecture and assumptions

Completing every item is not required. Prioritize a working core. After the exercise there is a
30–40 minute discussion about your implementation.
