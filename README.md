# AWS IAM Security and Access Management Lab

## Project Overview

A hands-on AWS cloud security project demonstrating
Identity and Access Management (IAM), role-based
access control, JSON permissions policies and secure
access to Amazon S3 from an EC2 instance.

This project forms part of my AWS Solutions Architect
practical learning portfolio.

## Project Objectives

- Understand AWS Identity and Access Management.
- Create and configure IAM roles.
- Configure JSON permissions policies.
- Associate IAM roles with EC2 instances.
- Understand temporary security credentials.
- Verify IAM identity using AWS STS.
- Enable secure access to Amazon S3.
- Apply the principle of least privilege.
- Troubleshoot IAM authentication issues.

## AWS Services and Technologies

- AWS Identity and Access Management (IAM)
- AWS Security Token Service (STS)
- Amazon EC2
- Amazon S3
- EC2 Instance Profiles
- AWS CLI
- Amazon Linux 2023
- JSON Policies
- IAM Policy Simulator

## AWS Region

EC2 and S3 lab region: Europe (London) - eu-west-2

IAM is a global AWS service.

## Reference Architecture

```mermaid
flowchart TD
    Admin[Cloud Administrator]
    Policy[IAM Permissions Policy]
    Role[IAM Role]
    Profile[EC2 Instance Profile]
    STS[AWS STS]
    EC2[Amazon EC2 - Amazon Linux 2023]
    CLI[AWS CLI]
    S3[Amazon S3 Bucket]

    Admin -->|Configure| Policy
    Policy -->|Attach| Role
    Role --> Profile
    Profile --> EC2
    Role -.->|Temporary credentials| STS
    STS -.-> EC2
    EC2 --> CLI
    CLI -->|Authorised API requests| S3
```

## Practical Implementation

1. Created an IAM role for Amazon EC2.
2. Configured permissions for S3 access.
3. Associated the IAM role with an EC2 instance.
4. Accessed Amazon Linux 2023.
5. Verified AWS CLI availability.
6. Verified the assumed role identity using AWS STS.
7. Listed accessible S3 resources.
8. Uploaded a test file to Amazon S3.
9. Downloaded the test file from Amazon S3.
10. Verified file integrity using SHA-256.

## IAM Trust Policy

The following example allows the EC2 service
to assume an IAM role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Example S3 Permissions Policy

This sanitised reference policy demonstrates
restricted access to a specific S3 bucket.

Replace YOUR-BUCKET-NAME with an authorised
bucket name before using the policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListSpecificBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME"
    },
    {
      "Sid": "ReadWriteBucketObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

## AWS CLI Commands

### Verify AWS CLI Installation

```bash
aws --version
```

### Verify IAM Identity

```bash
aws sts get-caller-identity
```

The STS response confirmed that the EC2 instance
was operating under an assumed IAM role.

### List Bucket Contents

```bash
aws s3 ls s3://YOUR-BUCKET-NAME/
```

### Create a Test File

```bash
echo "Hello AWS IAM Security" > aws-lab-test.txt
```

### Upload a File

```bash
aws s3 cp aws-lab-test.txt s3://YOUR-BUCKET-NAME/
```

### Download a File

```bash
aws s3 cp s3://YOUR-BUCKET-NAME/aws-lab-test.txt downloaded-test.txt
```

### Verify File Integrity

```bash
sha256sum aws-lab-test.txt downloaded-test.txt
```

Matching SHA-256 hashes confirmed that the
uploaded and downloaded files were identical.

## IAM Policy Simulator

The IAM Policy Simulator can be used to evaluate
whether selected actions are allowed or denied.

Example actions for permission testing:

| Action | Expected Result |
|---|---|
| s3:ListBucket | Allowed for specified bucket |
| s3:GetObject | Allowed for specified objects |
| s3:PutObject | Allowed for specified objects |
| s3:DeleteObject | Implicitly denied |
| iam:CreateUser | Implicitly denied |
| ec2:TerminateInstances | Implicitly denied |

These expected results apply to the example policy
in isolation. Other policies and explicit denies
can affect effective permissions.

## Troubleshooting

### Unable to Locate Credentials

An initial AWS CLI authentication issue occurred
because the IAM role was attached to a different
EC2 instance.

The issue was resolved by associating the role
with the correct EC2 instance.

### Access Denied

Recommended troubleshooting steps:

- Verify the current identity using AWS STS.
- Check the IAM role association.
- Review the IAM permissions policy.
- Verify the bucket and object ARNs.
- Check S3 bucket policies.
- Review explicit deny statements.
- Evaluate permissions using IAM Policy Simulator.

## Security Best Practices

- Apply the principle of least privilege.
- Use IAM roles instead of permanent access keys.
- Use temporary security credentials.
- Enable MFA for privileged human accounts.
- Avoid unnecessary wildcard permissions.
- Use IMDSv2 for EC2 instance metadata access.
- Review IAM permissions regularly.
- Never publish credentials or private keys.
- Use AWS CloudTrail for auditing API activity.

## Practical Results

- Successfully configured IAM role-based access.
- Verified assumed role identity using AWS STS.
- Successfully accessed Amazon S3 from EC2.
- Uploaded and downloaded test files.
- Verified file integrity using SHA-256.
- Resolved an IAM role association issue.
- Demonstrated secure access without manually
  configuring permanent AWS access keys.

## Skills Demonstrated

- AWS Cloud Security
- Identity and Access Management
- Role-Based Access Control
- JSON Policy Configuration
- AWS STS Authentication
- Least-Privilege Permissions
- Secure Cloud Storage Access
- Security Troubleshooting
- Technical Documentation

## Future Enhancements

- IAM Access Analyzer
- AWS CloudTrail
- Cross-Account IAM Roles
- AWS Organizations
- Service Control Policies
- AWS Secrets Manager
- AWS KMS Encryption
- Terraform IAM Automation

## Author

Rotiba Oluwafemi David

Network Infrastructure and Cloud Technology Professional

AWS Solutions Architect Learning Portfolio
AWS IAM security, access policies and practical lab documentation
