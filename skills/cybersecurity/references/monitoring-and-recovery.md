# Monitoring, Logging, and Recovery

## 1. Backups

### Purpose

Recover data after accidental deletion, infrastructure failure, ransomware, or security incidents.

### Requirements

- Create automated and periodic backups.
- Store backups separately from the primary system.
- Encrypt sensitive backups.
- Restrict backup access.
- Define backup retention policies.
- Monitor backup execution.
- Test restoration regularly.
- Document recovery procedures.

### 3-2-1 backup strategy

Maintain:

- Three copies of important data, including the original.
- Two different storage media or storage systems.
- One copy stored off-site.

Use isolated or immutable backups where appropriate.

### Recovery objectives

Define according to business requirements:

- RPO: Maximum acceptable data loss measured in time.
- RTO: Maximum acceptable recovery duration.

A successful backup does not guarantee successful recovery.

## 2. Security Logging

### Purpose

Record security-relevant events for investigation, monitoring, and incident response.

### Events to record

- Successful and failed authentication attempts.
- Password changes and recovery events.
- Account verification changes.
- MFA configuration changes.
- Session revocation.
- Authorization failures.
- Administrative operations.
- Permission changes.
- Suspicious requests.
- Rate-limit violations.
- Application and infrastructure errors.

### Logging requirements

- Use structured logs where appropriate.
- Include timestamps.
- Include request or correlation identifiers.
- Include relevant actor identifiers.
- Protect logs from unauthorized access.
- Define retention policies.
- Prevent log injection.
- Restrict access to security logs.

### Never log

- Plaintext passwords.
- Authentication tokens.
- Session credentials.
- API keys.
- Private cryptographic keys.
- Payment card details.
- Unnecessary personal information.

## 3. Monitoring and Alerting

### Purpose

Detect abnormal activity and security incidents early.

### Requirements

- Monitor authentication failures.
- Monitor unexpected traffic increases.
- Monitor repeated authorization failures.
- Monitor unusual administrative activity.
- Monitor application errors.
- Monitor backup failures.
- Configure actionable alerts.
- Assign responsibility for investigating alerts.
- Review security events regularly.

Avoid collecting unnecessary sensitive information.

## 4. Secure Error Handling

### Requirements

- Return safe and understandable error messages.
- Never expose stack traces in production responses.
- Never expose database credentials or internal queries.
- Keep technical diagnostics in protected server logs.
- Use consistent error formats.
- Associate client errors with internal request identifiers when useful.

## 5. Incident Response

When a security incident is detected:

1. Identify the affected systems.
2. Contain the incident.
3. Preserve relevant evidence.
4. Revoke compromised credentials.
5. Correct the underlying vulnerability.
6. Restore affected services safely.
7. Verify recovery.
8. Document the incident and preventive actions.

## Verification

- Confirm backups are created successfully.
- Perform an actual restoration test.
- Verify backup encryption and access restrictions.
- Confirm security events appear in logs.
- Confirm secrets are excluded from logs.
- Test alert delivery.
- Verify production errors do not expose internal details.
