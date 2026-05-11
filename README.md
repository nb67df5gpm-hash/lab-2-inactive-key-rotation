# Lab 2: Inactive Key Rotation — My Implementation

A Python automation tool that audits AWS IAM access keys for compliance with rotation policies. Built as part of a GRC (Governance, Risk, Compliance) engineering lab.

## What This Does

Scans every IAM user in an AWS account, evaluates each access key against age and last-used thresholds, classifies risk, and produces audit-ready reports mapped to **SOC 2 CC6.1** and **NIST 800-53 IA-4**.

## My Run Results

I executed this against my own AWS account and found:

| Metric | Before Remediation | After Remediation |
|---|---|---|
| Total users | 2 | 1 |
| Total access keys | 2 | 1 |
| Critical risk keys | **1** | **0** |
| Compliance status | NON_COMPLIANT | PARTIALLY_COMPLIANT |

### Finding

A stale access key (130 days old, last used 130 days ago) was identified on an unused IAM user. I remediated by removing the user and its key, which dropped critical-risk count to zero.

## Tech Stack

- **Python 3.14** with `boto3` AWS SDK
- **AWS IAM** APIs: `ListUsers`, `ListAccessKeys`, `GetAccessKeyLastUsed`, `GetLoginProfile`
- **Output formats:** JSON (technical) + CSV (executive summary)

## How to Run

```bash
# 1. Clone and enter the directory
git clone https://github.com/YOUR_USERNAME/lab-2-inactive-key-rotation.git
cd lab-2-inactive-key-rotation

# 2. Set up venv
python3 -m venv venv
source venv/bin/activate
pip install boto3

# 3. Configure AWS credentials (use a read-only IAM user)
aws configure
aws sts get-caller-identity   # verify

# 4. Run
python inactive_key_checker.py
```

### Custom Thresholds

```bash
python inactive_key_checker.py --key-age-threshold 60 --last-used-threshold 30
```

## Required IAM Permissions

The script needs **read-only** IAM access:

```json
{
    "Version": "2012-10-17",
    "Statement": [{
        "Effect": "Allow",
        "Action": [
            "iam:ListUsers",
            "iam:ListAccessKeys",
            "iam:GetAccessKeyLastUsed",
            "iam:GetLoginProfile"
        ],
        "Resource": "*"
    }]
}
```

## Risk Classification Logic

| Risk Level | Criteria |
|---|---|
| **CRITICAL** | Key >180 days old & never used, OR unused >120 days |
| **HIGH** | Key >90 days old & never used, OR unused >90 days |
| **MEDIUM** | Key >60 days old, OR unused >60 days |
| **LOW** | Key >30 days old but recently used |
| **COMPLIANT** | Recent key with active usage |

## Generated Reports (gitignored)

These files contain sensitive AWS account data and are excluded from the repo:

- `inactive_key_analysis_report.json` — per-user technical detail
- `inactive_key_summary.csv` — executive summary for auditors

## Compliance Mapping

- **SOC 2 CC6.1** — Restriction of logical access
- **NIST 800-53 IA-4** — Identifier management

## What I Learned

- AWS access keys persist indefinitely unless explicitly rotated/deleted — automated audits are essential
- `GetAccessKeyLastUsed` returns `None` for never-used keys, requiring careful null handling
- Risk classification needs both *age* AND *usage recency* — an old key in daily use is lower risk than a young key that's never been touched
- Generated audit artifacts must never be committed to public repos — account IDs and usernames are reconnaissance gold for attackers

## Lab Series

This is Lab 2 of a GRC automation series. Next up: Lab 3 — Logging and Monitoring Validation.

## License

MIT — feel free to adapt for your own compliance automation.
