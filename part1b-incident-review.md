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

| Date/time&nbsp;(UTC)     | Event                                                                                                                                     |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Sat 14 Nov, 13:02:11     | Attacker assumes the `gha-deploy` IAM role using GitHub repository `jx-builds/ci-sandbox`.                                                |
| Sat 14 Nov, 13:02:40     | Attacker confirms AWS identity using `sts:GetCallerIdentity`.                                                                             |
| Sat 14 Nov, 13:04:12     | Attempts to enumerate Secrets Manager secrets. Access denied.                                                                             |
| **Sat 14 Nov, 13:05:30** | **Successfully retrieves production Django secret key.**                                                                                  |
| **Sat 14 Nov, 13:05:31** | **Successfully retrieves production RDS password.**                                                                                       |
| **Sat 14 Nov, 13:05:33** | **Successfully retrieves Stripe API key.**                                                                                                |
| Sat 14 Nov, 13:09:02     | Enumerates `trackhouse-prod-static` S3 bucket.                                                                                            |
| Sat 14 Nov, 13:09:40     | Performs 41 S3 object enumeration requests against `trackhouse-prod-assets`.                                                              |
| **Sat 14 Nov, 13:14:03** | **Downloads 2,318 objects (61.2 GB) from `trackhouse-prod-assets`: 1,904 objects from organisation 8812 and 414 from organisation 1207.** |
| Sat 14 Nov, 14:01:08     | Attacker assumes `gha-deploy` role again from a second IP address.                                                                        |
| Sat 14 Nov, 14:53:20     | Attempts to create AWS IAM user `svc-backup`. Access denied.                                                                              |
| Sat 14 Nov, 14:53:41     | Attempts to create an access key for `svc-backup`. Access denied.                                                                         |
| Sat 14 Nov, 15:00:22     | Attacker assumes `gha-deploy` role from a third IP address.                                                                               |
| Sat 14 Nov, 15:02:09     | Registers ECS task definition `trackhouse-api:213`, referencing external image `ghcr.io/jx-builds/tools:latest`.                          |
| **Sat 14 Nov, 21:12:00** | **Slack message from on-call engineer**                                                                                                   |
| Sun 15 Nov, 19:10:02     | Application superuser account accessed from IP `203.0.113.77`.                                                                            |
| Sun 15 Nov, 19:10:31     | Accesses application administration interface.                                                                                            |
| Sun 15 Nov, 19:11:05     | Searches administrative organisation records for "north".                                                                                 |
| Sun 15 Nov, 19:12:47     | Successfully exports customer user records for Northbridge (id:8812) 1,284,551 bytes.                                                     |
| Sun 15 Nov, 19:13:30     | Creates unauthorised staff account `support-tmp@proton.me`.                                                                               |


## 3. Findings and impact assessment

### Infrastructure compromise

The primary vulnerability was an overly permissive IAM trust policy in
`infra/iam/github_deploy.tf`. The GitHub OIDC subject condition was configured as: `repo:*`
This allowed repositories outside the Trackhouse organisation to authenticate
as the deployment role.

The role also had excessive permissions, including `iam:PassRole` on all
resources. This introduced a potential privilege escalation path. The attacker
successfully assumed the role from `jx-builds/ci-sandbox` and performed several
unauthorised operations.

### Data exfiltration

AWS audit records confirm successful retrieval of 2,318 objects from
`trackhouse-prod-assets`, totalling approximately 61.2 GB.

The affected storage prefixes were:

| Organisation | Objects downloaded |
| ------------ | ------------------ |
| Northbridge  | 1,904              |
| Saltwater    | 414                |
| **Total**    | **2,318**          |

The attacker also enumerated other production storage locations. No additional
successful data downloads have been identified in the supplied records.

### Credential compromise

Three production credentials were successfully retrieved from Secrets Manager:

- Django application secret key.
- Production PostgreSQL/RDS password.
- Stripe API key.

These credentials were rotated. The available evidence confirms their
retrieval, the impact assessment confirms they were not used.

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

### Persistence attempt

An additional ECS task definition, `trackhouse-api:213`, was registered using
an external container image (`ghcr.io/jx-builds/tools:latest`).

This task definition was treated as hostile and deactivated. It was verified to not
have been executed by Cloudtrail logs.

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

