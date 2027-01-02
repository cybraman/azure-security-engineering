# Azure Security Engineering

Hands-on labs and technical reports covering Microsoft Azure, Microsoft Entra ID, identity security, and cloud security engineering.

Each lab is organized as a self-contained report with an overview, prerequisites, task-by-task implementation notes, screenshots where available, verification, and key takeaways. Use a test tenant and non-production accounts unless a report explicitly says otherwise.

## Lab Reports

| Report | Focus |
|---|---|
| [Microsoft Entra PIM: Groups and Roles](Azure%20PIM.md) | Just-in-time group membership and directory-role activation |
| [Microsoft Entra ID: Groups and Administrative Units](AzureAD%20Administrative%20Units.md) | Group-based access and scoped regional administration |
| [Conditional Access: Location-Based Access](EntraID%20Conditional%20Access%20Policy%20folder/readme.md) | Named locations, Conditional Access policy configuration, and sign-in validation |

## Repository Layout

```text
.
├── Azure PIM.md
├── AzureAD Administrative Units.md
├── EntraID Conditional Access Policy folder/
│   ├── readme.md
│   └── Screenshots/
└── README.md
```

## Safety Notes

- Validate tenant licensing, permissions, and current Microsoft documentation before performing a lab.
- Prefer a dedicated test tenant, test users, and report-only or otherwise non-enforcing modes during initial validation.
- Exclude and protect emergency access accounts when configuring Conditional Access.
- Clean up temporary assignments and resources when a lab is complete.

*Learning by building. Securing by understanding. Documenting every step.*
