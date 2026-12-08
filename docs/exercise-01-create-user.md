# Exercise 1: Create a User

## Goal
Create a new cloud user in Microsoft Entra ID.

## Steps
1. Sign in to the Entra admin center.
2. Go to Users > All users > New user > Create new user.
3. Enter the user principal name and display name.
4. Set a temporary password.
5. Select Review + create, then Create.


Exercise 1 - Create a new user and test their application admin rights
Task 1 - Add a new user
Open Microsoft Edge and navigate to the Microsoft Entra admin center at https://entra.microsoft.com. Sign in using the Global Administrator account provided for this lab.

Note: You may be prompted to complete Multi-Factor Authentication (MFA) during sign-in. Follow the prompts to configure or verify your authentication method before continuing.

In the left navigation menu, under Entra ID, select Users.


On the Users page, select All users, select + New user, and then select Create new user.

<img width="1320" height="693" alt="image" src="https://github.com/user-attachments/assets/81a17ca1-dc63-4173-ba0a-990224e6bc58" />

Create a user with the following information:

Setting	Value
User principal name	ChrisG
Display Name	Chris Green
Ensure the Auto-generate password option is marked.

Copy the user name and the generated password to a location so you can access them in the next task.

<img width="1199" height="822" alt="image" src="https://github.com/user-attachments/assets/9f711a97-589f-46c4-84c7-101945d8a404" />
You will have to change the password upon first login to this account

Select Review + Create. Then select Create on the review screen. The user is now created and registered to your organization.


## Result
The new user appears in the Users list.

## What I Learned
- A brand-new user has no admin permissions.
