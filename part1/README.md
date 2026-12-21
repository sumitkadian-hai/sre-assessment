# SRE Assessment – Part 1: Infrastructure

Deploy a containerized application to an existing EKS cluster, expose it over HTTPS through an
Application Load Balancer, and publish it under a DNS name.

## Environment

| Item | Value |
|---|---|
| AWS account | `267524938644` |
| Region | `us-east-1` |
| EKS cluster | `hai-dev-external-use1-eks` |
| ECR image | `267524938644.dkr.ecr.us-east-1.amazonaws.com/dev_external:http-echo-1.0.0` |
| Route53 hosted zone | `dev-external.hippocraticdev.com` (`Z04325922EG4WK9EN1DU9`) |
| ACM certificate | `*.dev-external.hippocraticdev.com` (us-east-1) |
| Ingress class | `alb` |
| ALB security group | `sg-0ca3ab43bd5000c58` (`http-echo-alb-candidate`) |

## Tasks

1. Deploy the ECR image to the cluster using a Helm chart.
2. Configure an internet-facing Application Load Balancer through the chart's Ingress.
   - Serve HTTPS using the existing ACM certificate.
   - Attach the security group `sg-0ca3ab43bd5000c58` to the ALB.
3. Configure health checks (readiness and liveness probes) and resource requests and limits.
4. Create the DNS record with Terraform: `<your-name>.dev-external.hippocraticdev.com`
   pointing to the ALB.
5. Verify the application is reachable over HTTPS.

## Expected result

```
$ curl https://<your-name>.dev-external.hippocraticdev.com/
hello from http-echo
```

HTTP status `200`, with a valid certificate.

## Deliverables

- Helm chart
- Terraform code for DNS
- `curl -v` output showing the expected response
- Short write-up of any problems you hit and how you resolved them

## Rules

- Use your own namespace and hostname.
- Do not modify other workloads or the cluster-wide controllers.
- Clean up what you created when you are done.
