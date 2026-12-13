# Lab 4 – Group Policy Management (GPO)
## Overview
In this lab, I created and configured a Group Policy Object (GPO) in Windows Server 2025 to restrict access to Control Panel and Windows Settings for Sales department users. The main purpose of this lab was to understand how Group Policy works in Active Directory and how administrators can apply specific restrictions to users based on their department. I linked the GPO to the Sales OU and tested it on my domain-joined Windows 10 computer.

## Lab Objectives

Create and link a new GPO.

Configure user restrictions.

Apply Group Policy to domain users.

Test the policy on a Windows 10 client.

## GPO Configuration

GPO Name: Sales_Control_Panel_Restriction

Target OU: Sales

Policy: Prohibit access to Control Panel and PC settings

Status: Enabled

## Steps Performed

Verified the Active Directory environment.

Opened Group Policy Management Console (GPMC).

Created and linked a new GPO to the Sales OU.

Enabled the Control Panel restriction.

Updated Group Policy using gpupdate /force.

Tested the restriction on the Windows 10 client.

Verified the applied policy using gpresult /r.

<img width="1364" height="660" alt="13th" src="https://github.com/user-attachments/assets/03ddbb75-061b-438e-a84e-7473146c7322" />
<img width="1357" height="637" alt="14th" src="https://github.com/user-attachments/assets/66c4d8dc-4ab5-4063-86fe-2060915b0815" />
<img width="1363" height="636" alt="15th" src="https://github.com/user-attachments/assets/1a9c64a1-2131-4c11-aff2-7f2f5e76b319" />
<img width="1366" height="759" alt="16th (1)" src="https://github.com/user-attachments/assets/6a4fb3a5-08eb-495a-930f-5b0b4bd5bc10" />
<img width="1182" height="739" alt="16th (2)" src="https://github.com/user-attachments/assets/db7964ea-b7c3-4be6-8e1e-6a3eb1fce0de" />
<img width="1366" height="721" alt="16th (3)" src="https://github.com/user-attachments/assets/6eaa5232-112d-411e-ae61-0a3bbb3ba065" />

