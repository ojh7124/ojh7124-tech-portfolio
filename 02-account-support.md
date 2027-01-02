# 02 - Account Support

## Request

Handle three common helpdesk requests for Sales users in Active Directory: a forgotten password, a locked account and a leaver.

**Environment:** DC-01 (Windows Server domain controller), Client-01 (Windows client), domain `corp.local`

## Ticket 1: Forgotten password

**Request:** Tom Reed has forgotten his password and can't sign in.

```powershell
$password = Read-Host "New password" -AsSecureString
Set-ADAccountPassword -Identity "treed" -NewPassword $password -Reset
Set-ADUser -Identity "treed" -ChangePasswordAtLogon $true
```

`-Reset` sets a new password without needing the old one. Tom has to change it when he signs in, so only he knows his final password.

![Password reset on DC-01](images/02-password-reset.png)

**Check:** signed in to Client-01 as `corp\treed` with the new password and was asked to change it.

![Password change prompt](images/02-treed-sign-in.png)

## Ticket 2: Locked account

**Request:** Nina Shah is locked out after entering the wrong password too many times.

To recreate this in the lab, I set the domain to lock accounts for 30 minutes after 3 failed attempts, then entered the wrong password for `nshah` on Client-01.

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity "corp.local" -LockoutThreshold 3 -LockoutObservationWindow 00:30:00 -LockoutDuration 00:30:00
```

Confirmed the account was locked:

```powershell
Get-ADUser -Identity "nshah" -Properties LockedOut | Select-Object Name, LockedOut
```

![Account locked](images/02-locked.png)

Found where the lockout came from:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 1 | Format-List TimeCreated, Message
```

Event 4740 is logged when an account is locked. The "Caller Computer Name" field shows which computer the failed attempts came from. This is worth checking before unlocking, because the cause could be an old saved password or someone trying to guess it.

![Event 4740](images/02-lockout-event.png)

Unlocked the account and checked it again:

```powershell
Unlock-ADAccount -Identity "nshah"
Get-ADUser -Identity "nshah" -Properties LockedOut | Select-Object Name, LockedOut
```

![Account unlocked](images/02-unlocked.png)

## Ticket 3: Leaver

**Request:** Jack Cole is leaving the company today and his access needs to be removed.

```powershell
New-ADOrganizationalUnit -Name "Leavers" -Path "DC=corp,DC=local"
Disable-ADAccount -Identity "jcole"
Remove-ADGroupMember -Identity "SG-Sales" -Members "jcole" -Confirm:$false
Get-ADUser -Identity "jcole" | Move-ADObject -TargetPath "OU=Leavers,DC=corp,DC=local"
```

The account is disabled rather than deleted, so it can be restored if needed and its history is kept. Removing him from SG-Sales takes away the access that group gives, and the Leavers OU keeps old accounts separate from current staff.

```powershell
Get-ADUser -Identity "jcole" -Properties MemberOf | Select-Object Name, Enabled, DistinguishedName, MemberOf
```

![Leaver account disabled and moved](images/02-leaver.png)

**Check:** tried to sign in to Client-01 as `corp\jcole` and was refused because the account is disabled.

![Disabled account refused](images/02-jcole-refused.png)
