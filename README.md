<p align="center">
  <img src="assets/hero.gif" alt="CDIS Y25 — Cloud Infrastructure and Services" width="100%">
</p>

# CDIS Y25 — Practical and Skill Records

<p align="center">
  <a href="https://github.com/karkalashivareddy/CDIS-Y25-PRATICAL-SKILL"><img src="https://img.shields.io/badge/Repository-CDIS--Y25--PRATICAL--SKILL-0A66C2" alt="Repository"></a>
  <a href="https://github.com/karkalashivareddy/CDIS-Y25-PRATICAL-SKILL"><img src="https://img.shields.io/badge/Course-Cloud%20Infrastructure%20%26%20Services-0A66C2" alt="Course"></a>
  <a href="https://github.com/karkalashivareddy/CDIS-Y25-PRATICAL-SKILL"><img src="https://img.shields.io/badge/Program-B.Tech%20CSE-1F6FEB" alt="Program"></a>
  <a href="https://github.com/karkalashivareddy/CDIS-Y25-PRATICAL-SKILL"><img src="https://img.shields.io/badge/Trimester-5-2EA043" alt="Trimester"></a>
  <a href="#experiment-matrix"><img src="https://img.shields.io/badge/Records-19-2EA043" alt="Records"></a>
  <a href="#experiment-matrix"><img src="https://img.shields.io/badge/Pages-229-2EA043" alt="Pages"></a>
  <a href="#experiment-matrix"><img src="https://img.shields.io/badge/Screenshots-282-2EA043" alt="Screenshots"></a>
  <a href="#github-repository-dashboard"><img src="https://img.shields.io/badge/Branch-main-2EA043" alt="Branch"></a>
</p>

**Verified, screenshot-backed AWS lab records for B.Tech Cloud Infrastructure and Services (25CS2206E).**<br>
This repository is the submission archive and GitHub-facing dashboard for six Practical experiments and twelve Skill experiments (plus one additional Skill record) completed in Trimester 5. Every record is a self-contained PDF prepared in the prescribed institutional format, with an aim, theory, numbered procedure, result and captioned console evidence where screenshots were supplied.

> **Repository note:** the directory name retains the original `PRATICAL` spelling so that existing clone URLs and submission links remain valid. The documentation uses the correct spelling, "Practical".

---

## At a glance

| Metric | Value |
| :--- | :--- |
| Published records | **20** (7 Practical, 12 Skill, 1 additional) |
| Total PDF pages | **229** |
| Captioned screenshots | **282** |
| Approximate repository size | **65.5 MiB** |
| Default branch | `main` |
| Documentation language | Markdown + PDF |
| Evidence standard | Real AWS console captures only; embedded in PDFs |
| Identity consistency | `KARKALA SHIVA REDDY` / `2520030105` on every cover |
| Verification status | PDFs parse cleanly; Skills 8–9 and 10–12 use browser-compatible JPEG image streams with no alpha/SMask so every figure renders in GitHub's PDF viewer |
| Secrets policy | No passwords, MFA seeds, private keys, session tokens or access keys stored |

---

## Overview

The course covers cloud service models, virtualization, compute, storage, identity, networking, automation and monitoring using Amazon Web Services. This archive holds the submitted records for Trimester 5, prepared for the Department of CSE.

Every PDF follows the same layout: institutional cover, `CDIS - Y25` running header, centred page number, numbered steps, a written result and an output section with figures numbered in execution order. The final PDFs are the source of truth; loose screenshots and build scripts are intentionally not tracked.

| Field | Details |
| :--- | :--- |
| Name | Karkala Shiva Reddy |
| Roll number | 2520030105 |
| Section | 3 |
| Program | B.Tech. Computer Science and Engineering |
| Trimester | 5 |
| Course | Cloud Infrastructure and Services |
| Course code | 25CS2206E |
| Course session | 2026–2027 Even Trimester (T5) |
| Record year printed on covers | 2026 |
| Institution | Department of CSE |
| AWS account used for lab evidence | `741973715162` (non-secret lab identifier) |

---

## Contents

- [At a glance](#at-a-glance)
- [Overview](#overview)
- [Learning outcomes](#learning-outcomes)
- [Quick start](#quick-start)
- [Repository structure](#repository-structure)
- [Experiment matrix](#experiment-matrix)
- [Record details](#record-details)
- [Evidence and verification policy](#evidence-and-verification-policy)
- [Known issues and verification notes](#known-issues-and-verification-notes)
- [Security and privacy](#security-and-privacy)
- [Troubleshooting large PDF previews](#troubleshooting-large-pdf-previews)
- [Maintenance checklist](#maintenance-checklist)
- [GitHub repository dashboard](#github-repository-dashboard)
- [Toolchain](#toolchain)
- [Author](#author)

---

## Learning outcomes

Across the nineteen records, the following AWS capabilities are demonstrated:

- **Identity and access:** IAM users, programmatic access, basic execution roles, role attachment and zero-spend billing alerts.
- **Compute:** EC2 launch, Amazon Linux and Ubuntu instances, user data, key pairs, security groups, Instance Connect and instance state control.
- **Storage:** S3 bucket creation, global namespace uniqueness, versioning, object restore, lifecycle rules and S3 Glacier transition.
- **Images and recovery:** custom AMI creation, launch from a custom AMI and cross-Region copy verification.
- **Serverless:** Python Lambda functions, S3 `ObjectCreated` triggers, SQS event-source mapping and JSON test events; Lambda with DLQ configuration and CloudWatch Events scheduled start/stop.
- **Monitoring:** CloudWatch Logs, log groups, log streams and invocation output verification.
- **Networking:** VPC creation, public/private subnets, Internet Gateway and NAT Gateway configuration, route tables, security groups vs. network ACLs (deny priority and stateless return traffic), bastion-host SSH access, NAT instance replacement with source/destination check disabled, and cost/availability/bandwidth comparison.
- **Automation:** AWS CLI v2 configuration, `describe-instances`, `stop-instances`, `start-instances`, `terminate-instances` and STS identity checks.
- **Documentation discipline:** consistent page layout, captioned evidence, Region/resource verification and explicit caveats where evidence is incomplete.

---

## Quick start

### Prerequisites

- Git
- A local PDF viewer
- Optional: Python 3.13 with `pymupdf` for the verification commands below
- Optional: GitHub CLI (`gh`) for checking repository metadata

### Clone and open a record

```bash
git clone https://github.com/karkalashivareddy/CDIS-Y25-PRATICAL-SKILL.git
cd CDIS-Y25-PRATICAL-SKILL
```

Open any record from the [experiment matrix](#experiment-matrix). The PDF links in the matrix are relative and work directly on GitHub.

### Verify the local checkout

```bash
git status --short --branch
git diff --check
```

The expected working state is clean and synchronized with `origin/main`.

---

## Repository structure

```text
CDIS-Y25-PRATICAL-SKILL/
├── assets/
│   └── hero.gif                         # animated repository banner
├── Practical/
│   ├── Practical-1/
│   │   └── CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Practical-2/
│   │   └── CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Practical-3/
│   │   └── CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Practical-4/
│   │   └── CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Practical-5/
│   │   └── CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   └── Practical-6/
│       └── CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf
├── Skill/
│   ├── Skill-1/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill-2/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill-3/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill-4/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill-5/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill-6/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill-7/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill-8/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill-8-Additional/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill-9/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill_10/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   ├── Skill_11/
│   │   └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
│   └── Skill_12/
│       └── CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf
├── .gitattributes                       # marks PDF/GIF assets as binary
├── .gitignore
└── README.md
```

Only final PDFs and the README banner are tracked. Screenshot originals, source documents and temporary build files remain outside the repository.

---

## Experiment matrix

Counts are measured from the final PDFs. "Figures" means captioned `Fig N:` entries; cover/decorative images are excluded.

### Practicals

| No. | Experiment | AWS services | Pages | Figures | Evidence | Record |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| 1 | AWS Free Tier account creation | Free Tier, Console | 4 | 0¹ | One uncaptioned console image | [Practical 1](Practical/Practical-1/CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 2 | MFA, first Linux instance and S3 objects | IAM/MFA, EC2, Instance Connect, S3 | 17 | 25 | Captioned screenshots | [Practical 2](Practical/Practical-2/CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 3 | Custom AMI and EC2 through the AWS CLI | EC2, AMI/EBS, CLI, STS, IAM | 18 | 25 | Console screenshots; CLI part documented in text | [Practical 3](Practical/Practical-3/CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 4 | Python Lambda with SQS trigger | Lambda, SQS, CloudWatch Logs, IAM | 11 | 12 | Real console screenshots | [Practical 4](Practical/Practical-4/CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 5 | VPC and Internet Gateway creation | VPC, Internet Gateway | 7 | 0² | Six numbered console outputs | [Practical 5](Practical/Practical-5/CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 6 | VPC with public/private subnets, Internet Gateway and NAT Gateway | VPC, Subnets, IGW, NAT Gateway, Route Tables | 19 | 39 | Captioned screenshots | [Practical 6](Practical/Practical-6/CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 7 | Creating, Attaching and Resizing an Amazon EBS Volume | EC2, EBS Volume, Linux | 7 | 8 | Real gallery screenshots captured 24 Dec 2026 | [Practical 7](Practical/Practical-7/CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf) |

¹ Practical 1 has no numbered `Fig N:` captions; its single output image is embedded without a figure caption.<br>
² Practical 5 labels its six console outputs as a numbered list instead of `Fig N:` captions.

### Skills

| No. | Skill | AWS services | Pages | Figures | Evidence | Record |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| 1 | IAM user with programmatic access and billing alert | IAM, AWS Budgets, CLI | 14 | 20 | Captioned screenshots | [Skill 1](Skill/Skill-1/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 2 | Ubuntu EC2 instance with Nginx through user data | EC2, VPC, Nginx, Instance Connect | 24 | 39 | Captioned screenshots | [Skill 2](Skill/Skill-2/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 3 | Nginx user-data reference | EC2, user data | 4 | 0 | Documentation only | [Skill 3](Skill/Skill-3/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 4 | S3 versioning, restore and Glacier lifecycle | S3, S3 Glacier | 7 | 11 | Captioned screenshots | [Skill 4](Skill/Skill-4/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 5 | EC2 instance state control from the AWS CLI | CLI, EC2, IAM, STS | 14 | 18 | Setup/auth screenshots; commands in text | [Skill 5](Skill/Skill-5/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 6 | AMI creation, cross-Region copy and Region verification | EC2, AMI/EBS | 12 | 14 | Captioned screenshots; caveat documented | [Skill 6](Skill/Skill-6/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 7 | S3 upload triggering Python Lambda with CloudWatch verification | S3, Lambda, CloudWatch Logs | 13 | 16 | Real gallery screenshots | [Skill 7](Skill/Skill-7/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 8 | SQS-triggered Lambda with Dead-Letter Queue | Lambda, SQS, CloudWatch, IAM | 12 | 16 | Repositioned gallery and existing captures | [Skill 8](Skill/Skill-8/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 9 | Two EC2 instances in public and private subnets of MyVPC, internet access for the public instance and EICE access to the private instance | VPC, EC2, Subnets, Internet Gateway, Route Tables, Security Groups, EC2 Instance Connect Endpoint | 16 | 18 | Real gallery screenshots captured 08 Dec 2026 | [Skill 9](Skill/Skill-9/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 9 (additional) | Earlier Lambda scheduled EC2 start/stop record | IAM, Lambda, EventBridge, EC2 | 10 | 12 | Existing gallery captures; some captions approximate | [Skill 9 additional](Skill/Skill-8-Additional/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 10 | Network ACL denying inbound SSH while the security group allows it | VPC, Network ACLs, Security Groups, Route Tables | 11 | 8 | Real gallery screenshots captured 22 Dec 2026 | [Skill 10](Skill/Skill_10/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 11 | Private1 EC2 instance reached via a public bastion host with NAT gateway outbound access | EC2, Key Pairs, Security Groups, Private Subnets, NAT Gateway | 7 | 4 | Real gallery screenshots captured 22 Dec 2026 | [Skill 11](Skill/Skill_11/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |
| 12 | Replacing the NAT gateway with a NAT instance and comparing cost, availability and bandwidth | EC2, NAT Gateway, NAT Instance, Route Tables, Source/Destination Check | 9 | 5 | Real gallery screenshots captured 22 Dec 2026 | [Skill 12](Skill/Skill_12/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf) |

**Totals:** 19 records · 229 pages · 282 captioned screenshots. The 13 earlier records account for 176 pages and 226 captions; Practicals 5–6 add 26 pages and 39 captions, and Skills 10–12 add 27 pages and 17 captions.

---

## Record details

### Practical 1 — AWS Free Tier account

Created and verified an AWS Free Tier account for provisioning cloud resources. The record covers sign-up, identity and payment verification, activation of `Basic Support - Free`, the `Personal` account type and the three Free Tier categories: `12-Months Free`, `Always Free` and `Short-Term Trials`. The result states the account was created successfully, but the evidence section is a single uncaptioned console image and does not name specific provisioned resources.

### Practical 2 — MFA, Linux instance and S3

Enabled passkey MFA for the root account using Google Password Manager on 12 November 2026. Launched the Amazon Linux 2023 `t3.micro` instance `i-02a5f5fe0ebec9742` from AMI `ami-04005916a1c241ff5` in `eu-north-1b`, connected through EC2 Instance Connect, ran basic Linux commands and terminated it. Created `shiva-s3-bucket-741973715162-eu-north-1-an` with five object extensions (`.pdf`, `.txt`, `.jpg`, `.csv`, `.docx`) and a second bucket `shiva-s3-bucket1-741973715162-eu-north-1-an` to verify global name uniqueness. The second bucket's Block Public Access settings were left unchecked during the naming test; the bucket was empty and was not used for submission evidence.

### Practical 3 — Custom AMI and AWS CLI

**3(a) Amazon Machine Image:** Created `MyUbuntuAMI` (`ami-08c6d22314e8a47c9`) from the Ubuntu instance `MyWEB` (`i-056900710ade36456`) in `eu-north-1`, verified the `Available` state, terminated the source instance and launched `NewOne` (`i-0c32445c58873e75f`) plus two test instances named `instance`.

**3(b) EC2 instance using AWS CLI:** Documented the CLI workflow: configure credentials, set `eu-north-1` and JSON output, list owned AMIs, use `run-instances` with subnet `subnet-0ba8811f9c21b7bc2` and security group `sg-02fd431a7e8857462`, tag the instance `CLIInstance`, verify status checks and terminate it. This part is command-reference documentation; no separate CLI-output figure captions were supplied.

### Practical 4 — Lambda with SQS trigger

Created the `MyFirstPythonLambda` function with runtime `Python 3.12` and `x86_64` architecture, deployed `lambda_function.py`, and tested it with `MyFirstTestEvent`; the result records `Status: Succeeded`. Created the standard `Student-Lambda-Queue`, attached `AWSLambdaSQSQueueExecutionRole` to the execution role, added SQS as an active trigger with batch size 1, and updated the handler to print every message body. The 12 captioned figures use real AWS console captures covering Lambda creation, code editing, testing, trigger setup and queue details; the invocation and CloudWatch evidence are described in the result text rather than separately captioned.

### Practical 5 — VPC and Internet Gateway

Created a Virtual Private Cloud (VPC) and attached an Internet Gateway using the AWS Management Console. The seven-page record documents the prerequisites, services required and the two-step console procedure (Part A: create the VPC; Part B: create and attach the Internet Gateway). Its six console outputs are presented as a numbered list rather than `Fig N:` captions.

### Practical 6 — VPC with public and private subnets, IGW and NAT Gateway

Documented a VPC with a public subnet and two private subnets, an Internet Gateway, a NAT Gateway (`My-NAT-Gateway`) and public/private route tables. The 19-page PDF carries 39 `Fig N:` captioned screenshots. Note: the replacement figures are taken from the user's `MyVPC` (`10.0.0.0/16`) console session, while the Practical 6 text refers to `My-VPC` (`120.0.0.0/16`); the captions follow the executed screenshots.

### Skill 1 — IAM access key and billing alert

Created IAM users `Shiva` and `New` with programmatic access. `AdministratorAccess` was attached, `Shiva` had console access enabled temporarily for testing and `New` remained console-disabled. An access key was generated for programmatic use; no literal access-key values are stored in the record. A `My Zero-Spend Budget` alert was configured with a `$0.01` threshold and email recipient `karkalashivareddy@gmail.com`. The region shown in the console evidence is `Europe (Stockholm)`.

### Skill 2 — Ubuntu EC2 instance with Nginx user data

Launched `ubuntu-nginx-server` (`i-0651a03b837221600`, public IP `54.80.112.210`) from Ubuntu Server 26.04 LTS on `t3.micro` in `us-east-1d`, installed Nginx manually, and verified `Welcome to nginx!`. Launched a second instance `ubuntu2` (`i-06379deb2e2f9189b`, public IP `34.238.163.108`) with a first-boot user-data script that installed and started Nginx. The first `systemctl enable nginx` attempt reported that the unit did not exist; the retry synchronized with the SysV service script. The record also compares Nginx paths with Apache's `/etc/httpd/conf/httpd.conf`.

### Skill 3 — Nginx user-data reference

A condensed documentation-only version of the Skill 2 workflow. It records the same user-data script, security-group requirement and service-name differences between Nginx and Apache. No separate output screenshots were supplied, so the PDF has four pages and no figure captions.

### Skill 4 — S3 versioning and lifecycle

Enabled versioning on `s3bucketversioncdis105` in `ap-south-1`. Uploaded `test.txt` twice with contents `hello world` (11.0 B) and `hello world, this is added in the second version` (48.0 B), deleted the latest version to restore the earlier content, and created the `TestLifeCycle` rule to transition objects to S3 Glacier after 30 days. The 11 captioned figures document the console steps; the test objects were emptied after verification.

### Skill 5 — EC2 control through the AWS CLI

Created the `EC2-CLI-Role` IAM role with `AmazonEC2FullAccess` and attached it to the `MyWeb` instance `i-04653ee77cb211742` in `eu-north-1`. Installed AWS CLI `aws-cli/2.42.1 Python/3.14.10 Linux/7.0.0-1018-aws exe/x86_64.ubuntu.26` and verified the assumed-role identity with `aws sts get-caller-identity`. The record documents `describe-instances`, `stop-instances`, `start-instances` and `terminate-instances` with real state codes; the 18 captioned screenshots cover setup and authentication, while the state-change commands are presented as a command reference.

### Skill 6 — AMI creation and cross-Region copy

Created the Apache web server `MYweb` (`i-0efae0cc7751f3952`) in `ap-south-1`, verified `http://13.203.205.216`, and created `My-WebServer-AMI` (`ami-00b16bb3c8d7a9fbf`). A copy named `My-WebServer-AMI-Singapore` (`ami-08036514b9c4c52ef`) and an instance `MYweb-Singapore` (`i-0d24d11c591233052`) were launched, but the verified console selector, URL and AMI list place both resources in `ap-south-1`, not `ap-southeast-1`. The record includes a Region-verification table, corrective action and 14 captioned screenshots.

### Skill 7 — S3-triggered Lambda with CloudWatch verification

Created the general-purpose bucket `student-s3-lambda-upload-bucket` in `ap-south-1` and deployed the Python function `S3ObjectDetails` with runtime `Python 3.15`. Added an S3 trigger for `All object create events`, verified `Triggers (1)`, uploaded `Project Abstract Submission Form - VERIFICATION.txt`, and confirmed the log group `/aws/lambda/S3ObjectDetails` recorded the bucket name, object name and size `1726 bytes`. The 16 captioned figures use real gallery screenshots from the execution; no generated or synthetic screenshots were used.

### Skill 8 — SQS triggered Lambda with DLQ

Deployed the Python function `SQSProcessor` with runtime `Python 3.12`, configured `MainQueue` to use `DeadLetterQueue` with a maximum receive count of 3, and attached MainQueue as a Lambda trigger with batch size 1. The handler raises an intentional exception for message body `FAIL`; the record describes sending `HELLO` and `FAIL`, retries, and DLQ verification. Screenshot placements were updated using the available gallery and existing PDF captures. The gallery did not contain an SQS handler-code or Monitor-metrics screenshot, and some evidence captions still lack an exact matching capture.

### Skill 9 — Public and private EC2 instances in MyVPC

Created `MyVPC` with IPv4 CIDR `10.0.0.0/16`, `PublicSubnet` (`10.0.1.0/24`, auto-assign public IPv4 enabled) and `PrivateSubnet` (`10.0.2.0/24`, auto-assign disabled). Attached `MyIGW` (`igw-05eb1a14e8a6b0d42`) and created `PublicRT` (`rtb-0d1b8d0364d9da1b0`) with a `0.0.0.0/0` route to the Internet Gateway, plus `PrivateRT` (`rtb-0932077610a26ba2b`) with only the local route. Created `PublicSG` (`sg-0fa5f373b54506779`) with HTTP/SSH ingress and `PrivateSG` (`sg-0411e451acfecd795`) with SSH ingress limited to PublicSG. Launched `Public-EC2` (`i-0148dcac7ec2ae169`) in PublicSubnet with Apache user data and `Private-EC2` (`i-008deeb724fc855b1`) in PrivateSubnet with private IP `10.0.2.151` and no public IPv4 address. Created `EICE-SG` (`sg-07206b6ae288f74ab`) and endpoint `eice-0cdd6648debd06b54`, then connected to Private-EC2 as `ec2-user` and ran `hostname` and `whoami`. The 16-page record uses 18 captioned figures from the 08 December 2026 gallery; Steps 7-8 are documented in text because the gallery did not include the browser welcome-page or failed direct-access captures.

### Skill 9 (additional) — Lambda scheduled EC2 start/stop

Earlier record retained as an additional submission. It describes a Python 3.12 Lambda function named `S3ObjectStartStop`, the `LambdaEC2StartStop` IAM role, Boto3 start/stop actions for EC2 instance `i-0abcdef1234567890`, a `rate(5 minutes)` CloudWatch Events schedule and `start`/`stop` test events. The gallery did not include EventBridge rule, Lambda test-result or monitoring screenshots, so some figures use the closest available Lambda/EC2 captures and do not exactly match their captions. The PDF is unchanged and is stored under `Skill/Skill-8-Additional` as requested.

### Skill 10 — Network ACL denying inbound SSH

Created `Public-Deny-SSH-NACL` (`acl-0d0e18ffa80292f61`) in `MyVPC` with inbound rule 1 set to Custom TCP port 22 from `0.0.0.0/0` = Deny while `PublicSG` (`sg-0fa5f373b54506779`) continued to allow SSH from the internet. Configured stateless outbound rules, associated the NACL with the public subnet and explained why the lower-numbered subnet-level Deny drops SSH before the security group Allow is reached. The 11-page record has 8 captioned gallery figures from 22 December 2026; Fig 8 shows the Subnet associations tab before the association is saved.

### Skill 11 — Bastion host and NAT gateway outbound access

Launched an EC2 instance in `Private1` (`PrivateSubnet`, `10.0.2.0/24`) with no public IPv4 using the `Key` key pair and `Private1-SG` (`sg-0a5a57e2ecf0d7cf7`, SSH sourced from `Bastion-SG`). Connected through the bastion host in the public subnet and ran `sudo yum update` to prove outbound internet access through the NAT gateway via `PrivateRT` (`rtb-0932077610a26ba2b`). The 7-page record has 4 captioned gallery figures from 22 December 2026; the SSH hops and `sudo yum update` terminal output are documented in text because the gallery contained no terminal capture.

### Skill 12 — NAT instance replacement and comparison

Reviewed the managed NAT gateway (`Lab-NAT-GW`, `nat-0c89326fe00784beb`), launched an EC2 instance for the NAT replacement with source/destination check disabled and IP forwarding/MASQUERADE configured, and repointed `PrivateRT`'s `0.0.0.0/0` route to the NAT instance. The result compares cost (hourly + per-GB NAT gateway vs. EC2 instance pricing), availability (AWS-managed AZ redundancy vs. single-instance failover) and bandwidth (auto-scaling up to 45 Gbps vs. instance-type network limits). The 9-page record has 5 captioned gallery figures from 22 December 2026 in execution order: NAT gateway configuration, EC2 launch form, launch success, route editing and `PrivateRT` details.

---

## Evidence and verification policy

1. **Real evidence only.** Screenshots come from actual AWS Management Console sessions. Generated or simulated images are not accepted.
2. **Embedded, not loose.** Evidence lives inside the submitted PDFs. Loose screenshot files are not tracked.
3. **Captions follow execution order.** Figures are numbered `Fig 1`, `Fig 2`, … and referenced in captions immediately below each image.
4. **Consistent presentation.** A4 pages, `CDIS - Y25` header, centred page number, numbered procedure, result and output section.
5. **Identity consistency.** Every cover uses `Roll Number: 2520030105` and `Name: KARKALA SHIVA REDDY`; account aliases in console evidence refer to the same lab account.
6. **Layout checks.** Before publication, every PDF is checked for page count, embedded images, text overflow and missing headers.
7. **Secret scanning.** Tracked text is scanned for credential-shaped strings before each push.

### Verification commands

Check that all README links resolve:

```bash
python -c "import pathlib,re; p=pathlib.Path('README.md'); s=p.read_text(encoding='utf-8'); bad=[h for _,h in re.findall(r'\[([^\]]+)\]\(([^)]+)\)',s) if not h.startswith(('http','#')) and not (p.parent/h).is_file()]; print('broken local links:',bad)"
```

Count records, pages and captioned figures:

```bash
python -m pip install pymupdf

python -c "import pathlib,re,pymupdf; fs=sorted([*pathlib.Path('.').glob('Practical/*/*.pdf'),*pathlib.Path('.').glob('Skill/*/*.pdf')]); rows=[(str(p),len(d:=pymupdf.open(p)),sum(len(re.findall(r'(?im)^\s*fig(?:ure)?\.?\s*\d+',q.get_text())) for q in d)) for p in fs]; [print(*r) for r in rows]; print('TOTAL',len(rows),sum(r[1] for r in rows),sum(r[2] for r in rows))"
```

Expected total after this update: `TOTAL 19 229 282`.

Scan tracked text for credential-shaped strings:

```bash
git grep -nEi 'AKIA[0-9A-Z]{16}|ASIA[0-9A-Z]{16}|BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY|secret[_-]?access[_-]?key' -- .
```

No matches are expected.

Verify the GitHub dashboard metadata:

```bash
gh repo view karkalashivareddy/CDIS-Y25-PRATICAL-SKILL \
  --json description,repositoryTopics,homepageUrl,visibility,defaultBranchRef
```

---

## Known issues and verification notes

These notes are documented rather than hidden, so the archive remains honest about what each screenshot set proves.

- **Skill 6:** the cross-Region copy was submitted with the destination still set to Mumbai (`ap-south-1`). The copied AMI and launched instance are in Mumbai, not Singapore; the record includes the required corrective action.
- **Skill 3:** documentation only. It describes the Nginx user-data workflow but has no output screenshots.
- **Practical 1:** one uncaptioned console image; the specific provisioned resources are not named in the record.
- **Practical 3, part 3(b):** AWS CLI operations are documented as commands and result text; no separate CLI terminal screenshots are captioned.
- **Practical 4:** captions stop at queue details. The test result, sent messages and CloudWatch log entries are described in the result section but are not individually captioned.
- **Skill 5:** the 18 captions cover installation and IAM authentication; instance-state commands are supplied as a command reference.
- **Skill 2:** the first `systemctl enable nginx` attempt failed because the unit did not exist; the retry succeeded through the SysV script.
- **Practical 2:** the second bucket used for the global-name check had Block Public Access unchecked during that temporary test and was left empty.
- **Skill 8:** The Lambda code raises an intentional exception when the message body is `FAIL`; after 3 retries configured for MainQueue the message is moved to DeadLetterQueue. The 16 figure captions span pages 5–12. The available gallery lacks the SQS handler-code and Monitor-metrics captures, and some screenshots do not exactly match their captions. In the procedure, Step 7 is clipped at the end of page 3 and page 4 starts at Step 8.
- **Skill 9 (additional):** The `Skill/Skill-8-Additional` record describes an EC2 start/stop Lambda and scheduled rule. Available screenshots support the console home, EC2 dashboard, IAM, Lambda creation and code figures; matching EventBridge rule, test-result and monitoring captures were not available, so those figures are not fully evidenced by their screenshots. Procedure numbering also skips items 1–5 under Step 4 and repeats item 5 in Step 5.
- **Practical 5:** The six console outputs are listed as numbered steps, not `Fig N:` captions.
- **Practical 6:** The inserted captioned screenshots come from the `MyVPC` (`10.0.0.0/16`) console session, while the surrounding procedure text refers to `My-VPC` (`120.0.0.0/16`); the PDF has not been rewritten to reconcile the naming/CIDR difference.
- **Skill 10:** Fig 8 (`115323.png`) shows the `Subnet associations` tab before the association is saved.
- **Skill 11:** The 22 December gallery contained no SSH terminal or `sudo yum update` output capture; the two-hop connection and package update are documented in the procedure and result text with supporting key-pair, security-group and launch screenshots.
- **Skill 12:** Fig 2 (`174447.png`) is the EC2 launch form with `MyVPC` / `PrivateSubnet` selected and Auto-assign public IP disabled, while a working NAT instance requires a public subnet and an Elastic IP; the text calls out this requirement. The `source/destination check` toggle and `iptables` forwarding commands are described in text rather than shown in dedicated screenshots.

---

## Security and privacy

This repository is public and contains academic evidence from a personal AWS lab account.

- **Never commit** passwords, MFA seeds, secret access keys, session tokens, `.pem`/`.ppk` private keys, presigned URLs or URL query tokens.
- **Non-secret identifiers** such as the roll number, section, resource IDs, bucket names and the AWS account number appear only where they are part of the console evidence.
- **No customer or personal data** should appear in future screenshots.
- If credentials are ever committed, **rotate them first**, then purge the history and ask GitHub Support to clear cached views.
- The credential scan command above is part of the pre-push checklist.

---

## Troubleshooting large PDF previews

GitHub's inline PDF preview can fail on large files. The largest records are Skill 7 (~7.7 MiB), Skill 8 (~7.0 MiB), Skill 9 additional (~6.0 MiB), Practical 4 (~5.5 MiB), Skill 9 (~5.4 MiB), Skill 1 (~5.1 MiB), Practical 3 (~4.8 MiB), Practical 2 (~4.7 MiB) and Skill 2 (~4.2 MiB).

Use **Download raw file** in GitHub's PDF viewer, or download directly:

```bash
curl -L --fail --output record.pdf \
  "https://raw.githubusercontent.com/karkalashivareddy/CDIS-Y25-PRATICAL-SKILL/main/Skill/Skill-9/CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf"
```

Replace the path in the URL with the record you need.

---

## Maintenance checklist

When adding or updating a record:

1. Use the canonical filename: `CDIS_Skill_Record_2520030105_Karkala_Shiva_Reddy.pdf` or `CDIS_Lab_Record_2520030105_Karkala_Shiva_Reddy.pdf`.
2. Keep the institutional cover, header, page numbering, procedure, result and output structure.
3. Embed only real screenshots and caption them in execution order.
4. Run the verification commands above; update the expected totals.
5. Update the repository structure tree, experiment matrix, record details and TOC if a new section is added.
6. Run the secret scan and `git diff --check`.
7. Commit to `main` and push directly; this repository does not use pull requests for record submissions.
8. Re-run `gh repo view` to confirm the GitHub dashboard metadata is still correct.

---

## GitHub repository dashboard

The repository homepage uses this README as its dashboard. The following GitHub-level metadata is kept in sync with it:

| Field | Value |
| :--- | :--- |
| Description | Verified AWS lab records for B.Tech Cloud Infrastructure and Services (25CS2206E): EC2, S3, IAM, Lambda, SQS, CloudWatch, AMIs, AWS CLI, Nginx, lifecycle rules, and screenshot-backed outputs. |
| Topics | `aws`, `amazon-web-services`, `cloud-computing`, `cloud-infrastructure`, `aws-lambda`, `amazon-ec2`, `amazon-s3`, `amazon-cloudwatch`, `iam`, `aws-cli`, `nginx`, `serverless`, `lab-records`, `student-project` |
| Visibility | Public |
| Default branch | `main` |
| Homepage | Not set; the repository itself is the project page |

The description and topics are set with GitHub CLI and are not part of the git commit:

```bash
gh repo edit karkalashivareddy/CDIS-Y25-PRATICAL-SKILL \
  --description "Verified AWS lab records for B.Tech Cloud Infrastructure and Services (25CS2206E): EC2, S3, IAM, Lambda, SQS, CloudWatch, AMIs, AWS CLI, Nginx, lifecycle rules, and screenshot-backed outputs." \
  --add-topic aws \
  --add-topic amazon-web-services \
  --add-topic cloud-computing \
  --add-topic cloud-infrastructure \
  --add-topic aws-lambda \
  --add-topic amazon-ec2 \
  --add-topic amazon-s3 \
  --add-topic amazon-cloudwatch \
  --add-topic iam \
  --add-topic aws-cli \
  --add-topic nginx \
  --add-topic serverless \
  --add-topic lab-records \
  --add-topic student-project
```

---

## Toolchain

| Component | Setup | Use |
| :--- | :--- | :--- |
| Operating system | Windows 11 | Console access, screenshots and document preparation |
| Browser | Google Chrome with AWS Console tabs | All AWS Management Console operations |
| AWS access | Root account with MFA; IAM user for programmatic access | Console work and AWS CLI configuration |
| AWS Regions used | `ap-south-1`, `eu-north-1`, `us-east-1` | Mumbai, Stockholm and N. Virginia lab work |
| AWS CLI | Version 2; `aws-cli/2.42.1` recorded in Skill 5 | CLI part of Practical 3 and all Skill 5 commands |
| Lambda runtimes recorded | Python 3.12 (Practical 4, Skill 5, Skill 8, Skill 9), Python 3.15 (Skill 7) | Serverless handler execution |
| Source control | Git and GitHub, `main` branch | Version history and submission |
| GitHub CLI | `gh` 2.97.0 | Repository description, topics and metadata checks |
| Editor | Visual Studio Code | README and script editing |
| Runtime | Python 3.13 | PDF assembly and verification |
| Python packages | PyMuPDF, Pillow, ReportLab, RapidOCR | Layout, image handling, PDF assembly and OCR checks |
| Evidence capture | Windows screenshot folder, resized before insertion | Output figures in each record |
| Credentials | Stored outside the repository; only non-secret identifiers appear in documents | Security of keys and account data |

---

## Author

**Karkala Shiva Reddy**<br>
B.Tech. CSE — Trimester 5 · Roll 2520030105 · Section 3

- [GitHub](https://github.com/karkalashivareddy)

---

*Maintained as an academic record for the CDIS course. Final PDFs are the submitted source of truth.*
