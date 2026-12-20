
# Project Prerequisites

## 1. AWS Account

- An active AWS account.
- Access to the AWS Management Console.
- Permissions to create and manage EC2, CloudWatch, and SNS resources.

## 2. AWS Region

- Region: Asia Pacific (Mumbai)
- Region Code: ap-south-1

## 3. EC2 Requirements

- Amazon Linux 2023 AMI.
- A suitable EC2 instance type.
- SSH key pair in PEM format.
- Security group allowing SSH access from the user's public IP address.

## 4. Monitoring Requirements

- EC2 detailed monitoring enabled.
- CloudWatch CPUUtilization metric.
- CloudWatch alarm configured with a 70% threshold and 5-minute period.

## 5. Notification Requirements

- Amazon SNS Standard topic.
- Valid email address.
- Confirmed email subscription.

## 6. Local Tools

- Git Bash.
- Git.
- GitHub account.
- Gmail or another email service.
- SSH client.

## 7. Testing Requirements

Install the Stress utility on Amazon Linux 2023:

sudo yum install stress -y

Generate CPU load:

stress --cpu 4 --timeout 600

Monitor CPU usage:

top

## 8. Security Notes

- Restrict SSH access to trusted IP addresses.
- Never upload PEM private keys to GitHub.
- Never publish AWS credentials or sensitive account information.
- Remove unused AWS resources after completing testing.
