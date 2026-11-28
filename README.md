# EWB-aws-with-devops--intern
AWS VPC Peering lab (ap-south-1): private cross-VPC connectivity between two non-overlapping VPCs with explicit route tables, strict /32 security groups, Bastion SSH ProxyJump, controlled failure testing, and full resource inventory.
# AWS VPC Peering — EWB Cloud Labs (Project 01)

**Student:** Avinash S  
**Region:** `ap-south-1` (Asia Pacific - Mumbai)  
**Tags:** `Project = EWB-VPC-Peering`, `Student = Avinash S`  

## Files in This Repository
- **[Avinash_S_EWB_VPC_Peering.pdf](./Avinash_S_EWB_VPC_Peering.pdf)** — Complete project report (architecture diagram, route tables, security groups, test evidence, controlled failure & recovery, viva answers, and cleanup).
- **[ewb_vpc_peering_inventory.csv](./ewb_vpc_peering_inventory.csv)** — Full inventory of all 17 AWS resources with IDs and CIDRs/IPs.

## Architecture Summary
- **VPC A (`ewb-vpc-a` / `vpc-a5bb1253`):** `10.10.0.0/16`
  - Public Subnet (`ewb-a-public` / `subnet-cd22aadc`): `10.10.1.0/24` + IGW (`ewb-igw-a`) + Bastion (`ewb-bastion`, `10.10.1.10`)
  - Private Subnet (`ewb-a-private` / `subnet-2e087d38`): `10.10.2.0/24` + App-A (`ewb-app-a`, `10.10.2.10`, no public IP)
- **VPC B (`ewb-vpc-b` / `vpc-31ceae2f`):** `10.20.0.0/16`
  - Private Subnet (`ewb-b-private` / `subnet-c470c3eb`): `10.20.1.0/24` + App-B (`ewb-app-b`, `10.20.1.10`, no public IP, no IGW)
- **VPC Peering (`ewb-a-b-peer` / `pcx-1424a71b`):** Active bidirectional peering with explicit routes in `ewb-rt-a-public`, `ewb-rt-a-private`, and `ewb-rt-b-private`.

## Verification Results
| Test | Host | Result |
| :--- | :--- | :--- |
| 01 / Baseline (before peering) | `ewb-app-a` → `10.20.1.10` | 4 transmitted, 0 received, 100% packet loss |
| 02 / Forward Path (after peering) | `ewb-app-a` → `10.20.1.10` | 4 transmitted, 4 received, 0% packet loss |
| 03 / Reverse Path (after peering) | `ewb-app-b` → `10.10.2.10` | 4 transmitted, 4 received, 0% packet loss |
| 04 / Private SSH via ProxyJump | `ewb-bastion` → `ewb-app-b` | Connected (`ewb-app-b` / `10.20.1.10`) |
| 05 / Isolation Check | `ewb-app-a` & `ewb-app-b` | No public IPv4 on either host |
| 06 / Controlled ICMP Failure & Recovery | `ewb-app-a` → `10.20.1.10` | 100% loss when rule removed; 0% loss when restored |
