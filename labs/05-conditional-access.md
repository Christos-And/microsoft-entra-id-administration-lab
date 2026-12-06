# Lab 05 — Conditional Access

**Date:** December 6–7, 2026  
**Platform:** Microsoft Entra ID Premium P2  
**Environment:** ICT Learning Lab  
**Status:** Configuration and simulation testing completed

## Objective

Develop practical Conditional Access administration skills, including group-based access control, geographical restrictions, device platform conditions, policy maintenance and simulated policy evaluation.

## Completed Exercises

| Ticket | Task | Status |
|---|---|---|
| INC-027 | Group-based MFA policy creation | Completed |
| INC-028 | Named location configuration | Completed |
| INC-029 | Location-based access restrictions | Completed |
| INC-030 | Device platform conditions | Completed |
| INC-031 | Existing policy modification | Completed |
| INC-032 | What If policy simulation | Completed |
| INC-033 | Policy impact monitoring | Completed |

## Conditional Access Policies

| Policy | Purpose | State |
|---|---|---|
| CA-IT-Require-MFA | Require MFA for IT employees | Report-only |
| CA-IT-Block-Outside-Cyprus | Block access from outside Cyprus | Report-only |
| CA-IT-Windows-Android-MFA | Require MFA on Windows and Android | Report-only |

## Common Policy Configuration

- Included group: SG-IT-Department.
- Global Administrator account excluded.
- Target resources: All resources.
- Session controls: None.
- Security Defaults preserved.
- All policies configured in Report-only mode.

## Named Location Configuration

| Property | Configuration |
|---|---|
| Name | NL-Cyprus |
| Location type | Countries |
| Lookup method | IPv4 and IPv6 addresses |
| Selected country | Cyprus |
| Include unknown countries | No |

The named location was excluded from the geographical blocking policy.

## Policy Maintenance

Modified the existing CA-IT-Windows-MFA policy to include Android devices alongside Windows.

Renamed the policy to CA-IT-Windows-Android-MFA while preserving its existing access requirements, assignments and Report-only state.

## What If Simulation Testing

Performed five simulated sign-in scenarios using Microsoft Exchange Online as the target resource and Browser as the client application.

| Scenario | General MFA | Location block | Device MFA |
|---|---|---|---|
| IT employee — Cyprus, Windows | Applies | Not applied | Applies |
| IT employee — Cyprus, macOS | Applies | Not applied | Not applied |
| IT employee — Germany, Windows | Applies | Applies | Applies |
| HR employee — Germany, Windows | Not applied | Not applied | Not applied |
| Administrator — Germany, Windows | Not applied | Not applied | Not applied |

All five simulations produced the expected results.

## Policy Monitoring and Troubleshooting

Reviewed policy applicability and exclusion reasons, including:

- Location conditions.
- Device platform conditions.
- User and group assignments.
- Policy configuration and saved state.
- Policy impact reporting.

Identified inconsistencies between policy summary information and detailed configuration views. Verified the underlying settings and used the refresh function to confirm updated policy information.

The Policy impact report contained no sign-in data at the time of review.

## Practical Skills Demonstrated

- Creating Conditional Access policies.
- Configuring group-based MFA requirements.
- Managing named locations.
- Implementing geographical access restrictions.
- Configuring device platform conditions.
- Excluding administrative accounts.
- Modifying existing security policies.
- Using Report-only mode.
- Performing What If simulations.
- Interpreting policy applicability and exclusion reasons.
- Reviewing policy impact reports.
- Troubleshooting portal display inconsistencies.

## Practical Evidence

### 1. Group-Based MFA Policy

**Group assignment:**

![Group MFA policy](40-group-mfa-policy.png)

**Administrator exclusion:**

![Administrator exclusion](41-administrator-exclusion.png)

**MFA grant control:**

![MFA grant control](42-mfa-grant-control.png)

**Successfully created policy:**

![MFA policy created](43-mfa-policy-created.png)

### 2. Named Location Configuration

![Named location](44-named-location.png)

### 3. Location-Based Access Restrictions

**Blocking policy configuration:**

![Location block policy](45-location-block-policy.png)

**Named location exclusion:**

![Location exclusion](46-location-exclusion.png)

**Condition verification:**

![Location condition verified](47-location-condition-verified.png)

### 4. Device Platform Conditions

![Windows policy](48-windows-policy.png)

### 5. Existing Policy Modification

![Windows and Android policy](49-windows-android-policy.png)

### 6. What If Simulation Testing

#### Scenario 1 — IT employee, Cyprus, Windows

![Applicable policies](50-what-if-cyprus-windows-applies.png)

![Excluded policies](51-what-if-cyprus-windows-excluded.png)

#### Scenario 2 — IT employee, Cyprus, macOS

![Applicable policies](52-what-if-cyprus-macos-applies.png)

![Excluded policies](53-what-if-cyprus-macos-excluded.png)

#### Scenario 3 — IT employee, Germany, Windows

![Applicable policies](54-what-if-germany-windows-applies.png)

#### Scenario 4 — Employee outside the IT group

![Non-IT employee exclusion](55-what-if-non-it-excluded.png)

#### Scenario 5 — Administrator non-applicability

![Administrator exclusion results](56-what-if-admin-excluded.png)

All five simulations returned the expected policy applicability results.

### 7. Policy Impact Monitoring

![Policy impact report](57-policy-impact.png)

The report contained no sign-in data at the time of review. All Conditional Access policies remained in Report-only mode throughout testing.

## Security and Privacy

All exercises were performed within a dedicated training tenant. Security Defaults remained enabled, and all Conditional Access policies remained in Report-only mode.

Sensitive account identifiers and personal information are excluded from published evidence.

## Testing Limitations

Policy applicability was successfully verified through simulation. Live policy enforcement, actual MFA challenges and access blocking were not tested.

Administrator non-applicability was confirmed, although explicit exclusion was not tested independently of group membership.

## Result

Successfully completed seven practical Conditional Access administration exercises and five policy simulation scenarios, demonstrating policy configuration, maintenance and evaluation in a real Microsoft Entra environment.
