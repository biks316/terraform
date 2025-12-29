# Django App on AWS ECS with Terraform

This Terraform configuration deploys a Django application on AWS ECS using Fargate, with VPC, ECR, ALB, and IAM roles.

## Prerequisites

- AWS CLI configured with appropriate permissions
- Terraform >= 1.5.0

## Usage

1. Initialize Terraform:
   ```bash
   terraform init
   ```

2. Plan the deployment:
   ```bash
   terraform plan
   ```

3. Apply the configuration:
   ```bash
   terraform apply
   ```

## Variables

- `aws_region`: AWS region (default: us-east-1)
- `vpc_cidr`: VPC CIDR block (default: 10.0.0.0/16)
- `public_subnets`: List of public subnet CIDRs
- `private_subnets`: List of private subnet CIDRs
- `availability_zones`: List of availability zones
- `app_name`: Application name (default: django-app)
- `container_port`: Container port (default: 8000)
- `desired_count`: Number of ECS tasks (default: 1)

## Outputs

- `vpc_id`: VPC ID
- `public_subnets`: Public subnet IDs
- `private_subnets`: Private subnet IDs
- `ecr_repository_url`: ECR repository URL
- `ecs_cluster_name`: ECS cluster name
- `ecs_service_name`: ECS service name
- `alb_dns_name`: ALB DNS name
- `alb_zone_id`: ALB zone ID

## Troubleshooting

- Ensure AWS credentials are configured.
- Check that the region has sufficient resources (e.g., Fargate capacity).
- Verify security groups allow necessary traffic.