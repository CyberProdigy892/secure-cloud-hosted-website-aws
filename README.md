# Secure Cloud-Hosted Website on AWS

A beginner AWS portfolio project demonstrating secure website hosting, cloud infrastructure, identity and access management, monitoring and auditing.

## Project Overview

The aim of this project was to gain practical experience with Amazon Web Services (AWS) by building and documenting a cloud-hosted website and exploring essential cloud security practices.

I used multiple AWS services to host website content, manage permissions, deploy a Linux server, monitor resources and investigate account activity.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Private website file storage |
| Amazon CloudFront | Content delivery and secure access to S3 |
| AWS IAM | Identity and permission management |
| Amazon EC2 | Linux virtual server |
| Amazon EBS | EC2 storage |
| Amazon CloudWatch | Resource monitoring and alarms |
| Amazon SNS | Email notifications |
| AWS CloudTrail | Account activity auditing |

## Security Features

- S3 Block Public Access enabled.
- CloudFront Origin Access Control (OAC) configured.
- Server-side encryption using SSE-S3.
- IAM read-only policy for EC2 access to S3.
- EC2 SSH access restricted to my IP address.
- Multi-factor authentication (MFA) enabled.
- AWS monthly budget configured.

## Practical Exercises

- Hosted a website using a private S3 bucket and CloudFront.
- Created an IAM policy and EC2 role using least-privilege permissions.
- Connected to an Amazon Linux 2023 EC2 instance.
- Practised Linux commands and AWS CLI.
- Tested S3 read-only permissions and confirmed that an upload attempt was denied.
- Created a CloudWatch dashboard and CPU alarm.
- Configured SNS email notifications.
- Investigated EC2 management events using CloudTrail.

## Project Structure

The repository contains seven documentation sections:

1. Account Security and Billing
2. S3 and CloudFront Website Setup
3. IAM Security
4. EC2 Linux Server
5. CloudWatch Monitoring
6. CloudTrail Auditing
7. Final Project Report

Each section contains written documentation and relevant screenshots.

## Testing and Limitations

The website was successfully accessed through CloudFront. IAM read-only permissions were tested, including a denied upload attempt.

The CloudWatch CPU alarm was configured but not fully tested under high CPU usage. It displayed Insufficient data while the EC2 instance was stopped.

AWS WAF was not enabled due to the estimated additional cost.

## What I Learned

This project helped me develop practical knowledge of:

- AWS cloud infrastructure.
- Website hosting and content delivery.
- IAM roles, policies and least privilege.
- Linux server administration.
- AWS CLI.
- Cloud monitoring and alerting.
- CloudTrail auditing and event investigation.
- Basic AWS cost management.

## Future Improvements

- Explore AWS WAF.
- Perform controlled CloudWatch alarm testing.
- Explore AWS networking and VPC security.
- Develop additional AWS automation projects.

## AWS Architecture

```mermaid

flowchart TB
    V["Website Visitor"]
    CF["Amazon CloudFront"]
    OAC["Origin Access Control (OAC)"]
    S3["Private Amazon S3 Bucket<br/>index.html and style.css"]

    V --> CF
    CF --> OAC
    OAC --> S3

    subgraph IAM["Identity and Access Management"]
        MFA["Root Account MFA"]
        ROLE["ZBA-EC2-S3-ReadOnly-Role"]
        POLICY["ZBA-S3-ReadOnly-Policy"]
        ROLE --> POLICY
    end

    EC2["Amazon EC2<br/>Amazon Linux 2023"]

    ROLE -. "Attached to instance" .-> EC2
    EC2 -->|"List and download objects"| S3

    subgraph MON["Monitoring and Alerts"]
        CW["Amazon CloudWatch<br/>Dashboard and CPU Alarm"]
        SNS["Amazon SNS<br/>Email Notifications"]
        CW --> SNS
    end

    EC2 -. "CPU and network metrics" .-> CW

    subgraph AUDIT["Security Auditing"]
        CT["AWS CloudTrail<br/>Management Event History"]
    end

    AWS["AWS Account Management Activity"]
    AWS --> CT

```




## Project Status

Completed – Beginner AWS Portfolio Project.

Author: CyberProdigy892
