# Lab 01: Account Hardening

> **Status:** ✅ Complete  ·  **Date:** <!-- YYYY-MM-DD -->  ·  **Time spent:** <!-- ~X hrs -->  ·  **Cost:** <!-- $X.XX -->

## Objective
Lock down a brand-new AWS account before building anything in it. A fresh account's root user has full access and no guardrails, so attackers who get those credentials go straight for crypto-mining and resource abuse.

## Architecture
![Account security baseline](screenshots/architecture.png)
<!-- Diagram idea: root (MFA, no keys, locked away) → admin identity → CloudTrail → S3 log bucket, with GuardDuty and Budgets alerts going to your email. -->

## Security controls
<!-- Tick what you did and fill in the "How" column with what you actually configured. Delete rows you skipped, or move them to "Next time". -->
| ✔ | Control | Why it matters | How I configured it |
|---|---|---|---|
| [ ] | MFA on root user | Root can't be restricted by IAM; MFA is the last line of defense | |
| [ ] | No root access keys | Leaked root keys mean full account takeover | |
| [ ] | Separate admin identity (IAM Identity Center or IAM user + MFA) | Day-to-day work never touches root | |
| [ ] | IAM password policy | Enforces length and complexity for IAM users | |
| [ ] | CloudTrail trail, all regions, log file validation | Audit trail for every API call; validation detects tampering | |
| [ ] | Budget + billing alerts | Catches abuse (crypto-mining) and runaway costs early | |
| [ ] | GuardDuty enabled | Managed threat detection on CloudTrail, VPC Flow and DNS logs | |
| [ ] | IAM Access Analyzer | Flags resources shared outside the account | |
| [ ] | S3 Block Public Access (account level) | Prevents accidental public buckets | |
| [ ] | Alternate security contact set | AWS can reach you about incidents | |

## Verification: attacker's-eye check
<!-- Example: sign in with the admin identity and try a denied action, or generate a GuardDuty sample finding. Did CloudTrail or GuardDuty show it? -->
- **Attempt:**
- **Result:**
- **Detected by:**
- **MITRE ATT&CK (Cloud):** T1078.004 Valid Accounts: Cloud Accounts

## Screenshots
<!-- Put these in ./screenshots/ with account IDs redacted: root MFA enabled, CloudTrail trail settings, budget alert, GuardDuty summary. -->

## Lessons learned
<!-- Your own words: what surprised you, what you'd automate next time (→ Lab 10 Terraform). -->
-
