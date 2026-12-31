# Conditional Access Security Architecture

## 1. Project Overview

| Attribute | Details |
|---|---|
| Organisation | Unigreen Bio |
| Platform | Microsoft Entra ID |
| Project | Enterprise Zero Trust Identity Program |
| Phase | Phase 5 - Conditional Access Security Architecture |
| Environment | Personal Microsoft Entra ID Learning Tenant |
| Licence | Microsoft Entra ID Free |
| Author | Tochukwu Osuji |
| Assessment Date | December 30, 2026 |
| Status | Architecture and Assessment Completed |
| Deployment Status | Pending Premium Licensing |

## 2. Executive Summary

This phase focused on assessing the existing identity security posture and designing an enterprise Conditional Access architecture aligned with Zero Trust principles.

The assessment covered:

- Existing authentication enforcement
- Conditional Access capabilities
- Named locations
- Authentication contexts
- Authentication strengths
- Sign-in log investigation
- Risk-based access control
- Device-based access control
- Privileged identity protection
- Enterprise policy deployment planning

Seven Conditional Access policies were designed to address identified security requirements.

Due to Microsoft Entra ID Free licensing limitations, custom Conditional Access policies were not deployed. Existing Security Defaults enforcement was investigated and verified through authentication and sign-in logs.

## 3. Current-State Assessment

| Security Control | Observed State |
|---|---|
| Security Defaults | Enabled |
| Custom Conditional Access policies | Deployment unavailable |
| Named locations | None configured |
| Authentication contexts | None configured |
| Built-in authentication strengths | Available for inspection |
| Phishing-resistant authentication | Successful synced passkey authentication step observed |
| MFA enforcement | Verified through sign-in evidence |
| Device compliance enforcement | Not implemented |
| Risk-based Conditional Access | Not implemented |
| Custom policy simulation | Unavailable under current licensing |

### 3.1 Authentication Strengths

The following built-in authentication strengths were reviewed:

- Multifactor authentication
- Passwordless MFA
- Phishing-resistant MFA

The phishing-resistant authentication strength includes:

- Windows Hello for Business / Platform Credentials
- Passkeys (FIDO2)
- Multifactor certificate-based authentication

No custom Conditional Access enforcement of these authentication strengths was implemented.

## 4. Practical Sign-in Investigation

An interactive administrator sign-in event was investigated on December 30, 2026.

### Observed Evidence

| Attribute | Observed Result |
|---|---|
| Application | Azure Portal |
| Client | Browser |
| Authentication requirement | Multifactor authentication |
| Authentication method | Passkey (synced) |
| Authentication method result | Successful |
| MFA requirement | Previously satisfied |
| Authentication policy | Security Defaults |
| Policy evaluation result | Success |
| Overall sign-in status | Interrupted |
| Sign-in error code | 50140 |
| Interruption reason | Keep-me-signed-in prompt |

### Investigation Outcome

The authentication details confirmed that the synced passkey authentication step succeeded and the MFA requirement was satisfied.

The Conditional Access tab recorded a successful Security Defaults policy evaluation.

The overall sign-in interruption was associated with the expected keep-me-signed-in prompt rather than an observed authentication failure.

Two subsequent successful Azure Portal sign-in events were also observed.

The authentication methods used by those subsequent events were not independently verified.

This investigation demonstrates the importance of distinguishing authentication results, policy evaluation results and overall sign-in status during identity security investigations.

## 5. Target-State Zero Trust Architecture

The proposed architecture follows three core Zero Trust principles:

1. Verify explicitly.
2. Use least-privilege access.
3. Assume breach.

Access decisions should consider:

- User identity
- Authentication strength
- Privileged role membership
- Device compliance
- Network location
- Target application
- Sign-in risk
- User risk

### Logical Architecture

```mermaid
flowchart TD
    A[User or Administrator] --> B[Microsoft Entra ID]
    B --> C[Conditional Access Evaluation]
    C --> D[Authentication Strength]
    C --> E[Device Compliance]
    C --> F[Network Location]
    C --> G[Identity Risk]
    C --> H[Application and User Scope]
    D --> I[Combined Policy Decision]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J[Grant Access]
    I --> K[Additional Verification]
    I --> L[Block Access]
    J --> M[Protected Resource]
    K --> N[Re-evaluate Requirements]
    N --> C
    I --> O[Security Monitoring and Investigation]
```

## 6. Conditional Access Policy Catalogue

| Policy ID | Policy Name | Priority | Required Licence |
|---|---|---|---|
| CA-001 | Require MFA for All Users | Critical | Entra ID P1 |
| CA-002 | Require Phishing-Resistant MFA for Administrators | Critical | Entra ID P1 |
| CA-003 | Block Legacy Authentication | Critical | Entra ID P1 |
| CA-004 | Require Compliant Finance Devices | High | Entra ID P1 + Intune |
| CA-005 | Block Unapproved Locations | High | Entra ID P1 |
| CA-006 | Block High-Risk Sign-ins | Critical | Entra ID P2 |
| CA-007 | Remediate High-Risk Users | Critical | Entra ID P2 |

All seven policies are proposed designs and have not been deployed or functionally tested.

## 7. Detailed Policy Specifications

### CA-001 - Require MFA for All Users

**Objective:** Reduce unauthorized access resulting from compromised passwords.

| Configuration | Proposed Value |
|---|---|
| Policy name | CA-001-Require-MFA-All-Users |
| Included users | All users |
| Exclusions | Designated emergency access accounts |
| Target resources | All resources |
| Conditions | All applicable sign-ins |
| Grant control | Require multifactor authentication |
| Initial deployment | Report-only |
| Status | Designed - Not deployed |

**Expected outcome:**

Users must satisfy the MFA requirement before accessing protected resources, subject to other applicable policies.

**Validation scenarios:**

- Password-only authentication: Additional verification required.
- Valid MFA: Requirement satisfied.
- Failed MFA: Access not granted.

---

### CA-002 - Require Phishing-Resistant MFA for Administrators

**Objective:** Protect privileged identities against credential phishing and authentication interception.

| Configuration | Proposed Value |
|---|---|
| Policy name | CA-002-Require-Phishing-Resistant-MFA-Admins |
| Included users | Selected privileged directory roles |
| Exclusions | Designated emergency access accounts |
| Target resources | All resources |
| Grant control | Require authentication strength |
| Authentication strength | Phishing-resistant MFA |
| Initial deployment | Report-only |
| Status | Designed - Not deployed |

**Target privileged roles include:**

- Global Administrator
- Privileged Role Administrator
- Security Administrator
- Conditional Access Administrator
- Authentication Administrator
- Privileged Authentication Administrator
- User Administrator

Additional privileged roles and assignments should be identified during implementation.

**Validation scenarios:**

- Administrator uses a supported FIDO2 passkey: Requirement satisfied.
- Administrator uses password and SMS: Requirement not satisfied.
- Administrator uses conventional Authenticator push MFA: Requirement not satisfied.
- Standard employee: Policy not applicable unless included through a targeted role.

---

### CA-003 - Block Legacy Authentication

**Objective:** Prevent authentication through legacy clients that cannot satisfy modern security requirements.

| Configuration | Proposed Value |
|---|---|
| Policy name | CA-003-Block-Legacy-Authentication |
| Included users | All users |
| Exclusions | Designated emergency access accounts |
| Target resources | All resources |
| Client apps | Exchange ActiveSync clients and other legacy clients |
| Grant control | Block access |
| Initial deployment | Report-only |
| Status | Designed - Not deployed |

**Validation scenarios:**

- Modern browser authentication: Continue policy evaluation.
- Legacy authentication attempt: Blocked.
- Modern OAuth-based client: Continue policy evaluation.

**Implementation considerations:**

Review existing authentication dependencies and migrate affected applications to modern authentication before enforcement.

---

### CA-004 - Require Compliant Finance Devices

**Objective:** Protect sensitive financial applications from unmanaged or noncompliant endpoints.

| Configuration | Proposed Value |
|---|---|
| Policy name | CA-004-Require-Compliant-Finance-Devices |
| Included group | SG-Finance-Access |
| Exclusions | Designated emergency access accounts |
| Target application | Unigreen-IAM-Lab-App01 |
| Device platforms | Any |
| Grant control | Require device to be marked as compliant |
| Initial deployment | Report-only |
| Status | Designed - Not deployed |

**Proposed device compliance requirements:**

- Device encryption
- Supported operating system
- Minimum operating system version
- Endpoint protection
- Firewall protection where supported
- No rooted or jailbroken devices
- Acceptable device threat level where supported

**Validation scenarios:**

- Finance user with compliant device: Requirement satisfied.
- Finance user with unmanaged device: Access blocked.
- Finance user with noncompliant device: Access blocked.
- User outside Finance: Policy not applicable.

Application authorization remains a separate access control requirement.

Functional application sign-in and device compliance testing require additional configuration and licensing.

---

### CA-005 - Block Unapproved Locations

**Objective:** Reduce unauthorized access originating from locations outside approved business operations.

| Configuration | Proposed Value |
|---|---|
| Policy name | CA-005-Block-Unapproved-Locations |
| Included users | All users |
| Exclusions | Emergency access accounts and approved travel exceptions |
| Target resources | All resources |
| Included locations | Any location |
| Excluded locations | NL-Approved-Countries |
| Grant control | Block access |
| Initial deployment | Report-only |
| Status | Designed - Not deployed |

**Proposed named locations:**

| Named Location | Country |
|---|---|
| NL-Canada | Canada |
| NL-Nigeria | Nigeria |
| NL-United-States | United States |
| NL-Approved-Countries | Canada, Nigeria, United States |

These countries are illustrative assumptions for the simulated enterprise and require business approval before implementation.

**Validation scenarios:**

- Sign-in from approved country: Continue policy evaluation.
- Sign-in from unapproved country: Blocked.
- Approved temporary travel exception: Excluded from this policy only.

**Implementation considerations:**

- Establish business-approved locations.
- Implement time-limited travel exceptions.
- Monitor exception usage.
- Consider VPN and proxy limitations.
- Do not treat geographical location as proof of identity.
- Evaluate unknown or unmapped locations during testing.

---

### CA-006 - Block High-Risk Sign-ins

**Objective:** Prevent access when Microsoft Entra ID Protection identifies a high-risk authentication attempt.

| Configuration | Proposed Value |
|---|---|
| Policy name | CA-006-Block-High-Risk-SignIns |
| Included users | All users |
| Exclusions | Designated emergency access accounts |
| Target resources | All resources |
| Condition | Sign-in risk |
| Risk level | High |
| Grant control | Block access |
| Initial deployment | Report-only |
| Status | Designed - Not deployed |

**Potential risk detection signals:**

- Anonymous IP address
- Unfamiliar sign-in properties
- Atypical travel
- Malicious IP address
- Password spray
- Anomalous token activity

Individual detections do not necessarily result in a high-risk classification.

**Validation scenarios:**

- Low-risk sign-in: Continue policy evaluation.
- Medium-risk sign-in: Continue policy evaluation.
- High-risk sign-in: Blocked.

**Incident response considerations:**

Investigate risk detections, authentication details, device information and account activity. Contain compromised identities, revoke sessions and coordinate credential remediation where necessary.

---

### CA-007 - Remediate High-Risk Users

**Objective:** Remediate potentially compromised user identities through secure credential recovery.

| Configuration | Proposed Value |
|---|---|
| Policy name | CA-007-Remediate-High-Risk-Users |
| Included users | All eligible users |
| Exclusions | Designated emergency access accounts |
| Target resources | All resources |
| Condition | User risk |
| Risk level | High |
| Grant controls | Require MFA and password change |
| Control relationship | Require all selected controls |
| Initial deployment | Report-only |
| Status | Designed - Not deployed |

**Prerequisites:**

- Microsoft Entra ID P2 licensing
- Appropriate MFA registration
- Self-service password reset configuration
- Password writeback where required for hybrid identities
- Helpdesk-assisted recovery procedures

**Validation scenarios:**

- Low user risk: Policy not applicable.
- High user risk: Secure password change required.
- User cannot complete MFA: Access not granted.
- User completes secure remediation: Risk may be remediated.
- High user risk and high sign-in risk: Blocking policy takes precedence.

The proposed password-change remediation applies to eligible password-based identities. Passwordless identities and other unsupported scenarios require an appropriate alternative remediation process.

## 8. Policy Interaction and Conflict Management

Conditional Access policies are evaluated collectively rather than sequentially according to policy names or identifiers.

All applicable grant requirements must be satisfied.

An applicable block policy takes precedence over grant controls.

### Example Scenario

A Finance employee attempts to access a sensitive financial application.

The employee:

- Successfully completes MFA.
- Uses a compliant corporate device.
- Signs in from an unapproved geographical location.

Expected outcome:

Access is blocked by CA-005 despite satisfying CA-001 and CA-004.

A separate application authorization check must also be satisfied before access is granted.

## 9. Risk Assessment and Remediation Register

| Risk ID | Security Gap | Priority | Proposed Remediation |
|---|---|---|---|
| CA-R001 | Custom MFA policy unavailable | High | CA-001 |
| CA-R002 | Privileged authentication strength not enforced through custom CA | Critical | CA-002 |
| CA-R003 | Custom legacy authentication policy unavailable | High | CA-003 |
| CA-R004 | Device compliance not enforced | High | CA-004 |
| CA-R005 | No approved location restrictions | High | CA-005 |
| CA-R006 | Risk-based sign-in blocking unavailable | Critical | CA-006 |
| CA-R007 | Automated user-risk remediation unavailable | Critical | CA-007 |

These findings represent gaps between the current learning environment and the proposed enterprise architecture.

Security Defaults provides baseline protection, including MFA and legacy authentication blocking. The absence of a custom policy does not necessarily mean the corresponding baseline protection is absent.

Risk ratings are qualitative design assessments rather than measured production risk scores.

## 10. Enterprise Deployment Roadmap

### Stage 1 - Preparation

- Obtain appropriate Microsoft Entra licensing.
- Identify business-critical applications.
- Inventory privileged identities.
- Establish emergency access accounts.
- Verify authentication method registration.
- Review application authentication dependencies.
- Establish device compliance requirements.
- Define approved geographical locations.
- Confirm SSPR and recovery readiness.

### Stage 2 - Policy Development

- Configure the seven proposed policies.
- Establish pilot user groups.
- Review policy exclusions.
- Document policy ownership.
- Obtain stakeholder approval.
- Prepare validation and rollback procedures.

### Stage 3 - Controlled Transition

- Plan the transition from Security Defaults to Conditional Access.
- Prepare replacement baseline controls.
- Validate emergency access readiness.
- Coordinate the transition to avoid a protection gap.
- Enable replacement baseline policies as part of the controlled transition.
- Introduce additional policies using report-only evaluation where supported.

### Stage 4 - Validation

- Review report-only policy results.
- Use the Conditional Access What If tool.
- Perform positive and negative authentication tests.
- Validate privileged authentication requirements.
- Test managed and unmanaged device scenarios.
- Review geographical access scenarios.
- Validate risk-based access and recovery workflows.

### Stage 5 - Enforcement

- Obtain change approval.
- Enforce policies through controlled pilot groups.
- Monitor authentication failures.
- Resolve business-impacting exceptions.
- Expand enforcement progressively.
- Confirm policy effectiveness.

### Stage 6 - Continuous Improvement

- Review sign-in logs.
- Monitor policy failures.
- Review privileged access.
- Review temporary exclusions.
- Reassess authentication methods.
- Monitor identity risk.
- Maintain audit evidence.
- Conduct periodic policy reviews.

## 11. Rollback and Business Continuity

A documented rollback strategy is required before policy enforcement.

Rollback activities include:

- Identify the policy responsible for unexpected access failures.
- Use an authorized emergency access account if required.
- Return the affected policy to report-only or disabled state where appropriate.
- Restore an approved alternative security control.
- Confirm that legitimate access is restored.
- Investigate the root cause.
- Document the incident and corrective action.
- Obtain approval before re-enforcement.

Emergency access accounts must be independently secured, monitored and periodically tested.

## 12. Security Monitoring Strategy

The proposed monitoring framework includes:

| Monitoring Source | Purpose |
|---|---|
| Interactive sign-in logs | User authentication investigation |
| Non-interactive sign-in logs | Background authentication monitoring |
| Audit logs | Administrative change tracking |
| Conditional Access results | Policy evaluation and troubleshooting |
| Identity Protection | User and sign-in risk investigation |
| Intune compliance reports | Device security posture |
| SIEM integration | Centralized detection and correlation |

### Proposed Security Metrics

- MFA registration coverage
- Phishing-resistant authentication adoption
- Legacy authentication attempts
- Conditional Access failure rate
- Noncompliant device access attempts
- High-risk sign-in events
- High-risk user remediation time
- Number of active policy exclusions
- Expired travel exceptions
- Emergency access account activity

These are proposed operational metrics. No production measurements are claimed.

## 13. Licensing and Implementation Limitations

The current environment uses Microsoft Entra ID Free.

Observed limitations include:

- Custom Conditional Access policy creation unavailable.
- Named location creation unavailable.
- Authentication context creation unavailable.
- Conditional Access What If simulation unavailable.
- Risk-based policy enforcement not implemented.
- Device compliance integration not implemented.

Microsoft Entra ID P1 is required for standard Conditional Access capabilities.

Microsoft Entra ID P2 is required for the proposed risk-based policies.

Appropriate Microsoft Intune licensing and configuration are required for the proposed device compliance architecture.

## 14. Evidence and Validation Status

| Activity | Status |
|---|---|
| Conditional Access capability assessment | Completed |
| Named location assessment | Completed |
| Authentication context assessment | Completed |
| Authentication strength review | Completed |
| Sign-in log investigation | Completed |
| Security Defaults policy evaluation verification | Completed |
| Successful synced passkey authentication step | Verified |
| Seven Conditional Access policy designs | Completed |
| Risk assessment | Completed |
| Deployment roadmap | Completed |
| Rollback strategy | Completed |
| Custom policy deployment | Pending licensing |
| Functional policy validation | Pending deployment |

## 15. Technical Competencies Demonstrated

- Microsoft Entra ID security assessment
- Conditional Access architecture
- Zero Trust identity security
- Multifactor authentication
- Phishing-resistant authentication
- Authentication strength assessment
- Sign-in log investigation
- Authentication troubleshooting
- Privileged identity protection
- Device-based access control design
- Named location architecture
- Identity Protection architecture
- Risk-based access control design
- Security gap analysis
- Enterprise deployment planning
- Change and rollback management
- Security monitoring strategy
- Technical documentation

## 16. Microsoft Technical References

- [Conditional Access Overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [Security Defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Authentication Strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths)
- [Microsoft Entra ID Protection](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- [Conditional Access Report-only Mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)
- [Emergency Access Accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)

## 17. Conclusion

This phase established a proposed enterprise Conditional Access security architecture consisting of seven complementary policies aligned with Zero Trust principles.

Practical investigation verified existing Security Defaults enforcement and successful passkey authentication at the authentication-step level.

The architecture addresses authentication security, privileged identities, legacy authentication, device compliance, geographical restrictions and identity risk remediation.

The assessment and design activities are complete.

Deployment and functional validation remain dependent on appropriate licensing, application readiness and implementation prerequisites.

---

**Author:** Tochukwu Osuji

**Project:** Enterprise Zero Trust Identity Program

**Organisation:** Unigreen Bio

**Environment:** Personal Microsoft Entra ID Learning Tenant
