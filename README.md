# HookRelay Infrastructure

AWS infrastructure and deployment automation for HookRelay.

Infrastructure is managed using AWS CloudFormation.

## AWS Region

Default region: `ap-south-1` (Mumbai)

## Repository Structure

```text
cloudformation/
  network.yaml

parameters/
  dev.json
```

## Network Architecture

The network stack provisions:

- One VPC
- Two public subnets
- Two private application subnets
- Two isolated database subnets
- Internet Gateway
- NAT Gateway(s)
- Public, private application, and database route tables

### Subnet responsibilities

| Subnet | Purpose |
|---|---|
| Public | Application Load Balancer and NAT |
| Private application | ECS API and worker |
| Isolated database | RDS PostgreSQL |

### NAT Gateway modes

- `Single`: One NAT Gateway shared by both application subnets. Intended for development.
- `PerAz`: One NAT Gateway in each Availability Zone. Better AZ isolation, with higher cost.
