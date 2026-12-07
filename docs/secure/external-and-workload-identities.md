# External and Workload Identities

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [What is Microsoft Entra?](https://learn.microsoft.com/en-us/entra/fundamentals/whatis)
- [Identity governance overview](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview)
- [Conditional Access for workload identities](https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity)
- [What's new in Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id)
- [Azure AD B2C frequently asked questions](https://learn.microsoft.com/en-us/azure/active-directory-b2c/faq)

</details>

## Objective

Establish secure and governed access patterns for partner, customer, and workload
identities in addition to employee identities.

## Identity categories

| Identity type | Typical controls |
| --- | --- |
| External collaboration identities | Invitation, conditional access, periodic review, and lifecycle removal |
| Customer identities | Registration, authentication journey, and application policy controls |
| Workload identities | App registration governance, credential hygiene, and scoped permissions |
| Agent identities | Microsoft Entra Agent ID, sponsor and owner accountability, supported policies, and lifecycle controls |

Workload Conditional Access has specific scope and licensing requirements:
eligible service principals must be targeted directly, not through a group,
and managed identities are not covered by these policies. See the workload
identity reference above. Agent capabilities and licensing should be evaluated
separately.

For customer identity planning, Azure AD B2C is unavailable to new customers
as of May 1, 2025; existing customers remain supported until at least May 2030.
B2C P2 was discontinued March 15, 2026. Evaluate Microsoft Entra External ID
and check migration and feature requirements.

## Setup priorities

1. Define identity inventory and ownership model.
2. Apply access package or request workflow where possible.
3. Require periodic access reviews for external and privileged pathways.
4. Enforce nonhuman identity credential and permission standards.

## Risk patterns

- Orphaned external users with stale access.
- Workload identities with broad, long-lived permissions.
- Missing accountability for autonomous or semi-autonomous agents.