# Phase 3 — Privileged Access Governance and Administrative Delegation

## 1. Project Overview

**Project:** Enterprise Zero Trust Identity Program  
**Organization:** Unigreen Bio (Simulated Enterprise)  
**Platform:** Microsoft Entra ID  
**Project Lead:** Tochukwu Osuji  
**Assessment Date:** December 16, 2026  
**Environment:** Personal IAM Learning Tenant  
**Status:** Assessment Completed — Remediation Roadmap Established

## 2. Executive Summary

This phase focused on assessing and strengthening privileged access governance within a Microsoft Entra ID environment.

The assessment included administrative role discovery, entitlement reconciliation, administrative unit governance, scoped role delegation, manual access certification, configuration standardization, and audit log investigation.

The objective was to establish a documented administrative access model aligned with Zero Trust, least privilege, accountability, and identity governance principles.

## 3. Assessment Objectives

- Identify directory-level and resource-scoped administrative roles.
- Assess privileged identity exposure.
- Review administrative boundaries and delegated permissions.
- Validate administrative unit membership.
- Identify undocumented administrative entitlements.
- Conduct manual access certification.
- Standardize administrative resource naming conventions.
- Validate configuration changes through audit logs.
- Establish a risk register and remediation roadmap.

## 4. Technologies and Security Concepts

- Microsoft Entra ID
- Role-Based Access Control (RBAC)
- Administrative Units (AU)
- Restricted Management Administrative Units
- Delegated Administration
- Privileged Access Governance
- Principle of Least Privilege
- Zero Trust Architecture
- User Access Reviews (UAR)
- Entitlement Certification
- Audit Log Analysis
- Identity Attribution
- Change Management
- Security Risk Assessment

## 5. Administrative Role Inventory

A directory role assignment export identified four administrative role assignments across three unique identities.

| Identity | Role | Scope | Decision |
|---|---|---|---|
| Primary Administrator | Global Administrator | Directory | Retain |
| Attribute Training User | Attribute Definition Reader | Directory | Retain |
| Regional Administrator | User Administrator | AU-NewYork-Restricted | Retain |
| Regional Administrator | User Administrator | AU-NewYork-Standard | Retain |

### Inventory Metrics

| Metric | Result |
|---|---:|
| Total role assignments | 4 |
| Unique assigned identities | 3 |
| Directory-level assignments | 2 |
| Administrative Unit-scoped assignments | 2 |
| Global Administrator assignments | 1 |
| Built-in role assignments | 4 |

All identified role assignments were reconciled against the Microsoft Entra ID portal.

## 6. Administrative Unit Architecture

Three Administrative Units were assessed to establish organizational boundaries and delegated administration capabilities.

| Administrative Unit | Type | Users | Groups | Devices |
|---|---|---:|---:|---:|
| AU-Finance | Standard | 1 | 0 | 0 |
| AU-NewYork-Standard | Standard | 2 | 0 | 0 |
| AU-NewYork-Restricted | Restricted | 0 | 0 | 0 |

### Architecture Diagram

```mermaid
flowchart TD
    A[Unigreen Bio - Microsoft Entra ID]
    A --> B[Directory-Level Administration]
    A --> C[Administrative Units]

    B --> D[Global Administrator]
    B --> E[Attribute Definition Reader]

    C --> F[AU-Finance]
    C --> G[AU-NewYork-Standard]
    C --> H[AU-NewYork-Restricted]

    F --> I[Finance User]
    G --> J[Two Member Users]
    H --> K[Reserved for Future Training]

    L[Regional User Administrator] --> G
    L --> H
```

## 7. Administrative Delegation Assessment

The regional administrator holds two User Administrator assignments scoped to separate Administrative Units.

This configuration demonstrates the architectural approach to delegated administration without assigning an additional tenant-wide User Administrator role.

The Finance Administrative Unit contains a designated Finance user but has no identified scoped administrative role assignment.

Administrative Unit membership and administrative role assignment were assessed separately.

Membership in an Administrative Unit does not automatically grant administrative permissions.

### Standard vs Restricted Management

| Capability | Standard AU | Restricted AU |
|---|---|---|
| Administrative delegation | Supported | Supported |
| Resource-scoped administration | Supported | Supported |
| Additional protection against tenant-wide administrative modification | No | Yes, for supported operations |
| Training purpose | Regional delegation | Administrative isolation |

Functional permission enforcement testing remains a future activity.

## 8. Configuration Standardization

The assessment identified two Administrative Units with inconsistent naming conventions and missing descriptions.

Both resources were retained and standardized.

| Original Name | Updated Name |
|---|---|
| New York | AU-NewYork-Restricted |
| New York again | AU-NewYork-Standard |

### Naming Convention

`AU-[BusinessFunction or Region]-[ManagementType]`

The naming convention improves resource identification, administrative accountability, operational consistency, and audit readability.

Descriptions were added to document the intended training purpose of each Administrative Unit.

No membership or role assignment changes were made during the naming exercise.

## 9. Manual Access Certification

A directory-wide Attribute Definition Reader assignment was identified during the administrative role reconciliation process.

The associated training identity was investigated through its user profile and assigned roles.

### Identity Assessment

| Attribute | Finding |
|---|---|
| Identity type | Member |
| Group memberships | 0 |
| Application assignments | 0 |
| Assigned licenses | 0 |
| Administrative roles | 1 |
| Assignment path | Direct |
| Role scope | Directory |
| Account purpose | IAM training |

### Certification Decision

| Attribute | Decision |
|---|---|
| Entitlement | Attribute Definition Reader |
| Certification outcome | Retain |
| Justification | Future custom security attribute and ABAC training |
| Decision authority | Tenant owner |
| Certification date | December 16, 2026 |
| Recommended next review | March 16, 2027 |
| Provisional residual risk | Low |

The account and entitlement were retained for future training exercises.

Recent sign-in activity was not independently verified.

This exercise demonstrates a manual access certification process involving entitlement discovery, investigation, justification, decision-making, and documentation.

## 10. Audit Log Investigation

Microsoft Entra ID audit logs were reviewed to validate the Administrative Unit configuration changes.

| Event | Restricted AU Update | Standard AU Update |
|---|---|---|
| Date | December 16, 2026 | December 16, 2026 |
| Local time | 21:24:11 | 21:25:19 |
| Activity | Update administrative unit | Update administrative unit |
| Category | AdministrativeUnit | AdministrativeUnit |
| Service | Core Directory | Core Directory |
| Status | Success | Success |
| Initiator type | User | User |
| Identity attribution | Confirmed | Confirmed |

### Modified Properties

Both audit events identified the following modified properties:

- DisplayName
- Description

Previous and updated property values were reviewed to establish an auditable configuration change history.

### Identity Attribution

The audit event initiator Object IDs were compared against the Global Administrator account Object ID.

Both comparisons were confirmed by the tenant owner.

This established accountability for the administrative changes even where the initiator display name was not populated.

Correlation identifiers and other sensitive operational identifiers are excluded from this public documentation.

## 11. Post-Change Role Reconciliation

Following configuration standardization, administrative role assignments were exported from Microsoft Entra ID.

The export confirmed the continued presence of:

- One Global Administrator assignment.
- One Attribute Definition Reader assignment.
- Two Administrative Unit-scoped User Administrator assignments.

The post-change assessment confirmed that the previously identified regional role assignments remained present following the Administrative Unit renaming exercise.

## 12. Risk Register

| Risk ID | Finding | Rating | Status |
|---|---|---|---|
| PA-001 | Single Global Administrator assignment | High | Open |
| PA-002 | Directory-wide training entitlement | Low | Certified for retention |
| PA-003 | Finance AU without scoped delegation | Medium | Deferred |
| PA-004 | Empty restricted management AU | Low | Accepted for training |
| PA-005 | Inconsistent AU naming | Low | Resolved |
| PA-006 | Missing AU descriptions | Low | Resolved |
| PA-007 | Scoped permission enforcement not functionally tested | Medium | Open |
| PA-008 | Training account sign-in activity not verified | Low | Open |

Risk ratings represent preliminary assessments within a simulated enterprise environment.

## 13. Remediation Roadmap

| Priority | Recommended Action | Status |
|---|---|---|
| P1 | Design emergency access account architecture | Planned |
| P1 | Review Global Administrator authentication and recovery controls | Planned |
| P2 | Evaluate Privileged Identity Management | Licensing dependent |
| P2 | Implement Finance AU-scoped delegation if required | Licensing dependent |
| P2 | Conduct positive and negative scoped permission tests | Planned |
| P2 | Establish periodic privileged access certification | Planned |
| P3 | Review training account sign-in activity | Planned |
| P3 | Conduct custom security attribute and ABAC exercises | Planned |

## 14. Licensing and Technical Limitations

The assessment was conducted within a personal Microsoft Entra ID learning tenant.

The current licensing configuration restricts certain premium identity governance capabilities, including new resource-scoped administrative role assignments.

Existing scoped role assignments were successfully inspected and reconciled.

The following capabilities remain future implementation or design activities, subject to appropriate licensing:

- Privileged Identity Management (PIM)
- Automated Access Reviews
- Just-in-Time privileged access
- Advanced Conditional Access
- Additional scoped administrative role assignments

No claim is made that these premium capabilities were implemented or functionally validated during this phase.

## 15. Audit Evidence Register

| Evidence ID | Description | Status |
|---|---|---|
| EVD-001 | Original Administrative Unit inventory | Verified |
| EVD-002 | Scoped administrative role assignments | Verified |
| EVD-003 | Updated Administrative Unit inventory | Verified |
| EVD-004 | Standard AU modification details | Verified |
| EVD-005 | Restricted AU modification details | Verified |
| EVD-006 | Change initiator identity attribution | Confirmed |
| EVD-007 | Post-change role assignment export | Reviewed |
| EVD-008 | Training identity profile assessment | Verified |
| EVD-009 | Attribute Definition Reader assignment | Verified |
| EVD-010 | Manual entitlement certification decision | Documented |

Original audit records and role assignment exports are retained privately to avoid exposing tenant identifiers, user principal names, object identifiers, and session information.

## 16. Security Outcomes

The assessment achieved the following measurable outcomes:

- Four administrative role assignments reconciled.
- Three assigned identities identified.
- Three Administrative Units assessed.
- Two scoped administrative role assignments verified.
- Two Administrative Units standardized.
- Two successful configuration changes validated through audit logs.
- Two administrative change initiators attributed.
- One additional directory-wide entitlement manually certified.
- Eight security findings documented with recommendations.

## 17. Professional Competencies Demonstrated

This project demonstrates practical competencies in:

- Identity and Access Management Engineering
- Privileged Access Governance
- Identity Governance and Administration
- Role-Based Access Control
- Administrative Delegation
- Access Certification
- Entitlement Reconciliation
- Security Control Assessment
- Audit Evidence Collection
- Identity Investigation
- Security Risk Management
- Technical Documentation

## 18. Conclusion

Phase 3 established a documented privileged access governance baseline for the Unigreen Bio simulated enterprise environment.

The assessment combined technical configuration review with administrative accountability, entitlement certification, audit evidence validation, and risk-based decision-making.

Outstanding risks and licensing limitations have been documented within a structured remediation roadmap.

The next phase will focus on authentication security, MFA, phishing-resistant authentication, Conditional Access architecture, and identity protection.

---

**Author:** Tochukwu Osuji

**Portfolio:** Identity Engineering Portfolio

**Certifications:** Microsoft SC-300 | CompTIA Security+ | ISC2 CC

**Environment Disclaimer:** This project represents independent, hands-on IAM engineering and security governance exercises conducted within a personal Microsoft Entra ID learning environment. It does not represent a production enterprise deployment.
