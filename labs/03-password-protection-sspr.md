# Lab 03 — Password Protection and SSPR

**Date:** December 5–6, 2026  
**Platform:** Microsoft Entra ID Premium P2  
**Environment:** ICT Learning Lab  
**Status:** Configuration completed — end-to-end testing partially completed

## Objective

Configure organizational password security policies and self-service password recovery to improve account security and reduce helpdesk intervention.

## Completed Exercises

| Ticket | Task | Status |
|---|---|---|
| INC-015 | Custom banned passwords and Smart Lockout | Completed |
| INC-016 | Group-based SSPR configuration | Completed |
| INC-017 | Authentication method requirements | Completed |
| INC-018 | Security information registration | Completed |
| INC-019 | Password reset notifications | Completed |
| INC-020 | Practical SSPR testing | Partially completed |

## Password Protection Configuration

| Setting | Configured value |
|---|---|
| Smart Lockout threshold | 10 |
| Lockout duration | 60 seconds |
| Custom banned password list | Enabled |
| Custom banned terms | 5 |

## Self-Service Password Reset Configuration

| Setting | Configured value |
|---|---|
| SSPR scope | Selected |
| Target group | SG-IT-Department |
| Required authentication methods | 2 |
| Microsoft Authenticator | Enabled |
| Email OTP | Enabled |
| Security questions | Disabled |
| Registration at sign-in | Required |
| Authentication information reconfirmation | 180 days |
| User password reset notifications | Enabled |
| Administrator password reset notifications | Enabled |

## Practical Testing

Tested the employee sign-in experience using a dedicated non-administrative account.

Successfully verified:

- Mandatory password change following an administrative password reset.
- Security information registration prompt.
- Two-method authentication registration requirement.

Full authentication method enrollment and end-to-end self-service password recovery were not performed.

## Practical Skills Demonstrated

- Configuring Smart Lockout.
- Managing custom banned password policies.
- Implementing group-based SSPR.
- Reviewing unified authentication method policies.
- Configuring registration and reconfirmation requirements.
- Managing password recovery notifications.
- Verifying the employee sign-in and security registration experience.

## Practical Evidence

### 1. Password Protection and Smart Lockout

![Password protection](23-password-protection.png)

### 2. Group-Based SSPR Configuration

![SSPR selected group](24-sspr-selected-group.png)

### 3. Authentication Method Requirements

**Two-method password recovery requirement:**

![SSPR authentication requirements](25-sspr-two-methods.png)

**Authentication methods policy:**

![Authentication methods policy](26-authentication-methods-policy.png)

**Email OTP configuration:**

![Email OTP policy](27-email-otp-policy.png)

### 4. Security Information Registration

![SSPR registration settings](28-sspr-registration.png)

### 5. Password Reset Notifications

![SSPR notifications](29-sspr-notifications.png)

### 6. Practical Employee Sign-in Verification

**Mandatory password change:**

![Required password change](30-required-password-change.png)

**Two-method security registration prompt:**

![Security registration prompt](31-security-registration-prompt.png)

The mandatory password change and security registration prompts were verified successfully. Full authentication method enrollment and end-to-end self-service password recovery were not performed.

## Security and Privacy

All configurations were performed within a dedicated training tenant. Existing administrator authentication methods were preserved. Sensitive account identifiers, passwords and custom banned password entries are excluded from published screenshots.

## Result

Successfully configured and verified password protection and SSPR policies in a real Microsoft Entra environment. The registration experience was verified, while complete self-service password recovery remains untested.
