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

## Security and Privacy

All exercises were performed within a dedicated training tenant. Security Defaults remained enabled, and all Conditional Access policies remained in Report-only mode.

Sensitive account identifiers and personal information are excluded from published evidence.

## Testing Limitations

Policy applicability was successfully verified through simulation. Live policy enforcement, actual MFA challenges and access blocking were not tested.

Administrator non-applicability was confirmed, although explicit exclusion was not tested independently of group membership.

## Result

Successfully completed seven practical Conditional Access administration exercises and five policy simulation scenarios, demonstrating policy configuration, maintenance and evaluation in a real Microsoft Entra environment.
