# AWS EC2 CPU Monitoring and Automated Email Alert System

**Hands-on AWS project** demonstrating EC2 infrastructure monitoring, automated CPU utilization alerts, and email notifications using Amazon CloudWatch and Amazon SNS.

**AWS Region:** Mumbai (`ap-south-1`)

---

## 1. Project Scenario

A company runs an application on an Amazon EC2 Linux server. The operations team needs to monitor CPU utilization and receive an automated email notification whenever CPU usage becomes unusually high.

This project implements a monitoring and alerting solution using Amazon CloudWatch and Amazon SNS.

The solution was tested by generating CPU load on the EC2 instance, triggering a CloudWatch alarm, and verifying the email notification.

## 2. Architecture

### AWS Monitoring Architecture

```mermaid
flowchart TD
    A["Amazon EC2 Instance<br/>Amazon Linux 2023"]
    B["Linux Stress Utility<br/>Generate CPU Load"]
    C["Amazon CloudWatch<br/>CPUUtilization Metric"]
    D{"CPU Utilization<br/>Greater Than 70%?"}
    E["CloudWatch Alarm<br/>ALARM State"]
    F["Amazon SNS<br/>HighCPUAlert Topic"]
    G["Email Notification<br/>Gmail"]
    H["CloudWatch Alarm<br/>OK State"]

    A --> C
    B --> A
    C --> D
    D -->|Yes| E
    E --> F
    F --> G
    D -->|No / CPU Recovered| H
    E -->|CPU Decreases| H
```

**Monitoring workflow:**

1. EC2 generates CPU utilization metrics.
2. CloudWatch collects and evaluates CPU utilization.
3. The CloudWatch alarm checks whether CPU utilization exceeds 70%.
4. When the threshold is breached, the alarm enters the ALARM state.
5. SNS sends an email notification.
6. When CPU utilization decreases, the alarm returns to the OK state.

Detailed architecture: [architecture/aws-architecture.md](architecture/aws-architecture.md)

## 3. AWS Services and Tools Used

| Category | Service / Tool | Purpose |
|---|---|---|
| Compute | Amazon EC2 | Hosts the Linux server |
| Operating System | Amazon Linux 2023 | EC2 operating system |
| Monitoring | Amazon CloudWatch | Collects CPU metrics |
| Alerting | CloudWatch Alarm | Detects high CPU utilization |
| Notification | Amazon SNS | Sends email alerts |
| Testing | Linux Stress Utility | Generates CPU load |
| Version Control | Git | Tracks project changes |
| Repository | GitHub | Stores project files and evidence |
| Email | Gmail | Receives notifications |

## 4. AWS Resource Inventory

| Resource | Configuration |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| EC2 Instance Name | CPU-Monitoring-Server |
| Operating System | Amazon Linux 2023 |
| EC2 Monitoring | Detailed Monitoring |
| CloudWatch Metric | CPUUtilization |
| Statistic | Average |
| Alarm Name | High-CPU-Utilization-Alarm |
| Alarm Threshold | Greater than 70% |
| Evaluation Period | 5 minutes |
| Datapoints to Alarm | 1 out of 1 |
| SNS Topic | HighCPUAlert |
| Notification Type | Email |

## 5. Project Requirements and Completion

| No. | Requirement | Status |
|---|---|---|
| 1 | Launch Amazon EC2 instance | Completed |
| 2 | Enable detailed monitoring | Completed |
| 3 | Create SNS topic | Completed |
| 4 | Configure email subscription | Completed |
| 5 | Confirm SNS email subscription | Completed |
| 6 | Create CloudWatch CPU alarm | Completed |
| 7 | Configure CPU threshold | Completed |
| 8 | Generate CPU load using Linux | Completed |
| 9 | Trigger CloudWatch alarm | Completed |
| 10 | Receive SNS email notification | Completed |
| 11 | Verify alarm recovery to OK | Completed |
| 12 | Document project and upload to GitHub | Completed |

## 6. Implementation Highlights

### 6.1 Amazon EC2 Configuration

Launched an EC2 instance using Amazon Linux 2023 in the Mumbai Region.

Enabled detailed monitoring to collect CPU utilization metrics at one-minute intervals.

**Evidence:** Screenshots 01–02.

### 6.2 Amazon SNS Configuration

Created an SNS Standard topic named `HighCPUAlert`.

Configured an email subscription and confirmed it through the subscription confirmation email.

**Evidence:** Screenshots 03–05.

### 6.3 Amazon CloudWatch Configuration

Created a CloudWatch alarm named `High-CPU-Utilization-Alarm`.

Configuration:

- Metric: CPUUtilization
- Statistic: Average
- Period: 5 minutes
- Threshold: Greater than 70%
- Datapoints to alarm: 1 out of 1
- Notification action: SNS topic `HighCPUAlert`

**Evidence:** Screenshot 06.

### 6.4 CPU Stress Testing

Installed the Linux Stress utility on the Amazon Linux 2023 EC2 instance to generate CPU load and test CloudWatch monitoring.

**Step 1: Install Stress Utility**

```bash
sudo dnf install stress -y
```

**Step 2: Generate CPU Load**

```bash
stress --cpu 4 --timeout 600
```

**Step 3: Monitor CPU Utilization**

```bash
top
```

CPU utilization reached approximately **99.8%**, demonstrating that the monitoring configuration could detect high CPU usage.

### 6.5 Automated Email Notification

When CPU utilization exceeded the configured threshold:

- CloudWatch alarm entered the ALARM state.
- SNS notification action executed successfully.
- An email alert was received in Gmail.

**Evidence:** Screenshots 07–08.

### 6.6 Alarm Recovery

After the CPU stress test ended, CPU utilization decreased.

The CloudWatch alarm subsequently returned to the OK state.

**Evidence:** Screenshot 09.

## 7. Testing Results

| Test Scenario | Expected Result | Actual Result |
|---|---|---|
| Normal CPU utilization | Alarm remains OK | Successful |
| Generate high CPU load | CPU utilization increases | Approximately 99.8% |
| Cross 70% threshold | Alarm enters ALARM state | Successful |
| Trigger SNS action | Email notification sent | Successful |
| Stop CPU stress test | CPU utilization decreases | Successful |
| Recover CPU utilization | Alarm returns to OK | Successful |

**Final result:** All major monitoring and notification tests were successful.

## 8. Screenshots and Implementation Evidence

The repository contains nine screenshots documenting the AWS implementation.

| Screenshot | Description |
|---|---|
| [01](screenshots/01-ec2-instance-launched.png) | EC2 instance launched |
| [02](screenshots/02-ec2-detailed-monitoring-enabled.png) | Detailed monitoring enabled |
| [03](screenshots/03-sns-topic-created.png) | SNS topic created |
| [04](screenshots/04-sns-email-subscription.png) | SNS email subscription |
| [05](screenshots/05-sns-subscription-confirmed.png) | Email subscription confirmed |
| [06](screenshots/06-cloudwatch-cpu-alarm-created.png) | CloudWatch CPU alarm created |
| [07](screenshots/07-cloudwatch-alarm-triggered.png) | CloudWatch alarm triggered |
| [08](screenshots/08-sns-high-cpu-email-alert.png) | SNS email alert received |
| [09](screenshots/09-cloudwatch-alarm-returned-to-ok.png) | CloudWatch alarm returned to OK |

## 9. Repository Structure

```text
AWS-EC2-CPU-Monitoring/
│
├── README.md
│
├── architecture/
│   └── aws-architecture.md
│
├── documentation/
│   ├── implementation-steps.md
│   ├── prerequisites.md
│   ├── project-summary.md
│   └── testing-results.md
│
├── screenshots/
│   ├── 01-ec2-instance-launched.png
│   ├── 02-ec2-detailed-monitoring-enabled.png
│   ├── 03-sns-topic-created.png
│   ├── 04-sns-email-subscription.png
│   ├── 05-sns-subscription-confirmed.png
│   ├── 06-cloudwatch-cpu-alarm-created.png
│   ├── 07-cloudwatch-alarm-triggered.png
│   ├── 08-sns-high-cpu-email-alert.png
│   └── 09-cloudwatch-alarm-returned-to-ok.png
│
└── scripts/
    └── README.md
```

## 10. Troubleshooting and Learning Outcomes

During this project, I gained practical experience with:

- Launching and configuring Amazon EC2 instances.
- Enabling EC2 detailed monitoring.
- Understanding CloudWatch metrics and alarms.
- Creating SNS topics and email subscriptions.
- Configuring automated alert notifications.
- Installing Linux utilities using DNF.
- Generating CPU load using Linux commands.
- Monitoring CPU utilization using the `top` command.
- Troubleshooting alarm state transitions.
- Managing project documentation using Git and GitHub.

## 11. Future Improvements

The project can be extended with:

1. CloudWatch dashboards for real-time monitoring.
2. CloudWatch alarms for memory and disk utilization using the CloudWatch Agent.
3. Automated EC2 recovery actions.
4. Lambda functions for automated incident response.
5. Multiple notification channels using SNS.
6. Terraform or CloudFormation for infrastructure automation.
7. CloudTrail for AWS activity auditing.

## 12. Project Cleanup

The EC2 instance and CloudWatch alarm used for testing were terminated/deleted after successful testing.

AWS resources should be checked before reuse. Any remaining SNS resources can be deleted if no longer required.

## 13. Conclusion

Successfully implemented an AWS EC2 CPU monitoring and automated email alerting solution using Amazon CloudWatch and Amazon SNS.

The project demonstrated how AWS monitoring services can detect high CPU utilization, trigger alarms, send automated email notifications, and identify recovery after CPU usage decreases.

This hands-on project strengthened my practical understanding of AWS monitoring, alerting, Linux administration, and cloud operations.

## 14. Author

**Sohan Dinakar** - AWS Cloud & DevOps Engineer | Pune, India

[LinkedIn](https://www.linkedin.com/in/sohan-dinakar-15b1662a9/) | [GitHub](https://github.com/sohandinakar)

*Account IDs in screenshots are masked.*