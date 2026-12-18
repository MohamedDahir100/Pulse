# Pulse

A serverless uptime monitor and public status page, built and run on AWS.

Pulse checks a list of websites on a schedule. It records whether each one is up and how fast it responded, emails an alert when a site goes down, and publishes the results to a status page. All of the infrastructure is defined in Terraform and deployed by a GitHub Actions pipeline that stores no AWS keys.

> **Status:** early development. v1 is being built now. This README describes the target design, and the roadmap below shows what is finished.

## Planned architecture

```
EventBridge Scheduler ──triggers──▶ Lambda checker (container image in ECR) ──HTTP checks──▶ monitored sites
                                          │
                 ┌────────────────────────┼────────────────────────┐
                 ▼                        ▼                        ▼
            DynamoDB                 SNS topic                S3 bucket ──▶ CloudFront
         (check results)           (email alerts)        (status.json + page)  (public status page)
                                          ▲
                                          │ alarms
                                     CloudWatch
                          (logs, dashboard, alarms on the checker)

Deploy path: push to main ──▶ GitHub Actions (OIDC, no stored keys) ──▶ terraform apply
```

## Stack

| Piece | Tool | Why |
| --- | --- | --- |
| Infrastructure | Terraform (remote state in S3) | Repeatable; can be destroyed and rebuilt in one command |
| CI/CD | GitHub Actions with OIDC | Short-lived credentials, no AWS keys stored in GitHub |
| Checker | AWS Lambda (container image in ECR) | No servers to patch, pay per run |
| Schedule | Amazon EventBridge Scheduler | Cron in the cloud, no always-on machine |
| Storage | Amazon DynamoDB | Serverless; fits lookups by site and time |
| Alerts | Amazon SNS (email) | Simplest reliable way to send an alert |
| Status page | Amazon S3 + CloudFront | Cheap, fast static hosting |
| Observability | Amazon CloudWatch | Logs, dashboard and alarms for the monitor itself |
| Access | One IAM role per component | Least privilege |

## Roadmap

### v1: the full pipeline, end to end
- [ ] AWS account guardrails: MFA, budget alert, no long-lived keys
- [ ] Terraform skeleton with S3 remote state
- [ ] Scheduled Lambda checks sites, writes results to DynamoDB, emails on failure
- [ ] GitHub Actions pipeline with OIDC: build image, `terraform apply` on push to `main`
- [ ] Public status page (S3 + CloudFront)
- [ ] CloudWatch dashboard and alarms; IAM least-privilege review
- [ ] Architecture diagram and "what I'd improve" section

### v2: production-style features
- [ ] Multi-region checks (3 regions) with 2-of-3 agreement before alerting
- [ ] SQS fan-out with retries and a dead-letter queue
- [ ] Terraform modules with separate dev and prod environments
- [ ] Plan-on-PR, Checkov and Trivy security scans, manual approval for prod
- [ ] SLOs with error-budget burn-rate alarms
- [ ] Game days with written postmortems

## Security

- No AWS access keys in this repository or in GitHub secrets. CI/CD assumes an IAM role through GitHub OIDC, and that role trusts only this repository's `main` branch.
- Each component has its own IAM role, scoped to the actions it uses.
- S3 buckets block public access; the status page is served only through CloudFront.
- Terraform state, variable files and secrets are never committed (see `.gitignore`).

## Author

Mohamed Dahir · [GitHub](https://github.com/mohameddahir100) · [LinkedIn](https://www.linkedin.com/in/mohamedadahir)
