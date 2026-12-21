---
title: "Week 2 Worklog"
date: 2026-09-02
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Goal

This week I needed to connect to an EC2 instance over SSH and give the instance read and write access to an S3 bucket.

### Work this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Traced traffic through public and private subnets, route tables, an internet gateway and a NAT gateway. Compared security groups with network ACLs. | 09/02/2026 | 09/02/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | Reviewed IAM users, groups, roles and policies and practiced granting only the permissions a task requires. | 09/03/2026 | 09/03/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | Created an S3 bucket for source documents and explored objects, storage classes, bucket policies and versioning. | 09/04/2026 | 09/04/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | Created a VPC, launched EC2 in a subnet and configured security group rules for SSH, HTTP and HTTPS. | 09/05/2026 | 09/05/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | Attached an IAM role to EC2, tested reads and writes to S3 and reviewed the results with my mentor. | 09/06/2026 | 09/06/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Results

I could sign in over SSH and access S3 through the instance role without storing access keys on the server. The exercise helped me distinguish network access from permission to work with the data.
