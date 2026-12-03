# Lab 02: VPC From Scratch

> **Status:** ✅ Complete  ·  **Date:** <!-- YYYY-MM-DD -->  ·  **Time spent:** <!-- ~X hrs -->  ·  **Cost:** <!-- $X.XX (NAT gateways bill hourly, so note this) -->

## Objective
Build a custom VPC by hand, without the wizard, so that every routing and security decision is deliberate. This network is the foundation that Labs 05, 07 and 08 build on.

## Architecture
![VPC diagram](screenshots/architecture.png)
<!-- Draw your actual layout: VPC CIDR, AZs, public and private subnets with their CIDRs, IGW, NAT, route tables, and where the SGs sit. -->

## What I built
<!-- Replace with your real values. -->
| Component | Value |
|---|---|
| VPC CIDR | `10.x.0.0/16` |
| Availability Zones | |
| Public subnets | |
| Private subnets | |
| Internet Gateway | attached to VPC |
| NAT | <!-- NAT Gateway / NAT instance / none --> |
| Route tables | <!-- public: 0.0.0.0/0 → IGW · private: 0.0.0.0/0 → NAT --> |

## Security controls
| ✔ | Control | Why it matters | How I configured it |
|---|---|---|---|
| [ ] | Private subnets for workloads | Nothing internal is directly internet-reachable | |
| [ ] | Security groups (stateful), least-privilege | Only the needed ports, sourced from SGs instead of 0.0.0.0/0 | |
| [ ] | Network ACLs (stateless) as a second layer | Subnet-level deny rules; remember ephemeral return ports | |
| [ ] | No SSH from 0.0.0.0/0 (bastion or SSM Session Manager) | Removes the most-scanned attack surface | |
| [ ] | VPC Flow Logs enabled | Network telemetry for investigation and GuardDuty | |

## Verification: attacker's-eye check
<!-- Example: from outside, nmap the public instance and try to reach the private one. Then check Flow Logs for the REJECT records. -->
- **Attempt:**
- **Result:**
- **Detected by:** <!-- VPC Flow Logs REJECT entries? -->
- **MITRE ATT&CK:** T1046 Network Service Discovery

## Lessons learned
<!-- e.g. SG vs NACL behaviour, the ephemeral-port gotcha, NAT cost. -->
-
