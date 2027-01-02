# Microsoft Entra PIM: Groups and Roles Lab

## Introduction

Microsoft Entra Privileged Identity Management (PIM) supports just-in-time (JIT) access to both **group membership** and **directory roles**. Both experiences use the terms *Active* and *Eligible*, but they describe different assignments at different layers.

This lab uses a fictional SOC administrator group to illustrate how PIM for Groups and PIM for Microsoft Entra roles can work together. It is designed as a conceptual and hands-on supplement for SC-500 preparation. Perform the exercise in a test tenant with test accounts.

## 1. Two privilege layers

Assume TechCorp has a role-assignable security group named `SOC-Security-Admins`, a user named Aman, and the Microsoft Entra **Security Administrator** role.

| PIM feature | Assignment being controlled | What Active and Eligible mean |
|---|---|---|
| **PIM for Groups** | A user's membership or ownership in a group | Active means membership or ownership is currently in effect. Eligible means the user or owner can activate it, subject to the configured requirements. |
| **PIM for Microsoft Entra roles** | A user or role-assignable group's directory role assignment | Active means the role assignment is currently in effect. Eligible means the role assignment can be activated, subject to the configured requirements. |

**Group-membership eligibility is not role eligibility.** A user can be eligible for group membership while the group has an active role assignment. Or, the user can be an active group member while the group's role assignment is eligible. Activating one assignment does not automatically activate the other.

## 2. How the layers combine

### Model A: Eligible group membership, active role on the group

1. Aman is an **Eligible member** of `SOC-Security-Admins` in PIM for Groups.
2. The group has an **Active** Security Administrator role assignment.
3. Aman activates group membership.
4. Aman becomes an active member of the group and can receive the permissions of its active role assignment, subject to applicable role and account restrictions.

Here, the user activates **membership**. The group's role was already active.

### Model B: Active group membership, eligible role on the group

1. Aman is an **Active member** of `SOC-Security-Admins`.
2. The group has an **Eligible** Security Administrator role assignment in PIM for Microsoft Entra roles.
3. Aman activates the group's role assignment through the role PIM experience.
4. The role assignment becomes active for its configured activation period, making the group members' role permissions available, subject to applicable role and account restrictions.

Here, the user activates the **role assignment**. Group membership was already active.

### Typical privileged-group pattern

A common design is to keep approved administrators as active members of a role-assignable group and make the group's directory role assignment eligible. Administrators then activate the role when they need it. Microsoft describes this pattern as useful for reducing permission propagation delays for some workloads, including Exchange and SharePoint; validate current service behavior and requirements for your tenant and workload.

This is not the only valid pattern. Choose which layer to make eligible based on the access boundary, activation experience, service support, and operational requirements. Avoid making a user's group membership and the group's role eligible without being clear about the activation sequence and dependencies.

## 3. Hands-on lab: JIT Security Administrator access

### Objective

Create a role-assignable SOC administrators group, add a test user as an active member, configure an eligible Security Administrator assignment for the group, and verify that the role is available only after activation.

### Prerequisites and safeguards

- Use a non-production Microsoft Entra tenant and dedicated test accounts.
- Confirm the tenant has the licenses required for PIM and role-assignable groups under Microsoft's current licensing terms.
- Use an administrator account authorized to create role-assignable groups and configure PIM assignments.
- Do not use a Global Administrator account as the test user. Keep a separate emergency access account under your organization's established controls.
- Review role permissions before assigning Security Administrator; it is a privileged directory role.
- Configure MFA, justification, approval where appropriate, and a short activation duration according to the lab's policy.

<details>
<summary>Task 1: Create a role-assignable security group</summary>

In the Microsoft Entra admin center, go to **Identity → Groups → All groups → New group**. Create a **Security** group named `SOC-Security-Admins` and enable **Microsoft Entra roles can be assigned to the group** during creation.

<img width="1637" height="867" alt="AzureAD_CreateGroup_Step-1" src="https://github.com/user-attachments/assets/0fe7a4e5-7a9a-4a9f-ba5c-1a1001864b1d" />
<img width="1637" height="862" alt="AzureAD_CreateGroup_Step-3" src="https://github.com/user-attachments/assets/97984e5d-5379-47dd-9a4b-136318a0f151" />
<img width="1641" height="866" alt="AzureAD_CreateGroup_Step-2" src="https://github.com/user-attachments/assets/fa37af18-2501-4822-8fe7-a332d1b3490d" />

Role-assignable status is a creation-time setting; an existing group cannot simply be converted later. Use assigned membership and follow Microsoft's current role-assignable group requirements.

</details>

<details>
<summary>Task 2: Add the test administrator as an active member</summary>

Open `SOC-Security-Admins`, go to **Members**, and add the test user Aman as an active member. Do not assign Aman the Security Administrator role directly; that would bypass the group-based role activation being tested.
<img width="1665" height="870" alt="AzureAD_CreateGroup_Step-10" src="https://github.com/user-attachments/assets/08150249-1568-4b98-9240-79aa69f63e7e" />



</details>

<details>
<summary>Task 3: Make the group's role assignment eligible</summary>

Open **Privileged Identity Management → Microsoft Entra roles → Assignments** (the exact navigation labels may change). Add an assignment for the **Security Administrator** role, select `SOC-Security-Admins` as the assignee, and configure the role assignment as **Eligible**. Set the approved activation duration and any required MFA, justification, or approval controls.

<img width="1665" height="870" alt="AzureAD_CreateGroup_Step-7" src="https://github.com/user-attachments/assets/f52228eb-02ba-4332-8aef-9343488ad201" />
<img width="1666" height="870" alt="AzureAD_CreateGroup_Step-8" src="https://github.com/user-attachments/assets/ca2f281f-36db-427e-9361-980edd5948db" />
<img width="1659" height="873" alt="AzureAD_CreateGroup_Step-9" src="https://github.com/user-attachments/assets/f8873022-b632-4bb9-b305-8d3a153edc72" />

Confirm the role is assigned to the group, not directly to Aman. Do not leave an unintended active role assignment in place.

</details>

<details>
<summary>Task 4: Activate and verify</summary>

Sign in as the test user and use **Privileged Identity Management → My roles → Microsoft Entra roles** to locate the eligible group role assignment. Activate it with the configured requirements. Verify the assignment's status and expiration, then test only an approved, low-risk action in the lab.

When the activation period ends, verify that the role assignment returns to an inactive/eligible state and that the test user no longer has the role permissions through this group. Allow for service-specific propagation and do not treat a delayed UI update alone as proof that access remains active.

<img width="1916" height="915" alt="AzureAD_CreateGroup_Step-11" src="https://github.com/user-attachments/assets/8882b981-e2a9-4823-8fdc-51dbba217eff" />
<img width="1909" height="911" alt="AzureAD_CreateGroup_Step-12" src="https://github.com/user-attachments/assets/39b61780-3938-47cb-9b84-f15b724b2741" />
<img width="1920" height="869" alt="AzureAD_CreateGroup_Step-13" src="https://github.com/user-attachments/assets/0d1e5eef-bcd1-44eb-822b-cc9b3c2518b6" />
<img width="1920" height="914" alt="AzureAD_CreateGroup_Step-14" src="https://github.com/user-attachments/assets/ef7621cf-d36a-4f9b-a19b-96602984f311" />
<img width="1920" height="916" alt="AzureAD_CreateGroup_Step-15" src="https://github.com/user-attachments/assets/dba7e5fd-af9b-43af-9105-76e6667e08f1" />
<img width="1920" height="916" alt="AzureAD_CreateGroup_Step-16" src="https://github.com/user-attachments/assets/52a0cad5-deb0-4b6e-a1aa-95a2d099d55a" />


</details>

<details>
<summary>Task 5: Compare with PIM for Groups</summary>

For learning purposes, inspect **Privileged Identity Management → Groups** and compare the membership assignment with the role assignment shown under **Microsoft Entra roles**. Optionally, in a separate test configuration, make Aman eligible for group membership while keeping the group's role active. Observe that activating group membership and activating the group's role are separate operations.

Do not leave both test configurations active unintentionally. Clean up temporary assignments and test group membership after recording results.

</details>

## 4. Verification matrix

| Scenario | Membership in group | Group's Security Administrator assignment | What must be activated? |
|---|---|---|---|
| Model A | Eligible for Aman | Active | Group membership |
| Model B (lab) | Active for Aman | Eligible | Group role assignment |
| Both layers eligible | Eligible for Aman | Eligible | Both layers, in the configured sequence; validate tenant and service behavior |

For Model B, record:

| Check | Expected observation |
|---|---|
| Before role activation | Aman is an active group member; the group's role is eligible, not active |
| After successful activation | The group's role assignment is active for its configured duration |
| At expiration | The role assignment is no longer active; eligible access may be activated again if still assigned |
| Direct assignment check | Aman has no unintended direct Security Administrator assignment |
| Audit check | Activation and assignment events are available in the relevant Entra audit/PIM records |

Role availability and resource access can depend on directory role permissions, the target service, propagation, licensing, activation requirements, and account restrictions. Check current Microsoft documentation and tenant configuration when observed behavior differs.

## 5. Key takeaways

- **PIM for Groups** controls eligible or active group membership and ownership.
- **PIM for Microsoft Entra roles** controls eligible or active directory role assignments.
- Activating membership is not the same as activating a role assignment.
- A role-assignable group can centralize a role assignment for its members, but the role and group must be configured appropriately.
- Use least privilege, time-bound activation, strong authentication, approval where warranted, and audit review.
- Verify both the assignment state and the actual supported operation; `Active` in one PIM blade does not mean every other privilege layer is active.

## Conclusion

PIM for Groups and PIM for Microsoft Entra roles govern separate assignment layers. Designing and testing those layers independently makes just-in-time access clearer to administrators and easier to audit.

## Lab Status

- [ ] Created `SOC-Security-Admins` as a role-assignable security group.
- [ ] Added the test administrator as an active group member.
- [ ] Configured an eligible Security Administrator role assignment for the group.
- [ ] Set activation controls and a limited duration.
- [ ] Activated the role as the test user and verified the assignment state.
- [ ] Confirmed there is no unintended direct role assignment.
- [ ] Reviewed audit records and cleaned up temporary lab assignments.

## Microsoft Learn

- [Privileged Identity Management for Microsoft Entra roles](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- [Assign Microsoft Entra roles in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-add-role-to-user)
- [Assign eligibility for a group in PIM for Groups](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-assign-member-owner)
- [Use PIM to manage role-assignable groups](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-pim-eligible)
