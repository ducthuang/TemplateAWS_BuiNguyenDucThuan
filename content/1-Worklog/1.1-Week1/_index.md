---
title: "Week 1 Worklog"
date: 2026-08-26
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Goal

I started the internship by meeting the First Cloud AI Journey (FCAJ) team. My first goal was to launch a server on AWS and check it from both the web console and the command line.

### Work this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 4 | Met the FCAJ team and reviewed the internship guidelines. | 08/26/2026 | 08/26/2026 |  |
| 5 | Explored AWS services for compute, storage, networking and databases. | 08/27/2026 | 08/27/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | Set up an AWS Free Tier account, explored the AWS Management Console and installed the AWS CLI. | 08/28/2026 | 08/28/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 2 | Reviewed EC2 instance types, Amazon Machine Images (AMIs), EBS volumes, SSH access and Elastic IP addresses. | 08/31/2026 | 08/31/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | Launched an EC2 instance, connected over SSH and attached an EBS volume. | 09/01/2026 | 09/01/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Results

I connected to the EC2 instance over SSH. To get familiar with both tools, I compared the details in the AWS Management Console with the output from the AWS CLI.

![AWS Free Tier account](accfree.jpg)

![AWS Management Console](console.jpg)

After setting the default region, I used the AWS CLI to check my account, list regions, inspect running EC2 instances and manage key pairs.

![Local AWS CLI configuration](caidatvacauhinh.jpg)

![Checking services with the AWS CLI](dichvu.jpg)

**The same resource in both tools**

![Resources in the AWS console](dongboweb.jpg)

![The same resources in the AWS CLI](dongbocmd.jpg)
