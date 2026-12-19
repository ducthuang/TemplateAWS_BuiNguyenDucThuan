---
title: "Week 2 Worklog"
date: 2026-09-02
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
### Week 2 Objectives:

* Master basic networking architecture on AWS (VPC, Subnet, Security Group) and Identity and Access Management (IAM).
* Practice provisioning and configuring EC2 virtual servers and S3 storage as the infrastructure foundation for the internship project.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 2   | - Research Amazon VPC service: <br>&emsp; + Design VPC, Public/Private Subnets <br>&emsp; + Internet Gateway, NAT Gateway, Route Tables <br>&emsp; + Security Groups & Network ACLs <br>                                                | 09/02/2026 | 09/02/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 3   | - Learn about access management with AWS IAM: <br>&emsp; + IAM Users, Groups, Roles, and Policies <br>&emsp; + Principle of Least Privilege <br>                                                                                       | 09/03/2026 | 09/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Explore Amazon S3 storage service: <br>&emsp; + Buckets, Objects, and Storage Classes <br>&emsp; + Bucket Policies & Versioning <br>                                                                                                 | 09/04/2026 | 09/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - **Practice:** Networking & Compute Lab: <br>&emsp; + Create a Custom VPC and deploy an EC2 instance within a Subnet <br>&emsp; + Configure Security Groups to open required ports (SSH, HTTP/HTTPS) <br>                             | 09/05/2026 | 09/05/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - **Practice:** Connect EC2 to S3 securely using an IAM Role <br> - Summarize Week 2 AWS infrastructure knowledge with the mentor <br>                                                                                                 | 09/06/2026 | 09/06/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Week 2 Achievements:

* Understood how to design and isolate secure networks on AWS using Amazon VPC, including:
  * Custom VPC and Public/Private Subnets
  * Internet Gateway and Route Tables
  * Security Groups and Network ACLs

* Mastered secure permission management through IAM Roles instead of hard-coding Access Keys, adhering to the Principle of Least Privilege.

* Created and configured an Amazon S3 Bucket to store raw documents for the upcoming project.

* Successfully deployed an EC2 instance on a custom VPC and established a secure SSH connection.

* Integrated EC2 with S3 via IAM Roles to read and write data securely without storing credentials on the server.