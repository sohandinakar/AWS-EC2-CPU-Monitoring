# AWS EC2 CPU Monitoring and Automated Email Alert System

## Project Overview

This project demonstrates how to monitor CPU utilization of an Amazon EC2 instance using Amazon CloudWatch and Amazon SNS.

When CPU utilization exceeds the configured threshold of 70%, CloudWatch triggers an alarm and SNS sends an email notification.

## AWS Services Used

1. Amazon EC2 – Hosts the Linux server.
2. Amazon CloudWatch – Monitors CPU utilization and manages alarms.
3. Amazon SNS – Sends email notifications.

## Tools Used

- AWS Management Console
- Amazon Linux 2023
- Git
- GitHub
- Gmail
- Linux Stress Utility

## Project Architecture

EC2 Instance → CloudWatch Metrics → CloudWatch Alarm → SNS Topic → Email Notification

## Monitoring Configuration

| Configuration | Value |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| Operating System | Amazon Linux 2023 |
| Metric | CPUUtilization |
| Statistic | Average |
| Monitoring Period | 5 Minutes |
| Alarm Threshold | Greater than 70% |
| Notification | Email |

## Project Implementation

1. Launch an EC2 instance.
2. Enable detailed monitoring.
3. Create an SNS topic.
4. Subscribe an email address to the SNS topic.
5. Confirm the email subscription.
6. Create a CloudWatch CPU utilization alarm.
7. Configure the alarm threshold.
8. Generate CPU load on EC2.
9. Verify the CloudWatch alarm.
10. Receive the SNS email notification.

## Repository Structure

- architecture/ – Project architecture diagrams.
- documentation/ – Project implementation documentation.
- screenshots/ – AWS configuration screenshots.
- scripts/ – Linux testing scripts.

## Project Outcome

Successfully monitor EC2 CPU utilization and receive automated email notifications when CPU usage exceeds the configured threshold.

## Author

Sohan Dinakar
