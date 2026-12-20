
# AWS EC2 CPU Monitoring and Automated Email Alert System

## 1. Project Overview

This project demonstrates how to monitor CPU utilization of an Amazon EC2 instance using Amazon CloudWatch and send automated email notifications through Amazon SNS.

## 2. AWS Services Used

- Amazon EC2
- Amazon CloudWatch
- Amazon SNS

## 3. EC2 Instance Configuration

- Operating System: Amazon Linux 2023
- Instance Name: CPU-Monitoring-Server
- Region: Asia Pacific (Mumbai)
- SSH Access: Restricted to My IP

## 4. SNS Configuration

- Topic Type: Standard
- Topic Name: HighCPUAlert
- Protocol: Email
- Subscription: Confirmed

## 5. CloudWatch Alarm Configuration

- Metric: CPUUtilization
- Statistic: Average
- Period: 5 minutes
- Threshold Type: Static
- Condition: Greater than 70%
- Notification: HighCPUAlert SNS topic

## 6. CPU Load Testing

Installed the Stress utility:

sudo yum install stress -y

Generated CPU load:

stress --cpu 4 --timeout 600

Monitored CPU utilization using:

top

## 7. Testing Results

- CPU utilization increased during the stress test.
- CloudWatch detected CPU utilization above 70%.
- The alarm changed from OK to ALARM.
- SNS successfully executed the notification action.
- Email notification was received in Gmail.
- After CPU utilization returned to normal, the alarm changed back to OK.

## 8. Project Outcome

Successfully implemented an AWS EC2 CPU monitoring and automated email alert system using Amazon EC2, CloudWatch, and SNS.

The project demonstrates cloud monitoring, alarm configuration, notification integration, Linux administration, and basic troubleshooting.
