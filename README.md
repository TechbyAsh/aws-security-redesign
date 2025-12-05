🛡️ AWS Security Hardening Lab
Transforming a Vulnerable Application into a Secure, Production-Ready AWS Architecture

This repository documents a full end-to-end AWS security transformation project, where an intentionally vulnerable application is deployed, assessed, redesigned, and rebuilt into a secure, enterprise-grade cloud environment.

This project mirrors real-world cloud security engagements and demonstrates practical AWS architecture, security engineering, and remediation skills.

🚀 Project Overview

This lab walks through:

Deploying a vulnerable web application inside a default, insecure AWS environment

Scanning & documenting vulnerabilities with Nikto

Designing a secure cloud architecture using AWS best practices

Migrating workloads into private subnets behind an Application Load Balancer

Hardening data storage with secure RDS + S3 configurations

Adding AWS WAF for Layer 7 protection

Producing before/after evidence to illustrate the security transformation

This project is ideal for:

AWS Solutions Architect Portfolio

Security Engineer Portfolio

Cloud Security Labs

Interview discussion

Hands-on AWS learning

📂 Repository Structure
aws-security-hardening-lab/
│
├── README.md
│
├── architecture/
│ ├── phase1-vulnerable-architecture.png
│ ├── phase2-secure-vpc-architecture.png
│ ├── phase3-alb-private-ec2-architecture.png
│ ├── phase4-rds-s3-secure-architecture.png
│ └── phase5-waf-protection-architecture.png
│
├── evidence/
│ ├── nikto/
│ │ ├── juice_scan.txt
│ │ └── Nikto_Security_Assessment_Report.pdf
│ └── screenshots/
│
├── reports/
│ ├── Phase1-Vulnerability-Assessment.pdf
│ ├── Phase2-VPC-Build.pdf
│ ├── Phase3-Migration-Report.pdf
│ ├── Phase4-Storage-Database-Hardening.pdf
│ └── Phase5-WAF-Defense-Layer.pdf
│
├── scripts/
│ ├── user-data.sh
│ └── run-nikto.sh
│
└── terraform/
├── vpc.tf
├── ec2.tf
├── alb.tf
├── rds.tf
├── waf.tf
└── variables.tf

🧪 Phase 1 — Deploying the Vulnerable Application
Goals:

Launch EC2 in the default VPC with public exposure

Deploy OWASP Juice Shop using Docker

Create intentionally insecure security groups

Run a full Nikto vulnerability scan

Document security issues

Artifacts included:

📄 evidence/nikto/juice_scan.txt
📄 evidence/nikto/Nikto_Security_Assessment_Report.pdf
📄 evidence/screenshoots/phase-1
📄 reports/Phase 1 — Vulnerability Assessment Report.pdf
![Phase 1 Vulnerable Architecture](architecture/phase1-vulnerable-architecture.png)

This phase establishes the baseline weaknesses before applying remediation.

🏗️ Phase 2 — Building the Secure VPC
Implemented:

Custom VPC (10.0.0.0/16)

Public + Private Subnets

Internet Gateway

NAT Gateway

Public + Private Route Tables

Segmentation for ALB, Bastion, EC2, RDS

Artifacts:

📄 Phase2-VPC-Build.pdf
🖼️ Network diagrams in /architecture

This creates the foundation for secure workloads.

🔒 Phase 3 — Migrating EC2 into Private Subnets
Implemented:

Application Load Balancer (public)

EC2 app servers (private)

Bastion host for SSH

Target group registration + health checks

Removal of public exposure

Artifacts:

📄 Phase3-Migration-Report.pdf
🖼️ Updated architecture diagrams

This phase moves compute into a zero-trust posture.

🗄️ Phase 4 — Securing Storage and Databases
Implemented:

RDS in private subnets

AES-256 KMS encryption

No public exposure

S3 with bucket policies, KMS, and VPC Gateway Endpoint

IAM role least-privilege design

Artifacts:

📄 Phase4-Storage-Database-Hardening.pdf
🖼️ RDS + S3 architecture diagram

This completes the secure data layer.

🛡️ Phase 5 — AWS WAF Defense Layer
Implemented:

Web ACL associated with ALB

AWS Managed Rule Groups

Rate limiting

Custom IP rules

Logging to S3

Tuning → Enforcement

Artifacts:

📄 Phase5-WAF-Defense-Layer.pdf
🖼️ WAF architecture diagram

Establishes the application’s perimeter defense.

🔧 Technologies Used

AWS EC2

AWS VPC

AWS ALB

AWS RDS

AWS S3 + KMS

AWS WAF

IAM

CloudWatch

Nikto Vulnerability Scanner

Docker

Linux (Amazon Linux 2 / 2023)

📘 How to Reproduce This Lab

Deploy vulnerable EC2 instance → run Juice Shop

Run Nikto scan → export evidence

Build secure VPC & subnet structure

Migrate EC2 → add ALB + Bastion

Deploy RDS → secure connectivity

Secure S3 → add VPC Endpoint & bucket policies

Deploy WAF → test with attacker simulations

Document before/after state

Step-by-step instructions are included in the /reports folder.

🧑‍💻 Author

Ashley Johnson Jackson (TechByAsh)
Cloud & Mobile Engineer • AWS Architect in Progress • Security Enthusiast

⭐ Want to Explore This Architecture?

Diagrams are available in /architecture.
Detailed walkthroughs are found in /reports.
