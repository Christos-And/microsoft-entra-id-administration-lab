# Lab 04 — Multifactor Authentication Administration

**Date:** December 6, 2026  
**Platform:** Microsoft Entra ID Premium P2  
**Environment:** ICT Learning Lab  
**Status:** Administrative exercises completed

## Objective

Develop practical multifactor authentication administration, authentication policy management, account recovery and security auditing skills within a dedicated Microsoft Entra ID tenant.

## Completed Exercises

| Ticket | Task | Status |
|---|---|---|
| INC-021 | Microsoft Authenticator policy verification | Completed |
| INC-022 | Group-based authentication method targeting | Completed |
| INC-023 | Per-user MFA administration | Completed |
| INC-024 | MFA re-registration and session revocation | Completed |
| INC-025 | Temporary Access Pass creation and cleanup | Completed |
| INC-026 | Authentication registration reporting | Completed |

## Authentication Policy Configuration

| Authentication method | Status | Target |
|---|---|---|
| Microsoft Authenticator | Enabled | All users |
| SMS | Enabled | SG-IT-Department |
| Temporary Access Pass | Enabled | All users |

Microsoft Authenticator authentication mode was verified as Any. Existing administrator authentication methods were preserved.

## Per-User MFA Administration

Enabled legacy per-user MFA for Sarah Johnson while preserving the existing settings of all other accounts.

Recognized the distinction between Disabled, Enabled and Enforced MFA states.

Conditional Access is the preferred approach for modern organizational MFA enforcement.

## Authentication Recovery

Performed the following administrative recovery actions for James Miller:

- Required MFA re-registration.
- Revoked existing sign-in sessions.
- Preserved the existing password and user account.

Both administrative operations completed successfully. Removal of an existing registered authentication method was not tested.

## Temporary Access Pass

| Property | Configuration |
|---|---|
| Test user | James Miller |
| Activation | Immediate |
| Lifetime | 60 minutes |
| One-time use | Yes |
| Creation | Successful |
| Security cleanup | Deleted after testing |

The Temporary Access Pass was generated successfully and subsequently deleted because it was not required for authentication enrollment.

## Authentication Registration Audit

Reviewed the User registration details report to assess MFA capability, passwordless capability and SSPR readiness.

| Metric | Result |
|---|---|
| Users reviewed | 6 |
| MFA-capable users | 1 |
| Users not MFA capable | 5 |
| SSPR-capable users | 0 |

The report demonstrated that enabling an authentication policy does not automatically make users MFA capable. Users must register suitable authentication methods.

## Practical Skills Demonstrated

- Reviewing Microsoft Authenticator policies.
- Configuring group-based authentication method targeting.
- Managing legacy per-user MFA.
- Performing administrative authentication recovery.
- Revoking user sessions.
- Generating and managing Temporary Access Passes.
- Reviewing authentication registration reports.
- Distinguishing authentication policy configuration from user registration and capability.

## Practical Evidence

### 1. Microsoft Authenticator Policy

![Microsoft Authenticator policy](32-microsoft-authenticator-policy.png)

### 2. Group-Based Authentication Method Targeting

**SMS group targeting:**

![SMS group targeting](33-sms-group-targeting.png)

**Saved authentication policies:**

![Authentication policies overview](34-authentication-policies-overview.png)

### 3. Per-User MFA Administration

![Per-user MFA](35-per-user-mfa.png)

### 4. Authentication Recovery and Session Revocation

![MFA recovery actions](36-mfa-recovery-actions.png)

### 5. Temporary Access Pass

**TAP configuration:**

![Temporary Access Pass configuration](37-temporary-access-pass-configuration.png)

**Successful TAP creation:**

![Temporary Access Pass created](38-temporary-access-pass-created.png)

The unused Temporary Access Pass was subsequently deleted for security purposes.

### 6. Authentication Registration Audit

![Authentication registration report](39-authentication-registration-report.png)

## Security and Privacy

All exercises were performed within a dedicated training tenant. Administrator authentication methods were preserved. Temporary credentials, personal information and sensitive identifiers are excluded from published evidence.

End-user MFA enrollment and live authentication challenges were not performed.

## Result

Successfully completed six practical MFA administration exercises, demonstrating authentication policy management, administrative recovery procedures and security reporting in a real Microsoft Entra environment.
