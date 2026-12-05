# Lab 02 — Group Management

**Date:** December 5, 2026  
**Platform:** Microsoft Entra ID Premium P2  
**Environment:** ICT Learning Lab  
**Status:** Completed

## Objective

Develop practical group administration and automated license management skills in a dedicated Microsoft Entra ID tenant.

## Completed Exercises

| Ticket | Task | Status |
|---|---|---|
| INC-008 | Security group creation | Completed |
| INC-009 | Group membership management | Completed |
| INC-010 | Group owner assignment | Completed |
| INC-011 | Dynamic security group creation and rule validation | Completed |
| INC-012 | Group-based licensing | Completed |
| INC-013 | Inherited license verification | Completed |
| INC-014 | Automatic license removal | Completed |

## Practical Skills Demonstrated

- Creating cloud-based security groups.
- Managing assigned group memberships.
- Delegating group management through ownership.
- Configuring attribute-based dynamic membership rules.
- Validating dynamic rules against existing users.
- Verifying automatic group membership.
- Configuring group-based licensing.
- Understanding direct and inherited license assignments.
- Verifying automatic license removal following membership changes.

## Group Configuration

| Property | Assigned Group | Dynamic Group |
|---|---|---|
| Name | SG-IT-Department | DG-IT-Department |
| Group type | Security | Security |
| Membership type | Assigned | Dynamic User |
| Membership management | Manual | Attribute-based |
| Group-based licensing | Entra ID P2 | Not configured |

## Dynamic Membership Rule

```text
(user.department -eq "IT")
```

### Rule Validation

| User | Department | Rule result |
|---|---|---|
| James Miller | IT | Included |
| Michael Brown | IT | Included |
| Sarah Johnson | HR | Excluded |
| Emily Davis | Finance | Excluded |

All four validation results matched the expected outcome. Dynamic membership was subsequently verified.

## License Lifecycle Management

Michael Brown automatically inherited a Microsoft Entra ID P2 license through membership in SG-IT-Department.

After removing Michael from the assigned security group, his inherited license was automatically removed while his user account remained enabled.

This exercise demonstrated how group membership can simplify license allocation and removal without individual administrative intervention.

## Tools Used

- Microsoft Entra Admin Center
- Microsoft 365 Admin Center
- Dynamic Membership Rule Builder
- Dynamic Membership Rule Validation

## Security and Privacy

All exercises were performed within a dedicated training tenant using simulated employees. Sensitive identifiers and account information are excluded from published evidence.

## Result

Successfully completed seven practical group administration exercises, including dynamic membership automation and group-based license lifecycle management.
