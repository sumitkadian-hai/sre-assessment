# DevOps Assessment – Part 1: Infrastructure

Hands-on assessment covering Kubernetes, Helm, Terraform, AWS and troubleshooting.

## Scenario

Deploy a containerized web app to an existing EKS cluster, expose it over HTTPS through an
Application Load Balancer, and publish it under a DNS name. Something in the environment has been
deliberately misconfigured. Finding and fixing it is part of the assessment.

## Environment

| Item | Value |
|---|---|
| AWS account | `267524938644` |
| Region | `us-east-1` |
| EKS cluster | `hai-dev-external-use1-eks` |
| Container image | `267524938644.dkr.ecr.us-east-1.amazonaws.com/dev_external:http-echo-1.0.0` |
| Route53 hosted zone | `dev-external.hippocraticdev.com` (`Z04325922EG4WK9EN1DU9`, public) |
| ACM certificate | Issued, covers `*.dev-external.hippocraticdev.com` (us-east-1) |
| Ingress class | `alb` (AWS Load Balancer Controller is already installed) |
| ALB security group | `sg-0ca3ab43bd5000c58` (`http-echo-alb-candidate`) |

Image notes: `/http-echo` is the entrypoint and it takes flags (e.g. `-listen=:5678 -text="..."`).
It listens on TCP **5678**.

## Tasks

1. **Deploy with Helm.** Write a Helm chart that deploys the image to the cluster
   (Deployment + Service) in its own namespace.
2. **Ingress / ALB.** In the same chart, configure an Ingress that provisions an internet-facing
   Application Load Balancer with:
   - HTTPS (443) using the existing ACM certificate, and HTTP (80) redirecting to HTTPS
   - the dedicated security group **`sg-0ca3ab43bd5000c58`** attached to the ALB
   - target health checks configured
3. **Health checks, requests and limits.** Add readiness and liveness probes, and CPU/memory
   requests and limits for the container.
4. **DNS with Terraform.** Using Terraform (not the console), create a Route53 record for
   `<your-name>.dev-external.hippocraticdev.com` that points at the ALB.
5. **Verify.** `curl https://<your-name>.dev-external.hippocraticdev.com/` must return the
   expected response over valid HTTPS (certificate verifies, HTTP 200).

## Troubleshooting

The environment contains an intentional fault. If something does not work, diagnose it
systematically and fix it. Be ready to explain:

- what symptoms you saw and how you narrowed down the cause
- which tools and commands you used
- what the root cause was and how you fixed it

## Deliverables

- The Helm chart
- The Terraform code for DNS
- Evidence that the app works over HTTPS (e.g. `curl -v` output)
- A short write-up of the problem you found and how you resolved it

## Rules

- Use your own namespace and a unique hostname. Do not modify other workloads.
- Do not change the cluster-wide AWS Load Balancer Controller installation.
- Clean up what you created when you finish, except where told otherwise.
