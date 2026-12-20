\# AWS EC2 CPU Monitoring and Automated Email Alert System



\## Project Overview



This project demonstrates an AWS-based monitoring and automated email alerting solution using Amazon EC2, Amazon CloudWatch, and Amazon SNS.



CloudWatch monitors EC2 CPU utilization. When CPU utilization exceeds the configured threshold of 70%, CloudWatch triggers an alarm and Amazon SNS sends an email notification.



\## AWS Services Used



| Service | Purpose |

|---|---|

| Amazon EC2 | Hosts the Linux server |

| Amazon CloudWatch | Monitors CPU utilization and manages alarms |

| Amazon SNS | Sends automated email notifications |



\## Tools and Technologies



\- AWS Management Console

\- Amazon Linux 2023

\- Linux

\- Git and GitHub

\- Gmail

\- Stress utility



\## Architecture



\*\*Monitoring workflow:\*\*



EC2 Instance → CloudWatch Metrics → CloudWatch Alarm → SNS Topic → Email Notification



Detailed architecture: \[AWS Architecture](architecture/aws-architecture.md)



\## AWS Configuration



| Configuration | Value |

|---|---|

| AWS Region | ap-south-1 (Mumbai) |

| EC2 Instance | CPU-Monitoring-Server |

| Operating System | Amazon Linux 2023 |

| Metric | CPUUtilization |

| Statistic | Average |

| Monitoring Period | 5 minutes |

| Alarm Threshold | Greater than 70% |

| SNS Topic | HighCPUAlert |

| Notification | Email |



\## Project Implementation



1\. Launched an Amazon EC2 instance.

2\. Enabled detailed monitoring.

3\. Created an SNS topic.

4\. Configured an email subscription and confirmed it.

5\. Created a CloudWatch CPU utilization alarm.

6\. Configured the alarm threshold to greater than 70%.

7\. Installed the Linux stress utility.

8\. Generated CPU load to test monitoring.

9\. Verified the CloudWatch alarm entered the ALARM state.

10\. Confirmed that an SNS email notification was received.

11\. Verified that the alarm returned to the OK state after CPU utilization decreased.



\## Testing Results



| Test Case | Result |

|---|---|

| Normal CPU utilization | Successful |

| High CPU utilization test | Successful |

| CPU utilization reached approximately 99.8% | Successful |

| CloudWatch alarm triggered | Successful |

| SNS email notification received | Successful |

| Alarm returned to OK state | Successful |



\## Screenshots



The screenshots folder contains evidence of the AWS implementation and testing.



1\. \[EC2 Instance Launched](screenshots/01-ec2-instance-launched.png)

2\. \[EC2 Detailed Monitoring Enabled](screenshots/02-ec2-detailed-monitoring-enabled.png)

3\. \[SNS Topic Created](screenshots/03-sns-topic-created.png)

4\. \[SNS Email Subscription](screenshots/04-sns-email-subscription.png)

5\. \[SNS Subscription Confirmed](screenshots/05-sns-subscription-confirmed.png)

6\. \[CloudWatch CPU Alarm Created](screenshots/06-cloudwatch-cpu-alarm-created.png)

7\. \[CloudWatch Alarm Triggered](screenshots/07-cloudwatch-alarm-triggered.png)

8\. \[SNS High CPU Email Alert](screenshots/08-sns-high-cpu-email-alert.png)

9\. \[CloudWatch Alarm Returned to OK](screenshots/09-cloudwatch-alarm-returned-to-ok.png)



\## Repository Structure



```text

AWS-EC2-CPU-Monitoring/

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

&#x20;   └── README.md

```



\## Learning Outcomes



\- Creating and configuring EC2 instances.

\- Monitoring AWS resources using CloudWatch.

\- Creating CloudWatch alarms.

\- Configuring SNS topics and email subscriptions.

\- Performing Linux CPU stress testing.

\- Implementing automated email alerting.



\## Conclusion



Successfully implemented and tested an AWS monitoring solution that detects high EC2 CPU utilization and sends automated email notifications through Amazon SNS.



\## Author



\*\*Sohan Dinakar\*\*

