# CloudOps Sentinel 
### AWS Infrastructure Monitoring & Automated Incident Processing

## Overview

CloudOps Sentinel is an AWS-based project that monitors EC2 infrastructure, detects high CPU utilization, sends automated notifications, and processes incident events using AWS Lambda.

The goal is to demonstrate practical Cloud Operations concepts through an event-driven monitoring and alerting workflow.

## Architecture

```mermaid
flowchart TD
    A[Amazon EC2] --> B[Amazon CloudWatch]
    B --> C[CPU Alarm]
    C --> D[Amazon SNS]
    D --> E[Email Notification]
    D --> F[AWS Lambda]
    F --> G[CloudWatch Logs]
```

## 🛠️ AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the monitored Linux instance |
| AWS IAM | Manages service permissions |
| AWS Systems Manager | Provides secure instance access |
| Amazon CloudWatch | Monitors CPU metrics and triggers alarms |
| Amazon SNS | Sends incident notifications |
| AWS Lambda | Processes incident events |
| CloudWatch Logs | Stores incident-processing records |

## ⚙️ Configuration

| Setting | Value |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| EC2 Instance | CloudOps-Sentinel-02 |
| Instance Type | t3.micro |
| Operating System | Amazon Linux 2023 |
| Monitored Metric | CPUUtilization |
| Alarm Threshold | Greater than 30% |
| Evaluation Period | 5 minutes |
| SNS Topic | CloudOps-Sentinel-Alerts |
| Lambda Function | CloudOps-Sentinel-IncidentHandler |
| Dashboard | CloudOps-Sentinel-Dashboard |

## How It Works

1. CloudWatch monitors EC2 CPU utilization.
2. The alarm detects CPU utilization above the configured threshold.
3. SNS receives the alarm notification.
4. SNS sends an email and invokes the Lambda function.
5. Lambda extracts incident information.
6. The incident details are recorded in CloudWatch Logs.

## Testing and Results

A controlled CPU-load test was performed to validate the monitoring workflow.

**Verified results:**

- CloudWatch alarm transitioned to ALARM.
- SNS email notification was received.
- Lambda was successfully invoked.
- Incident details were recorded in CloudWatch Logs.
- The alarm returned to OK after the workload ended.

**Test incident:** INC-001

##  Security Considerations

- IAM roles are used for AWS service access.
- Systems Manager Session Manager provides instance access.
- Avoid unnecessary public SSH access.
- Do not publish AWS credentials, account IDs, or sensitive infrastructure information.

##  Cost Considerations

The project was designed with cost awareness in mind. However, AWS usage may incur charges depending on account eligibility and service consumption.

Monitor EC2, EBS, public IPv4, CloudWatch, SNS, and Lambda usage. Stop or remove unused resources after preserving project evidence.

##  Future Enhancements

- Memory and disk utilization monitoring.
- Automated incident severity classification.
- Persistent incident history.
- Incident analytics dashboard.
- Controlled automated remediation.

##  Author

**Ganesh**

B.Tech – Computer Science and Artificial Intelligence

##  Project Outcome

CloudOps Sentinel demonstrates an event-driven AWS monitoring and incident-processing pipeline using EC2, CloudWatch, SNS, Lambda, IAM, and Systems Manager.

## Project Screenshots

## 📸 Project Screenshots

### EC2 Instance
![EC2 Instance](<Project screenshots/Screenshot 2026-12-03 183412.png>)

### CloudWatch Dashboard
![CloudWatch Dashboard](<Project screenshots/Screenshot 2026-12-03 183515.png>)

### CloudWatch Alarm
![CloudWatch Alarm](<Project screenshots/Screenshot 2026-12-03 184642.png>)

### SNS Notification
![SNS Notification](<Project screenshots/Screenshot 2026-12-03 184730.png>)

### Lambda Incident Logs
![Lambda Logs](<Project screenshots/Screenshot 2026-12-03 184754.png>)
