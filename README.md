# Entra-ID-Ticketing_Lab

# Microsoft Entra ID Ticketing Lab (Tickets 1–10)

## Project Overview

This project demonstrates hands-on administration and troubleshooting tasks performed within Microsoft Entra ID. The objective of this lab was to simulate real-world identity and access management scenarios commonly handled by Help Desk Technicians, System Administrators, Identity Administrators, and Microsoft 365 Administrators.

The lab focuses on user lifecycle management, group administration, password management, role-based access control (RBAC), auditing, guest access management, and identity governance.

---

# Technologies Used

* Microsoft Entra ID
* Microsoft 365 Admin Center
* Identity and Access Management (IAM)
* Security Groups
* Role-Based Access Control (RBAC)
* Audit Logs
* Sign-In Logs
* External Identities
* User Lifecycle Management
* Microsoft Cloud Administration

---

# Ticket 1 – Password Reset Request

## Incident Number

INC0001

### Description

User Sophie Smith reported being unable to access her Microsoft 365 account due to a forgotten password.

### Resolution

The user account was located in Microsoft Entra ID and a password reset was performed. A temporary password was generated and the user was required to change their password during the next sign-in.

### Skills Demonstrated

* Password Administration
* User Support
* Identity Management

<img width="960" height="540" alt="reset ssmith password and temporary pass was created" src="https://github.com/user-attachments/assets/e3198ae1-80a6-4566-8273-584e63b75f5a" />

[Sophie Smith Password Reset Confirmation]

---

# Ticket 2 – Add User to Security Group

## Incident Number

INC0002

### Description

John Doe required access to resources assigned to the Sales Team department.

### Resolution

The user account was opened and added to the Sales Team Security Group through group membership management.

### Skills Demonstrated

* Security Group Administration
* Access Management
* Identity Governance

<img width="960" height="540" alt="jdoe needed access to sales" src="https://github.com/user-attachments/assets/e1320a55-d8f2-4627-8036-46d3b23930d7" />

[John Doe Added To Sales Team]

---

# Ticket 3 – Remove User from Security Group

## Incident Number

INC0003

### Description

John Doe transferred departments and no longer required Sales Team access.

### Resolution

The Sales Team Security Group membership was removed from the user's account.

### Skills Demonstrated

* Group Membership Management
* Access Control
* Identity Administration
* 
<img width="960" height="540" alt="jdoe transfered and no more access to sales" src="https://github.com/user-attachments/assets/692f82a5-cdff-4d84-af65-cb87286c60a9" />

[John Doe Removed From Sales Team]

---

# Ticket 4 – Assign Administrative Role

## Incident Number

INC0004

### Description

Mike Brown was promoted to a Help Desk role and required elevated permissions.

### Resolution

The Helpdesk Administrator role was assigned through Microsoft Entra ID Role-Based Access Control (RBAC).

### Skills Demonstrated

* Role-Based Access Control (RBAC)
* Privileged Access Management
* Administrative Role Assignment


<img width="960" height="540" alt="mike assigned helpdesk administrato" src="https://github.com/user-attachments/assets/3d5263b7-fad0-4925-a61e-c82bf19c9529" />

[Helpdesk Administrator Assigned To Mike Brown]

---

# Ticket 5 – Remove Administrative Role

## Incident Number

INC0005

### Description

Temporary administrative access was no longer required for Mike Brown.

### Resolution

The Helpdesk Administrator role assignment was removed from the user account.

### Skills Demonstrated

* RBAC Management
* Privileged Access Removal
* Principle of Least Privilege

<img width="960" height="540" alt="revocked mike as the admin for help help desk" src="https://github.com/user-attachments/assets/82497ae5-3abf-4e09-917f-535481d58fa5" />

[Helpdesk Administrator Removed From Mike Brown]

---

# Ticket 6 – Employee Onboarding

## Incident Number

INC0006

### Description

A new employee, Emily Carter, joined the Human Resources department and required a Microsoft 365 account.

### Resolution

A new user account was created and assigned to the HR Team Security Group.

### Skills Demonstrated

* User Provisioning
* Group Assignment
* Identity Lifecycle Management

<img width="960" height="540" alt="T6 new employee ecarter" src="https://github.com/user-attachments/assets/f9225bd6-dd59-49e0-b843-f8c60f070f50" />

[Emily Carter User Creation]

<img width="960" height="540" alt="added ecarter to hr" src="https://github.com/user-attachments/assets/97e21a06-2dad-4518-bd9f-eaf8bba6bbad" />

[Emily Carter Added To HR Team]

---

# Ticket 7 – Employee Offboarding

## Incident Number

INC0007

### Description

Sarah Adams left the organization and access needed to be revoked.

### Resolution

The user account was disabled, sign-in access was blocked, and administrative access was reviewed.

### Skills Demonstrated

* User Deprovisioning
* Access Revocation
* Identity Governance

### Insert Screenshots
<img width="960" height="540" alt="Smith left the ogarnizations" src="https://github.com/user-attachments/assets/43beb4c3-d1a8-41f5-86d7-d9105f27ea1e" />

<img width="960" height="540" alt="disable the smith acc" src="https://github.com/user-attachments/assets/ec157ea5-f330-45e6-b093-88d98098df79" />

[Sarah Adams Account Disabled]

<img width="960" height="540" alt="T9 reviewed sdams audits" src="https://github.com/user-attachments/assets/9aaab790-dcc9-4ab0-a921-cf786be70cf7" />

[Sarah Adams Access Review]

---

# Ticket 8 – IT Employee Onboarding With Administrative Access

## Incident Number

INC0008

### Description

Kevin Walker joined the IT department and required administrative access.

### Resolution

A new user account was created, added to the IT Administrators Security Group, and assigned the User Administrator role.

### Skills Demonstrated

* User Provisioning
* RBAC
* Administrative Access Assignment
* Identity Lifecycle Management

<img width="960" height="540" alt="T8 new user Kwalker" src="https://github.com/user-attachments/assets/e18aff56-3a9d-4396-bd7b-8978ff9bbdff" />

[Kevin Walker User Creation]

<img width="960" height="540" alt="T8 added kwalker to IT admin group" src="https://github.com/user-attachments/assets/b3c4be88-6b77-4565-85ba-253bcb5ec066" />

[Kevin Walker Added To IT Administrators]

<img width="960" height="540" alt="T8 assigned Kwalker as the user admin" src="https://github.com/user-attachments/assets/1d238973-0e77-4a13-a96c-e2ebe7499286" />

[Kevin Walker Assigned User Administrator Role]

---

# Ticket 9 – Complete Employee Offboarding

## Incident Number

INC0009

### Description

Sarah Adams was terminated and all access needed to be removed immediately.

### Resolution

The account was disabled, group memberships were reviewed and removed where necessary, administrative permissions were reviewed, and audit logs were inspected.

### Skills Demonstrated

* Identity Governance
* Access Revocation
* Audit Investigation
* User Lifecycle Management


<img width="960" height="540" alt="T9 reviewed sdams audits" src="https://github.com/user-attachments/assets/6995d283-c502-4964-8656-ebe9c7798cc0" />

[Audit Log Review]

---

# Ticket 10 – Guest User Access

## Incident Number

INC0010

### Description

An external vendor required temporary access to organizational resources.

### Resolution

A guest account was created using Microsoft Entra External Identities. The account was verified as a Guest User and external identity settings were reviewed.

### Skills Demonstrated

* B2B Collaboration
* External Identities
* Guest User Management
* Identity Administration


[Guest User Invitation]

<img width="960" height="540" alt="T10 1 created an external user" src="https://github.com/user-attachments/assets/d4d9a5f7-8596-44d1-8d30-241838683684" />

[Guest User Created]

---

# Key Skills Demonstrated

* Microsoft Entra ID Administration
* Identity and Access Management (IAM)
* User Provisioning
* User Deprovisioning
* Security Group Administration
* Role-Based Access Control (RBAC)
* Privileged Access Management
* Password Management
* Identity Governance
* Audit Investigation
* Sign-In Monitoring
* Guest User Administration
* External Identity Management
* Microsoft 365 Administration

---

# Lab Outcome

Successfully completed ten hands-on Microsoft Entra ID administrative scenarios involving user onboarding, offboarding, password management, security group administration, role assignment, guest access management, and identity governance. These exercises demonstrate practical experience with cloud identity management and administrative operations commonly performed by Help Desk Technicians, System Administrators, Identity Administrators, and Microsoft 365 Administrators.
