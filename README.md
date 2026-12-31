# The-Hunt
" There is an over-provisioned account that is assigned Owner of a hidden resource group. You'll have to activate an eligible Azure role on your operative account in order to begin the hunt and find the flag buried under the list of permissions on the resource group."

Step 1: Activate Azure Operative account 

<img width="1903" height="510" alt="image" src="https://github.com/user-attachments/assets/69681206-184d-4c48-8581-4bb897a0670c" />

Step 2: Check for Hidden permissions via the resource group that wasn't visible before now that the operative account has been activated 

<img width="1920" height="919" alt="image" src="https://github.com/user-attachments/assets/93ae068a-8f63-4917-97fb-ef39eb0431b9" />



Step 3: Using Azure CLI because I was not able to find the owner name through the filter in Role Assignments


<img width="1920" height="919" alt="image" src="https://github.com/user-attachments/assets/8e6a3693-da86-4c33-9f58-b31951b78651" />


## Finding 5: Over-Provisioned Owner on a Hidden Resource Group

**Goal:** Find an account with Owner access on a resource group my audit
account couldn't see by default.

### What I did

**1. Activated an eligible role through PIM**
My audit account had an eligible (not active) role on a resource group I
couldn't see yet. I activated only that one role through Privileged Identity
Management, with a short duration and a justification, instead of
activating everything I was eligible for.

Once the role was active, the resource group showed up in the portal.
Before activation, it didn't appear anywhere.

**2. Checked the resource group's access in the IAM blade**
I opened Access control (IAM) on the resource group and went to Role
assignments. Even after activation, filtering for privileged roles returned
no results, so the portal wasn't giving me the full picture.

**3. Switched to Azure CLI**
I opened a new Cloud Shell session so it picked up my newly activated
permissions, and filtered for Owner assignments on that resource group:

    az role assignment list --resource-group <hidden-rg> --query "[?roleDefinitionName=='Owner']"

This returned the assignment the portal didn't show:
- Principal type: User (assigned directly, not through a group)
- Role: Owner
- Scope: the hidden resource group
- Standing assignment, not managed through PIM
- A condition attached that blocks the account from assigning or removing
  Owner, User Access Administrator, and RBAC Administrator roles

### Why it matters

- **Owner is the highest-risk role in Azure RBAC.** It gives full control over
  every resource in scope. This one was assigned directly to a single user
  and was always on.
- **The condition helps, but only partly.** It stops this account from handing
  out privileged roles to others, which limits privilege escalation. It does
  not limit what the account itself can do to the resources: delete them,
  change them, or read their data.
- **Hidden scope means a missed audit.** If I had only audited what my account
  could see by default, this resource group would never have shown up.
  Auditors need enough access to see the whole environment, or they
  report a clean result that isn't real.
- **One tool isn't enough.** The portal filter showed nothing. The CLI showed
  the assignment right away. Checking with more than one method is what
  caught it.

### Recommendation

1. Confirm whether this user actually needs Owner on this resource group.
2. If they do, convert it to a PIM eligible assignment with approval and
   a time limit, so the access isn't always on.
3. If they don't, replace it with a narrower role like Contributor, or a
   custom role with only what they need.
4. Assign access through a group instead of directly to the user, so it
   gets cleaned up automatically during offboarding.
5. Keep the condition limiting privileged role assignment. It's a good
   control and should be the default on any Owner assignment that remains.
