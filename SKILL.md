---
name: rds-extended-support-guard
description: Air-gapped FinOps and Terraform audit skill for AWS RDS, Aurora, and Azure PostgreSQL Extended Support vCPU surcharges ($876-$1,752/vCPU/year, Multi-AZ billed 2x). Use when auditing aws_db_instance, aws_rds_cluster, MySQL 5.7/8.0, PostgreSQL 11-14, or engine_lifecycle_support traps.
---

# AWS RDS / Aurora & Azure PostgreSQL Extended Support Tax Audit Skill

Use this zero-dependency offline skill to audit Terraform repositories for databases silently paying (or approaching) **AWS RDS / Aurora Extended Support** (`$0.10/vCPU-hr = $876/vCPU/yr` in Years 1–2; `$0.20/vCPU-hr = $1,752/vCPU/yr` in Year 3; Multi-AZ standbys billed 2x; zero Reserved Instance discount) and **Azure PostgreSQL Flexible Server** (`$613.20/vCore/yr`).

## Verified 2026-2027 Database Lifecycle Cutoffs

- **MySQL 5.7**: Year 3 (`$0.20/vCPU-hr = $1,752/vCPU/yr`) through `2029-06-30`. Upgrading to `8.0` does NOT stop fees — must step `5.7 -> 8.0 -> 8.4`.
- **MySQL 8.0**: Standard support ended `2026-07-31`; actively billing `$0.10/vCPU-hr` since `2026-08-01`.
- **PostgreSQL 11**: Year 3 (`$0.20/vCPU-hr`) since `2026-04-01`.
- **PostgreSQL 12**: Billing `$0.10/vCPU-hr` now; **doubles to `$0.20/vCPU-hr` on `2027-03-01`**.
- **PostgreSQL 13**: Actively billing `$0.10/vCPU-hr` since `2026-03-01`.
- **PostgreSQL 14**: Standard support ends `2027-02-28` (`$0.10/vCPU-hr` starts `2027-03-01`; Azure PG 14 starts `2027-02-01`).

## Step 1: Run the Offline Read-Only Auditor

```bash
python3 -B scripts/audit_rds_extended_support.py --path . --json-out ./rds_extended_support_audit.json
```

## Step 2: Critical Terraform Traps to Avoid

1. **Silent Default Enrollment**: Omitting `engine_lifecycle_support = "open-source-rds-extended-support-disabled"` automatically enrolls new DBs into Extended Support.
2. **Immutable Enrollment Trap (`terraform-provider-aws` #44552/#51081)**: Adding `engine_lifecycle_support = "open-source-rds-extended-support-disabled"` in-place on an ALREADY-ENROLLED RDS instance silently does nothing. You must run a major version upgrade (`allow_major_version_upgrade = true` + new `aws_db_parameter_group` with `create_before_destroy = true` + `blue_green_update { enabled = true }`).
3. **MySQL Two-Step Path**: Never stop at MySQL 8.0 when upgrading from 5.7; target `8.4` LTS.

## Step 3: FinOps CSV, Blue/Green Upgrade Plan & CUR SQL

For automated generation of `rds_finops_bleed_report.csv`, `rds_blue_green_upgrade_plan.md`, `rds_upgrade_patch.tf`, and `cur_cost_explorer_query.sql`, see the **RDSGuard Pro CLI ($29)** and **Multi-Account Platform Pack ($149)** in `README.md`.
