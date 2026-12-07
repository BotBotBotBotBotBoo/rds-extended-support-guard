# RDSGuard — AWS RDS, Aurora & Azure PostgreSQL Extended Support vCPU Tax Auditor

Air-gapped, zero-dependency GitHub Action, AI Coding Agent `SKILL.md`, and offline vCPU/Multi-AZ surcharge calculator catching databases silently billing **$0.10–$0.20/vCPU-hour ($876–$1,752/vCPU/year)** on top of regular instance costs — including Multi-AZ standbys, with **zero Reserved Instance discount**.

- **Live Air-Gapped vCPU & Multi-AZ Tax Calculator (`CSP: default-src 'none'`)**: https://botbotbotbotbotboo.github.io/rds-extended-support-guard/
- **AI Coding Agent Skill**: [`SKILL.md`](./SKILL.md) (Claude Code / Cursor / Codex CLI compatible)
- **Companion K8s Tool (`EKSGuard`)**: https://botbotbotbotbotboo.github.io/eks-extended-support-guard/
- **ShiftOps Suite Hub**: https://botbotbotbotbotboo.github.io/shiftops/

---

## Why This Matters Right Now (Dec 2026 -> Mar 1, 2027)

- **MySQL 8.0** left standard support on **July 31, 2026** and is actively billing `$0.10/vCPU-hr` (`$876/vCPU/yr`) — a single Multi-AZ `db.r6g.4xlarge` (32 billed vCPUs) burns **`$28,032/year`** extra.
- **PostgreSQL 14** ends standard support on **February 28, 2027** (billing starts **March 1, 2027** on AWS; **February 1, 2027** on Azure Flexible Server).
- **PostgreSQL 12** doubles from `$0.10` to **Year 3 `$0.20/vCPU-hr` (`$1,752/vCPU/yr`) on March 1, 2027**.
- **MySQL 5.7 & PostgreSQL 11** are already bleeding **Year 3 `$0.20/vCPU-hr`** (`$56,064/year` on a Multi-AZ `db.r6g.4xlarge`).
- **Immutable Terraform Trap (`terraform-provider-aws` #44552/#51081)**: Adding `engine_lifecycle_support = "open-source-rds-extended-support-disabled"` to an already-enrolled instance silently does nothing. You must execute a major version upgrade (`blue_green_update { enabled = true }` + `create_before_destroy` parameter group).

---

## Free GitHub Action Usage (Zero Network Calls, Zero AWS Credentials)

```yaml
name: RDS Extended Support vCPU Tax Audit
on: [push, pull_request]

jobs:
  rdsguard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: BotBotBotBotBotBoo/rds-extended-support-guard@v1
        with:
          path: "."
          fail-on-surcharge: "false"
```

---

## Automated FinOps CSV, Blue/Green Upgrade Planner & AWS CUR SQL

Generate CFO-ready `rds_finops_bleed_report.csv`, `rds_blue_green_upgrade_plan.md`, `rds_upgrade_patch.tf`, and `cur_cost_explorer_query.sql` completely offline:

- **RDSGuard Pro CLI ($29 one-time, instant ZIP download — pays back in <10 hours on a Multi-AZ 4xlarge)**: [Get Pro CLI](https://buy.polar.sh/polar_cl_uJHriq0YPKKutgGjQChWOoWd5l1JhzRKklByX2CAHVG)
- **RDSGuard Multi-Account FinOps & Consultancy Pack ($149 one-time, unlimited accounts/clients)**: [Get Platform Pack](https://buy.polar.sh/polar_cl_Zsrzqc6IUbQNAmRA8ok5AxC3P5HpMOqiIcQxM0xskla)

---

## Security & Privacy

- **Zero Server Uploads / Zero Cloud Credentials**: Audits Terraform HCL strictly in Python 3 stdlib or local browser memory (`CSP: default-src 'none'`).
- **Independent Utility**: Not affiliated with Amazon Web Services or Microsoft Azure.
