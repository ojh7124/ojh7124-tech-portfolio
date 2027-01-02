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

<img width="1664" height="946" alt="Screenshot (99)" src="https://github.com/user-attachments/assets/d87e1c28-fc91-4215-84b9-ebac9491cbcf" />

**Check:** signed in to Client-01 as `corp\treed` with the new password and was asked to change it.

<img width="1664" height="996" alt="Screenshot (101)" src="https://github.com/user-attachments/assets/4870231f-8952-43de-8954-cb56617ec782" />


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

<img width="1664" height="946" alt="Screenshot (102)" src="https://github.com/user-attachments/assets/dcce3ed4-150d-4c11-9a35-cf37a3f096de" />

Found where the lockout came from:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 1 | Format-List TimeCreated, Message
```

Event 4740 is logged when an account is locked. The "Caller Computer Name" field shows which computer the failed attempts came from. This is worth checking before unlocking, because the cause could be an old saved password or someone trying to guess it.

<img width="1664" height="946" alt="Screenshot (103)" src="https://github.com/user-attachments/assets/5e4fbef7-ab24-4ec7-943b-1333721be406" />

Unlocked the account and checked it again:

```powershell
Unlock-ADAccount -Identity "nshah"
Get-ADUser -Identity "nshah" -Properties LockedOut | Select-Object Name, LockedOut
```

<img width="1664" height="946" alt="Screenshot (104)" src="https://github.com/user-attachments/assets/862736b9-2e2a-41bc-b026-95837e0dcc2c" />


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

<img width="1662" height="946" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/d0932a38-1dd9-4c50-9545-502ac9bb15bb" />

**Check:** tried to sign in to Client-01 as `corp\jcole` and was refused because the account is disabled.

![Disabled account refused](images/02-jcole-refused.png)


PS C:\WINDOWS\system32> New-ADOrganizationalUnit -Name "Leavers" -Path "DC=corp,DC=local"
>> Disable-ADAccount -Identity "jcole"
>> Remove-ADGroupMember -Identity "SG-Sales" -Members "jcole" -Confirm:$false
>> Get-ADUser -Identity "jcole" | Move-ADObject -TargetPath "OU=Leavers,DC=corp,DC=local"
PS C:\WINDOWS\system32> Get-ADUser -Identity "jcole" -Properties MemberOf | Select-Object Name, Enabled, DistinguishedName, MemberOf
