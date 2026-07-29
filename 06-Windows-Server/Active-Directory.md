# 🏢 Active Directory Setup

Guide to promoting Windows Server 2025 to a Domain Controller and configuring the `cyberlab.local` domain.

---

## Overview

```mermaid
graph TD
    Domain["🏢 cyberlab.local"]
    Domain --> DC["🪟 WIN-DC01<br/>Domain Controller"]
    DC --> DNS["DNS Server"]
    DC --> Users["Users & Computers"]
    DC --> Groups["Security Groups"]
    DC --> Policies["Group Policies"]
```

---

## Step 1 — Install AD DS Role

### Using Server Manager

1. Open **Server Manager**
2. Click **Manage → Add Roles and Features**
3. Select **Role-based or feature-based installation**
4. Select the local server
5. Check **Active Directory Domain Services**
6. Click **Add Features** when prompted
7. Click **Next** through remaining screens
8. Click **Install**
9. Wait for installation to complete

### Using PowerShell

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

---

## Step 2 — Promote to Domain Controller

### Using Server Manager

1. After AD DS role installation, click the **notification flag** (⚠️)
2. Click **Promote this server to a domain controller**
3. Select **Add a new forest**
4. Enter Root domain name: `cyberlab.local`
5. Configure:

| Setting | Value |
|---|---|
| Forest functional level | Windows Server 2025 |
| Domain functional level | Windows Server 2025 |
| DNS Server | ✅ Checked |
| Global Catalog | ✅ Checked |
| DSRM Password | Set a recovery password |

6. Click **Next** through remaining screens
7. Click **Install**
8. The server will **restart automatically**

### Using PowerShell

```powershell
Install-ADDSForest `
  -DomainName "cyberlab.local" `
  -DomainNetBIOSName "CYBERLAB" `
  -ForestMode "WinThreshold" `
  -DomainMode "WinThreshold" `
  -InstallDns:$true `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "YourDSRMPassword!" -AsPlainText -Force) `
  -Force:$true
```

---

## Step 3 — Verify Domain Controller

After reboot, verify the domain controller is operational:

```powershell
# Check AD DS service
Get-Service NTDS

# Verify domain
Get-ADDomain

# Verify forest
Get-ADForest

# Check DNS
Resolve-DnsName cyberlab.local
```

---

## Step 4 — Create Organizational Units (OUs)

```powershell
# Create OUs
New-ADOrganizationalUnit -Name "CyberLab Users" -Path "DC=cyberlab,DC=local"
New-ADOrganizationalUnit -Name "CyberLab Computers" -Path "DC=cyberlab,DC=local"
New-ADOrganizationalUnit -Name "CyberLab Groups" -Path "DC=cyberlab,DC=local"
New-ADOrganizationalUnit -Name "CyberLab Servers" -Path "DC=cyberlab,DC=local"
```

---

## Step 5 — Create Users

### Create Individual Users

```powershell
# Create a test user
New-ADUser `
  -Name "John Smith" `
  -GivenName "John" `
  -Surname "Smith" `
  -SamAccountName "jsmith" `
  -UserPrincipalName "jsmith@cyberlab.local" `
  -Path "OU=CyberLab Users,DC=cyberlab,DC=local" `
  -AccountPassword (ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force) `
  -Enabled $true

# Create an admin user
New-ADUser `
  -Name "Lab Admin" `
  -SamAccountName "labadmin" `
  -UserPrincipalName "labadmin@cyberlab.local" `
  -Path "OU=CyberLab Users,DC=cyberlab,DC=local" `
  -AccountPassword (ConvertTo-SecureString "Adm1n!Pass" -AsPlainText -Force) `
  -Enabled $true

# Add to Domain Admins
Add-ADGroupMember -Identity "Domain Admins" -Members "labadmin"
```

### Create Bulk Users (for lab exercises)

```powershell
$users = @(
    @{First="Alice"; Last="Johnson"; SAM="ajohnson"},
    @{First="Bob"; Last="Williams"; SAM="bwilliams"},
    @{First="Carol"; Last="Davis"; SAM="cdavis"},
    @{First="Dave"; Last="Brown"; SAM="dbrown"},
    @{First="Eve"; Last="Wilson"; SAM="ewilson"}
)

foreach ($user in $users) {
    New-ADUser `
      -Name "$($user.First) $($user.Last)" `
      -GivenName $user.First `
      -Surname $user.Last `
      -SamAccountName $user.SAM `
      -UserPrincipalName "$($user.SAM)@cyberlab.local" `
      -Path "OU=CyberLab Users,DC=cyberlab,DC=local" `
      -AccountPassword (ConvertTo-SecureString "Welcome1!" -AsPlainText -Force) `
      -Enabled $true
}
```

---

## Step 6 — Create Security Groups

```powershell
New-ADGroup -Name "IT Department" `
  -GroupScope Global `
  -Path "OU=CyberLab Groups,DC=cyberlab,DC=local"

New-ADGroup -Name "HR Department" `
  -GroupScope Global `
  -Path "OU=CyberLab Groups,DC=cyberlab,DC=local"

# Add users to groups
Add-ADGroupMember -Identity "IT Department" -Members "jsmith", "labadmin"
Add-ADGroupMember -Identity "HR Department" -Members "ajohnson", "bwilliams"
```

---

## Useful AD Commands

| Command | Purpose |
|---|---|
| `Get-ADUser -Filter *` | List all users |
| `Get-ADComputer -Filter *` | List all computers |
| `Get-ADGroup -Filter *` | List all groups |
| `Get-ADGroupMember -Identity "Group"` | List group members |
| `Get-ADDomainController` | Domain controller info |
| `dcdiag /v` | Domain controller diagnostics |

---

[← Windows Server Installation](Installation.md) · [Next: DNS →](DNS.md)
