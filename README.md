# CloudContent governance

CloudContent uses Terraform to manage AWS organization policies and spending alerts. One design decision connects this repository directly to the workload: the sandbox OU blocks NAT gateway creation. The private EC2 lab reaches the AWS services it needs through VPC endpoints.

```mermaid
flowchart TD
  Org[AWS Organizations] --> OU[Sandbox OU]
  Policy[Deny NAT gateway creation] --> OU
  OU --> EC2[Private EC2 workload]
  EC2 --> ECR[ECR endpoints]
  EC2 --> SSM[Systems Manager endpoints]
  EC2 --> S3[S3 gateway endpoint]
```

In the companion lab, the instance retrieves its container image from ECR, including its layers through S3. Systems Manager delivers the Ansible configuration. An operator checks the application over a Session Manager tunnel. Interface endpoints carry hourly and data-processing charges, so the number of endpoints and availability zones matters when comparing this design with NAT. [Workload runbook](https://github.com/rochaOps/cloudcontent-infrastructure/tree/main/labs/compute-ec2-ecr)

| Directory | What to review |
|---|---|
| [bootstrap](bootstrap) | Terraform bootstrap configuration |
| [organization](organization) | Organization structure, policy definitions and their attachments |
| [finops](finops) | AWS Budgets, anomaly detection and SNS notifications |

To trace a guardrail, start at its attachment, identify the target OU, then read the actions and conditions in the policy. For spending controls, follow the budget or anomaly monitor to its notification destination. [Sandbox policies](organization/scp.tf) · [FinOps configuration](finops)
