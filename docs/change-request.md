# LAB-CICD-01 Change Request

## Objective
Deploy a new application version on ECS using Blue/Green deployment.
Change the customer-name database field from full_name to display_name
without breaking the original application during cutover or rollback.

## Infrastructure
Use CloudFormation YAML to manage the lab infrastructure.
Use ECS Fargate, ECR, an Application Load Balancer,
CodeDeploy, RDS PostgreSQL, Secrets Manager and CloudWatch.
Reference existing approved lab IAM roles.

## Database migration approach
1. Add display_name while retaining full_name.
2. Keep writes through either column consistent.
3. Backfill existing records and validate the results.
4. Deploy and test the new application.
5. Switch traffic and monitor application behaviour.
6. Retain compatibility during the rollback window.
7. Remove the old column only in a separate approved change.

## Acceptance criteria
- The original application works after the additive schema change.
- The new application reads and writes customer records correctly.
- Continuous tests record no failed requests during cutover.
- Validation finds no lost updates or mismatched column values.
- Rollback preserves records written by the new version.
- No credentials are committed to Git.

## Training limitations
CodeBuild access is restricted.
Initial build and release steps are triggered from CloudShell.
This lab is not yet a fully automated Git-triggered CI/CD pipeline.
Availability and IAM choices will reflect the training account limits.

## Cleanup
Remove the disposable lab resources after testing.
Check for retained storage, snapshots, images and logs.
