# Self-Healing Infrastructure on AWS

An automated **detect → alert → remediate → recover** pipeline that keeps an Nginx web server alive on EC2 without any human intervention. When Nginx goes down, the system notices within minutes and restarts it on its own.

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20Lambda%20%7C%20CloudWatch%20%7C%20SSM-orange)
![Python](https://img.shields.io/badge/Python-boto3-blue)
![Shell](https://img.shields.io/badge/Shell-Bash-green)
![OS](https://img.shields.io/badge/OS-Ubuntu-E95420)

---

## Overview

Traditional monitoring tells you something broke. This project goes one step further: it **fixes it automatically**.

A health-check script on an EC2 instance reports the state of Nginx to CloudWatch as a custom metric. A CloudWatch alarm watches that metric. When the alarm fires, EventBridge triggers a Lambda function, which uses AWS Systems Manager (SSM) Run Command to restart Nginx on the instance. Within about three minutes the service is back and the alarm returns to `OK`.

## Architecture

```mermaid
flowchart LR
    A[EC2 Instance<br/>Ubuntu + Nginx] -->|health-check.sh<br/>put-metric-data| B[CloudWatch Metric<br/>NginxHealth]
    B --> C[CloudWatch Alarm<br/>NginxHealth <= 0]
    C -->|state change: In alarm| D[EventBridge Rule]
    D --> E[Lambda<br/>SelfHeling_nginx_function]
    E -->|ssm:SendCommand| F[SSM Run Command<br/>AWS-RunShellScript]
    F -->|sudo systemctl restart nginx| A
```

## Tech Stack

| Component | Purpose |
|---|---|
| **Amazon EC2** (t3.micro, Ubuntu) | Hosts the Nginx web server |
| **Nginx** | The service being protected |
| **Bash script** (`health-check.sh`) | Checks Nginx status and publishes a custom metric |
| **Amazon CloudWatch** (Metrics + Alarm) | Stores the health metric and detects failure |
| **Amazon EventBridge** | Routes the alarm state change to Lambda |
| **AWS Lambda** (Python, boto3) | Remediation logic |
| **AWS Systems Manager** (Run Command, Fleet Manager) | Executes the restart command on the instance |
| **AWS IAM** | Least-privilege roles for EC2, Lambda and EventBridge |

---

## Project Stages

### Stage 1: Launch the EC2 instance

An Ubuntu `t3.micro` instance named `self_healing_instance` runs in `us-east-1`. It has an IAM instance profile (`SelfHealingEC2Role`) attached so it can talk to CloudWatch and Systems Manager.

![EC2 instance](images_of_projects/self_heal_instance_made%20.png)

### Stage 2: Register the instance with Systems Manager

The SSM Agent on the instance registers it as a **managed node**. In Fleet Manager the node shows **Online**, which confirms Lambda can later send commands to it.

![SSM managed nodes](images_of_projects/SSM_nodes.png)

### Stage 3: Configure IAM roles

Three roles tie the pipeline together:

| Role | Trusted entity | Purpose |
|---|---|---|
| `SelfHealingEC2Role` | EC2 | Lets the instance publish metrics and register with SSM |
| `SelfHeling_nginx_function-role-*` | Lambda | Lets the function call SSM `SendCommand` and write logs |
| `Amazon_EventBridge_Invoke_Lambda_*` | EventBridge | Lets EventBridge invoke the Lambda function |

![IAM roles](images_of_projects/IAM_roles.png)

### Stage 4: Install Nginx and verify it is running

Nginx is installed and managed by `systemd`. Baseline check:

```bash
sudo systemctl status nginx
```

Output shows `active (running)` with a master process and two workers.

![Nginx running](images_of_projects/checking_nginx_status%28active%29.png)

### Stage 5: Create the health-check script

`health-check.sh` checks whether Nginx is active and publishes `1` (healthy) or `0` (down) to CloudWatch as a custom metric.

```bash
#!/bin/bash

if systemctl is-active --quiet nginx
then
    HEALTH=1
else
    HEALTH=0
fi

aws cloudwatch put-metric-data \
  --namespace "SelfHealingProject" \
  --metric-name "NginxHealth" \
  --value "$HEALTH" \
  --unit Count
```

The script is run on a schedule (every minute) so CloudWatch always has fresh data.

![Health check script](images_of_projects/bash_script.png)

### Stage 6: Verify the custom metric in CloudWatch

The metric `SelfHealingProject → NginxHealth` appears in CloudWatch Metrics, confirming data is flowing from the instance.

>![NginxHealth metric graph](images_of_projects/Graphical_representation_of_nginx_health.png)


### Stage 7: Create the CloudWatch alarm

`SelfHealing_nginx_alarm` triggers when:

```
NginxHealth <= 0 for 1 datapoint within 1 minute
```

While Nginx is healthy the alarm stays in the **OK** state.

![CloudWatch alarm](images_of_projects/set_alarm_with_help_of_the_script%28put_metrics%29.png)

### Stage 8: Create the Lambda remediation function

`SelfHeling_nginx_function` uses boto3 to send a shell command to the instance through SSM:

```python
import boto3

def lambda_handler(event, context):

    ssm = boto3.client('ssm', region_name='us-east-1')

    response = ssm.send_command(
        InstanceIds=['<your-instance-id>'],
        DocumentName='AWS-RunShellScript',
        Parameters={
            'commands': ['sudo systemctl restart nginx']
        }
    )

    print(response)

    return {
        'statusCode': 200,
        'body': 'Nginx restart command sent successfully'
    }
```

The function can be validated first with a saved test event (`TestSelfHealing`) before wiring it to the alarm.

>![Lambda function code](images_of_projects/python_boto3_script_for_kambda.png)

### Stage 9: Connect the alarm to Lambda with EventBridge

An EventBridge rule listens for the alarm entering the `ALARM` state and invokes the Lambda function. The role `Amazon_EventBridge_Invoke_Lambda_*` grants it permission to do so.

![Lambda triggered by the alarm](images_of_projects/created_a_lambda_function_which_is_triggered_by_the_alarm.png)
### Stage 10: Simulate a failure

To test the pipeline, Nginx is stopped manually:

```bash
sudo systemctl stop nginx
sudo systemctl status nginx
```

Status shows `inactive (dead)`. The next health-check run publishes `NginxHealth = 0`.

![Nginx deliberately stopped](images_of_projects/delibrately_stopped_nginx.png)

### Stage 11: Alarm fires

The CloudWatch alarm flips from **OK** to **In alarm** as soon as the `0` datapoint arrives.

>![Alarm in alarm state](images_of_projects/alarmed_when_nginx_had_stopped.png)
![Graph change after Nginx stopped](images_of_projects/change_in_graph_after_nginx_stopped.png)

### Stage 12: Lambda runs automatically

The alarm event invokes the Lambda function. CloudWatch Logs (`/aws/lambda/SelfHeling_nginx_function`) show the invocation, the SSM command ID returned, and a successful run (about 2.8 s duration, 128 MB memory).

![CloudWatch log streams](images_of_projects/Cloudwatch_logs.png)
![Lambda log events](images_of_projects/logs_events_lambda.png)

### Stage 13: SSM Run Command executes the fix

Systems Manager **Run Command → Command history** records the command sent by Lambda: document `AWS-RunShellScript`, parameter `sudo systemctl restart nginx`, status **Success**, 1 target, 0 errors.

![Run Command history](images_of_projects/Run_command_history.png)
![Run Command parameters](images_of_projects/run_command_parametres.png)

### Stage 14: Nginx is back, alarm returns to OK

`systemctl status nginx` now shows a fresh `active (running)` state with new process IDs, and the CloudWatch alarm returns to **OK**. No manual action was needed.

![Nginx restarted](images_of_projects/nginx_restarted.png)
![Healing procedure successful](images_of_projects/Healing_procedure_successful.png)

---

## Recovery Timeline (from the test run, 02 Dec 2026, UTC)

| Time | Event |
|---|---|
| 09:14:13 | Nginx stopped manually (failure injected) |
| 09:16:55 | CloudWatch alarm enters **In alarm**, Lambda invoked |
| 09:16:58 | SSM Run Command sends `systemctl restart nginx` |
| 09:16:59 | Nginx running again (new master PID) |
| 09:18:55 | Alarm returns to **OK** |

**Detection to recovery: roughly 4 seconds. Failure to full recovery: under 3 minutes, fully automated.**

## Prerequisites

- An AWS account with access to EC2, Lambda, CloudWatch, EventBridge, SSM and IAM
- An Ubuntu EC2 instance with the SSM Agent running
- AWS CLI available on the instance
- Nginx installed on the instance

## How to Reproduce

1. Launch an Ubuntu EC2 instance and attach an IAM role with SSM and CloudWatch permissions.
2. Install Nginx: `sudo apt update && sudo apt install nginx -y`
3. Create `health-check.sh` (Stage 5) and schedule it every minute with cron.
4. Create the CloudWatch alarm on `SelfHealingProject/NginxHealth`.
5. Create the Lambda function (Stage 8) with a role allowed to call `ssm:SendCommand`.
6. Create the EventBridge rule that triggers Lambda when the alarm enters `ALARM`.
7. Test it: `sudo systemctl stop nginx` and watch it come back on its own.

## Key Learnings

- Custom CloudWatch metrics turn any service state into something alarms can act on.
- Event-driven remediation with EventBridge and Lambda removes the need for always-on automation servers.
- SSM Run Command lets Lambda operate on instances without SSH keys or open ports.
- Separate, scoped IAM roles for EC2, Lambda and EventBridge keep the design least-privilege.

## Future Improvements

- Add an SNS notification so the team is told when auto-healing happens
- Extend health checks to HTTP status codes instead of only process state
- Add retry limits and a failure escalation path if the restart does not help
- Use an Auto Scaling group to replace the instance when a restart is not enough
- Define the whole stack with Terraform or CloudFormation

## Author

**MD.AFFAN KALYANI**: *AWS, Cloud and DevOps.*