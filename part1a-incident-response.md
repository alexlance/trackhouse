# Critical Security Incident

**Date:** Monday 16 November 2026

**Classification:** Critical

**Status:** Potentially ongoing. Immediate remediation required.

## 1. Incident status

This incident is classified as **critical**, potentially ongoing, and requires
immediate remediation.

## 2. Containment actions

Actions are assigned to teams and prioritised below.

### Infrastructure Team: Update permissions

**a) Restrict GitHub OIDC authentication**

Adjust infrastructure permissions to ensure only Trackhouse-controlled
repositories can assume roles in our AWS account.

Update the `gha-deploy` IAM role trust policy to restrict the GitHub repository
subject condition from: `repo:*` To: `repo:trackhouse/*`

Ideally, restrict this further to the `trackhouse/platform` repository and (if
practical) the `main` branch.

**b) Restrict IAM PassRole permissions**

Remove unrestricted `iam:PassRole` permissions from the `gha-deploy` role.
PassRole should only be granted for explicitly approved resources.

**c) Disable compromised ECS task definition**

Disable ECS task definition `trackhouse-api:213`.

This task definition must be considered compromised and hostile, as it was
created by the attacker. The existing PassRole permission could potentially be
used to obtain elevated AWS permissions through a malicious ECS task.

### Platform Team: Rotate credentials

**a)** Rotate the Django application secret key.

**b)** Rotate the production PostgreSQL/RDS password.

**c)** Rotate the Stripe API key.

**d)** Disable the unauthorised Trackhouse application account created by the attacker: `support-tmp@proton.me`

### Security Team: Impact assessment

**a)** Investigate CloudTrail and CloudWatch logs to determine whether ECS task
definition `trackhouse-api:213` was executed and, if so, what actions it
performed.

**b)** Determine the specific permissions associated with the compromised
Stripe API key. Review Stripe audit logs to establish whether the key was used.

**c)** Review PostgreSQL database login records to determine whether the
compromised database password was used.

**d)** Retrieve a definitive inventory of customer data files that were
successfully exfiltrated.

## 3. Leadership update

Our infrastructure monitoring system alerted us to a security breach targeting
Trackhouse. The attacker successfully exfiltrated (downloaded) a number of
customer audio files over the weekend.

At this stage, two customers appear to be affected: **Northbridge Records and
Saltwater Music**.

The root cause was a GitHub deployment pipeline with a suboptimal security
configuration. This configuration allowed a GitHub account outside the
Trackhouse organisation to perform unauthorised actions within our AWS
infrastructure.

In addition to the customer files being extracted, several important
credentials were successfully stolen from our credential storage system:

- Web application secret key.
- Production database password.
- Stripe API key.

Our immediate priorities are to restrict infrastructure permissions and rotate
the compromised credentials.

We will need to inform Northbridge within the next 72 hours, in accordance with
our SLA, and notify Saltwater as soon as appropriate based on our legal
obligations.

Once the immediate threat has been contained, we will conduct a deeper impact
assessment and develop a plan to prevent similar attacks in the future.

## 4. Notifications and responsibilities

| Team / Stakeholders | Responsibility                                                                  |
|---------------------|---------------------------------------------------------------------------------|
| Infrastructure      | Implement IAM permission and trust policy changes.                              |
| Platform            | Rotate compromised credentials and redeploy the application.                    |
| Security            | Analyse logs, investigate attacker activity and complete the impact assessment. |
| Success and Legal   | Coordinate customer notifications and regulatory obligations.                   |
| All affected teams  | Participate in the post-mortem and preventative planning.                       |

## 5. Draft feedback to Slack support engineer

*Thanks for the heads up on the security incident. What a day. I just wanted to
take a moment to say thank you for responding early Sunday morning, and also
give you some (hopefully positive!) feedback.*

*One thing that jumps out in your initial message: you mentioned that no
customer data was exposed. While it's considerate to avoid raising unnecessary
alarm bells, it's generally a good idea to hold off making that sort of claim
until you're certain.*

*Unfortunately, there were two customers whose data appears to have been
illegally downloaded from our platform - and as you can imagine every minute is
critical during these experiences.*

*If you're curious, it's the `s3:GetObject` log entry that gives it away
(S3 is our cloud storage, and `GetObject` means something was downloaded from it).*

> `s3:GetObject × 2,318 (61.2 GB) ... 1,904 keys under orgs/8812/, 414 under orgs/1207/`

*Anyway I'm going to put together some documentation once the immediate fires
have died down, and perhaps organise a meeting to talk through the fixes with
everyone - love for you to come along?*


