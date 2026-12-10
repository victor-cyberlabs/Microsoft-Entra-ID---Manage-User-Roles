# Exercise 2, Task 1: Assign a Role to a User

## Goal
Use Microsoft Entra ID to give a user a limited administrator role, so they can manage specific identity tasks without full Global Administrator access.

## Background
- Limited administrators can handle tasks such as adding or changing users, assigning roles, resetting passwords, managing licenses, and managing domain names.
- Giving the narrowest role needed is safer than giving Global Administrator.

## Steps

### 1. Sign in
1. Open the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Sign in with an account that has the **Global Administrator** role.

### 2. Find the user
1. Go to **Identity > Users**.
2. Under **Manage**, select **All users**.
3. Select the **Chris Green** account.

### 3. Assign the role
1. From the **Manage** menu, choose **Assigned roles**.
<img width="1652" height="843" alt="image" src="https://github.com/user-attachments/assets/5523c677-2c5a-479e-9a7c-0239248c8630" />

3. Select **+ Add assignments**.
4. In the dropdown, select the **Application administrator** role.
5. Select **Next**.
6. For **Assignment type**, mark **Active**.
7. Select **Assign**.
<img width="1592" height="894" alt="image" src="https://github.com/user-attachments/assets/286168c9-a4ba-49f6-98eb-dbe7f36d216a" />

## Result
- **Application administrator** now appears in Chris Green's **Assigned roles**.
- The assignment type is **Active**.

## Screenshots
<!-- Add screenshots here, for example: ![Role assigned](images/role-assigned.png) -->

## What I Learned
- Roles are assigned to a user after the account is created.
- Entra ID lets you assign limited roles instead of full admin access.
- **Active** means the role works right away. **Eligible** means the user must activate it first.

## Production Notes
- Use **least privilege**: assign only the role needed, and only to people who need it.
- Use **Privileged Identity Management (PIM)** to make roles eligible and time-limited instead of permanently active.
- Require **MFA** for every admin account.

[Back to README](../README.md) | [Next: Task 2 - Check Application Permissions](exercise-02-check-app-permissions.md)
