# SRE Assessment – Part 3: Autoscaling and Operations

Extend the inference service from Part 2 with a custom autoscaling controller, admission control
and a CI pipeline, then show that the system behaves correctly under failure.

Everything runs on the same EKS cluster (`hai-dev-external-use1-eks`) as Part 2, in your own
namespace. Start from your Part 2 solution (or from a working version provided by the interviewer).

## Tasks

### 1. Custom autoscaling controller
Write a controller in Python or Go that periodically queries Prometheus and changes the
Deployment's replica count through the Kubernetes client library. Do not use HPA or KEDA.

| Condition | Expected action |
|---|---|
| Average active requests per ready pod > 10 | Scale up |
| P95 latency > 500 ms under sustained load | Your choice; document the policy |
| Average active requests per ready pod < 2 for 60 seconds | Scale down |
| Replica bounds | Minimum 1, maximum 5 |
| Missing or stale metrics | Hold current capacity and log the reason |
| Kubernetes API failure | Retry with bounded backoff |
| Fluctuating traffic | No oscillation (use a cooldown) |
| Controller restart | Resume safely from current cluster state |

Suggested settings: poll every 10 s, cooldown 30 s. Thresholds must be configurable.

Also: log the reason for every scaling decision, handle zero ready pods, use namespace-scoped
RBAC, and include unit tests for the decision logic.

### 2. Admission control
Limit concurrent requests per pod (configurable, default 20). Reject the excess with HTTP `429`
and a `Retry-After` header. Release capacity on completion or failure. No unbounded queue.

### 3. CI
Create a GitHub Actions workflow that runs lint and unit tests, builds the images, and validates
the Kubernetes manifests and Helm charts without needing cluster access. The pipeline must fail
when validation fails. No cloud credentials are required.

## Scenarios to demonstrate

| Scenario | Expected result |
|---|---|
| Normal traffic | Valid predictions and observable metrics |
| Sustained traffic increase | Replica count increases automatically |
| Traffic stops | Replica count decreases after the configured window |
| Capacity exhausted | HTTP 429 with `Retry-After` |
| Inference pod deleted | Pod is replaced and the service recovers |
| Prometheus unavailable | No unsafe scaling decisions |
| Controller restarted | Resumes from current cluster state |
| Insufficient cluster resources | Explain the pending pods and the capacity limit |
| Fluctuating traffic | No uncontrolled oscillation |

## Extra credit (optional)

- Deploy the application with Terraform
- Secret management with Vault or OpenBao
- Grafana dashboards, NetworkPolicies, container vulnerability scanning
- Priority-aware admission or scheduling for multiple workload classes

## Deliverables

- Controller source and tests, manifests, RBAC and the CI workflow
- Load generator and the commands used to reproduce each scenario
- `README` covering architecture, assumptions and known limitations

Clean up everything you created in the cluster when you are done. Whatever you complete in the time available is fine; prioritize a working core. The session ends
with a discussion of your design choices, failure handling, and how you would adapt this for a
production cloud environment.
