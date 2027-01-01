# Active Directory User and Group Management

## 1. Project Overview

This practical exercise involved managing users, 
Organizational Units (OUs) and security groups 
within a Windows Server 2022 Active Directory domain.

Domain: corp.example.com
Domain Controller: SERVER01
Operating System: Windows Server 2022

## 2. Objectives

- Create Organizational Units.
- Create domain user accounts.
- Create security groups.
- Add users to security groups.
- Verify Active Directory objects using PowerShell.

## 3. Organizational Unit Configuration

Created a main Organizational Unit named Company.

Created the following departmental OUs:

- IT
- HR
- Finance

These OUs organise users according to their departments.

## 4. User Account Management

Created the following fictional domain accounts:

| Full Name | Username | Department |
|-----------|----------|------------|
| John Smith | jsmith | IT |
| Khanyisile Yobo| kyobo | HR |
| David Mountain|dmountain | Finance |

## 5. Security Group Management

Created the following security groups:

- IT-Support
- HR-Staff
- Finance-Staff

Configured the groups using Global scope
and Security group type.

## 6. Group Membership

Assigned users to their respective departmental groups.

| Security Group | Member |
|----------------|--------|
| IT-Support | jsmith |
| HR-Staff | kyobo |
| Finance-Staff | dmountain |

## 7. PowerShell Verification

Used PowerShell to verify Active Directory
users, groups and Organizational Units.

Commands used:

Get-ADDomain

Get-ADUser -Filter *

Get-ADOrganizationalUnit -Filter *

Get-ADGroup -Filter *

Get-ADGroupMember IT-Support

## 8. Skills Practised

- Active Directory administration
- User account management
- Organizational Unit management
- Security group management
- Group membership administration
- PowerShell administration
- Windows Server 2022

## 9. Learning Outcome

Developed practical experience managing
Active Directory objects in a Windows Server
2022 domain environment.
