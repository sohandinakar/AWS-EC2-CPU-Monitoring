# CPU Load Testing Commands

## Purpose
These commands were used to generate CPU load on the Amazon Linux 2023 EC2 instance for testing CloudWatch alarms.

## Install Stress Utility

sudo dnf install stress -y

## Generate CPU Load

stress --cpu 4 --timeout 600

## Monitor CPU Usage

top

## Expected Result
- CPU utilization increases during the stress test.
- CloudWatch detects CPU utilization above 70%.
- The CloudWatch alarm enters the ALARM state.
- Amazon SNS sends an email notification.
- After the test ends, CPU utilization decreases and the alarm returns to OK.