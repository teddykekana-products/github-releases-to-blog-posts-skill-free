# AWS Cloud Costs (deployed stack)

These are estimates for the deployed engine in **us-east-1**, the engine's
default region (`AWS_REGION=us-east-1` in its `.env.example`). Prices come from
AWS's public price list, published 2026-11-25. Resource sizes come from the
engine's CloudFormation defaults in `infrastructure/`. **Nothing here comes from
a billed run.** Check current prices before you quote a customer, and recompute
if you deploy to another region.

## Unit prices (us-east-1, on-demand)

| Service | What the stack uses | Price |
| --- | --- | --- |
| Bedrock, Claude Opus 4.8 | The `us.anthropic.claude-opus-4-8` regional profile | **$5.50 input / $27.50 output** per million tokens. The global profile is $5 / $25. |
| ECS Fargate, ARM | `content-runner`: 2 vCPU, 4 GB (`content.yaml`) | $0.03238 per vCPU-hour + $0.00356 per GB-hour = **$0.079/hour** |
| EC2 | `t4g.small` n8n host (`compute.yaml`) | **$0.0168/hour** while running |
| Public IPv4 | The EC2 host and each Fargate task (`AssignPublicIp: ENABLED`) | $0.005/hour per address while in use |
| EBS gp3 | 20 GB root + 20 GB data volume, both billed while stopped | $0.08 per GB-month, so **$3.20/month** |
| Secrets Manager | 3 secrets in the templates, plus 1 GitHub PAT per registered repo | $0.40 per secret-month |
| KMS | 1 customer-managed key (`bootstrap.yaml`) | $1 per month |
| CloudWatch | 6 alarms, 1 dashboard, logs kept for 14 days | Alarms $0.10 each per month. Logs are $0.50/GB ingested and $0.03/GB-month stored. Look up the dashboard price on the CloudWatch pricing page. |
| Step Functions (Standard) | The `GenerateContent` state machine | $0.000025 per state transition (the first 4,000 are free) |
| ECR | Container images for the stack | $0.10 per GB-month |

Lambda, API Gateway, DynamoDB (on-demand) and S3 cost fractions of a cent at
this volume. They aren't itemised here.

## Fixed monthly cost (even with zero runs)

| Item | Per month |
| --- | --- |
| EBS: 40 GB of gp3 | $3.20 |
| Secrets Manager: 3 secrets (+$0.40 per registered repo) | $1.20 |
| KMS key | $1.00 |
| CloudWatch alarms (6) | $0.60 |
| **The daily schedule.** `scheduler.yaml` defaults to `ScheduleState: ENABLED` and starts the host every day at 18:00 UTC. It stops at 20:00, or after 30 idle minutes, checked hourly. That's about 30–60 host-hours a month, at $0.0168 for the instance plus $0.005 for the IPv4 address per hour. | $0.65–$1.30 |
| ECR image storage | about $0.05–$0.10 |
| **Total** | **about $7/month**, plus the CloudWatch dashboard |

Deploying with `ScheduleState=DISABLED` drops the daily start, and the host
then starts only when a run needs it. That saves about $0.65–$1.30 a month,
for a total of about $6 a month.

> The engine's own README describes the idle cost as "cents per month (EBS
> storage)". With the default templates, the always-on items above add up to
> about $6–$7 a month. Use this table when you estimate running costs.

## Cost per run (repository run on the deployed stack)

| Item | Basis | Per run |
| --- | --- | --- |
| Fargate `content-runner` | 2 vCPU / 4 GB, with a 60-minute timeout. The actual duration hasn't been measured. | up to about $0.08 |
| n8n host for approval | Started by `notify-n8n` and stopped by idle-stop, so roughly 0.5–1.5 hours | about $0.01–$0.03 |
| Step Functions, Lambda, API Gateway, S3 | A handful of transitions, invocations and objects | under $0.01 |
| **AWS compute subtotal** | | **under $0.15** |
| Claude Opus 4.8 on Bedrock | The deployed written-core run (blog, README, docs, architecture summary, release notes and diagram) **hasn't been measured**. | see below |

**About the Bedrock tokens:** the measured local set of blog plus
architecture uses about 16k–33k input tokens and 10k–45k output tokens. At
Bedrock's `us.` price for Opus 4.8, and allowing for its tokenizer using up to
1.35× as many tokens, that set would cost **about $0.35–$1.90**. The written
core produces more formats, so expect it to cost more. Treat that figure as a
floor until a run is measured.

If Bedrock is throttled, the router falls back to the Anthropic API, where
Opus 4.8 costs $5 / $25 per million tokens. That's slightly cheaper than the
`us.` Bedrock profile.

**Reruns:** artifacts that already exist in S3 are reused, so rerunning costs
only the compute for the missing stages.

## Example month

| Usage | Estimate |
| --- | --- |
| Idle (deployed, no runs) | about $7 |
| 4 runs per month | about $7 + 4 × (compute under $0.15 + tokens from about $0.35) = **from about $9**, until the token cost is measured |

## How to get real numbers

1. Turn on AWS Cost Explorer, and tag the stacks so costs can be grouped.
2. Run one repository run, then compare Bedrock token usage (in CloudWatch, under
   `AWS/Bedrock` `InputTokenCount` / `OutputTokenCount`) and Fargate task
   durations against this sheet.
3. Replace the cost ranges in `SKILL.md` and `README.md` with the measured
   figures.
