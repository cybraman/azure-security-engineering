# Conditional Access Lab: Restrict Access by Location

**Hands-on lab · Beginner–Intermediate**

## Introduction

Configure and validate a Microsoft Entra Conditional Access policy that permits authentication from the United States and blocks authentication requests from other locations.

### Scenario

An organization wants to restrict access to Microsoft 365 and other cloud applications so that users can authenticate only when accessing services from the United States. Authentication requests originating from outside the USA should be blocked automatically through Conditional Access.

## Prerequisites

Before starting the lab, ensure you have:
- Microsoft Entra ID tenant.
- An account with Conditional Access Administrator or Global Administrator permissions.
- Microsoft Entra ID P1 or P2 licensing.
- Access to the Microsoft Entra admin center.
- A test user account for validating the policy.
Portal: Microsoft Entra Admin Center

## Lab Tasks

<details>
<summary>Task 1: Navigate to Conditional Access</summary>

1. Sign in to the Microsoft Entra admin center.
2. Navigate to Entra ID.
3. Select Conditional Access.
4. Click Named locations under the Conditional Access section.

![Conditional Access navigation](Screenshots/Entra_ConditionalAcess_Policy_Step-1.png)
![Conditional Access navigation](Screenshots/Entra_ConditionalAcess_Policy_Step-2.png)
![Conditional Access navigation](Screenshots/Entra_ConditionalAcess_Policy_Step-3.png)

</details>

<details>
<summary>Task 2: Configure a Named Location for the USA</summary>

1. Select + IP ranges location.
2. Enter the following details:
   - Name: USA-Allowed-Location
   - Determine location by: IP ranges.
3. Select the option Countries/Regions.
4. Select United States from the country list.
5. Enable Include unknown countries/regions only if your policy objective is to explicitly include unknown locations in the blocked category. For this lab, leave it unchecked.
6. Click Create.
![Create the USA named location](Screenshots/Entra_ConditionalAcess_Policy_Step-4.png)

</details>

<details>
<summary>Task 3: Create a Conditional Access Policy</summary>

1. Navigate back to Conditional Access.
2. Select Policies.
3. Click + New policy.
![Create a Conditional Access policy](Screenshots/Entra_ConditionalAcess_Policy_Step-5.png)
4. Enter the following policy name:
CA - Allow Authentication from USA Only

</details>

<details>
<summary>Task 4: Configure Users and Groups</summary>

1. Under Users, select All users.
2. Under Exclude, select your emergency access or break-glass accounts.

Recommendation: For the initial lab, use a dedicated test group instead of applying the policy to all users.

![Configure users and groups](Screenshots/Entra_ConditionalAcess_Policy_Step-6.png)
![Configure users and groups](Screenshots/Entra_ConditionalAcess_Policy_Step-7.png)

</details>

<details>
<summary>Task 5: Configure Target Resources</summary>

1. Navigate to Target resources (previously called Cloud apps or actions).
2. Select Resources (formerly cloud apps).
3. Choose All resources to apply the policy across supported resources.

For a controlled lab, you can initially select Office 365 or Microsoft 365 instead.

![Configure target resources](Screenshots/Entra_ConditionalAcess_Policy_Step-8.png)

</details>

<details>
<summary>Task 6: Configure Network Conditions</summary>

1. Navigate to Network or Conditions → Locations, depending on the portal experience.
2. Set Configure to Yes.
3. Under Include, select Any network or location.
4. Under Exclude, select Selected locations.
5. Select the previously created named location: USA-Allowed-Location

Configuration logic:
- USA: Excluded from the policy's location condition, so this policy does not block authentication from the USA.
- All other locations: Included in the policy's location condition, so the block control applies.

![Configure network conditions](Screenshots/Entra_ConditionalAcess_Policy_Step-9.png)
![Configure network conditions](Screenshots/Entra_ConditionalAcess_Policy_Step-10.png)

</details>

<details>
<summary>Task 7: Configure Access Controls</summary>

1. Navigate to Access controls → Grant.
2. Select Block access.
3. Click Select.

![Configure the block access control](Screenshots/Entra_ConditionalAcess_Policy_Step-11.png)

</details>

<details>
<summary>Task 8: Enable the Policy</summary>

Under Enable policy, select:
- Report-only: Recommended for initial validation.
- On: Enable the policy after successful testing.
  
Click Create.
![Select the policy state](Screenshots/Entra_ConditionalAcess_Policy_Step-12.png)

Expected configuration
The policy should now block authentication requests from locations outside the United States while allowing requests originating from the USA, subject to other applicable Conditional Access policies.

When I clicked Create to create the Conditional Access policy, Microsoft Entra displayed an error indicating that Security Defaults must be disabled before configuring Conditional Access policies.
![Security Defaults must be disabled before configuring Conditional Access](Screenshots/Entra_ConditionalAcess_Policy_Step-13.png)

To resolve this issue, I performed the following steps:
1. Opened the Microsoft Entra Admin Center.
2. Navigated to Entra ID → Overview → Properties.
3. Scrolled down and selected Manage security defaults.
4. Changed Security defaults from Enabled to Disabled.
5. Selected the reason: My organization is planning to use Conditional Access policies.
6. Clicked Save to apply the changes.

![Manage Security Defaults](Screenshots/Entra_ConditionalAcess_Policy_Step-14.png)

</details>

<details>
<summary>Task 9: Validate the Conditional Access Policy</summary>

To validate the configured policy, I performed a sign-in test using a user belonging to the USA Employees group.

Test Details:
- Test User: Alice Brown
- Group Membership: USA Employees
- Sign-in Location: India
- Expected Result: Access Blocked
- Observed Result: Access Successfully Blocked
- 
Validation:
Reviewed the authentication event under Microsoft Entra ID → Monitoring & health → Sign-in logs and verified the IP address, geographical location, Conditional Access policy evaluation, and sign-in result.

![Review the sign-in result](Screenshots/Entra_ConditionalAcess_Policy_Step-15.png)
![Review sign-in details](Screenshots/Entra_ConditionalAcess_Policy_Step-16.png)

</details>

<details>
<summary>Task 10: Record Lab Results and Observations</summary>

Successfully validated
The Conditional Access policy was successfully tested using Alice Brown, a member of the USA Employees group. The user attempted to authenticate from India, and the sign-in request was successfully blocked by the configured Conditional Access policy.

This confirms that the geographical restriction is functioning as intended and that authentication requests originating outside the permitted USA location are blocked for the selected group.

</details>

## Security Considerations

- Emergency access accounts: Always exclude appropriately secured break-glass accounts to prevent accidental tenant lockout.
- Report-only mode: Validate the policy before enabling enforcement.
- VPN considerations: Microsoft Entra evaluates the public IP address observed by its services. A user connecting from India through a USA VPN may appear to authenticate from the USA.
- Location accuracy: Country determination is based on Microsoft's IP-to-location mapping and may not always be accurate.
- Other policies: An additional Conditional Access policy can still block a user even when this policy permits access from the USA.
- MFA: This policy controls geographical access, not MFA requirements. Configure a separate policy if MFA is also required.

## Microsoft Learn

- Microsoft – Conditional Access Network Assignment
- Microsoft – Block Access by Location
- Microsoft – Named Locations

## Conclusion

The policy was configured and validated to allow access from the United States and block access from other locations for the selected resources and users. Location-based controls depend on Microsoft's IP geolocation, network routing, policy scope, and other Conditional Access policies; validate the result against the sign-in logs and tenant requirements.
