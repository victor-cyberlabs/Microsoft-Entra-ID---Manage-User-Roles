# Exercise 5, Task 1: Remove a User

## Goal
Delete a user account in Microsoft Entra ID so I can later practice recovering it. Accounts are sometimes deleted by mistake, so it's important to know they can be restored.

## Steps

### 1. Open the Users page
1. Go to the [Microsoft Entra admin center](https://entra.microsoft.com).
2. In the left navigation, under **Identity**, select **Users**.

### 2. Select the user
1. Open the **All users** list.
2. Select the check box next to the user to delete (for example, **Chris Green**).
<img width="1605" height="781" alt="image" src="https://github.com/user-attachments/assets/0948046e-b537-4e63-b072-ef3a6a8c2a89" />


> **Tip:** Selecting users with the check box lets you manage multiple users at once. Clicking the user's name opens that user's page, where you only manage that one person.

### 3. Delete the user
1. With the user selected, choose **Delete** from the menu.
2. Review the dialog box.
3. Select **Yes**.
<img width="1643" height="768" alt="image" src="https://github.com/user-attachments/assets/c7a8642f-db22-4c2d-8210-015233b99c58" />


## Result
- Chris Green no longer appears in the **All users** list.
- The account is now in the **Deleted users** list, where it can be recovered.

## Screenshots
<!-- Add screenshots here, for example: <img src="images/delete-user.png" alt="Delete user" width="700"/> -->

## What I Learned
- Deleting a user is not instant and permanent. There is a recovery window.
- The check box selects users from the list, while clicking a name opens that user's page.
- Always read the confirmation dialog before selecting **Yes**.

## Production Notes
- Restrict who can delete users, using the least-privileged role needed.
- Review audit logs to see who deleted an account and when.
- Confirm with the account owner or a ticket before deleting.

[Back to README](../README.md) | [Next: Task 2 - Restore a User](exercise-05-restore-user.md)
