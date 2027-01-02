# Microsoft Entra ID: Groups and Administrative Units

## Introduction

Managing users and permissions in a growing organization quickly becomes complicated. Consider **TechCorp**, a company with 500 employees across several departments and locations. Groups make it easier to manage access for sets of users, while Administrative Units (AUs) let organizations delegate supported administrative tasks within defined boundaries.

This guide explains the difference and walks through a small regional administration lab.

## 1. Groups: Manage Access at Scale

TechCorp has a Security Operations Center (SOC), HR, Finance, and IT teams. Rather than assigning supported access and permissions to each employee separately, TechCorp can organize people into groups.

### Example: `SOC-Security-Team`

| Member | Organizational role |
|---|---|
| Aman | SOC Analyst |
| Rahul | SOC Analyst |
| Priya | SOC Lead |

After creating the security group and adding these employees, TechCorp can grant supported access to the group instead of repeating assignments for each person. Depending on the service and resource, group-based assignments can be used for:

- **Microsoft Sentinel:** Assign supported workspace roles, commonly through Azure role-based access control (Azure RBAC).
- **Azure resources:** Assign Azure RBAC roles at supported scopes such as a subscription or resource group.
- **Microsoft 365 and other applications:** Manage access where the application supports group assignment.
- **SharePoint:** Grant access to supported sites and resources.
- **Microsoft Entra directory roles:** Assign a directory role to a role-assignable group when the group and tenant meet the applicable requirements.

When a new SOC analyst joins, adding them to the group can grant the group's assigned access. Verify each service's group-assignment support and the scope of its assignment.

> **Important:** Group membership alone does not grant administrative privileges. Permissions must be assigned, and the target service must support the assignment. Azure RBAC and Microsoft Entra directory roles are separate permission systems.

## 2. Administrative Units: Delegate Administration

TechCorp operates offices in India, the United States, and the United Kingdom. Each office has local IT staff, but the company does not want regional administrators to administer the entire tenant.

An **Administrative Unit** is an organizational container in Microsoft Entra ID. It can define the scope for supported administrative role assignments over its included users, groups, or devices. The exact operations available depend on the assigned role and the object or property being managed.

TechCorp creates three AUs:

- `AU-India`
- `AU-USA`
- `AU-UK`

### Example AU membership

| Administrative Unit | Example members |
|---|---|
| `AU-India` | Aman, Rahul, Priya |
| `AU-USA` | John, Michael |
| `AU-UK` | James, Oliver |

TechCorp assigns the **User Administrator** directory role to its India IT administrator at the scope of `AU-India`. The assignment allows supported user-administration operations for users in that AU, rather than granting tenant-wide authority. The corresponding regional administrator can receive an equivalent assignment scoped to their AU.

This is **delegated administration**: role assignments give administrators defined permissions, and the AU limits the scope of supported operations.

### Groups and AU membership are different

Suppose TechCorp has a security group named `India-Employees` and an AU named `AU-India`. Adding the group object to the AU does **not** automatically add the group's individual members to the AU. If an administrator needs to manage individual users, include those users in the AU's scope themselves (or use an explicitly configured, supported membership method).

Managing a group object and managing the users inside that group are separate operations. Group membership also does not determine an AU-scoped role assignment.

**Remember:**

- **Groups** organize users and help manage access to supported resources.
- **Administrative Units** establish administrative boundaries for supported operations.
- **Directory role assignments** determine what an administrator can do; the AU-scoped assignment determines where supported operations apply.

## 3. Hands-on Lab: Regional Administration

### Objective

Create employee groups and regional AUs for India and the USA, add test users to the appropriate groups and AUs, and delegate supported user-administration tasks to separate regional administrator accounts.

### Prerequisites and safeguards

- Use a non-production Microsoft Entra tenant and dedicated test accounts.
- Use an account authorized to create groups and Administrative Units and assign the required directory roles.
- Keep the Restricted Management Administrative Unit option disabled for this lab; it has additional behavior and requirements.

### Expected architecture

**TechCorp tenant**

- `India-Employees` security group
- `USA-Employees` security group
- `AU-India` — India test users and an AU-scoped User Administrator assignment for the India IT administrator
- `AU-USA` — USA test users and an AU-scoped User Administrator assignment for the USA IT administrator

> Do not use privileged production accounts or real employee accounts for this exercise.

<details>
<summary>Task 1: Create security groups</summary>

In the Microsoft Entra admin center, go to **Microsoft Entra ID → Groups → All groups → New group**. Create these security groups:

| Group | Purpose |
|---|---|
| `India-Employees` | Organize India-based test employees |
| `USA-Employees` | Organize USA-based test employees |

Add the appropriate test users to each group. These groups are for organization and supported access assignments; they do not themselves establish administrative scope.

<img width="1666" height="871" alt="AzureAD_AU_Step-4" src="https://github.com/user-attachments/assets/374c2350-f6f1-481b-9dab-50b01f7a7203" />


</details>

<details>
<summary>Task 2: Create Administrative Units</summary>

Go to **Microsoft Entra ID → Roles & admins → Administrative units → Add**. Create `AU-India` and `AU-USA`, and add suitable descriptions. Leave **Restricted management** disabled for this exercise.

<img width="1665" height="870" alt="AzureAD_AU_Step-1 - Copy" src="https://github.com/user-attachments/assets/52dcffa6-d5e0-45eb-a221-a39003e63610" />
<img width="1663" height="869" alt="AzureAD_AU_Step-2" src="https://github.com/user-attachments/assets/99d81e20-5b8d-434b-a7a0-3c2c66b84393" />
<img width="1668" height="869" alt="AzureAD_AU_Step-3" src="https://github.com/user-attachments/assets/869d1304-fe75-4aa3-a084-d98bc814eb80" />

</details>

<details>
<summary>Task 3: Add users to the AUs</summary>

Open `AU-India`, go to **Members**, choose **Add members**, and add each India test user individually. Repeat for `AU-USA` with the USA test users.

Group membership and AU membership are separate. Adding employees to `India-Employees` or `USA-Employees` does not, by itself, add those users to the corresponding AU.

<img width="1669" height="868" alt="AzureAD_AU_Step-5" src="https://github.com/user-attachments/assets/d50d8aa1-b448-4da6-ae31-7c8cd2e4656a" />
<img width="1668" height="866" alt="AzureAD_AU_Step-6" src="https://github.com/user-attachments/assets/2ea99e59-f710-4f50-9994-41e3e9e391ad" />
<img width="1667" height="871" alt="AzureAD_AU_Step-7" src="https://github.com/user-attachments/assets/9363364d-fd4a-486d-87f6-bebcd8cd80bb" />

</details>

<details>
<summary>Task 4: Assign scoped administrator roles</summary>

For `AU-India`, open **Roles and administrators**, select **User Administrator**, choose **Add assignments**, select the India IT administrator account, and assign the role at the AU scope. Repeat for `AU-USA` with the USA IT administrator account.

Use separate, non-privileged administrator test accounts. The scope limits supported operations; it does not mean every action or every user property is manageable. Role permissions, target account protections, licensing, and the specific operation can affect the result.

<img width="1666" height="873" alt="AzureAD_AU_Step-8" src="https://github.com/user-attachments/assets/20149367-bf80-4078-a995-6a3c7b69b7cf" />
<img width="1666" height="782" alt="AzureAD_AU_Step-9" src="https://github.com/user-attachments/assets/f6afe7b4-56dd-45b5-affa-e6566018d322" />
<img width="1672" height="870" alt="AzureAD_AU_Step-10" src="https://github.com/user-attachments/assets/c03e44b3-cd50-48ec-a735-fd82f201e1ae" />

</details>

<details>
<summary>Task 5: Test with the regional administrator accounts</summary>

Sign in separately as each regional administrator and test with the lab users. Record the actual result and any error or limitation.

| Test as | Operation | Expected result |
|---|---|---|
| India IT administrator | Reset an India test user's password | Allowed when supported by the role and target account conditions |
| India IT administrator | Update a supported property of an India test user | Allowed when supported by the role |
| India IT administrator | Reset a USA test user's password | Denied by the AU scope |
| India IT administrator | Update a USA test user's properties | Denied by the AU scope |
| USA IT administrator | Reset a USA test user's password | Allowed when supported by the role and target account conditions |
| USA IT administrator | Update a supported property of a USA test user | Allowed when supported by the role |
| USA IT administrator | Reset an India test user's password | Denied by the AU scope |
| USA IT administrator | Update an India test user's properties | Denied by the AU scope |

Expected results are subject to the role's supported actions and account restrictions. If an allowed test is denied, check role assignment scope, AU membership, the exact property or operation, and any restrictions on the target account. Avoid treating one successful operation as proof that all administrative actions are supported.

<img width="1669" height="870" alt="AzureAD_AU_Step-11" src="https://github.com/user-attachments/assets/94c17c5b-c900-49e3-981e-b2a9ac20d26b" />
<img width="1665" height="860" alt="AzureAD_AU_Step-12" src="https://github.com/user-attachments/assets/a885b16f-9c9c-443e-9c8c-9d40a7c64197" />
<img width="1664" height="865" alt="AzureAD_AU_Step-13" src="https://github.com/user-attachments/assets/fb77adc2-761c-4522-b8d3-373a85244ef0" />
<img width="1668" height="870" alt="AzureAD_AU_Step-14" src="https://github.com/user-attachments/assets/9014e7af-aff3-4b1f-a366-943c59de795e" />
<img width="1920" height="891" alt="AzureAD_AU_Step-15" src="https://github.com/user-attachments/assets/7b11d963-6d42-4ca5-b37d-c9754b987137" /><img width="1920" 
<img width="1920" height="916" alt="AzureAD_AU_Step-16" src="https://github.com/user-attachments/assets/4b940945-a56b-48d0-9ab1-88cf7a5a6b2e" />
<img width="1920" height="918" alt="AzureAD_AU_Step-17" src="https://github.com/user-attachments/assets/0480e6af-0b9d-49f4-b936-e36adb8eeebd" />

</details>

## 4. Key Takeaways

| Feature | Primary purpose |
|---|---|
| Security groups | Organize users and manage access to supported resources |
| Administrative Units | Scope supported administrative responsibilities |
| Microsoft Entra directory roles | Define administrative permissions |
| AU-scoped role assignments | Apply supported role permissions within an AU boundary |

Groups help manage **who gets access to what**. Administrative Units help control **who can administer which objects**. Role assignments determine **what administrative actions are permitted**. Use all three deliberately and verify the resulting access with separate test accounts.

## Lab Status

- [ ] Created India and USA security groups.
- [ ] Added test employees to their respective groups.
- [ ] Created India and USA Administrative Units.
- [ ] Added test users individually to their respective AUs.
- [ ] Assigned AU-scoped User Administrator roles to the regional administrator accounts.
- [ ] Tested in-scope and out-of-scope operations using separate accounts.
- [ ] Recorded results, errors, and observations.

## Conclusion

Groups help organize users and manage supported resource access, while Administrative Units scope supported administrative tasks. Validate both the role's permissions and AU boundaries with dedicated test accounts before using a similar design in production.

*Learning by building. Securing by understanding. Documenting every step.*
