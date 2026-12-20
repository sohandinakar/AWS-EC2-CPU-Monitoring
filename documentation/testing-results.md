
# Testing Results – AWS EC2 CPU Monitoring

## 1. Objective

To verify that Amazon CloudWatch monitors EC2 CPU utilization and triggers an email notification through Amazon SNS when CPU utilization exceeds 70%.

## 2. Test Environment

- EC2 Instance: CPU-Monitoring-Server
- Operating System: Amazon Linux 2023
- Region: ap-south-1 (Mumbai)
- Monitoring Service: Amazon CloudWatch
- Notification Service: Amazon SNS
- SNS Topic: HighCPUAlert

## 3. Test Execution

### Test Case 1: Normal CPU Utilization

- CPU utilization was monitored under normal conditions.
- Alarm state: OK.
- Result: Passed.

### Test Case 2: High CPU Utilization

Command executed:

stress --cpu 4 --timeout 600

CPU utilization observed using:

top

Observed CPU utilization:

99.8% user CPU utilization.

- Alarm state changed from OK to ALARM.
- Result: Passed.

### Test Case 3: SNS Email Notification

- CloudWatch successfully executed the SNS notification action.
- Email notification was received in Gmail.
- Result: Passed.

### Test Case 4: CPU Recovery

- Stress test completed.
- CPU utilization returned to normal.
- Alarm state changed from ALARM to OK.
- Result: Passed.

## 4. Final Test Summary

| Test Case | Expected Result | Status |
|---|---|---|
| Normal CPU monitoring | OK | Passed |
| High CPU monitoring | ALARM | Passed |
| SNS notification | Email received | Passed |
| CPU recovery | Return to OK | Passed |

## 5. Conclusion

All major test cases were successfully executed. The project demonstrated automated EC2 CPU monitoring and email notification using Amazon CloudWatch and Amazon SNS.
