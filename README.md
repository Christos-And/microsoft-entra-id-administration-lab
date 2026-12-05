# Microsoft Entra ID Administration Lab

## Project Overview

A hands-on cloud identity and access management lab designed to develop practical Microsoft Entra ID administration and security skills using a real organizational tenant.

This project complements my Windows Server Active Directory home lab and supports my preparation for the Microsoft Applied Skills APL-0501 credential.

## Lab Environment

| Component | Configuration |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant | Independent cloud tenant |
| Subscription | Microsoft Entra ID Premium P2 |
| Administrative role | Global Administrator |
| Trial licenses | 25 |
| Management tools | Microsoft Entra and Microsoft 365 Admin Centers |

## Completed Tasks

- Created an independent Microsoft Entra tenant.
- Activated Microsoft Entra ID P2 trial licensing.
- Configured subscription renewal settings to prevent unwanted charges.
- Verified Global Administrator permissions.
- Assigned and verified a P2 license for the administrator account.

## Practical Training Roadmap

- [x] Tenant setup and administration
- [x] Subscription and license management
- [ ] User administration
- [ ] Group administration
- [ ] Guest user management
- [ ] Bulk user creation using CSV
- [ ] Password Protection
- [ ] Self-service password reset (SSPR)
- [ ] Multifactor authentication (MFA)
- [ ] Conditional Access
- [ ] Identity security and audit logs

## Lab Configuration Evidence

### 1. Microsoft Entra Tenant and Administrator Verification

![Entra Tenant Dashboard](screenshots/01-entra-tenant-dashboard.png)

### 2. P2 Subscription and Renewal Management

![Subscription Configuration](screenshots/02-p2-trial-renewal-disabled.png)

### 3. P2 License Assignment

![License Assignment](screenshots/03-p2-license-assignment.png)

## Practical Evidence

### 1. Internal User Creation

![User creation](../screenshots/04-user-creation.png)

### 2. Employee Property Management

![Updated user properties](../screenshots/05-user-properties-updated.png)

### 3. Direct License Assignment

![P2 license assignment](../screenshots/06-direct-license-assignment.png)

### 4. Administrative Password Reset

![Password reset](../screenshots/07-password-reset.png)

### 5. Account Suspension and Access Restoration

**Account disabled:**

![Account disabled](../screenshots/08-account-disabled.png)

**Sign-in sessions revoked:**

![Sessions revoked](../screenshots/09-sessions-revoked.png)

**Account restored:**

![Account restored](../screenshots/10-account-restored.png)

### 6. B2B Guest Collaboration

![Guest invitation accepted](../screenshots/11-guest-invitation-accepted.png)

### 7. Bulk User Creation Using CSV

![Bulk user creation results](../screenshots/12-bulk-user-creation.png)

## Security and Privacy

All practical exercises are performed in a dedicated training tenant. Sensitive identifiers, personal information and billing details are redacted from published screenshots.

## Project Status

In progress — December 2026.

Documentation will be updated as additional practical exercises are completed.
