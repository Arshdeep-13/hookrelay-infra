# HookRelay Infrastructure

AWS infrastructure and deployment automation for HookRelay.

Infrastructure is managed using AWS CloudFormation.

## AWS region

Default region: `ap-south-1` (Mumbai).

The integration environment uses the `int` environment suffix and stack names such as
`hookrelay-int-network`.

## Repository structure

```text
cloudformation/
  network.yaml
  security.yaml
  database.yaml
  ecr.yaml
  ecs.yaml
  alb.yaml
  api-service.yaml
  worker-service.yaml
  migration-task.yaml

parameters/
  int.json
  security-int.json
  database-int.json
  ecr-int.json
  ecs-int.json
  alb-int.json
  api-service-int.json
  worker-service-int.json
  migration-task-int.json
```

## Infrastructure stack dependencies

Create or update stacks in this dependency order:

1. **Network** — VPC, public subnets, private application subnets, isolated database subnets, IGW and NAT.
2. **Security** — ALB, API, worker, migration and database security groups.
3. **ECR** — private repositories for API, worker and migration images.
4. **ECS foundation** — cluster, task execution role, application task roles, load-balancer infrastructure role and log groups.
5. **Database** — private RDS PostgreSQL instance and subnet group.
6. **ALB** — public ALB, HTTP-to-HTTPS redirect, blue/green target groups and production listener rule.
7. **Migration task** — one-off Fargate task definition; it does not create a continuously running service.
8. **API service** — ECS-native blue/green deployment using the ALB target groups and production listener rule.
9. **Worker service** — ECS rolling deployment; no load balancer is required.

The API and worker services default to desired count zero to avoid starting Fargate tasks unintentionally. Set the desired count explicitly when launching the application.

The ALB template requires a valid ACM certificate ARN in `ap-south-1`. The runtime-secret ARN placeholders in parameter files must be replaced with actual Secrets Manager ARNs before deployment. Placeholder parameter values are intentionally invalid so they cannot be deployed accidentally.

## Network architecture

The network stack provisions one VPC with two Availability Zones:

| Subnet tier | AZ A | AZ B | Purpose |
|---|---|---|---|
| Public | `10.20.0.0/24` | `10.20.1.0/24` | ALB and NAT |
| Private application | `10.20.10.0/24` | `10.20.11.0/24` | ECS API, worker and one-off migration tasks |
| Isolated database | `10.20.20.0/24` | `10.20.21.0/24` | RDS PostgreSQL |

The database subnets have no default internet route.

### NAT Gateway modes

- `Single`: one NAT Gateway shared by both application subnets. Lower fixed cost; the second AZ uses cross-AZ NAT egress.
- `PerAz`: one NAT Gateway in each Availability Zone. Better AZ isolation, with higher fixed cost.

A NAT Gateway incurs hourly and data-processing charges. Delete the network stack when the environment is not in use if you want to avoid those charges.

## Deployment model

The application deployment pipeline will:

1. Build API, worker and migration container images from the same backend commit.
2. Push immutable `git-<commit-sha>` tags to ECR.
3. Update the one-off migration task definition and run it in private subnets.
4. Stop the pipeline if the migration task exits unsuccessfully.
5. Update the API service stack, triggering ECS-native blue/green deployment.
6. Update the worker service stack, triggering ECS rolling deployment.
7. Run post-deployment smoke checks.

Migrations must follow an expand-and-contract approach so the old and new application revisions can safely overlap during deployment.

## Cost and data safety

- ECS cluster, roles, task definitions and empty ECR repositories do not start Fargate compute.
- Fargate tasks incur charges only while running.
- ALB and NAT Gateways incur ongoing charges while provisioned.
- RDS incurs instance and storage charges while provisioned.
- The development RDS template uses a delete policy. Deleting that stack deletes its database data; create a manual snapshot first when the data must be retained.
- Do not deploy the complete stack set until all parameters, secret ARNs, domain and certificate dependencies have been reviewed.
