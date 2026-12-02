# Trackhouse Security Incident Review

**Incident date:** 14-16 November 2026
**Review date:** 19 November 2026
**Classification:** Critical security incident
**Status:** Contained. Impact assessment completed, preventative actions identified.

## 1. Executive summary

On 14 November, an unauthorised third-party GitHub repository successfully
authenticated against Trackhouse's AWS infrastructure through a misconfigured
GitHub Actions OIDC trust policy.

The configuration permitted any GitHub repository to assume the `gha-deploy`
IAM role, rather than restricting access to Trackhouse-controlled repositories.

Using this access, the attacker obtained three production secrets from AWS
Secrets Manager, enumerated production S3 storage and successfully downloaded
2,318 customer audio files, totalling approximately 61.2 GB.

The affected data belonged to two customers, Northbridge Records and Saltwater
Music. The attacker also attempted to create an AWS IAM user and access key,
both of which were denied. They subsequently registered a modified ECS task
definition using an externally hosted container image.

Application logs also show administrative access using a superuser identity,
including the export of customer user information and the creation of an
unauthorised Trackhouse staff account (`support-tmp@proton.me`).

The incident was detected through AWS GuardDuty monitoring. Infrastructure
permissions were corrected, compromised credentials were rotated, the
unauthorised application account was addressed, and the affected application
was redeployed.

Northbridge Records and Saltwater Music were notified, and an impact assessment
was conducted.

## 2. Incident timeline

Times below distinguish between the supplied AWS UTC audit records and the
operational response timeline. The exact date alignment of some records should
be reconciled against the original logs.

| Time | Event |
|---|---|
| Sat 13:02 UTC | Attacker assumes `gha-deploy` role using GitHub repository `jx-builds/ci-sandbox`. |
| Sat 13:05 UTC | Successfully retrieves Django secret key, production RDS password and Stripe API key. |
| Sat 13:09-13:12 UTC | Enumerates production S3 storage. |
| Sat 13:14-14:51 UTC | Downloads 2,318 objects (61.2 GB) from two customer organisation prefixes. |
| Sat 14:53 UTC | Attempts to create an IAM user and access key. Both attempts denied. |
| Sat 15:02 UTC | Registers compromised ECS task definition `trackhouse-api:213`, referencing an external container image. |
| Sun 08:00 | On-call engineer reports GuardDuty security alert in Slack. |
| Sun 13:00 | Infrastructure team corrects IAM permissions and restricts GitHub OIDC trust. |
| Sun 15:00 | Platform team rotates compromised credentials and redeploys the application. |
| Sun 17:00 | Security team completes initial impact assessment. |
| Mon 06:10 UTC | Application logs record administrative access, customer user export and creation of an unauthorised staff account. |
| Mon 09:40 UTC | Legitimate Trackhouse deployment registers task definition `trackhouse-api:214` and updates the ECS service. |
| Mon 09:00 | Legal contacts affected customers and addresses notification obligations. |
| Wed 10:00 | Security and engineering teams conduct post-incident review and preventative planning. |
| Thu 10:00 | Executive incident review. |

## 3. Findings and impact assessment

### Infrastructure compromise

The primary vulnerability was an overly permissive IAM trust policy in
`infra/iam/github_deploy.tf`.

The GitHub OIDC subject condition was configured as:

`repo:*`

This allowed repositories outside the Trackhouse organisation to authenticate
as the deployment role.

The role also had excessive permissions, including `iam:PassRole` on all
resources. This introduced a potential privilege escalation path.

The attacker successfully assumed the role from `jx-builds/ci-sandbox` and
performed several unauthorised operations.

### Data exfiltration

AWS audit records confirm successful retrieval of 2,318 objects from
`trackhouse-prod-assets`, totalling approximately 61.2 GB.

The affected storage prefixes were:

| Organisation ID | Objects downloaded |
|---|---:|
| 8812 | 1,904 |
| 1207 | 414 |
| **Total** | **2,318** |

These organisations correspond to Northbridge Records and Saltwater Music.

The attacker also enumerated other production storage locations. No additional
successful data downloads have been identified in the supplied records.

### Credential compromise

Three production credentials were successfully retrieved from Secrets Manager:

- Django application secret key.
- Production PostgreSQL/RDS password.
- Stripe API key.

These credentials were rotated. The available evidence confirms their
retrieval, but does not independently establish whether they were subsequently
used.

### Application compromise

Application logs show successful administrative requests using `user_id=1`,
identified as a staff superuser.

The activity included:

- Access to the administrative interface.
- Searching for Northbridge organisation records.
- Exporting customer user information for organisation 8812 (approximately 1.28 MB).
- Creating a new staff account using `support-tmp@proton.me`.

This indicates that the compromise extended beyond S3 object retrieval to
administrative application functionality.

### Persistence and privilege escalation attempts

The attacker attempted to create an AWS IAM user (`svc-backup`) and associated
access key. Both operations were denied.

An additional ECS task definition, `trackhouse-api:213`, was registered using
an external container image (`ghcr.io/jx-builds/tools:latest`).

This task definition must be treated as hostile. Its execution and any
resulting activity require explicit verification against ECS, CloudTrail and
application logs.

## 4. Response and remediation

The following actions were undertaken:

**Infrastructure**
- Restricted GitHub OIDC authentication to Trackhouse-controlled repositories.
- Removed unrestricted `iam:PassRole` permissions.
- Addressed the compromised ECS task definition.
- Reviewed infrastructure permissions.

**Platform**
- Rotated the Django secret key.
- Rotated the production database password.
- Rotated the Stripe API key.
- Disabled the unauthorised application account.
- Redeployed the application.

**Security and management**
- Reviewed CloudTrail, CloudWatch and application logs.
- Identified affected customer data.
- Conducted an impact assessment.
- Notified Northbridge Records and Saltwater Music.
- Addressed applicable legal and regulatory notification requirements.

## 5. Opportunities for improvement

The incident identified several areas where our security posture and
operational processes can be improved.

**Infrastructure change management**

Critical infrastructure changes should require mandatory peer review before
merging. Direct commits to protected branches should be restricted. We should
also investigate automated security analysis of Terraform changes as part of
the CI/CD pipeline.

**IAM least privilege**

Deployment roles should have narrowly scoped permissions. In particular,
`iam:PassRole` should be restricted to explicitly approved ECS task roles, with
appropriate conditions. Deployment permissions should not provide general
access to production customer data or secrets.

**Monitoring and alerting**

GuardDuty notifications were being delivered to an unmonitored email address.
Security alerts should be integrated into an actively monitored channel, such
as Slack, with clear escalation procedures.

We should also investigate alerting on unusual S3 download volumes, unexpected
role assumptions, access to production secrets and administrative account
creation.

**Incident response and on-call**

The incident began around midnight and was detected approximately eight hours
later. Although the response was timely once detected, the lack of continuous
on-call coverage represents a detection gap. We should review our out-of-hours
monitoring and escalation arrangements.

**Data protection**

We should investigate encryption strategies for customer audio files, including
whether client-specific encryption keys and stricter key-access controls could
reduce the impact of future storage compromises.

Encryption at rest alone would not prevent an attacker with authorised
application-level access from retrieving decrypted files.

**Security training and LLM usage**

During the incident, an engineer used an LLM to assist with log analysis. Some
findings were inaccurate and could have resulted in incorrect conclusions or
delayed customer notification.

We should establish guidance for using LLMs during security incidents,
including verification of findings against primary evidence and restrictions on
submitting sensitive customer data or credentials.

**Third-party security**

The GitHub repository associated with the attack (`jx-builds/ci-sandbox`)
should be reported to GitHub, with supporting evidence provided where
appropriate.

## 6. Conclusion

The incident resulted in confirmed unauthorised access to Trackhouse
infrastructure, theft of production credentials, and exfiltration of customer
audio files belonging to two customers.

The primary vulnerability was an excessively permissive GitHub OIDC trust
policy, compounded by excessive permissions assigned to the deployment role.

The immediate infrastructure and credential remediation was completed, and
affected customers were notified.

The incident also demonstrated the value of maintaining detailed audit logs and
following established incident response procedures. These records enabled us to
reconstruct the attack, identify affected customer data and establish the
extent of the known compromise.

The focus now shifts to strengthening infrastructure permissions, improving
detection and alerting, and ensuring that similar deployment configuration
errors cannot expose production infrastructure in the future.


