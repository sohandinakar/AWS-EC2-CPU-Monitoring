# AWS EC2 CPU Monitoring and Automated Email Alert System

## Project Overview
This project demonstrates how to monitor an Amazon EC2 instance using Amazon CloudWatch and receive automated email notifications through Amazon SNS when CPU utilization becomes high.

## AWS Services Used
- Amazon EC2
- Amazon CloudWatch
- Amazon SNS

## Project Configuration
- AWS Region: ap-south-1 (Mumbai)
- EC2 Instance: CPU-Monitoring-Server
- Operating System: Amazon Linux 2023
- CloudWatch Metric: CPUUtilization
- Alarm Threshold: Greater than 70%
- Alarm Period: 5 minutes
- SNS Topic: HighCPUAlert

## Implementation
1. Launched an Amazon EC2 instance.
2. Enabled detailed monitoring.
3. Created an SNS topic and confirmed the email subscription.
4. Created a CloudWatch alarm for CPU utilization.
5. Generated CPU load using the Linux stress utility.
6. Verified that the alarm entered the ALARM state.
7. Verified that an email notification was received.
8. Confirmed that the alarm returned to the OK state after CPU utilization decreased.

## Testing Result
The CPU stress test increased utilization to approximately 99.8%. CloudWatch detected the high utilization and successfully triggered the SNS email notification.

After the stress test stopped, CPU utilization decreased and the alarm returned to the OK state.

## Learning Outcomes
- EC2 instance monitoring
- CloudWatch metrics and alarms
- SNS topic and email subscriptions
- Linux CPU stress testing
- Automated monitoring and alerting

## Conclusion
This project demonstrates a basic AWS monitoring and alerting solution that helps administrators identify high CPU utilization and receive email notifications automatically.