# AWS Career Labs

Hands-on AWS labs for security and infrastructure. Each one is built from scratch, hardened, verified, and torn down. These labs are part of my path toward cloud and AI infrastructure security: **AWS SAA-C03 → RHCSA → OpenShift EX280 → AI Infrastructure Security**.

Every lab write-up follows the same format (see [`TEMPLATE.md`](TEMPLATE.md)): objective, architecture diagram, build steps, security controls, verification (including an attacker's-eye check), cost and cleanup, and lessons learned.

## Lab roadmap

| # | Lab | Focus | Status |
|---|-----|-------|--------|
| 01 | [Account Hardening](01-account-hardening/) | Root lockdown, MFA, CloudTrail, budgets, GuardDuty | ✅ Complete |
| 02 | [VPC From Scratch](02-vpc-from-scratch/) | Subnets, route tables, IGW/NAT, SGs vs NACLs | ✅ Complete |
| 03 | [S3 Security](03-s3-security/) | Block Public Access, bucket policies, encryption, access logging | ⬜ Planned |
| 04 | [IAM Deep Dive](04-iam-deep-dive/) | Least privilege, roles, policy evaluation, privilege-escalation paths | ⬜ Planned |
| 05 | [Three-Tier Architecture](05-three-tier-architecture/) | ALB → app tier → RDS, private subnets | ⬜ Planned |
| 06 | [Serverless Pipeline](06-serverless-pipeline/) | Lambda, API Gateway, event-driven processing | ⬜ Planned |
| 07 | [SOC Lab](07-soc-lab/) | CloudTrail / GuardDuty / Security Hub detections, ATT&CK for Cloud | ⬜ Planned |
| 08 | [Active Directory](08-active-directory/) | AWS Managed Microsoft AD / EC2 domain controllers | ⬜ Planned |
| 09 | [Migration Lab](09-migration-lab/) | Lift-and-shift of an on-prem workload | ⬜ Planned |
| 10 | [Terraform](10-terraform/) | Rebuild earlier labs as infrastructure as code | ⬜ Planned |
| 11 | [Python Automation](11-python-automation/) | boto3 security auditing scripts | ⬜ Planned |
| 12 | [AI Infrastructure](12-ai-infrastructure/) | SageMaker / Bedrock deployment and security | ⬜ Planned |

## Ground rules

- **No secrets in this repo.** Account IDs, ARNs, IPs, and keys are redacted in all screenshots and configs.
- **Everything gets torn down** after each lab, and each write-up records what it cost.
- **Purple team lens:** each lab ends with "how would an attacker abuse this, and would I detect it?"
