# AWS Step Functions Multi-EC2 POC Documentation

## Project Overview

**Project Name:** AWS Step Functions Multi-EC2 Parallel Job Execution POC  
**Version:** 1.0  
**Last Updated:** November 4, 2025  
**Estimated Completion Time:** 2-3 hours

---

## Table of Contents

1. [Introduction](#introduction)
2. [Architecture Overview](#architecture-overview)
3. [Prerequisites](#prerequisites)
4. [Component Details](#component-details)
5. [Implementation Steps](#implementation-steps)
6. [Testing & Verification](#testing--verification)
7. [Monitoring & Troubleshooting](#monitoring--troubleshooting)
8. [Cleanup Instructions](#cleanup-instructions)
9. [Appendix](#appendix)

---

## 1. Introduction

### 1.1 Purpose
This POC demonstrates an AWS serverless orchestration solution using Step Functions to execute jobs across multiple EC2 instances. The workflow implements parallel and sequential job execution patterns with intelligent job distribution.

### 1.2 Business Use Case
- Automated data processing pipelines
- Distributed batch job execution
- Multi-stage ETL workflows
- System health checks and reporting
- Database backup and validation processes

### 1.3 Key Features
✅ **Parallel Execution:** Multiple jobs run simultaneously  
✅ **Sequential Dependencies:** Jobs execute only after prerequisites complete  
✅ **Multi-Instance Distribution:** Workload distributed across 2 EC2 instances  
✅ **No SSH Required:** Uses AWS Systems Manager (SSM) for secure command execution  
✅ **Centralized Logging:** All outputs stored in S3  
✅ **Error Handling:** Built-in retry and failure mechanisms  

### 1.4 Workflow Pattern

```
PHASE 1: PARALLEL EXECUTION (3 Jobs)
├── Job 1 (EC2-A): Data Validation
├── Job 2 (EC2-B): Database Backup
└── Job 3 (EC2-A): System Health Check

PHASE 2: SEQUENTIAL EXECUTION (1 Job)
└── Job 4 (EC2-B): Aggregate Results

PHASE 3: PARALLEL EXECUTION (2 Jobs)
├── Job 5 (EC2-A): Send Report
└── Job 6 (EC2-B): Update Dashboard
```

---

## 2. Architecture Overview

### 2.1 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    AWS STEP FUNCTIONS                            │
│                 (Workflow Orchestration)                         │
└─────────────────────┬───────────────────────────────────────────┘
                      │
         ┌────────────┴────────────┐
         │   EventBridge (Optional)│
         │   Scheduled Triggers    │
         └────────────┬────────────┘
                      │
    ┌─────────────────┴─────────────────┐
    │         PARALLEL PHASE 1          │
    └─────────────────┬─────────────────┘
                      │
    ┌─────────────────┼─────────────────┐
    │                 │                 │
┌───▼────┐      ┌─────▼─────┐    ┌─────▼─────┐
│ EC2-A  │      │   EC2-B   │    │   EC2-A   │
│ Job 1  │      │   Job 2   │    │   Job 3   │
│ Data   │      │  Backup   │    │  Health   │
│ Valid. │      │    DB     │    │   Check   │
└───┬────┘      └─────┬─────┘    └─────┬─────┘
    │                 │                │
    └─────────────────┼────────────────┘
                      │
                      │ AWS SSM
                      │ (Command Execution)
                      │
                ┌─────▼─────┐
                │   EC2-B   │
                │   Job 4   │
                │ Aggregate │
                └─────┬─────┘
                      │
        ┌─────────────┴─────────────┐
        │     PARALLEL PHASE 2      │
        └─────────────┬─────────────┘
                      │
            ┌─────────┴─────────┐
            │                   │
       ┌────▼────┐         ┌────▼────┐
       │  EC2-A  │         │  EC2-B  │
       │  Job 5  │         │  Job 6  │
       │  Report │         │Dashboard│
       └────┬────┘         └────┬────┘
            │                   │
            └────────┬──────────┘
                     │
              ┌──────▼──────┐
              │  Amazon S3  │
              │   Outputs   │
              └─────────────┘
```

### 2.2 AWS Services Used

| Service | Purpose |
|---------|---------|
| **AWS Step Functions** | Workflow orchestration and state management |
| **EC2 (Amazon Linux 2023)** | Job execution workers (2 instances) |
| **AWS Systems Manager (SSM)** | Secure command execution without SSH |
| **Amazon S3** | Storage for scripts and job outputs |
| **IAM** | Access control and permissions |
| **CloudWatch Logs** | Centralized logging and monitoring |
| **EventBridge** | Optional scheduled triggers |

### 2.3 Job Distribution Matrix

| Job ID | Name | Assigned To | Phase | Duration |
|--------|------|-------------|-------|----------|
| Job 1 | Data Validation | EC2-A | Parallel Phase 1 | ~5 sec |
| Job 2 | Database Backup | EC2-B | Parallel Phase 1 | ~6 sec |
| Job 3 | Health Check | EC2-A | Parallel Phase 1 | ~4 sec |
| Job 4 | Aggregate Results | EC2-B | Sequential | ~5 sec |
| Job 5 | Send Report | EC2-A | Parallel Phase 2 | ~4 sec |
| Job 6 | Update Dashboard | EC2-B | Parallel Phase 2 | ~4 sec |

**Total Estimated Execution Time:** 45-60 seconds

---

## 3. Prerequisites

### 3.1 AWS Account Requirements
- Active AWS account with administrative access
- AWS CLI installed and configured
- Sufficient permissions to create:
  - EC2 instances
  - IAM roles and policies
  - S3 buckets
  - Step Functions state machines
  - SSM documents

### 3.2 Technical Requirements
- **Operating System:** Linux/macOS/Windows with WSL
- **AWS CLI Version:** 2.x or higher
- **bash:** Version 4.0 or higher
- **jq:** JSON processor (optional but recommended)
- **Basic Knowledge:**
  - AWS services fundamentals
  - Linux command line
  - JSON syntax
  - bash scripting

### 3.3 AWS CLI Configuration

```bash
# Configure AWS CLI
aws configure

# Verify configuration
aws sts get-caller-identity

# Check your default region
aws configure get region
```

### 3.4 Cost Estimation

| Resource | Estimated Cost |
|----------|----------------|
| 2 × t3.micro EC2 instances (1 hour) | $0.0208 |
| S3 storage (1 GB) | $0.023 |
| Step Functions executions (10 runs) | $0.025 |
| SSM commands | Free tier |
| **Total Estimated Cost** | **< $0.10** |

⚠️ **Note:** Remember to clean up resources after testing to avoid ongoing charges.

---

## 4. Component Details

### 4.1 EC2 Instance Configuration

**Instance Type:** t3.micro  
**AMI:** Amazon Linux 2023  
**IAM Role:** Attached for S3 and SSM access  
**Security Group:** No inbound rules (SSM uses outbound only)

**Worker Distribution:**
- **EC2-A (Primary Worker):** Executes Jobs 1, 3, 5
- **EC2-B (Secondary Worker):** Executes Jobs 2, 4, 6

### 4.2 Job Scripts Overview

#### Job 1: Data Validation
- **Purpose:** Validate data integrity and quality
- **Checks:** Format validation, schema checking, duplicate detection
- **Output:** Data quality score and validation report

#### Job 2: Database Backup
- **Purpose:** Create database snapshot
- **Process:** Connect to database, create backup, upload to S3
- **Output:** Backup confirmation with size and location

#### Job 3: System Health Check
- **Purpose:** Monitor system resources
- **Metrics:** CPU, memory, disk usage, network status
- **Output:** Health status report

#### Job 4: Aggregate Results
- **Purpose:** Combine outputs from Jobs 1-3
- **Process:** Download previous outputs, analyze, summarize
- **Output:** Consolidated summary report

#### Job 5: Send Report
- **Purpose:** Distribute execution report
- **Actions:** Generate PDF, send email, post to Slack
- **Output:** Notification confirmation

#### Job 6: Update Dashboard
- **Purpose:** Refresh monitoring dashboard
- **Actions:** Push metrics to CloudWatch, update Grafana
- **Output:** Dashboard update confirmation

### 4.3 IAM Roles and Permissions

#### Step Functions Role
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "states:*",
        "ssm:SendCommand",
        "ssm:GetCommandInvocation",
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

#### EC2 Role
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket",
        "ssm:UpdateInstanceInformation",
        "ssmmessages:*",
        "ec2messages:*",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## 5. Implementation Steps

### 5.1 Environment Setup

#### Step 1: Create Project Directory

```bash
# Create project directory
mkdir aws-stepfunctions-poc
cd aws-stepfunctions-poc

# Create subdirectories
mkdir -p scripts outputs configs

echo "Project directory structure created!"
```

#### Step 2: Set Environment Variables

```bash
# Create environment configuration file
cat > configs/env-config.sh <<'EOF'
#!/bin/bash

# Project Configuration
export PROJECT_NAME="multi-ec2-jobs"
export AWS_REGION=$(aws configure get region)
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# S3 Bucket Names
export INPUT_BUCKET="${PROJECT_NAME}-input"
export OUTPUT_BUCKET="${PROJECT_NAME}-output"

# IAM Role Names
export STEPFUNCTIONS_ROLE_NAME="MultiEC2StepFunctionsRole"
export EC2_ROLE_NAME="MultiEC2JobsRole"
export EC2_INSTANCE_PROFILE="MultiEC2JobsProfile"

# Resource Names
export STATE_MACHINE_NAME="MultiEC2JobsWorkflow"
export SSM_DOCUMENT_NAME="ExecuteMultiEC2Job"
export SECURITY_GROUP_NAME="multi-ec2-jobs-sg"

echo "Environment variables configured!"
echo "Region: $AWS_REGION"
echo "Account ID: $AWS_ACCOUNT_ID"
EOF

# Load environment variables
source configs/env-config.sh
```

### 5.2 IAM Roles Creation

#### Step 3: Create Step Functions IAM Role

```bash
# Create trust policy for Step Functions
cat > configs/stepfunctions-trust-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "states.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# Create the IAM role
aws iam create-role \
  --role-name $STEPFUNCTIONS_ROLE_NAME \
  --assume-role-policy-document file://configs/stepfunctions-trust-policy.json

# Attach managed policies
aws iam attach-role-policy \
  --role-name $STEPFUNCTIONS_ROLE_NAME \
  --policy-arn arn:aws:iam::aws:policy/AWSStepFunctionsFullAccess

aws iam attach-role-policy \
  --role-name $STEPFUNCTIONS_ROLE_NAME \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess

aws iam attach-role-policy \
  --role-name $STEPFUNCTIONS_ROLE_NAME \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMFullAccess

echo "✅ Step Functions IAM role created successfully!"
```

#### Step 4: Create EC2 IAM Role

```bash
# Create trust policy for EC2
cat > configs/ec2-trust-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# Create the IAM role
aws iam create-role \
  --role-name $EC2_ROLE_NAME \
  --assume-role-policy-document file://configs/ec2-trust-policy.json

# Attach managed policies
aws iam attach-role-policy \
  --role-name $EC2_ROLE_NAME \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess

aws iam attach-role-policy \
  --role-name $EC2_ROLE_NAME \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess

aws iam attach-role-policy \
  --role-name $EC2_ROLE_NAME \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

# Create instance profile
aws iam create-instance-profile \
  --instance-profile-name $EC2_INSTANCE_PROFILE

# Add role to instance profile
aws iam add-role-to-instance-profile \
  --instance-profile-name $EC2_INSTANCE_PROFILE \
  --role-name $EC2_ROLE_NAME

echo "✅ EC2 IAM role and instance profile created successfully!"

# Wait for IAM role propagation
echo "⏳ Waiting for IAM role propagation (30 seconds)..."
sleep 30
```

### 5.3 S3 Buckets Creation

#### Step 5: Create S3 Buckets

```bash
# Create input bucket for scripts
aws s3 mb s3://$INPUT_BUCKET

# Create output bucket for results
aws s3 mb s3://$OUTPUT_BUCKET

# Verify buckets created
aws s3 ls | grep $PROJECT_NAME

echo "✅ S3 buckets created successfully!"
```

### 5.4 Job Scripts Creation

#### Step 6: Create All Job Scripts

```bash
# Job 1: Data Validation (EC2-A)
cat > scripts/job1-data-validation.sh <<'EOF'
#!/bin/bash
OUTPUT_FILE=$1
EXECUTION_ID=$2
WORKER="EC2-A (Primary Worker)"

echo "========================================" > $OUTPUT_FILE
echo "JOB 1: DATA VALIDATION" >> $OUTPUT_FILE
echo "========================================" >> $OUTPUT_FILE
echo "Execution ID: $EXECUTION_ID" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
echo "Instance ID: $(ec2-metadata --instance-id | cut -d ' ' -f 2)" >> $OUTPUT_FILE
echo "Started at: $(date)" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE

echo "Validating data integrity..." >> $OUTPUT_FILE
sleep 5

echo "✓ Checking data format... PASSED" >> $OUTPUT_FILE
echo "✓ Validating schema... PASSED" >> $OUTPUT_FILE
echo "✓ Checking for duplicates... PASSED" >> $OUTPUT_FILE
echo "✓ Data quality score: 98%" >> $OUTPUT_FILE
echo "✓ Records processed: 10,000" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE
echo "Completed at: $(date)" >> $OUTPUT_FILE
echo "Status: SUCCESS" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
EOF

# Job 2: Backup Database (EC2-B)
cat > scripts/job2-backup-database.sh <<'EOF'
#!/bin/bash
OUTPUT_FILE=$1
EXECUTION_ID=$2
WORKER="EC2-B (Secondary Worker)"

echo "========================================" > $OUTPUT_FILE
echo "JOB 2: BACKUP DATABASE" >> $OUTPUT_FILE
echo "========================================" >> $OUTPUT_FILE
echo "Execution ID: $EXECUTION_ID" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
echo "Instance ID: $(ec2-metadata --instance-id | cut -d ' ' -f 2)" >> $OUTPUT_FILE
echo "Started at: $(date)" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE

echo "Performing database backup..." >> $OUTPUT_FILE
sleep 6

echo "✓ Connected to database" >> $OUTPUT_FILE
echo "✓ Creating snapshot..." >> $OUTPUT_FILE
echo "✓ Backup size: 2.5 GB" >> $OUTPUT_FILE
echo "✓ Backup location: s3://backups/db-$(date +%Y%m%d)" >> $OUTPUT_FILE
echo "✓ Tables backed up: 45" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE
echo "Completed at: $(date)" >> $OUTPUT_FILE
echo "Status: SUCCESS" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
EOF

# Job 3: Health Check (EC2-A)
cat > scripts/job3-health-check.sh <<'EOF'
#!/bin/bash
OUTPUT_FILE=$1
EXECUTION_ID=$2
WORKER="EC2-A (Primary Worker)"

echo "========================================" > $OUTPUT_FILE
echo "JOB 3: SYSTEM HEALTH CHECK" >> $OUTPUT_FILE
echo "========================================" >> $OUTPUT_FILE
echo "Execution ID: $EXECUTION_ID" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
echo "Instance ID: $(ec2-metadata --instance-id | cut -d ' ' -f 2)" >> $OUTPUT_FILE
echo "Started at: $(date)" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE

echo "Running system diagnostics..." >> $OUTPUT_FILE
sleep 4

echo "✓ CPU Usage: 45%" >> $OUTPUT_FILE
echo "✓ Memory Usage: 62%" >> $OUTPUT_FILE
echo "✓ Disk Usage: 38%" >> $OUTPUT_FILE
echo "✓ Network Status: Online" >> $OUTPUT_FILE
echo "✓ All services: Running" >> $OUTPUT_FILE
echo "✓ Uptime: 24 days" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE
echo "Completed at: $(date)" >> $OUTPUT_FILE
echo "Status: HEALTHY" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
EOF

# Job 4: Aggregate Results (EC2-B)
cat > scripts/job4-aggregate-results.sh <<'EOF'
#!/bin/bash
OUTPUT_FILE=$1
EXECUTION_ID=$2
WORKER="EC2-B (Secondary Worker)"

echo "========================================" > $OUTPUT_FILE
echo "JOB 4: AGGREGATE RESULTS" >> $OUTPUT_FILE
echo "========================================" >> $OUTPUT_FILE
echo "Execution ID: $EXECUTION_ID" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
echo "Instance ID: $(ec2-metadata --instance-id | cut -d ' ' -f 2)" >> $OUTPUT_FILE
echo "Started at: $(date)" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE

echo "Aggregating results from Jobs 1, 2, 3..." >> $OUTPUT_FILE
sleep 5

echo "" >> $OUTPUT_FILE
echo "AGGREGATED SUMMARY REPORT:" >> $OUTPUT_FILE
echo "-------------------------" >> $OUTPUT_FILE
echo "✓ Job 1 (EC2-A): Data Validation PASSED (98% quality)" >> $OUTPUT_FILE
echo "✓ Job 2 (EC2-B): Database Backup COMPLETED (2.5 GB)" >> $OUTPUT_FILE
echo "✓ Job 3 (EC2-A): System Health HEALTHY (All operational)" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE
echo "Overall Status: ALL CHECKS PASSED ✓" >> $OUTPUT_FILE
echo "Ready for final processing..." >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE
echo "Completed at: $(date)" >> $OUTPUT_FILE
echo "Status: SUCCESS" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
EOF

# Job 5: Send Report (EC2-A)
cat > scripts/job5-send-report.sh <<'EOF'
#!/bin/bash
OUTPUT_FILE=$1
EXECUTION_ID=$2
WORKER="EC2-A (Primary Worker)"

echo "========================================" > $OUTPUT_FILE
echo "JOB 5: SEND REPORT" >> $OUTPUT_FILE
echo "========================================" >> $OUTPUT_FILE
echo "Execution ID: $EXECUTION_ID" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
echo "Instance ID: $(ec2-metadata --instance-id | cut -d ' ' -f 2)" >> $OUTPUT_FILE
echo "Started at: $(date)" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE

echo "Generating and sending reports..." >> $OUTPUT_FILE
sleep 4

echo "✓ Report generated: execution-report-$(date +%Y%m%d).pdf" >> $OUTPUT_FILE
echo "✓ Email sent to: admin@company.com" >> $OUTPUT_FILE
echo "✓ Slack notification: Posted to #operations" >> $OUTPUT_FILE
echo "✓ Dashboard updated" >> $OUTPUT_FILE
echo "✓ Recipients: 5 stakeholders" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE
echo "Completed at: $(date)" >> $OUTPUT_FILE
echo "Status: SUCCESS" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
EOF

# Job 6: Update Dashboard (EC2-B)
cat > scripts/job6-update-dashboard.sh <<'EOF'
#!/bin/bash
OUTPUT_FILE=$1
EXECUTION_ID=$2
WORKER="EC2-B (Secondary Worker)"

echo "========================================" > $OUTPUT_FILE
echo "JOB 6: UPDATE DASHBOARD" >> $OUTPUT_FILE
echo "========================================" >> $OUTPUT_FILE
echo "Execution ID: $EXECUTION_ID" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
echo "Instance ID: $(ec2-metadata --instance-id | cut -d ' ' -f 2)" >> $OUTPUT_FILE
echo "Started at: $(date)" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE

echo "Updating monitoring dashboard..." >> $OUTPUT_FILE
sleep 4

echo "✓ Metrics pushed to CloudWatch" >> $OUTPUT_FILE
echo "✓ Grafana dashboard refreshed" >> $OUTPUT_FILE
echo "✓ Status board updated: ALL GREEN" >> $OUTPUT_FILE
echo "✓ Last execution: $(date)" >> $OUTPUT_FILE
echo "✓ Widgets updated: 12" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE
echo "Completed at: $(date)" >> $OUTPUT_FILE
echo "Status: SUCCESS" >> $OUTPUT_FILE
echo "Worker: $WORKER" >> $OUTPUT_FILE
EOF

# Make all scripts executable
chmod +x scripts/*.sh

echo "✅ All 6 job scripts created successfully!"
```

#### Step 7: Upload Scripts to S3

```bash
# Upload all scripts to S3
for script in scripts/job*.sh; do
  aws s3 cp $script s3://$INPUT_BUCKET/scripts/
  echo "Uploaded: $(basename $script)"
done

# Verify uploads
echo ""
echo "Scripts in S3:"
aws s3 ls s3://$INPUT_BUCKET/scripts/

echo "✅ All scripts uploaded to S3 successfully!"
```

### 5.5 EC2 Instances Setup

#### Step 8: Launch EC2 Instances

```bash
# Get default VPC and subnet
VPC_ID=$(aws ec2 describe-vpcs \
  --filters "Name=isDefault,Values=true" \
  --query "Vpcs[0].VpcId" \
  --output text)

SUBNET_ID=$(aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "Subnets[0].SubnetId" \
  --output text)

echo "VPC ID: $VPC_ID"
echo "Subnet ID: $SUBNET_ID"

# Create security group
SG_ID=$(aws ec2 create-security-group \
  --group-name $SECURITY_GROUP_NAME \
  --description "Security group for multi-EC2 jobs POC" \
  --vpc-id $VPC_ID \
  --output text --query 'GroupId')

echo "Security Group ID: $SG_ID"

# Launch EC2 Instance A (Primary Worker)
echo "Launching EC2 Instance A (Primary Worker)..."
INSTANCE_A_ID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --iam-instance-profile Name=$EC2_INSTANCE_PROFILE \
  --security-group-ids $SG_ID \
  --subnet-id $SUBNET_ID \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=Worker-A-Primary},{Key=Worker,Value=A},{Key=Project,Value=$PROJECT_NAME}]" \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "✅ Instance A ID: $INSTANCE_A_ID"

# Launch EC2 Instance B (Secondary Worker)
echo "Launching EC2 Instance B (Secondary Worker)..."
INSTANCE_B_ID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --iam-instance-profile Name=$EC2_INSTANCE_PROFILE \
  --security-group-ids $SG_ID \
  --subnet-id $SUBNET_ID \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=Worker-B-Secondary},{Key=Worker,Value=B},{Key=Project,Value=$PROJECT_NAME}]" \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "✅ Instance B ID: $INSTANCE_B_ID"

# Save instance IDs to file
cat > configs/instance-ids.txt <<EOF
INSTANCE_A_ID=$INSTANCE_A_ID
INSTANCE_B_ID=$INSTANCE_B_ID
SG_ID=$SG_ID
EOF

# Wait for instances to be running
echo ""
echo "⏳ Waiting for instances to be in running state..."
aws ec2 wait instance-running --instance-ids $INSTANCE_A_ID $INSTANCE_B_ID

echo "✅ Both instances are now running!"

# Wait for SSM agent to be ready
echo ""
echo "⏳ Waiting for SSM agent to be ready (60 seconds)..."
sleep 60

# Verify SSM connectivity
echo ""
echo "Verifying SSM connectivity..."
echo "Instance A:"
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_A_ID" \
  --query "InstanceInformationList[0].[InstanceId,PingStatus,PlatformName]" \
  --output table

echo "Instance B:"
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_B_ID" \
  --query "InstanceInformationList[0].[InstanceId,PingStatus,PlatformName]" \
  --output table

echo "✅ EC2 instances are ready for job execution!"
```

### 5.6 SSM Document Creation

#### Step 9: Create SSM Document for Job Execution

```bash
cat > configs/ssm-document.json <<'EOF'
{
  "schemaVersion": "2.2",
  "description": "Execute job script from S3 on specific EC2 instance",
  "parameters": {
    "scriptName": {
      "type": "String",
      "description": "Name of the script to execute"
    },
    "executionId": {
      "type": "String",
      "description": "Execution ID for tracking"
    },
    "inputBucket": {
      "type": "String",
      "description": "S3 bucket containing scripts"
    },
    "outputBucket": {
      "type": "String",
      "description": "S3 bucket for outputs"
    }
  },
  "mainSteps": [
    {
      "action": "aws:runShellScript",
      "name": "executeJob",
      "inputs": {
        "runCommand": [
          "#!/bin/bash",
          "set -e",
          "",
          "SCRIPT_NAME={{scriptName}}",
          "EXEC_ID={{executionId}}",
          "INPUT_BUCKET={{inputBucket}}",
          "OUTPUT_BUCKET={{outputBucket}}",
          "",
          "SCRIPT_PATH=/tmp/$SCRIPT_NAME",
          "OUTPUT_PATH=/tmp/output-$SCRIPT_NAME.txt",
          "",
          "echo \"[$(date)] Starting job: $SCRIPT_NAME\"",
          "echo \"[$(date)] Execution ID: $EXEC_ID\"",
          "echo \"[$(date)] Worker: $(ec2-metadata --instance-id | cut -d ' ' -f 2)\"",
          "",
          "echo \"[$(date)] Downloading script from S3...\"",
          "aws s3 cp s3://$INPUT_BUCKET/scripts/$SCRIPT_NAME $SCRIPT_PATH",
          "chmod +x $SCRIPT_PATH",
          "",
          "echo \"[$(date)] Executing script...\"",
          "$SCRIPT_PATH $OUTPUT_PATH $EXEC_ID",
          "",
          "echo \"[$(date)] Uploading results to S3...\"",
          "aws s3 cp $OUTPUT_PATH s3://$OUTPUT_BUCKET/$EXEC_ID/$SCRIPT_NAME-output.txt",
          "",
          "echo \"[$(date)] Job completed successfully!\""
        ]
      }
    }
  ]
}
EOF

# Create SSM document
aws ssm create-document \
  --name $SSM_DOCUMENT_NAME \
  --document-type "Command" \
  --content file://configs/ssm-document.json

echo "✅ SSM document created successfully!"
```

### 5.7 Step Functions State Machine Creation

#### Step 10: Create State Machine Definition

```bash
# Load instance IDs
source configs/instance-ids.txt

# Create state machine definition with instance IDs embedded
cat > configs/state-machine-definition.json <<EOF
{
  "Comment": "Multi-EC2 Parallel Jobs Workflow with Job Distribution",
  "StartAt": "InitializeExecution",
  "States": {
    "InitializeExecution": {
      "Type": "Pass",
      "Parameters": {
        "executionId.\$": "\$\$.Execution.Name",
        "instanceA": "$INSTANCE_A_ID",
        "instanceB": "$INSTANCE_B_ID",
        "inputBucket": "$INPUT_BUCKET",
        "outputBucket": "$OUTPUT_BUCKET",
        "startTime.\$": "\$\$.Execution.StartTime"
      },
      "Next": "ParallelPhase1"
    },
    
    "ParallelPhase1": {
      "Type": "Parallel",
      "Comment": "Jobs 1,3 on EC2-A | Job 2 on EC2-B",
      "Branches": [
        {
          "StartAt": "Job1_EC2A_DataValidation",
          "States": {
            "Job1_EC2A_DataValidation": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:sendCommand",
              "Parameters": {
                "DocumentName": "$SSM_DOCUMENT_NAME",
                "InstanceIds.\$": "States.Array(\$.instanceA)",
                "Parameters": {
                  "scriptName": ["job1-data-validation.sh"],
                  "executionId.\$": "States.Array(\$.executionId)",
                  "inputBucket.\$": "States.Array(\$.inputBucket)",
                  "outputBucket.\$": "States.Array(\$.outputBucket)"
                }
              },
              "ResultPath": "\$.job1Result",
              "Next": "WaitJob1"
            },
            "WaitJob1": {
              "Type": "Wait",
              "Seconds": 8,
              "Next": "CheckJob1Status"
            },
            "CheckJob1Status": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:getCommandInvocation",
              "Parameters": {
                "CommandId.\$": "\$.job1Result.Command.CommandId",
                "InstanceId.\$": "\$.instanceA"
              },
              "ResultPath": "\$.job1Status",
              "Next": "EvaluateJob1"
            },
            "EvaluateJob1": {
              "Type": "Choice",
              "Choices": [
                {
                  "Variable": "\$.job1Status.Status",
                  "StringEquals": "Success",
                  "Next": "Job1Complete"
                },
                {
                  "Or": [
                    {"Variable": "\$.job1Status.Status", "StringEquals": "InProgress"},
                    {"Variable": "\$.job1Status.Status", "StringEquals": "Pending"}
                  ],
                  "Next": "WaitJob1"
                }
              ],
              "Default": "Job1Failed"
            },
            "Job1Complete": {
              "Type": "Pass",
              "Parameters": {
                "jobName": "Job1_DataValidation",
                "worker": "EC2-A",
                "status": "SUCCESS"
              },
              "End": true
            },
            "Job1Failed": {
              "Type": "Fail",
              "Error": "Job1Failed",
              "Cause": "Data validation failed on EC2-A"
            }
          }
        },
        {
          "StartAt": "Job2_EC2B_BackupDatabase",
          "States": {
            "Job2_EC2B_BackupDatabase": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:sendCommand",
              "Parameters": {
                "DocumentName": "$SSM_DOCUMENT_NAME",
                "InstanceIds.\$": "States.Array(\$.instanceB)",
                "Parameters": {
                  "scriptName": ["job2-backup-database.sh"],
                  "executionId.\$": "States.Array(\$.executionId)",
                  "inputBucket.\$": "States.Array(\$.inputBucket)",
                  "outputBucket.\$": "States.Array(\$.outputBucket)"
                }
              },
              "ResultPath": "\$.job2Result",
              "Next": "WaitJob2"
            },
            "WaitJob2": {
              "Type": "Wait",
              "Seconds": 9,
              "Next": "CheckJob2Status"
            },
            "CheckJob2Status": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:getCommandInvocation",
              "Parameters": {
                "CommandId.\$": "\$.job2Result.Command.CommandId",
                "InstanceId.\$": "\$.instanceB"
              },
              "ResultPath": "\$.job2Status",
              "Next": "EvaluateJob2"
            },
            "EvaluateJob2": {
              "Type": "Choice",
              "Choices": [
                {
                  "Variable": "\$.job2Status.Status",
                  "StringEquals": "Success",
                  "Next": "Job2Complete"
                },
                {
                  "Or": [
                    {"Variable": "\$.job2Status.Status", "StringEquals": "InProgress"},
                    {"Variable": "\$.job2Status.Status", "StringEquals": "Pending"}
                  ],
                  "Next": "WaitJob2"
                }
              ],
              "Default": "Job2Failed"
            },
            "Job2Complete": {
              "Type": "Pass",
              "Parameters": {
                "jobName": "Job2_BackupDatabase",
                "worker": "EC2-B",
                "status": "SUCCESS"
              },
              "End": true
            },
            "Job2Failed": {
              "Type": "Fail",
              "Error": "Job2Failed",
              "Cause": "Database backup failed on EC2-B"
            }
          }
        },
        {
          "StartAt": "Job3_EC2A_HealthCheck",
          "States": {
            "Job3_EC2A_HealthCheck": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:sendCommand",
              "Parameters": {
                "DocumentName": "$SSM_DOCUMENT_NAME",
                "InstanceIds.\$": "States.Array(\$.instanceA)",
                "Parameters": {
                  "scriptName": ["job3-health-check.sh"],
                  "executionId.\$": "States.Array(\$.executionId)",
                  "inputBucket.\$": "States.Array(\$.inputBucket)",
                  "outputBucket.\$": "States.Array(\$.outputBucket)"
                }
              },
              "ResultPath": "\$.job3Result",
              "Next": "WaitJob3"
            },
            "WaitJob3": {
              "Type": "Wait",
              "Seconds": 7,
              "Next": "CheckJob3Status"
            },
            "CheckJob3Status": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:getCommandInvocation",
              "Parameters": {
                "CommandId.\$": "\$.job3Result.Command.CommandId",
                "InstanceId.\$": "\$.instanceA"
              },
              "ResultPath": "\$.job3Status",
              "Next": "EvaluateJob3"
            },
            "EvaluateJob3": {
              "Type": "Choice",
              "Choices": [
                {
                  "Variable": "\$.job3Status.Status",
                  "StringEquals": "Success",
                  "Next": "Job3Complete"
                },
                {
                  "Or": [
                    {"Variable": "\$.job3Status.Status", "StringEquals": "InProgress"},
                    {"Variable": "\$.job3Status.Status", "StringEquals": "Pending"}
                  ],
                  "Next": "WaitJob3"
                }
              ],
              "Default": "Job3Failed"
            },
            "Job3Complete": {
              "Type": "Pass",
              "Parameters": {
                "jobName": "Job3_HealthCheck",
                "worker": "EC2-A",
                "status": "SUCCESS"
              },
              "End": true
            },
            "Job3Failed": {
              "Type": "Fail",
              "Error": "Job3Failed",
              "Cause": "Health check failed on EC2-A"
            }
          }
        }
      ],
      "ResultPath": "\$.phase1Results",
      "Next": "Job4_EC2B_AggregateResults"
    },
    
    "Job4_EC2B_AggregateResults": {
      "Type": "Task",
      "Comment": "Sequential job on EC2-B after Phase 1",
      "Resource": "arn:aws:states:::aws-sdk:ssm:sendCommand",
      "Parameters": {
        "DocumentName": "$SSM_DOCUMENT_NAME",
        "InstanceIds.\$": "States.Array(\$.instanceB)",
        "Parameters": {
          "scriptName": ["job4-aggregate-results.sh"],
          "executionId.\$": "States.Array(\$.executionId)",
          "inputBucket.\$": "States.Array(\$.inputBucket)",
          "outputBucket.\$": "States.Array(\$.outputBucket)"
        }
      },
      "ResultPath": "\$.job4Result",
      "Next": "WaitJob4"
    },
    
    "WaitJob4": {
      "Type": "Wait",
      "Seconds": 8,
      "Next": "CheckJob4Status"
    },
    
    "CheckJob4Status": {
      "Type": "Task",
      "Resource": "arn:aws:states:::aws-sdk:ssm:getCommandInvocation",
      "Parameters": {
        "CommandId.\$": "\$.job4Result.Command.CommandId",
        "InstanceId.\$": "\$.instanceB"
      },
      "ResultPath": "\$.job4Status",
      "Next": "EvaluateJob4"
    },
    
    "EvaluateJob4": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "\$.job4Status.Status",
          "StringEquals": "Success",
          "Next": "ParallelPhase2"
        },
        {
          "Or": [
            {"Variable": "\$.job4Status.Status", "StringEquals": "InProgress"},
            {"Variable": "\$.job4Status.Status", "StringEquals": "Pending"}
          ],
          "Next": "WaitJob4"
        }
      ],
      "Default": "Job4Failed"
    },
    
    "Job4Failed": {
      "Type": "Fail",
      "Error": "Job4Failed",
      "Cause": "Aggregate results failed on EC2-B"
    },
    
    "ParallelPhase2": {
      "Type": "Parallel",
      "Comment": "Job 5 on EC2-A | Job 6 on EC2-B",
      "Branches": [
        {
          "StartAt": "Job5_EC2A_SendReport",
          "States": {
            "Job5_EC2A_SendReport": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:sendCommand",
              "Parameters": {
                "DocumentName": "$SSM_DOCUMENT_NAME",
                "InstanceIds.\$": "States.Array(\$.instanceA)",
                "Parameters": {
                  "scriptName": ["job5-send-report.sh"],
                  "executionId.\$": "States.Array(\$.executionId)",
                  "inputBucket.\$": "States.Array(\$.inputBucket)",
                  "outputBucket.\$": "States.Array(\$.outputBucket)"
                }
              },
              "ResultPath": "\$.job5Result",
              "Next": "WaitJob5"
            },
            "WaitJob5": {
              "Type": "Wait",
              "Seconds": 7,
              "Next": "CheckJob5Status"
            },
            "CheckJob5Status": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:getCommandInvocation",
              "Parameters": {
                "CommandId.\$": "\$.job5Result.Command.CommandId",
                "InstanceId.\$": "\$.instanceA"
              },
              "ResultPath": "\$.job5Status",
              "Next": "EvaluateJob5"
            },
            "EvaluateJob5": {
              "Type": "Choice",
              "Choices": [
                {
                  "Variable": "\$.job5Status.Status",
                  "StringEquals": "Success",
                  "Next": "Job5Complete"
                },
                {
                  "Or": [
                    {"Variable": "\$.job5Status.Status", "StringEquals": "InProgress"},
                    {"Variable": "\$.job5Status.Status", "StringEquals": "Pending"}
                  ],
                  "Next": "WaitJob5"
                }
              ],
              "Default": "Job5Failed"
            },
            "Job5Complete": {
              "Type": "Pass",
              "Parameters": {
                "jobName": "Job5_SendReport",
                "worker": "EC2-A",
                "status": "SUCCESS"
              },
              "End": true
            },
            "Job5Failed": {
              "Type": "Fail",
              "Error": "Job5Failed",
              "Cause": "Send report failed on EC2-A"
            }
          }
        },
        {
          "StartAt": "Job6_EC2B_UpdateDashboard",
          "States": {
            "Job6_EC2B_UpdateDashboard": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:sendCommand",
              "Parameters": {
                "DocumentName": "$SSM_DOCUMENT_NAME",
                "InstanceIds.\$": "States.Array(\$.instanceB)",
                "Parameters": {
                  "scriptName": ["job6-update-dashboard.sh"],
                  "executionId.\$": "States.Array(\$.executionId)",
                  "inputBucket.\$": "States.Array(\$.inputBucket)",
                  "outputBucket.\$": "States.Array(\$.outputBucket)"
                }
              },
              "ResultPath": "\$.job6Result",
              "Next": "WaitJob6"
            },
            "WaitJob6": {
              "Type": "Wait",
              "Seconds": 7,
              "Next": "CheckJob6Status"
            },
            "CheckJob6Status": {
              "Type": "Task",
              "Resource": "arn:aws:states:::aws-sdk:ssm:getCommandInvocation",
              "Parameters": {
                "CommandId.\$": "\$.job6Result.Command.CommandId",
                "InstanceId.\$": "\$.instanceB"
              },
              "ResultPath": "\$.job6Status",
              "Next": "EvaluateJob6"
            },
            "EvaluateJob6": {
              "Type": "Choice",
              "Choices": [
                {
                  "Variable": "\$.job6Status.Status",
                  "StringEquals": "Success",
                  "Next": "Job6Complete"
                },
                {
                  "Or": [
                    {"Variable": "\$.job6Status.Status", "StringEquals": "InProgress"},
                    {"Variable": "\$.job6Status.Status", "StringEquals": "Pending"}
                  ],
                  "Next": "WaitJob6"
                }
              ],
              "Default": "Job6Failed"
            },
            "Job6Complete": {
              "Type": "Pass",
              "Parameters": {
                "jobName": "Job6_UpdateDashboard",
                "worker": "EC2-B",
                "status": "SUCCESS"
              },
              "End": true
            },
            "Job6Failed": {
              "Type": "Fail",
              "Error": "Job6Failed",
              "Cause": "Update dashboard failed on EC2-B"
            }
          }
        }
      ],
      "ResultPath": "\$.phase2Results",
      "Next": "WorkflowComplete"
    },
    
    "WorkflowComplete": {
      "Type": "Pass",
      "Parameters": {
        "status": "SUCCESS",
        "message": "All jobs completed successfully across both EC2 instances!",
        "executionId.\$": "\$.executionId",
        "workers": {
          "ec2A": "$INSTANCE_A_ID",
          "ec2B": "$INSTANCE_B_ID"
        },
        "jobDistribution": {
          "ec2A": ["Job1", "Job3", "Job5"],
          "ec2B": ["Job2", "Job4", "Job6"]
        },
        "phase1Results.\$": "\$.phase1Results",
        "phase2Results.\$": "\$.phase2Results",
        "completedAt.\$": "\$\$.State.EnteredTime"
      },
      "End": true
    }
  }
}
EOF

# Get IAM role ARN
ROLE_ARN=$(aws iam get-role \
  --role-name $STEPFUNCTIONS_ROLE_NAME \
  --query 'Role.Arn' \
  --output text)

echo "IAM Role ARN: $ROLE_ARN"

# Create state machine
STATE_MACHINE_ARN=$(aws stepfunctions create-state-machine \
  --name $STATE_MACHINE_NAME \
  --definition file://configs/state-machine-definition.json \
  --role-arn $ROLE_ARN \
  --type "STANDARD" \
  --query 'stateMachineArn' \
  --output text)

# Save state machine ARN
echo "STATE_MACHINE_ARN=$STATE_MACHINE_ARN" >> configs/instance-ids.txt

echo "✅ Step Functions state machine created successfully!"
echo "State Machine ARN: $STATE_MACHINE_ARN"
```

---

## 6. Testing & Verification

### 6.1 Manual Execution Test

#### Step 11: Execute the Workflow

```bash
# Load environment variables
source configs/env-config.sh
source configs/instance-ids.txt

# Start execution
echo "🚀 Starting workflow execution..."

EXECUTION_ARN=$(aws stepfunctions start-execution \
  --state-machine-arn $STATE_MACHINE_ARN \
  --name "test-execution-$(date +%Y%m%d-%H%M%S)" \
  --query 'executionArn' \
  --output text)

echo "✅ Execution started!"
echo "Execution ARN: $EXECUTION_ARN"
echo ""
echo "📊 Job Distribution:"
echo "   EC2-A ($INSTANCE_A_ID): Jobs 1, 3, 5"
echo "   EC2-B ($INSTANCE_B_ID): Jobs 2, 4, 6"
echo ""

# Save execution ARN for monitoring
echo "EXECUTION_ARN=$EXECUTION_ARN" > configs/current-execution.txt
```

### 6.2 Monitoring Script

#### Step 12: Monitor Execution in Real-Time

```bash
cat > scripts/monitor-execution.sh <<'EOF'
#!/bin/bash

# Load configuration
if [ -f configs/current-execution.txt ]; then
  source configs/current-execution.txt
else
  echo "❌ No active execution found!"
  echo "Please run the workflow first."
  exit 1
fi

echo "🔍 Monitoring Execution"
echo "======================"
echo "Execution ARN: $EXECUTION_ARN"
echo ""

COUNTER=0
MAX_ITERATIONS=60

while [ $COUNTER -lt $MAX_ITERATIONS ]; do
  STATUS=$(aws stepfunctions describe-execution \
    --execution-arn $EXECUTION_ARN \
    --query 'status' \
    --output text)
  
  CURRENT_TIME=$(date '+%H:%M:%S')
  printf "[$CURRENT_TIME] [%2d/%2d] Status: %-12s\r" $((COUNTER+1)) $MAX_ITERATIONS "$STATUS"
  
  if [ "$STATUS" == "SUCCEEDED" ]; then
    echo ""
    echo ""
    echo "🎉 Workflow completed successfully!"
    
    # Get execution name
    EXEC_NAME=$(echo $EXECUTION_ARN | awk -F: '{print $NF}')
    
    echo ""
    echo "📥 Downloading job outputs..."
    mkdir -p outputs/$EXEC_NAME
    aws s3 sync s3://$OUTPUT_BUCKET/$EXEC_NAME/ outputs/$EXEC_NAME/
    
    echo ""
    echo "📊 Job Results Summary:"
    echo "======================"
    for i in {1..6}; do
      FILE=$(ls outputs/$EXEC_NAME/job${i}-*.txt 2>/dev/null | head -1)
      if [ -f "$FILE" ]; then
        JOB_NAME=$(grep "^JOB ${i}:" "$FILE" | head -1)
        WORKER=$(grep "^Worker:" "$FILE" | head -1 | cut -d: -f2)
        STATUS=$(grep "^Status:" "$FILE" | tail -1 | cut -d: -f2)
        echo "Job $i:$WORKER -$STATUS"
      fi
    done
    
    echo ""
    echo "✅ All outputs downloaded to: outputs/$EXEC_NAME/"
    exit 0
    
  elif [ "$STATUS" == "FAILED" ]; then
    echo ""
    echo ""
    echo "❌ Workflow failed!"
    aws stepfunctions describe-execution --execution-arn $EXECUTION_ARN
    exit 1
  fi
  
  COUNTER=$((COUNTER+1))
  sleep 5
done

echo ""
echo "⏱️  Monitoring timeout reached"
echo "Execution may still be running. Check manually:"
echo "aws stepfunctions describe-execution --execution-arn $EXECUTION_ARN"
EOF

chmod +x scripts/monitor-execution.sh

# Run the monitoring script
./scripts/monitor-execution.sh
```

### 6.3 Verification Script

#### Step 13: Verify Job Distribution

```bash
cat > scripts/verify-distribution.sh <<'EOF'
#!/bin/bash

source configs/env-config.sh
source configs/instance-ids.txt

# Get latest execution
EXEC_DIR=$(ls -t outputs/ | head -1)

if [ -z "$EXEC_DIR" ]; then
  echo "❌ No execution outputs found!"
  exit 1
fi

echo "🔍 Verifying Job Distribution for Execution: $EXEC_DIR"
echo "=========================================================="
echo ""

echo "Expected Distribution:"
echo "----------------------"
echo "EC2-A ($INSTANCE_A_ID): Jobs 1, 3, 5"
echo "EC2-B ($INSTANCE_B_ID): Jobs 2, 4, 6"
echo ""

echo "Actual Distribution:"
echo "--------------------"

ALL_CORRECT=true

for job in {1..6}; do
  FILE=$(ls outputs/$EXEC_DIR/job${job}-*.txt 2>/dev/null | head -1)
  
  if [ -f "$FILE" ]; then
    JOB_TITLE=$(grep "^JOB ${job}:" "$FILE" | sed 's/^JOB [0-9]*: //')
    WORKER=$(grep "^Worker:" "$FILE" | head -1 | sed 's/^Worker: //')
    INSTANCE=$(grep "^Instance ID:" "$FILE" | sed 's/^Instance ID: //')
    STATUS=$(grep "^Status:" "$FILE" | tail -1 | sed 's/^Status: //')
    
    # Verify correct distribution
    EXPECTED_WORKER=""
    case $job in
      1|3|5) EXPECTED_WORKER="EC2-A"
             EXPECTED_INSTANCE=$INSTANCE_A_ID ;;
      2|4|6) EXPECTED_WORKER="EC2-B"
             EXPECTED_INSTANCE=$INSTANCE_B_ID ;;
    esac
    
    if [[ "$WORKER" == *"$EXPECTED_WORKER"* ]] && [ "$INSTANCE" == "$EXPECTED_INSTANCE" ]; then
      echo "✅ Job $job: $JOB_TITLE"
      echo "   Worker: $WORKER (Correct)"
      echo "   Instance: $INSTANCE"
      echo "   Status: $STATUS"
    else
      echo "❌ Job $job: $JOB_TITLE"
      echo "   Worker: $WORKER (Expected: $EXPECTED_WORKER)"
      echo "   Instance: $INSTANCE (Expected: $EXPECTED_INSTANCE)"
      echo "   Status: $STATUS"
      ALL_CORRECT=false
    fi
    echo ""
  else
    echo "❌ Job $job: Output file not found!"
    ALL_CORRECT=false
    echo ""
  fi
done

if [ "$ALL_CORRECT" = true ]; then
  echo "🎉 SUCCESS: All jobs executed on correct EC2 instances!"
else
  echo "⚠️  WARNING: Some jobs may have executed on incorrect instances!"
fi
EOF

chmod +x scripts/verify-distribution.sh

# Run verification
./scripts/verify-distribution.sh
```

### 6.4 Automated Test Suite

#### Step 14: Complete Test Script

```bash
cat > scripts/run-complete-test.sh <<'EOF'
#!/bin/bash

echo "╔════════════════════════════════════════════════════════════╗"
echo "║   AWS Step Functions Multi-EC2 POC - Complete Test Suite   ║"
echo "╚════════════════════════════════════════════════════════════╝"
echo ""

# Load configuration
source configs/env-config.sh
source configs/instance-ids.txt

# Test 1: Verify Prerequisites
echo "📋 Test 1: Verifying Prerequisites"
echo "===================================="

echo -n "Checking AWS CLI... "
if command -v aws &> /dev/null; then
  echo "✅ Installed"
else
  echo "❌ Not found"
  exit 1
fi

echo -n "Checking AWS credentials... "
if aws sts get-caller-identity &> /dev/null; then
  echo "✅ Valid"
else
  echo "❌ Invalid"
  exit 1
fi

echo -n "Checking S3 buckets... "
if aws s3 ls s3://$INPUT_BUCKET &> /dev/null && aws s3 ls s3://$OUTPUT_BUCKET &> /dev/null; then
  echo "✅ Exist"
else
  echo "❌ Missing"
  exit 1
fi

echo -n "Checking EC2 instances... "
INSTANCE_A_STATUS=$(aws ec2 describe-instances --instance-ids $INSTANCE_A_ID --query 'Reservations[0].Instances[0].State.Name' --output text)
INSTANCE_B_STATUS=$(aws ec2 describe-instances --instance-ids $INSTANCE_B_ID --query 'Reservations[0].Instances[0].State.Name' --output text)
if [ "$INSTANCE_A_STATUS" == "running" ] && [ "$INSTANCE_B_STATUS" == "running" ]; then
  echo "✅ Running"
else
  echo "❌ Not running (A: $INSTANCE_A_STATUS, B: $INSTANCE_B_STATUS)"
  exit 1
fi

echo -n "Checking SSM connectivity... "
SSM_A=$(aws ssm describe-instance-information --filters "Key=InstanceIds,Values=$INSTANCE_A_ID" --query 'InstanceInformationList[0].PingStatus' --output text)
SSM_B=$(aws ssm describe-instance-information --filters "Key=InstanceIds,Values=$INSTANCE_B_ID" --query 'InstanceInformationList[0].PingStatus' --output text)
if [ "$SSM_A" == "Online" ] && [ "$SSM_B" == "Online" ]; then
  echo "✅ Connected"
else
  echo "⚠️  Waiting for SSM (A: $SSM_A, B: $SSM_B)"
  echo "   Retrying in 30 seconds..."
  sleep 30
fi

echo ""

# Test 2: Execute Workflow
echo "🚀 Test 2: Executing Workflow"
echo "=============================="

EXECUTION_ARN=$(aws stepfunctions start-execution \
  --state-machine-arn $STATE_MACHINE_ARN \
  --name "automated-test-$(date +%Y%m%d-%H%M%S)" \
  --query 'executionArn' \
  --output text)

echo "✅ Execution started: $EXECUTION_ARN"
EXEC_NAME=$(echo $EXECUTION_ARN | awk -F: '{print $NF}')
echo ""

# Test 3: Monitor Execution
echo "⏱️  Test 3: Monitoring Execution (max 2 minutes)"
echo "================================================"

for i in {1..24}; do
  STATUS=$(aws stepfunctions describe-execution \
    --execution-arn $EXECUTION_ARN \
    --query 'status' \
    --output text)
  
  printf "[%2d/24] Status: %-12s\r" $i "$STATUS"
  
  if [ "$STATUS" == "SUCCEEDED" ]; then
    echo ""
    echo "✅ Execution completed successfully!"
    break
  elif [ "$STATUS" == "FAILED" ]; then
    echo ""
    echo "❌ Execution failed!"
    aws stepfunctions describe-execution --execution-arn $EXECUTION_ARN
    exit 1
  fi
  
  sleep 5
done

echo ""

# Test 4: Download and Verify Outputs
echo "📥 Test 4: Downloading Outputs"
echo "==============================="

mkdir -p outputs/$EXEC_NAME
aws s3 sync s3://$OUTPUT_BUCKET/$EXEC_NAME/ outputs/$EXEC_NAME/ --quiet

echo "✅ Downloaded outputs to: outputs/$EXEC_NAME/"
echo ""

# Test 5: Verify Job Distribution
echo "🔍 Test 5: Verifying Job Distribution"
echo "======================================"

ALL_JOBS_CORRECT=true

for job in {1..6}; do
  FILE=$(ls outputs/$EXEC_NAME/job${job}-*.txt 2>/dev/null | head -1)
  
  if [ -f "$FILE" ]; then
    INSTANCE=$(grep "^Instance ID:" "$FILE" | sed 's/^Instance ID: //')
    
    case $job in
      1|3|5) EXPECTED=$INSTANCE_A_ID ;;
      2|4|6) EXPECTED=$INSTANCE_B_ID ;;
    esac
    
    if [ "$INSTANCE" == "$EXPECTED" ]; then
      echo "✅ Job $job executed on correct instance"
    else
      echo "❌ Job $job executed on wrong instance!"
      ALL_JOBS_CORRECT=false
    fi
  else
    echo "❌ Job $job output file missing!"
    ALL_JOBS_CORRECT=false
  fi
done

echo ""

# Final Results
echo "╔════════════════════════════════════════════════════════════╗"
echo "║                      TEST RESULTS                          ║"
echo "╚════════════════════════════════════════════════════════════╝"
echo ""

if [ "$ALL_JOBS_CORRECT" = true ]; then
  echo "✅ All tests PASSED!"
  echo ""
  echo "Summary:"
  echo "--------"
  echo "• Prerequisites: ✅ Verified"
  echo "• Workflow Execution: ✅ Successful"
  echo "• Job Distribution: ✅ Correct"
  echo "• Outputs: ✅ Downloaded"
  echo ""
  echo "Execution Details:"
  echo "------------------"
  echo "Execution ARN: $EXECUTION_ARN"
  echo "Outputs Location: outputs/$EXEC_NAME/"
  echo ""
  echo "View in AWS Console:"
  REGION=$(aws configure get region)
  echo "https://console.aws.amazon.com/states/home?region=$REGION#/executions/details/$EXECUTION_ARN"
  exit 0
else
  echo "❌ Some tests FAILED!"
  echo "Please review the logs above for details."
  exit 1
fi
EOF

chmod +x scripts/run-complete-test.sh

# Run the complete test
./scripts/run-complete-test.sh
```

---

## 7. Monitoring & Troubleshooting

### 7.1 Useful AWS CLI Commands

```bash
# View all executions
aws stepfunctions list-executions \
  --state-machine-arn $STATE_MACHINE_ARN \
  --max-results 10

# Get execution details
aws stepfunctions describe-execution \
  --execution-arn <execution-arn>

# View execution history
aws stepfunctions get-execution-history \
  --execution-arn <execution-arn> \
  --max-results 100

# Check EC2 instance status
aws ec2 describe-instances \
  --instance-ids $INSTANCE_A_ID $INSTANCE_B_ID \
  --query 'Reservations[].Instances[].[InstanceId,State.Name,PrivateIpAddress]' \
  --output table

# Check SSM agent status
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_A_ID,$INSTANCE_B_ID" \
  --query 'InstanceInformationList[].[InstanceId,PingStatus,LastPingDateTime]' \
  --output table

# View SSM command history
aws ssm list-commands \
  --instance-id $INSTANCE_A_ID \
  --max-results 10

# List S3 outputs
aws s3 ls s3://$OUTPUT_BUCKET/ --recursive

# Download specific job output
aws s3 cp s3://$OUTPUT_BUCKET/<execution-id>/job1-data-validation.sh-output.txt -
```

### 7.2 Common Issues and Solutions

#### Issue 1: SSM Agent Not Connected

**Symptoms:**
- Error: "InvalidInstanceId" when executing workflow
- SSM status shows "Offline" or not found

**Solution:**
```bash
# Wait for SSM agent to initialize
sleep 60

# Restart SSM agent (via AWS Console Systems Manager > Fleet Manager)
# Or recreate instances if persistent
```

#### Issue 2: IAM Permission Errors

**Symptoms:**
- AccessDenied errors in Step Functions
- Jobs fail to download scripts from S3

**Solution:**
```bash
# Verify IAM role policies
aws iam list-attached-role-policies --role-name $EC2_ROLE_NAME
aws iam list-attached-role-policies --role-name $STEPFUNCTIONS_ROLE_NAME

# Reattach policies if needed
aws iam attach-role-policy \
  --role-name $EC2_ROLE_NAME \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
```

#### Issue 3: Job Timeout

**Symptoms:**
- Jobs remain in "InProgress" status indefinitely
- Workflow takes longer than expected

**Solution:**
```bash
# Check EC2 instance health
aws ec2 describe-instance-status --instance-ids $INSTANCE_A_ID $INSTANCE_B_ID

# Connect to instance via Session Manager
aws ssm start-session --target $INSTANCE_A_ID

# Check logs on instance
tail -f /var/log/amazon/ssm/amazon-ssm-agent.log
```

#### Issue 4: S3 Upload Failures

**Symptoms:**
- Jobs execute but outputs not in S3
- "Unable to upload" errors in SSM logs

**Solution:**
```bash
# Verify S3 bucket permissions
aws s3api get-bucket-policy --bucket $OUTPUT_BUCKET

# Test S3 write from EC2
aws ssm send-command \
  --instance-ids $INSTANCE_A_ID \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["echo test > /tmp/test.txt && aws s3 cp /tmp/test.txt s3://'$OUTPUT_BUCKET'/test.txt"]'
```

### 7.3 Debugging Checklist

- [ ] AWS CLI configured correctly
- [ ] IAM roles have proper permissions
- [ ] EC2 instances are running
- [ ] SSM agent is online
- [ ] S3 buckets exist and are accessible
- [ ] Scripts are uploaded to S3
- [ ] State machine definition is valid
- [ ] Instance IDs are correct in state machine
- [ ] Network connectivity is working
- [ ] No service quotas exceeded

---

## 8. Cleanup Instructions

### 8.1 Automated Cleanup Script

```bash
cat > scripts/cleanup-all-resources.sh <<'EOF'
#!/bin/bash

echo "╔════════════════════════════════════════════════════════════╗"
echo "║        AWS Step Functions Multi-EC2 POC - CLEANUP          ║"
echo "╚════════════════════════════════════════════════════════════╝"
echo ""
echo "⚠️  WARNING: This will delete ALL resources created for this POC!"
echo ""
read -p "Are you sure you want to continue? (yes/no): " CONFIRM

if [ "$CONFIRM" != "yes" ]; then
  echo "Cleanup cancelled."
  exit 0
fi

echo ""
echo "🧹 Starting cleanup process..."
echo ""

# Load configuration
if [ -f configs/env-config.sh ]; then
  source configs/env-config.sh
fi

if [ -f configs/instance-ids.txt ]; then
  source configs/instance-ids.txt
fi

# Step 1: Delete Step Functions State Machine
echo "1️⃣  Deleting Step Functions state machine..."
if [ ! -z "$STATE_MACHINE_ARN" ]; then
  aws stepfunctions delete-state-machine --state-machine-arn $STATE_MACHINE_ARN 2>/dev/null
  echo "   ✅ State machine deleted"
else
  # Try to find it by name
  STATE_MACHINE_ARN=$(aws stepfunctions list-state-machines \
    --query "stateMachines[?name=='$STATE_MACHINE_NAME'].stateMachineArn" \
    --output text)
  if [ ! -z "$STATE_MACHINE_ARN" ] && [ "$STATE_MACHINE_ARN" != "None" ]; then
    aws stepfunctions delete-state-machine --state-machine-arn $STATE_MACHINE_ARN 2>/dev/null
    echo "   ✅ State machine deleted"
  else
    echo "   ⏭️  State machine not found (may already be deleted)"
  fi
fi

# Step 2: Terminate EC2 Instances
echo ""
echo "2️⃣  Terminating EC2 instances..."
if [ ! -z "$INSTANCE_A_ID" ] && [ ! -z "$INSTANCE_B_ID" ]; then
  aws ec2 terminate-instances --instance-ids $INSTANCE_A_ID $INSTANCE_B_ID 2>/dev/null
  echo "   ⏳ Waiting for instances to terminate..."
  aws ec2 wait instance-terminated --instance-ids $INSTANCE_A_ID $INSTANCE_B_ID 2>/dev/null
  echo "   ✅ Instances terminated"
else
  # Try to find instances by project tag
  INSTANCE_IDS=$(aws ec2 describe-instances \
    --filters "Name=tag:Project,Values=$PROJECT_NAME" "Name=instance-state-name,Values=running,stopped" \
    --query 'Reservations[].Instances[].InstanceId' \
    --output text)
  if [ ! -z "$INSTANCE_IDS" ]; then
    aws ec2 terminate-instances --instance-ids $INSTANCE_IDS 2>/dev/null
    echo "   ⏳ Waiting for instances to terminate..."
    aws ec2 wait instance-terminated --instance-ids $INSTANCE_IDS 2>/dev/null
    echo "   ✅ Instances terminated"
  else
    echo "   ⏭️  Instances not found (may already be terminated)"
  fi
fi

# Step 3: Delete SSM Document
echo ""
echo "3️⃣  Deleting SSM document..."
aws ssm delete-document --name $SSM_DOCUMENT_NAME 2>/dev/null
if [ $? -eq 0 ]; then
  echo "   ✅ SSM document deleted"
else
  echo "   ⏭️  SSM document not found (may already be deleted)"
fi

# Step 4: Delete S3 Buckets
echo ""
echo "4️⃣  Deleting S3 buckets..."
aws s3 rb s3://$INPUT_BUCKET --force 2>/dev/null
if [ $? -eq 0 ]; then
  echo "   ✅ Input bucket deleted"
else
  echo "   ⏭️  Input bucket not found (may already be deleted)"
fi

aws s3 rb s3://$OUTPUT_BUCKET --force 2>/dev/null
if [ $? -eq 0 ]; then
  echo "   ✅ Output bucket deleted"
else
  echo "   ⏭️  Output bucket not found (may already be deleted)"
fi

# Step 5: Delete Security Group
echo ""
echo "5️⃣  Deleting security group..."
sleep 10  # Wait for instances to fully terminate
if [ ! -z "$SG_ID" ]; then
  aws ec2 delete-security-group --group-id $SG_ID 2>/dev/null
  if [ $? -eq 0 ]; then
    echo "   ✅ Security group deleted"
  else
    echo "   ⚠️  Security group deletion failed (may still be in use)"
  fi
else
  # Try to find by name
  SG_ID=$(aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=$SECURITY_GROUP_NAME" \
    --query 'SecurityGroups[0].GroupId' \
    --output text)
  if [ ! -z "$SG_ID" ] && [ "$SG_ID" != "None" ]; then
    aws ec2 delete-security-group --group-id $SG_ID 2>/dev/null
    if [ $? -eq 0 ]; then
      echo "   ✅ Security group deleted"
    else
      echo "   ⚠️  Security group deletion failed (may still be in use)"
    fi
  else
    echo "   ⏭️  Security group not found (may already be deleted)"
  fi
fi

# Step 6: Delete IAM Resources
echo ""
echo "6️⃣  Deleting IAM resources..."

# Remove role from instance profile
aws iam remove-role-from-instance-profile \
  --instance-profile-name $EC2_INSTANCE_PROFILE \
  --role-name $EC2_ROLE_NAME 2>/dev/null

# Delete instance profile
aws iam delete-instance-profile --instance-profile-name $EC2_INSTANCE_PROFILE 2>/dev/null
if [ $? -eq 0 ]; then
  echo "   ✅ Instance profile deleted"
else
  echo "   ⏭️  Instance profile not found"
fi

# Detach and delete EC2 role
for policy in \
  "arn:aws:iam::aws:policy/AmazonS3FullAccess" \
  "arn:aws:iam::aws:policy/CloudWatchLogsFullAccess" \
  "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"; do
  aws iam detach-role-policy --role-name $EC2_ROLE_NAME --policy-arn $policy 2>/dev/null
done

aws iam delete-role --role-name $EC2_ROLE_NAME 2>/dev/null
if [ $? -eq 0 ]; then
  echo "   ✅ EC2 IAM role deleted"
else
  echo "   ⏭️  EC2 IAM role not found"
fi

# Detach and delete Step Functions role
for policy in \
  "arn:aws:iam::aws:policy/AWSStepFunctionsFullAccess" \
  "arn:aws:iam::aws:policy/CloudWatchLogsFullAccess" \
  "arn:aws:iam::aws:policy/AmazonSSMFullAccess"; do
  aws iam detach-role-policy --role-name $STEPFUNCTIONS_ROLE_NAME --policy-arn $policy 2>/dev/null
done

aws iam delete-role --role-name $STEPFUNCTIONS_ROLE_NAME 2>/dev/null
if [ $? -eq 0 ]; then
  echo "   ✅ Step Functions IAM role deleted"
else
  echo "   ⏭️  Step Functions IAM role not found"
fi

# Step 7: Clean up local files (optional)
echo ""
read -p "Do you want to delete local configuration and output files? (yes/no): " DELETE_LOCAL

if [ "$DELETE_LOCAL" == "yes" ]; then
  echo ""
  echo "7️⃣  Cleaning up local files..."
  rm -rf configs/ outputs/ 2>/dev/null
  echo "   ✅ Local files deleted"
fi

echo ""
echo "╔════════════════════════════════════════════════════════════╗"
echo "║                   CLEANUP COMPLETE! ✅                      ║"
echo "╚════════════════════════════════════════════════════════════╝"
echo ""
echo "All AWS resources have been deleted."
echo "You will no longer incur charges for this POC."
echo ""
EOF

chmod +x scripts/cleanup-all-resources.sh
```

### 8.2 Manual Cleanup Steps

If the automated script fails, follow these manual steps:

```bash
# 1. Delete Step Functions
aws stepfunctions delete-state-machine --state-machine-arn <state-machine-arn>

# 2. Terminate EC2 instances
aws ec2 terminate-instances --instance-ids <instance-a-id> <instance-b-id>

# 3. Delete SSM document
aws ssm delete-document --name ExecuteMultiEC2Job

# 4. Empty and delete S3 buckets
aws s3 rm s3://multi-ec2-jobs-input --recursive
aws s3 rb s3://multi-ec2-jobs-input

aws s3 rm s3://multi-ec2-jobs-output --recursive
aws s3 rb s3://multi-ec2-jobs-output

# 5. Delete security group (after instances terminated)
aws ec2 delete-security-group --group-id <sg-id>

# 6. Delete IAM resources
aws iam remove-role-from-instance-profile \
  --instance-profile-name MultiEC2JobsProfile \
  --role-name MultiEC2JobsRole

aws iam delete-instance-profile --instance-profile-name MultiEC2JobsProfile

aws iam detach-role-policy \
  --role-name MultiEC2JobsRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
aws iam detach-role-policy \
  --role-name MultiEC2JobsRole \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess
aws iam detach-role-policy \
  --role-name MultiEC2JobsRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name MultiEC2JobsRole

aws iam detach-role-policy \
  --role-name MultiEC2StepFunctionsRole \
  --policy-arn arn:aws:iam::aws:policy/AWSStepFunctionsFullAccess
aws iam detach-role-policy \
  --role-name MultiEC2StepFunctionsRole \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess
aws iam detach-role-policy \
  --role-name MultiEC2StepFunctionsRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMFullAccess
aws iam delete-role --role-name MultiEC2StepFunctionsRole
```

---

## 9. Appendix

### 9.1 Quick Reference Commands

```bash
# Source configuration
source configs/env-config.sh
source configs/instance-ids.txt

# Start execution
aws stepfunctions start-execution \
  --state-machine-arn $STATE_MACHINE_ARN \
  --name "execution-$(date +%Y%m%d-%H%M%S)"

# Check execution status
aws stepfunctions describe-execution --execution-arn <execution-arn>

# List all executions
aws stepfunctions list-executions --state-machine-arn $STATE_MACHINE_ARN

# Download outputs
aws s3 sync s3://$OUTPUT_BUCKET/<execution-id>/ ./outputs/

# View specific job output
aws s3 cp s3://$OUTPUT_BUCKET/<execution-id>/job1-data-validation.sh-output.txt -

# Check EC2 status
aws ec2 describe-instances \
  --instance-ids $INSTANCE_A_ID $INSTANCE_B_ID \
  --query 'Reservations[].Instances[].[InstanceId,State.Name]' \
  --output table

# Verify SSM connectivity
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_A_ID,$INSTANCE_B_ID"
```

### 9.2 State Machine Visualization

To view the visual workflow in AWS Console:

```bash
REGION=$(aws configure get region)
STATE_MACHINE_ARN=$(cat configs/instance-ids.txt | grep STATE_MACHINE_ARN | cut -d= -f2)

echo "Visual Workflow URL:"
echo "https://console.aws.amazon.com/states/home?region=$REGION#/statemachines/view/$STATE_MACHINE_ARN"
```

### 9.3 Troubleshooting Flowchart

```
Issue Detected
     │
     ├─> Execution Fails to Start
     │   └─> Check IAM permissions
     │       └─> Verify state machine ARN
     │
     ├─> Jobs Don't Execute
     │   └─> Check EC2 instance status
     │       └─> Verify SSM connectivity
     │           └─> Check IAM roles on EC2
     │
     ├─> Outputs Not in S3
     │   └─> Check S3 bucket permissions
     │       └─> Verify network connectivity
     │           └─> Check SSM command output
     │
     └─> Execution Timeout
         └─> Increase wait times in state machine
             └─> Check EC2 instance performance
                 └─> Review job script logic
```

### 9.4 Additional Resources

- [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/)
- [AWS Systems Manager Documentation](https://docs.aws.amazon.com/systems-manager/)
- [EC2 Instance Connect Documentation](https://docs.aws.amazon.com/ec2/latest/instanceconnect/)
- [AWS CLI Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/index.html)

### 9.5 Glossary

| Term | Definition |
|------|------------|
| **Step Functions** | AWS service for orchestrating workflows |
| **SSM (Systems Manager)** | AWS service for managing EC2 instances |
| **State Machine** | Definition of workflow logic in Step Functions |
| **Execution** | Single run of a state machine |
| **IAM Role** | Set of permissions for AWS resources |
| **Instance Profile** | Container for IAM role attached to EC2 |
| **Parallel State** | Step Functions state that runs branches concurrently |
| **Sequential State** | State that executes after previous states complete |

---

## 10. Success Criteria

Your POC implementation is successful if:

✅ All 6 job scripts execute successfully  
✅ Jobs are distributed correctly across EC2-A and EC2-B  
✅ Parallel Phase 1 (3 jobs) completes simultaneously  
✅ Job 4 executes only after Phase 1 completes  
✅ Parallel Phase 2 (2 jobs) executes after Job 4  
✅ All outputs are stored in S3 with correct naming  
✅ Total execution time is 45-60 seconds  
✅ No SSH or direct instance access required  
✅ State machine visualization shows correct flow  

---

## 11. Next Steps

After completing this POC, consider:

1. **Add Error Handling:** Implement retry logic and error notifications
2. **Add Monitoring:** Set up CloudWatch alarms for failures
3. **Scale Up:** Add more EC2 instances and distribute more jobs
4. **Add SNS Notifications:** Send email/SMS on completion/failure
5. **Implement EventBridge Scheduling:** Run workflows on schedule
6. **Add Input Parameters:** Make jobs configurable via execution input
7. **Implement Job Dependencies:** Add complex dependency chains
8. **Add CloudWatch Dashboards:** Create monitoring dashboards

---

## Document Information

**Version:** 1.0  
**Last Updated:** November 4, 2025  
**Author:** AWS Solutions Architect  
**Contact:** [Your Contact Information]  
**License:** Internal Use Only

---

**END OF DOCUMENTATION**
