# LAB-CICD-01

## Purpose
Practise an ECS Blue/Green application deployment with a
backward-compatible PostgreSQL database schema change.

## Planned architecture
- CloudFormation YAML for AWS infrastructure.
- Amazon ECR for container images.
- Amazon ECS with Fargate for application containers.
- Application Load Balancer for routing traffic.
- AWS CodeDeploy for Blue/Green releases.
- Amazon RDS PostgreSQL for customer records.
- Secrets Manager for database credentials.
- CloudWatch for logs and monitoring.

## Database change
The original application uses full_name.
The new application will use display_name.

We will add the new column, synchronize values, backfill existing
records, test the new application and switch traffic.
The old column will remain available during the rollback window.

## Project folders
- app: application code and Dockerfile.
- infrastructure: CloudFormation templates.
- migrations: versioned database-change scripts.
- scripts: build, deployment and verification scripts.
- tests: application and migration tests.
- docs: architecture, change request and operating instructions.

## Training constraints
Use the existing approved lab roles.
CodeBuild access is restricted in this training account.
Initial build and deployment commands will run from CloudShell.
Never commit passwords, access keys or secret values.

## Current status
Repository setup in progress. No lab infrastructure deployed.
