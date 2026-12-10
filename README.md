<h1>Microsoft Entra ID: User &amp; Role Management Lab <br/><a href="https://github.com/YOUR-USERNAME">Identity &amp; Access Management</a>, <a href="https://www.linkedin.com/in/YOUR-PROFILE/">Cloud Security</a>, <a href="https://learn.microsoft.com/entra/">Microsoft Entra</a></h1>

- A beginner-friendly write-up of a hands-on lab
- Focused on practicing how to manage identities in Microsoft Entra ID

> **Note:** This lab ran in a temporary training tenant provided with the course. It expired when the class ended, so nothing here touches a real organization. All names, domains, and passwords in this repo are fake placeholders.

<h2>📑 Table of Contents</h2>

- [Summary](#-summary)
- [Skills Demonstrated](#-skills-demonstrated)
- [Tools Used](#-tools-used)
- [Lab Exercises](#-lab-exercises)
- [Repo Structure](#-repo-structure)
- [Key Takeaways](#-key-takeaways)
- [What I'd Do Differently in Production](#-what-id-do-differently-in-production)
- [Glossary](#-glossary)

<h2>📝 Summary</h2>

I worked through six exercises covering the user lifecycle in Entra ID:

- <b>Created a user</b> in the Entra admin center
- <b>Assigned an admin role</b> to that user, then <b>removed it</b>
- <b>Created users in bulk</b> from a CSV file
- <b>Deleted and restored</b> an account
- <b>Assigned a license</b> to a user

I also wrote a reusable PowerShell script for bulk user creation with Microsoft Graph.

<h2>🛠️ Skills Demonstrated</h2>

- Creating and managing cloud user accounts
- Assigning and removing directory roles (RBAC)
- Testing permissions by signing in as the user
- Bulk provisioning with CSV and PowerShell
- Recovering deleted accounts
- Assigning licenses and understanding prerequisites (usage location)

<h2>🧰 Tools Used</h2>

- Microsoft Entra admin center
- Microsoft 365 admin center
- PowerShell 7 with the Microsoft Graph module
- Notepad / a text editor for the CSV

<h2>🧪 Lab Exercises</h2>

- <b>User Creation &amp; Role Management</b>
  - [Exercise 1: Create a User](docs/exercise-01-create-user.md)
  - [Exercise 2: Assign a Role](docs/exercise-02-assign-a-role-to-a-user.md)
  - [Exercise 3: Remove a Role](docs/exercise-05-remove-a-user.md)
- <b>PowerShell (Microsoft Graph)</b>
  - [Exercise 4: Bulk Create Users](docs/exercise-04-bulk-users.md)
  - [bulk-create-users.ps1](scripts/bulk-create-users.ps1)
- <b>Account Lifecycle &amp; Licensing</b>
  - [Exercise 5: Delete and Restore a User](docs/exercise-05-delete-restore.md)
  - [Exercise 6: Assign a License](docs/exercise-06-assign-license.md)

<h2>📁 Repo Structure</h2>

```
.
├── README.md
├── docs/
│   ├── exercise-01-create-user.md
│   ├── exercise-02-assign-role.md
│   ├── exercise-03-remove-role.md
│   ├── exercise-04-bulk-users.md
│   ├── exercise-05-delete-restore.md
│   ├── exercise-06-assign-license.md
│   └── glossary.md
├── scripts/
│   └── bulk-create-users.ps1
└── data/
    └── sample-users.csv
```

<h2>💡 Key Takeaways</h2>

- A brand-new user has no admin power, and I confirmed this by testing it.
- Roles give limited, specific permissions, so you don't need to hand out Global Administrator.
- Scripts make repetitive work faster and more consistent than clicking through the portal.
- Deleting a user isn't instant and permanent. There's a recovery window.
- A license can't be assigned until the user has a usage location.

<h2>🔒 What I'd Do Differently in Production</h2>

- <b>Use least privilege:</b> assign the narrowest role needed, and only to people who need it.
- <b>Use PIM for admin roles:</b> make roles eligible and time-limited instead of permanently active.
- <b>Require MFA</b> for every account, especially admins.
- <b>Force a password change at first sign-in</b> and never reuse one shared temporary password.
- <b>Never hard-code or share passwords.</b> Use a secure prompt or a secrets vault.
- <b>Add approvals and logging:</b> use a ticket for role requests and review audit logs regularly.
- <b>Run access reviews</b> to catch stale roles and accounts.
- <b>Test scripts on a small batch</b> before running them on a whole department.

<h2>📖 Glossary</h2>

See [docs/glossary.md](docs/glossary.md).

<h2> 🤳 Connect with me:</h2>

[<img align="left" alt="GitHub" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/github.svg" />][github]
[<img align="left" alt="LinkedIn" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/linkedin.svg" />][linkedin]

[github]: https://github.com/YOUR-USERNAME
[linkedin]: https://www.linkedin.com/in/YOUR-PROFILE/
