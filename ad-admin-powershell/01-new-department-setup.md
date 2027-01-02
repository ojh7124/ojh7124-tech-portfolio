# 01 - New Department Setup

## Request

Set up a new Sales department in Active Directory with its own OU, security group and three user accounts.

**Environment:** DC-01 (Windows Server domain controller), Client-01 (Windows client), domain `corp.local`

## Steps

### 1. Create the OU

```powershell
New-ADOrganizationalUnit -Name "Sales" -Path "DC=corp,DC=local"
```

The OU keeps all the Sales accounts in one place, so they can be managed together and have Group Policy applied to them as a department.

<img width="1662" height="948" alt="Creating-OU" src="https://github.com/user-attachments/assets/2bd27dbd-5d94-45f4-a589-e5d3245b3258" />


### 2. Create the security group

```powershell
New-ADGroup -Name "SG-Sales" -GroupScope Global -GroupCategory Security -Path "OU=Sales,DC=corp,DC=local"
```

The group controls what Sales staff can access. Permissions are given to the group once, rather than to each user separately.

![SG-Sales group created](images/01-sg-sales.png)

### 3. Create the users

```powershell
$password = Read-Host "Starting password" -AsSecureString

New-ADUser -Name "Tom Reed" -GivenName "Tom" -Surname "Reed" -SamAccountName "treed" -UserPrincipalName "treed@corp.local" -Department "Sales" -Path "OU=Sales,DC=corp,DC=local" -AccountPassword $password -ChangePasswordAtLogon $true -Enabled $true
```

Repeated for `nshah` and `jcole`.

`Read-Host -AsSecureString` keeps the password out of the command and the screenshots. Each user has to change it when they first sign in, so nobody else knows their final password. New accounts are disabled by default, so `-Enabled $true` turns them on.

![Sales users created](images/01-sales-users.png)

### 4. Add the users to the group

```powershell
Add-ADGroupMember -Identity "SG-Sales" -Members "treed","nshah","jcole"
```

Being in the Sales OU doesn't make a user a member of SG-Sales, so they have to be added separately. The OU is where the account is stored, and the group decides what it can access.

![SG-Sales members](images/01-group-members.png)

## Check

Signed in to Client-01 as `corp\treed` and was asked to change the password.

![Client-01 sign-in](images/01-client-sign-in.png)

## Problem and Fix

- **Problem:** `Get-ADOrganizationalUnit -Name "Sales"` failed with "A parameter cannot be found".
- **Cause:** `-Name` is used to name a new OU with `New-ADOrganizationalUnit`. The `Get-` version doesn't have that parameter, so it needs a filter to search by name.
- **Fix:** `Get-ADOrganizationalUnit -Filter 'Name -eq "Sales"'`

![Parameter error](images/01-parameter-error.png)
