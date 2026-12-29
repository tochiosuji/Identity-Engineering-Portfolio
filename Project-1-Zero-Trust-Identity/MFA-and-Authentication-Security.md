# Phase 4 — MFA and Authentication Security Architecture

## 1. Executive Summary

This phase of the Enterprise Zero Trust Identity Program for Unigreen Bio focuses on strengthening authentication security, reducing credential-based attack risks, enabling passwordless authentication, and assessing account recovery controls.

The assessment was conducted in a Microsoft Entra ID Free learning environment, combining hands-on implementation, configuration analysis, audit investigation, and enterprise security architecture recommendations.

## 2. Security Objectives

- Reduce reliance on password-based authentication.
- Enable phishing-resistant authentication methods.
- Establish secure user credential onboarding.
- Assess authentication policy configurations.
- Evaluate password recovery security.
- Improve authentication monitoring and audit readiness.
- Identify licensing limitations and compensating controls.

## 3. Technology Environment

| Component | Technology |
|---|---|
| Identity provider | Microsoft Entra ID |
| License | Microsoft Entra ID Free |
| Identity architecture | Cloud-only |
| Authentication application | Microsoft Authenticator |
| Passwordless authentication | FIDO2 passkeys |
| Credential onboarding | Temporary Access Pass |
| Baseline protection | Security Defaults |
| Monitoring | Entra audit and sign-in logs |

## 4. Authentication Methods Assessment

The tenant authentication methods policies were reviewed to establish the available authentication mechanisms and their security implications.

| Authentication method | Observed policy status |
|---|---|
| Microsoft Authenticator | Enabled |
| Passkey (FIDO2) | Enabled |
| Temporary Access Pass | Enabled |
| Software OATH tokens | Enabled |
| SMS authentication | Disabled |
| Email OTP | Enabled |
| QR code authentication | Enabled |

Policy availability does not independently establish user registration, successful authentication, or enforcement.

## 5. Secure Credential Onboarding

A controlled credential onboarding exercise was performed using Nora Williams, a standard Finance test identity.

### Initial State

- No usable authentication methods registered.
- No default MFA method configured.
- No administrative roles assigned.

### Implementation

1. Generated a one-time Temporary Access Pass.
2. Authenticated using the test identity.
3. Registered Microsoft Authenticator on an iPhone.
4. Registered a FIDO2 passkey using Google Password Manager.
5. Verified registered authentication methods through the Entra administration portal.
6. Confirmed that the one-time Temporary Access Pass was consumed and no longer usable.

### Implementation Results

| Control | Result |
|---|---|
| Temporary Access Pass onboarding | Successful |
| One-time credential consumption | Verified |
| Microsoft Authenticator registration | Verified |
| FIDO2 passkey registration | Verified |
| Authenticator number matching | User-tested successfully |
| Passwordless FIDO2 sign-in | Pending validation |
| System-preferred MFA method | FIDO2 |

This exercise demonstrates secure credential bootstrapping and the transition from an unregistered identity to an identity with modern authentication credentials.

## 6. Authentication Strengths Assessment

Microsoft Entra ID provides three built-in authentication strengths.

| Authentication strength | Purpose |
|---|---|
| Multifactor authentication | Requires an approved MFA method combination |
| Passwordless MFA | Supports authentication without traditional passwords |
| Phishing-resistant MFA | Restricts authentication to phishing-resistant method combinations |

All three built-in authentication strengths were reviewed.

No Conditional Access policies were shown as associated with these authentication strengths.

### Proposed Enterprise Authentication Architecture

| Identity category | Recommended authentication requirement |
|---|---|
| Standard employees | Multifactor authentication |
| Finance employees | Phishing-resistant MFA |
| HR employees | Phishing-resistant MFA |
| Privileged administrators | Device-bound phishing-resistant MFA |
| Contractors | MFA with appropriate access restrictions |
| Emergency access accounts | Independent, resilient strong authentication |
| Workload identities | Managed identities or certificate-based authentication where supported |

These requirements represent proposed enterprise architecture and have not been enforced through Conditional Access in the learning tenant.

## 7. Password Protection Assessment

The Microsoft Entra password protection configuration was reviewed.

| Control | Observed configuration |
|---|---|
| Smart lockout threshold | 10 |
| Initial lockout duration | 60 seconds |
| Custom banned password list | Not enabled |
| On-premises password protection | Not functionally validated |
| Custom configuration | Restricted by licensing |

### Enterprise Recommendations

- Maintain Microsoft global banned password protection.
- Introduce an organization-specific banned password list.
- Monitor password spray and brute-force attempts.
- Evaluate smart lockout settings against organizational risk.
- Extend password protection to on-premises Active Directory if hybrid identity is introduced.

## 8. Authentication Registration Campaign

The authentication registration campaign was reviewed.

| Configuration | Observed value |
|---|---|
| Campaign state | Microsoft managed |
| Displayed authentication method | Passkey (FIDO2) |
| Included population | All users |
| Excluded groups | None selected |
| Displayed snooze duration | 1 day |

The campaign configuration was assessed without modification.

Actual campaign prompting and organization-wide registration coverage were not independently validated.

## 9. System-Preferred Authentication

System-preferred authentication prioritizes stronger available authentication methods over weaker registered alternatives.

The Finance test identity was observed with:

- Microsoft Authenticator registered.
- FIDO2 passkey registered.
- System-preferred authentication enabled.
- FIDO2 identified as the preferred method.

This confirms user-level method preference but does not establish tenant-wide enforcement or successful passwordless authentication.

## 10. Authentication Audit and Monitoring

Authentication-related audit events were investigated to assess policy change traceability.

Successful policy update events were observed on December 24, 2026.

| Audit attribute | Observed value |
|---|---|
| Activity | Update policy |
| Status | Success |
| Actor type | Application |
| Initiating service | Azure Credential Configuration Endpoint Service |
| Target policies | Default Policy and Fido Policy |

The available modified-property records did not provide sufficient detail to establish the exact configuration changes.

User-level sign-in logs were also reviewed. The selected sign-in event confirmed successful password validation, but did not independently establish MFA or FIDO2 authentication.

Tenant-wide authentication registration reporting was unavailable due to Premium licensing requirements.

## 11. Self-Service Password Reset Assessment

Self-Service Password Reset (SSPR) was assessed as part of credential lifecycle and account recovery governance.

### Administrator Recovery Policy

| Control | Observed configuration |
|---|---|
| Administrator SSPR | Enabled |
| Required recovery methods | 1 |
| Email | Available |
| Mobile phone | SMS only |
| Mobile application code | Available |

The displayed single-method recovery requirement is consistent with Microsoft's documented exception for certain tenants using their default onmicrosoft.com domain without directory synchronization.

Actual administrator password recovery enforcement was not tested.

### End-User Recovery

The password reset authentication methods page returned HTTP 403 Forbidden.

Consequently, end-user recovery methods and verification requirements could not be established.

Password reset notification settings were reviewed, but their effective configuration could not be confirmed.

### Enterprise Recommendations

- Require two independent recovery verification methods where supported.
- Avoid security questions and reduce reliance on SMS.
- Enable password reset notifications.
- Monitor privileged account recovery events.
- Establish secure help desk identity verification procedures.
- Maintain documented emergency access and recovery procedures.

## 12. Security Risk Register

The following ratings are qualitative estimates for the proposed enterprise environment, rather than confirmed production vulnerabilities.

| ID | Finding | Risk | Recommended Treatment |
|---|---|---|---|
| AUTH-001 | Conditional Access authentication strengths not enforced | High | Implement appropriate Entra licensing and authentication strength policies |
| AUTH-002 | Single-method administrator recovery displayed | High | Validate stronger recovery requirements in the production environment |
| AUTH-003 | Tenant-wide authentication registration reporting unavailable | Medium | Enable appropriate reporting capabilities |
| AUTH-004 | Custom banned password protection unavailable | Medium | Implement organization-specific banned passwords |
| AUTH-005 | Suspicious authentication reporting restricted | Medium | Enable appropriate licensing and incident response integration |
| AUTH-006 | FIDO2 sign-in not independently validated | Medium | Perform passwordless sign-in testing and collect log evidence |
| AUTH-007 | Password reset notification status unverified | Medium | Validate notification configuration and delivery |

## 13. Licensing and Implementation Limitations

The learning environment uses Microsoft Entra ID Free.

The following capabilities were restricted, unavailable, or not implemented:

- Conditional Access policy enforcement.
- Authentication strength enforcement through Conditional Access.
- Tenant-wide authentication registration reporting.
- Custom password protection configuration.
- Suspicious authentication activity reporting.
- Advanced identity risk detection and risk-based access policies.
- Full end-user SSPR configuration assessment.

These limitations are documented to distinguish practical implementation from proposed enterprise architecture.

## 14. Proposed Enterprise Roadmap

### Stage 1 — Authentication Baseline

- Maintain secure authentication methods.
- Establish credential registration procedures.
- Reduce reliance on legacy authentication methods.
- Monitor authentication events.

### Stage 2 — Phishing-Resistant Authentication

- Pilot FIDO2 authentication.
- Validate passwordless sign-in.
- Introduce device-bound credentials for privileged identities.
- Establish secure credential recovery procedures.

### Stage 3 — Conditional Access Integration

- Require MFA for standard users.
- Require phishing-resistant MFA for sensitive identities.
- Introduce device compliance requirements.
- Establish emergency access exclusions and monitoring.
- Test policies before enforcement.

### Stage 4 — Continuous Improvement

- Monitor authentication registration coverage.
- Review authentication failures and suspicious activity.
- Track passwordless adoption.
- Conduct periodic authentication policy reviews.
- Maintain audit evidence and remediation records.

## 15. Proposed Security Metrics

| Metric | Proposed Target |
|---|---|
| Eligible employee MFA registration | 100% |
| Privileged phishing-resistant MFA coverage | 100% |
| Privileged account recovery policy compliance | 100% |
| Unauthorized authentication exceptions | 0 |
| Authentication policy review frequency | Quarterly |
| Authentication incidents investigated | 100% |

These are proposed enterprise targets, not measured tenant-wide results.

## 16. Skills Demonstrated

- Microsoft Entra ID administration
- Authentication methods policy assessment
- Multifactor authentication
- FIDO2 passkey registration
- Passwordless authentication architecture
- Temporary Access Pass provisioning
- Secure credential onboarding
- Authentication strength assessment
- Password protection governance
- Authentication audit log investigation
- Sign-in log analysis
- Account recovery governance
- Security risk assessment
- Zero Trust identity architecture
- Enterprise security documentation

## 17. Conclusion

Phase 4 established and assessed modern authentication capabilities within the Unigreen Bio identity engineering learning environment.

Practical implementation included Temporary Access Pass onboarding, Microsoft Authenticator registration, FIDO2 passkey registration, and user-level authentication method verification.

The assessment also identified opportunities to strengthen privileged account recovery, enforce authentication strengths, improve authentication monitoring, and expand password protection through appropriate enterprise licensing.

The resulting architecture provides a foundation for subsequent Zero Trust identity security initiatives.

---

**Project:** Enterprise Zero Trust Identity Program

**Organization:** Unigreen Bio — Simulated Enterprise Environment

**Platform:** Microsoft Entra ID

**Phase:** 4 — MFA and Authentication Security Architecture

**Assessment Status:** Completed with documented limitations and outstanding validation tests

**Author:** Tochukwu Osuji

**Date:** December 28, 2026
