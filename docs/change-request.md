## Application and database technology

- Application: Java Servlets handling HTTP requests.
- Build: Maven compiles the application, runs automated tests, and
  packages the application as a WAR file.
- Application server: Apache Tomcat runs the WAR inside a Docker container.
- Database connectivity: JDBC with the Oracle JDBC driver.
- Database: Amazon RDS for Oracle 19c, Standard Edition Two,
  using the License Included model.
- Database credentials: stored in AWS Secrets Manager, not in Git.

## Deployment architecture

- Store the application container images in Amazon ECR.
- Run Blue and Green application versions on Amazon ECS Fargate.
- Route application traffic through an Application Load Balancer.
- Use CodeDeploy to coordinate application Blue/Green deployment.
- Both application versions connect to the same RDS Oracle database.
- Manage AWS infrastructure using CloudFormation.

## Database migration and rollback

Business requirement: transition the employees table from full_name
to display_name without breaking the old application during deployment.

1. Blue initially reads and writes full_name.
2. Add display_name while retaining full_name.
3. Introduce an Oracle trigger to synchronize the two columns.
   Define and test insert, update, null-value, and conflict behavior.
4. Backfill display_name for existing employee records.
5. Validate data consistency before deploying Green.
6. Deploy Green using display_name and test database reads and writes.
7. Shift application traffic to Green while monitoring errors.
8. Test application rollback to Blue, including records written by Green.
9. Remove full_name and synchronization only in a later controlled
   migration, after the rollback window closes and all dependencies
   on full_name have been removed.

Run schema migrations as controlled deployment steps, not automatically
during application-container startup. Review Oracle DDL locking and
implicit-commit behavior before executing migrations.

## Training-account configuration and constraints

- AWS Region: us-east-1.
- Proposed database instance: db.t3.small, Single-AZ.
- Initial storage: 20 GiB General Purpose SSD (gp2).
- Keep storage within the training-account limit of 100 GB.
- Disable Enhanced Monitoring as required by the training account.
- Keep the database private and restrict access to approved clients.
- Oracle is listed as supported in the Learner Lab instructions.
- Database creation permissions have not yet been verified by deployment.

## Cost and cleanup

- Planning estimate for database compute: USD 0.075 per hour.
  Reconfirm pricing before provisioning.
- Storage, secrets, applicable CPU credits, backups, and application
  infrastructure charges are additional.
- Create the database only when needed for integration testing.
- Delete lab resources after practice and check for retained snapshots,
  storage, secrets, logs, and container images.
- Ending the training session does not guarantee that RDS stops.
