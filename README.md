# DBVault – PostgreSQL Backup & Restore System

DBVault is an automated PostgreSQL backup and restore utility built using **Node.js, PostgreSQL CLI tools, Amazon S3, AWS IAM, and Terraform**.

It automates PostgreSQL database backups, securely stores SQL dumps in Amazon S3, manages backup retention, and allows developers to restore individual databases or multiple databases using simple CLI commands.

The project is designed to run on an AWS EC2 instance and uses an attached IAM role for secure access to S3.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Prerequisites](#4-prerequisites)
5. [EC2 Instance Setup](#5-ec2-instance-setup)
6. [PostgreSQL Setup](#6-postgresql-setup)
7. [AWS S3 Setup](#7-aws-s3-setup)
8. [IAM Role and Permissions](#8-iam-role-and-permissions)
9. [Terraform Infrastructure Setup](#9-terraform-infrastructure-setup)
10. [DBVault Application Setup](#10-dbvault-application-setup)
11. [Environment Configuration](#11-environment-configuration)
12. [Running DBVault](#12-running-dbvault)
13. [Backup Operations](#13-backup-operations)
14. [Restore Operations](#14-restore-operations)
15. [Automated Scheduling with PM2](#15-automated-scheduling-with-pm2)
16. [Backup Retention and S3 Lifecycle](#16-backup-retention-and-s3-lifecycle)
17. [Important Commands](#17-important-commands)
18. [Troubleshooting](#18-troubleshooting)
19. [Important Production Considerations](#19-important-production-considerations)
20. [Future Improvements](#20-future-improvements)

---

## 1. Project Overview

DBVault provides an automated backup mechanism for PostgreSQL databases.

The application supports:

- Automated backups at regular intervals.
- Manual backup of all configured databases.
- Manual backup of an individual database.
- Direct streaming of PostgreSQL dumps to Amazon S3.
- Daily backup snapshots.
- S3 versioning.
- S3 Object Lock protection for daily snapshots.
- Automated backup expiration through S3 lifecycle policies.
- Database restoration from S3.
- Infrastructure management using Terraform.

### Backup schedule

| Backup type | Frequency | S3 prefix | Retention |
|---|---|---|---|
| Regular backup | Every 15 minutes | `backups/` | 7 days |
| Daily backup | Every 24 hours | `daily/` | 30 days |

The daily scheduler currently uses an interval relative to application startup. It does not necessarily run at midnight.

---

## 2. Architecture

```text
                    EC2 INSTANCE
                         |
                         |
                  DBVault (Node.js)
                         |
              +----------+----------+
              |                     |
              v                     v
          Scheduler             CLI Commands
              |                     |
              +----------+----------+
                         |
                         v
                    PostgreSQL
                         |
                         v
                      pg_dump
                         |
                         v
                    SQL Stream
                         |
                         v
                  AWS SDK Upload
                         |
                         v
                    AMAZON S3
                         |
              +----------+----------+
              |                     |
              v                     v
          backups/                daily/
        Every 15 min           Every 24 hours
              |                     |
              +----------+----------+
                         |
                         v
                  RESTORE PROCESS
                         |
                         v
                  S3 GetObject
                         |
                         v
                       psql
                         |
                         v
                  PostgreSQL DB
```

### How it works

**Backup flow**

1. DBVault identifies the configured PostgreSQL databases.
2. It starts `pg_dump` as a child process.
3. PostgreSQL generates the SQL dump.
4. The dump is streamed directly to Amazon S3 using the AWS SDK.
5. Regular backups are stored under `backups/`.
6. Daily snapshots are stored under `daily/`.

**Restore flow**

1. The developer provides a database name and backup timestamp.
2. DBVault retrieves the corresponding SQL dump from S3.
3. The S3 response is streamed into `psql`.
4. PostgreSQL executes the SQL statements.
5. The database is recreated from the backup.

---

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Application runtime |
| PostgreSQL | Database |
| `pg_dump` | Database backup generation |
| `psql` | Database restoration |
| Amazon EC2 | Application and database hosting |
| Amazon S3 | Backup storage |
| AWS SDK | S3 upload and download operations |
| AWS IAM | Secure AWS access |
| Terraform | Infrastructure as Code |
| PM2 | Background process management |

---

## 4. Prerequisites

Before starting, make sure you have:

- An AWS account.
- An Ubuntu EC2 instance.
- SSH access to your EC2 instance.
- An installed PostgreSQL server or access to a PostgreSQL server.
- An AWS S3 bucket for backup storage.
- A separate S3 bucket for Terraform remote state.
- An IAM role attached to EC2 with the required S3 permissions.
- Node.js and npm.
- Terraform.
- PostgreSQL client utilities.

**Important:** This guide uses placeholders. Replace them with your own infrastructure values. Never commit credentials, passwords, private keys, or `.env` files to Git.

---

## 5. EC2 Instance Setup

Connect to your Ubuntu EC2 instance:

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_HOST
```

Update the operating system:

```bash
sudo apt update
sudo apt upgrade -y
```

Install essential utilities:

```bash
sudo apt install -y \
  curl \
  wget \
  git \
  unzip \
  ca-certificates \
  build-essential
```

### Install Node.js

Install an appropriate supported Node.js LTS release.

Verify the installation:

```bash
node --version
npm --version
```

### Install PM2

```bash
sudo npm install -g pm2
```

Verify:

```bash
pm2 --version
```

PM2 will be used to keep the DBVault scheduler running in the background.

---

## 6. PostgreSQL Setup

If PostgreSQL is not already installed, install it:

```bash
sudo apt install -y postgresql postgresql-client
```

Check PostgreSQL status:

```bash
sudo systemctl status postgresql
```

Start PostgreSQL if required:

```bash
sudo systemctl start postgresql
```

Enable automatic startup:

```bash
sudo systemctl enable postgresql
```

Check the installed PostgreSQL version:

```bash
psql --version
pg_dump --version
```

Both commands should be available.

### Configure PostgreSQL authentication

Access PostgreSQL:

```bash
sudo -u postgres psql
```

Set a password for the PostgreSQL user:

```sql
\password postgres
```

Exit:

```sql
\q
```

Test password authentication:

```bash
psql -h localhost \
  -p 5432 \
  -U postgres \
  -d postgres \
  -c "SELECT current_user, current_database();"
```

The command should successfully return the PostgreSQL user and database.

### Important

DBVault uses the configured PostgreSQL credentials to execute backups.

The configured database user must have sufficient permissions to dump all intended databases and restore them, including database creation and deletion when using the current `--create` restore strategy.

For simplicity, this project can use a PostgreSQL superuser in a controlled development environment. For production, consider a dedicated backup and restore role with carefully scoped privileges.

---

## 7. AWS S3 Setup

DBVault requires two separate S3 buckets.

| Bucket | Purpose |
|---|---|
| Backup bucket | Stores PostgreSQL SQL dumps |
| Terraform state bucket | Stores Terraform state remotely |

Do not use the same bucket for both purposes.

### A. Create the backup bucket

Create a dedicated S3 bucket for DBVault backups.

Enable Object Lock when creating the bucket.

Object Lock capability must be enabled at bucket creation. It cannot simply be added later to an ordinary existing bucket.

After creating the bucket, enable versioning.

Example:

```bash
aws s3api put-bucket-versioning \
  --bucket YOUR_BACKUP_BUCKET \
  --versioning-configuration Status=Enabled
```

Verify versioning:

```bash
aws s3api get-bucket-versioning \
  --bucket YOUR_BACKUP_BUCKET
```

Verify Object Lock:

```bash
aws s3api get-object-lock-configuration \
  --bucket YOUR_BACKUP_BUCKET
```

### B. Create the Terraform state bucket

Create a separate S3 bucket for Terraform state.

The backend bucket must exist before running `terraform init`.

Enable versioning and appropriate encryption for the state bucket. Restrict access to the people and roles that manage the infrastructure.

---

## 8. IAM Role and Permissions

The EC2 instance should access S3 through an attached IAM instance role.

Avoid storing permanent AWS access keys inside the application.

Attach a policy similar to the following to the EC2 role.

Replace `YOUR_BACKUP_BUCKET` with your own bucket name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::YOUR_BACKUP_BUCKET"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:AbortMultipartUpload",
        "s3:PutObjectRetention"
      ],
      "Resource": "arn:aws:s3:::YOUR_BACKUP_BUCKET/*"
    }
  ]
}
```

### Permission explanation

| Permission | Purpose |
|---|---|
| `s3:ListBucket` | Lists backup objects |
| `s3:PutObject` | Uploads database backups |
| `s3:GetObject` | Downloads backups for restoration |
| `s3:AbortMultipartUpload` | Aborts incomplete multipart uploads |
| `s3:PutObjectRetention` | Applies Object Lock retention |

If Terraform provisions infrastructure from the EC2 instance, the IAM role will also need the relevant permissions for the Terraform backend and infrastructure operations. Keep those permissions separate from the application's runtime permissions where possible.

### Verify AWS access from EC2

Install AWS CLI if it is not already installed.

Verify:

```bash
aws --version
```

Check the current AWS identity:

```bash
aws sts get-caller-identity
```

List the backup bucket:

```bash
aws s3 ls s3://YOUR_BACKUP_BUCKET/
```

Test uploading a file:

```bash
echo "DBVault S3 test" > test.txt

aws s3 cp test.txt \
  s3://YOUR_BACKUP_BUCKET/test.txt
```

Verify:

```bash
aws s3 ls s3://YOUR_BACKUP_BUCKET/
```

Clean up the test object when finished:

```bash
rm test.txt
```

If the test object was uploaded with Object Lock retention, it cannot be permanently deleted until its retention period expires.

---

## 9. Terraform Infrastructure Setup

Terraform manages the backup bucket configuration.

The infrastructure includes:

- S3 backup bucket.
- S3 versioning.
- S3 Object Lock capability.
- S3 lifecycle rules.

### Terraform backend configuration

Open the Terraform configuration file and configure your own remote state bucket.

Example:

```hcl
terraform {
  backend "s3" {
    bucket       = "YOUR_TERRAFORM_STATE_BUCKET"
    key          = "dbvault/terraform.tfstate"
    region       = "YOUR_AWS_REGION"
    use_lockfile = true
    encrypt      = true
  }

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "YOUR_AWS_REGION"
}
```

Use the same AWS region for the backend configuration as the region where your Terraform state bucket exists.

The `use_lockfile` option requires Terraform 1.10 or later.

### Backup bucket variable

```hcl
variable "db_vault_bucket" {
  type = string
}
```

The backup bucket name is supplied using:

```bash
export TF_VAR_db_vault_bucket="YOUR_BACKUP_BUCKET"
```

### S3 lifecycle configuration

The lifecycle rules automatically expire old backup objects and noncurrent versions.

```hcl
resource "aws_s3_bucket" "db_vault" {
  bucket              = var.db_vault_bucket
  object_lock_enabled = true
}

resource "aws_s3_bucket_versioning" "db_vault" {
  bucket = aws_s3_bucket.db_vault.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "db_vault" {
  bucket = aws_s3_bucket.db_vault.id

  depends_on = [
    aws_s3_bucket_versioning.db_vault
  ]

  rule {
    id     = "expire-15min-backups"
    status = "Enabled"

    filter {
      prefix = "backups/"
    }

    expiration {
      days = 7
    }

    noncurrent_version_expiration {
      noncurrent_days = 8
    }
  }

  rule {
    id     = "expire-daily-backups"
    status = "Enabled"

    filter {
      prefix = "daily/"
    }

    expiration {
      days = 30
    }

    noncurrent_version_expiration {
      noncurrent_days = 8
    }
  }
}
```

The application applies seven-day COMPLIANCE retention to daily backup copies.

The Terraform configuration enables Object Lock capability but does not configure default bucket-level retention.

### Initialize Terraform

From the Terraform configuration directory:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Review the infrastructure plan:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

Review the changes and confirm when prompted.

Verify Terraform-managed resources:

```bash
terraform state list
```

Expected resources include:

```text
aws_s3_bucket.db_vault
aws_s3_bucket_versioning.db_vault
aws_s3_bucket_lifecycle_configuration.db_vault
```

### Important: Existing S3 bucket

If you manually created the backup bucket before Terraform started managing it, import the existing resources instead of attempting to recreate them.

Example:

```bash
terraform import \
  aws_s3_bucket.db_vault \
  YOUR_BACKUP_BUCKET
```

```bash
terraform import \
  aws_s3_bucket_versioning.db_vault \
  YOUR_BACKUP_BUCKET
```

Then run:

```bash
terraform plan
terraform apply
```

Only import resources that already exist and correspond to the Terraform configuration.

---

## 10. DBVault Application Setup

Clone the project repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Move into the project:

```bash
cd DBVault
```

Install dependencies:

```bash
npm install
```

Review the project structure:

```bash
ls -la
```

The project should contain its application code, environment loader, Terraform configuration, and package configuration.

### Configure the database list

Open `app.js`.

The application maintains a list of databases that DBVault will back up.

Update this configuration to match the databases available in your own PostgreSQL instance.

For example:

```javascript
const databases = [
  "database_one",
  "database_two",
  "database_three"
];
```

Use the actual configuration structure already present in the repository; the example above is illustrative.

Make sure every configured database exists and can be accessed by the configured PostgreSQL user.

---

## 11. Environment Configuration

Create an environment file:

```bash
nano .env
```

Add the following configuration:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
PGPASSWORD=YOUR_POSTGRES_PASSWORD

TF_VAR_db_vault_bucket=YOUR_BACKUP_BUCKET
```

Replace the placeholders with your own values.

Save the file.

Restrict its permissions:

```bash
chmod 600 .env
```

### Important environment variables

| Variable | Description |
|---|---|
| `DB_HOST` | PostgreSQL server hostname |
| `DB_PORT` | PostgreSQL server port |
| `DB_USER` | PostgreSQL username |
| `PGPASSWORD` | PostgreSQL password |
| `TF_VAR_db_vault_bucket` | Terraform backup bucket variable |

The project's `env.sh` script loads environment configuration. Follow the repository's existing configuration flow when running application and Terraform commands.

### Protect environment files

Add the following to `.gitignore`:

```gitignore
.env
.env.*
!.env.example

node_modules/
```

Create an `.env.example` file containing only placeholders:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
PGPASSWORD=CHANGE_ME

TF_VAR_db_vault_bucket=CHANGE_ME
```

Never commit the actual `.env` file.

---

## 12. Running DBVault

After configuring PostgreSQL, AWS access, Terraform, and environment variables, test the application.

Start the DBVault scheduler:

```bash
dbvault
```

This starts the automated backup scheduler.

The scheduler performs:

- Regular backups every 15 minutes.
- Daily backup snapshots every 24 hours.

For manual operations, use the backup and restore commands described below.

---

## 13. Backup Operations

### A. Back up all configured databases

```bash
dbvault backup all
```

This creates backups for every database configured in the application.

Example output:

```text
[+] Backed up database_one@TIMESTAMP
[+] Backed up database_two@TIMESTAMP
[+] Backed up database_three@TIMESTAMP
```

### B. Back up one database

```bash
dbvault backup citymarket
```

Replace `citymarket` with the database name configured in your application.

### C. Verify S3 backup files

```bash
aws s3 ls s3://YOUR_BACKUP_BUCKET/backups/ \
  --recursive
```

Check daily snapshots:

```bash
aws s3 ls s3://YOUR_BACKUP_BUCKET/daily/ \
  --recursive
```

### D. Check backup file size

```bash
aws s3 ls s3://YOUR_BACKUP_BUCKET/backups/ \
  --recursive
```

Verify that backup files have nonzero sizes.

A successful-looking application message alone should not be considered proof of a valid backup. Inspect the uploaded objects and periodically perform restoration tests.

---

## 14. Restore Operations

DBVault supports restoring a specific database or all configured databases.

### A. Restore one database

```bash
dbvault restore citymarket@2026-12-16T15-31-53-699Z
```

Replace the database name and timestamp with the actual backup you want to restore.

### B. Restore all databases

```bash
dbvault restore all@2026-12-16T15-31-53-699Z
```

The timestamp identifies the backup snapshot to restore.

### Important: Restoration is destructive

The current DBVault backup uses `pg_dump` with:

```bash
--clean
--if-exists
--create
```

The resulting dump includes database drop and creation commands.

Therefore, restoring a database can:

1. Drop the existing database.
2. Recreate the database.
3. Restore its contents from the selected backup.

**Before restoration:**

- Stop applications that are writing to the target database.
- Confirm the database name.
- Confirm the backup timestamp.
- Verify that the selected backup exists in S3.
- Understand that changes made after that backup may be lost.
- Ensure you have a separate recovery point if needed.

Never run a restore command against a production database without understanding its impact and obtaining the necessary approval.

### Verify restored data

Connect to PostgreSQL:

```bash
psql -h localhost \
  -p 5432 \
  -U postgres \
  -d citymarket
```

List tables:

```sql
\dt
```

Check records:

```sql
SELECT COUNT(*) FROM messages;
```

Exit:

```sql
\q
```

A successful restore should be verified by checking application data, database objects, and application functionality.

---

## 15. Automated Scheduling with PM2

DBVault can run continuously using PM2.

Start the configured production process:

```bash
npm run prod
```

Check running processes:

```bash
pm2 list
```

View logs:

```bash
pm2 logs
```

View logs for a specific process:

```bash
pm2 logs YOUR_PROCESS_NAME
```

Restart the process:

```bash
pm2 restart YOUR_PROCESS_NAME
```

Stop the process:

```bash
pm2 stop YOUR_PROCESS_NAME
```

Delete the process:

```bash
pm2 delete YOUR_PROCESS_NAME
```

Save the process list:

```bash
pm2 save
```

Configure PM2 startup:

```bash
pm2 startup
```

Run the command generated by PM2, then save the process list again:

```bash
pm2 save
```

This allows PM2 to restore the configured process list after an EC2 reboot.

---

## 16. Backup Retention and S3 Lifecycle

DBVault uses S3 lifecycle management to control backup storage.

### Regular backups

```text
backups/
```

- Current objects expire after seven days.
- Noncurrent versions expire after eight noncurrent days.

### Daily backups

```text
daily/
```

- Current objects expire after 30 days.
- Noncurrent versions expire after eight noncurrent days.

### Object Lock

Daily backup copies receive seven-day COMPLIANCE retention.

During that period, the protected object versions cannot be permanently deleted.

### Important S3 versioning behavior

In a versioned bucket, expiration of a current object generally creates a delete marker. The old object version can remain until the noncurrent-version lifecycle rule makes it eligible for removal.

Object Lock can delay permanent deletion until the retention period has expired.

S3 lifecycle execution is asynchronous, so expiration does not necessarily happen at the exact moment the configured number of days is reached.

---

## 17. Important Commands

A quick reference for frequently used commands.

### Linux and application

| Command | Purpose |
|---|---|
| `sudo apt update` | Update package information |
| `node --version` | Check Node.js version |
| `npm install` | Install project dependencies |
| `npm run prod` | Start the configured production process |
| `pm2 list` | List PM2 processes |
| `pm2 logs` | View application logs |
| `chmod 600 .env` | Restrict environment file access |

### PostgreSQL

| Command | Purpose |
|---|---|
| `psql --version` | Check PostgreSQL client version |
| `pg_dump --version` | Check dump utility version |
| `sudo -u postgres psql` | Access PostgreSQL as the postgres OS user |
| `\l` | List databases |
| `\c database_name` | Connect to a database |
| `\dt` | List tables |
| `\du` | List PostgreSQL roles |
| `\q` | Exit psql |

### AWS CLI

| Command | Purpose |
|---|---|
| `aws --version` | Check AWS CLI version |
| `aws sts get-caller-identity` | Check active AWS identity |
| `aws s3 ls` | List accessible S3 buckets |
| `aws s3 ls s3://BUCKET/ --recursive` | List bucket objects |
| `aws s3 cp FILE s3://BUCKET/` | Upload a file |
| `aws s3 cp s3://BUCKET/FILE -` | Stream an S3 object to stdout |
| `aws s3api get-bucket-versioning --bucket BUCKET` | Check bucket versioning |

### Terraform

| Command | Purpose |
|---|---|
| `terraform init` | Initialize Terraform |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Apply infrastructure changes |
| `terraform destroy` | Destroy Terraform-managed resources |
| `terraform state list` | List managed resources |
| `terraform state show RESOURCE` | Inspect a resource |
| `terraform import RESOURCE ID` | Import an existing resource |

**Warning:** Do not casually run `terraform destroy` on production infrastructure. It may affect backup storage or other resources.

### DBVault

```bash
dbvault
```

Start the scheduler.

```bash
dbvault backup all
```

Back up all configured databases.

```bash
dbvault backup citymarket
```

Back up an individual database.

```bash
dbvault restore citymarket@TIMESTAMP
```

Restore one database.

```bash
dbvault restore all@TIMESTAMP
```

Restore all configured databases.

---

## 18. Troubleshooting

### Problem 1: PostgreSQL password authentication failed

Example:

```text
FATAL: password authentication failed for user "postgres"
```

Check:

- `DB_HOST`
- `DB_PORT`
- `DB_USER`
- `PGPASSWORD`

Test the connection manually:

```bash
psql -h localhost \
  -p 5432 \
  -U postgres \
  -d postgres \
  -c "SELECT current_user;"
```

If the command fails, resolve PostgreSQL authentication before running DBVault.

### Problem 2: AWS S3 AccessDenied

Example:

```text
AccessDenied
```

Check:

- Is the EC2 IAM role attached?
- Does the role have the required S3 permissions?
- Is the bucket name correct?
- Is the application using the expected AWS identity?
- Are bucket policies or other explicit denies blocking access?

Verify the AWS identity:

```bash
aws sts get-caller-identity
```

### Problem 3: NoSuchBucket

Example:

```text
NoSuchBucket
```

Check:

- The backup bucket exists.
- The bucket name is correct.
- The AWS account has access to it.
- The application is configured with the correct bucket variable.

### Problem 4: Backup objects have zero-byte sizes

A successful application log does not necessarily prove that a complete SQL dump was uploaded.

Check the objects:

```bash
aws s3 ls s3://YOUR_BACKUP_BUCKET/backups/ \
  --recursive
```

Investigate:

- `pg_dump` process errors.
- PostgreSQL authentication.
- Stream errors.
- AWS multipart upload errors.
- Child-process exit codes.

Do not rely on an incomplete or zero-byte backup for restoration.

### Problem 5: Terraform backend initialization fails

Check:

- The Terraform state bucket already exists.
- The bucket is accessible.
- The AWS identity has backend permissions.
- The configured state key is correct.
- The configured AWS region matches the state bucket's region.

Retry initialization when the configuration and permissions are correct:

```bash
terraform init
```

### Problem 6: Restore fails

Check:

- The selected backup exists.
- The timestamp matches the S3 backup directory.
- PostgreSQL authentication works.
- The PostgreSQL user has sufficient restore permissions.
- No application connections are blocking database recreation.
- The S3 object is readable.

---

## 19. Important Production Considerations

DBVault is a useful automated backup utility, but production deployments should account for the following limitations.

### 1. Restore is destructive

The current restore strategy drops and recreates the target database.

Always coordinate restoration with application downtime and data-loss expectations.

### 2. Verify backup integrity

A successful upload is not enough.

Check:

- Object size.
- PostgreSQL dump output.
- Child-process exit status.
- AWS upload completion.
- Actual restoration results.

### 3. Error propagation

The current bulk backup and restore operations handle individual database errors internally.

Because errors may be caught without being propagated to the top-level command, a bulk operation can potentially finish with a successful process exit status even when one or more databases failed.

Production monitoring should inspect per-database results and report partial failures explicitly.

### 4. Restore sequencing

The current restore flow terminates database connections before completing the S3 download and restore.

A failed download could therefore leave the database unavailable.

A stronger implementation should validate backup availability before disrupting the target database.

### 5. Scheduler reliability

The daily backup interval is relative to process startup.

If precise calendar scheduling, missed-run recovery, or multiple application instances are required, consider a dedicated scheduler or external orchestration mechanism.

### 6. Test recovery regularly

A backup that has never been restored is an unverified backup.

Schedule recovery tests in a separate environment and document the results.

---

## 20. Future Improvements

DBVault currently uses periodic SQL snapshots. As the database and application grow, a more advanced recovery architecture may become necessary.

### A. WAL – Write-Ahead Logging

PostgreSQL uses Write-Ahead Logging to record database changes before they are considered durable.

WAL records allow PostgreSQL to replay changes after restoring a base backup.

**When should we use WAL archiving?**

Use WAL archiving when periodic snapshots are not sufficient and the system needs more granular recovery.

For example, if losing the last 15 minutes of database changes is unacceptable, WAL archiving becomes an important consideration.

### B. PITR – Point-in-Time Recovery

Point-in-Time Recovery allows PostgreSQL to restore a database to a specific point in time by combining a base backup with the required WAL records.

Example:

```text
10:00 AM  -> Base backup
10:05 AM  -> Database changes
10:10 AM  -> Database changes
10:15 AM  -> Database changes
10:18 AM  -> Accidental deletion
10:20 AM  -> Recovery requested
```

With the necessary base backup and WAL archive, PostgreSQL can recover to a point before the accidental deletion.

**When should we use PITR?**

Use PITR when the business requires recovery to a precise time rather than simply restoring the most recent periodic snapshot.

### C. WAL-G

WAL-G is a backup and WAL archiving tool that supports PostgreSQL and cloud object storage such as Amazon S3.

It can help manage:

- Base backups.
- WAL archiving.
- Backup storage.
- Database restoration.
- Point-in-Time Recovery workflows.

**When should we use WAL-G?**

Consider WAL-G when:

- Database size becomes significantly larger.
- Periodic SQL dumps take too long.
- Recovery Point Objectives become stricter.
- Point-in-Time Recovery is required.
- Continuous WAL archival is needed.
- Database recovery becomes a critical production requirement.

DBVault's periodic SQL snapshots and WAL-G's physical backup/WAL archival approach solve related but different recovery problems. WAL-G would be an evolution of the recovery architecture, not simply a replacement for every DBVault feature.

### D. Amazon RDS – Managed PostgreSQL

Currently, DBVault is designed around self-managed PostgreSQL infrastructure.

In this architecture, the team is responsible for:

- PostgreSQL installation and configuration.
- Database upgrades.
- Server maintenance.
- Storage management.
- Backup and recovery configuration.
- Monitoring.
- Availability and operational reliability.

Amazon RDS for PostgreSQL provides a managed database service.

AWS handles much of the underlying database infrastructure management and offers features such as automated backups, snapshots, and point-in-time recovery, subject to configuration and service limits.

**When should we move to Amazon RDS?**

Consider migrating when:

- The application becomes business-critical.
- Database availability requirements increase.
- Database administration becomes operational overhead.
- Automated backups and managed recovery are needed.
- The team needs managed database maintenance.
- Scaling and operational reliability become more important than managing the database server directly.

### Possible future architecture

```text
                  APPLICATION
                       |
                       v
                   EC2 / ECS
                       |
                       v
                AMAZON RDS
                PostgreSQL
                       |
              +--------+--------+
              |                 |
              v                 v
        Automated Backups   WAL Archiving
              |                 |
              v                 v
             S3                S3
              |                 |
              +--------+--------+
                       |
                       v
                Recovery / PITR
```

Moving to RDS does not eliminate the need for a backup and recovery strategy. It changes which responsibilities AWS manages and which responsibilities remain with the application team.

---

## Conclusion

DBVault demonstrates how to build an automated PostgreSQL backup and restore system using Node.js and AWS infrastructure.

It brings together:

- PostgreSQL backup and restore operations.
- Direct SQL streaming to S3.
- S3 versioning and Object Lock.
- Automated lifecycle management.
- IAM-based AWS authentication.
- Terraform infrastructure management.
- PM2 process management.
- Practical database recovery testing.

The most important principle is that **a backup system is only reliable when its restoration process has been tested successfully**.

As the application grows, the recovery architecture can evolve from periodic SQL snapshots toward WAL archiving, Point-in-Time Recovery, WAL-G, and eventually a managed Amazon RDS PostgreSQL deployment.

---

## Security Checklist

Before making the repository public or deploying DBVault:

- [ ] Remove all actual passwords and credentials.
- [ ] Do not commit `.env` files.
- [ ] Use an EC2 IAM role instead of hardcoded AWS access keys.
- [ ] Use your own S3 bucket names.
- [ ] Use a separate Terraform state bucket.
- [ ] Restrict access to Terraform state.
- [ ] Enable S3 versioning.
- [ ] Configure Object Lock and retention appropriately.
- [ ] Verify S3 lifecycle policies.
- [ ] Test database restoration.
- [ ] Verify backup file sizes.
- [ ] Review IAM permissions for least privilege.
- [ ] Review restore commands before running them against production databases.

**DBVault – Automated PostgreSQL Backup & Restore.**