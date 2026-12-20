
# AWS EC2 CPU Monitoring Architecture

```mermaid
flowchart TD
    A[EC2 Instance - Amazon Linux 2023]
    B[Stress Utility]
    C[Amazon CloudWatch]
    D[CPUUtilization Metric]
    E[CloudWatch Alarm - Greater Than 70%]
    F[Amazon SNS - HighCPUAlert]
    G[Gmail Notification]

    B -->|Generates CPU Load| A
    A -->|Publishes CPU Metrics| C
    C --> D
    D --> E
    E -->|ALARM State| F
    F -->|Email Alert| G
```

## Architecture Workflow

1. Launch an Amazon Linux 2023 EC2 instance.
2. Install the Stress utility to generate CPU load.
3. Amazon CloudWatch monitors the EC2 CPUUtilization metric.
4. CloudWatch evaluates the average CPU utilization every 5 minutes.
5. When CPU utilization exceeds 70%, the alarm enters ALARM state.
6. Amazon SNS sends an email notification to the subscribed Gmail address.
7. When CPU utilization returns to normal, the alarm changes back to OK.
