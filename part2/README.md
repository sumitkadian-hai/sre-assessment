# SRE Assessment – Part 2: Build and Deploy an Inference Service

Build a simple inference API in Python or Go, containerize it, and run it on the provided EKS
cluster with monitoring. No real AI model or GPU is needed; inference is simulated.

## Environment

| Item | Value |
|---|---|
| AWS account | `267524938644` |
| Region | `us-east-1` |
| EKS cluster | `hai-dev-external-use1-eks` |
| Container registry | ECR repository `dev_external` in the account above |
| Prometheus (use this one) | `http://prometheus-server.monitoring.svc.cluster.local` |

## Prerequisites

Install before the session: Docker, `kubectl`, `helm`, AWS CLI, Git, and Python or Go.
You may use Google and AI tools.

## Tasks

### 1. Cluster setup
- Create a dedicated namespace on the EKS cluster. Use your own name so it does not clash with others.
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
A Prometheus server is already installed on the cluster (see the Environment table). Use it; do not install your own. Make it scrape every pod of your service. Expose these metrics:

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

Clean up everything you created in the cluster when you are done.

Completing every item is not required. Prioritize a working core. After the exercise there is a
30–40 minute discussion about your implementation.
