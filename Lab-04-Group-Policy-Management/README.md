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

<img width="1366" height="721" alt="16th (3)" src="https://github.com/user-attachments/assets/f7263939-8b2d-4eb6-83ea-d3e368e1ad72" />
<img width="1182" height="739" alt="16th (2)" src="https://github.com/user-attachments/assets/87c9a589-8c6e-4a44-a98f-3a132c369de5" />
<img width="1366" height="759" alt="16th (1)" src="https://github.com/user-attachments/assets/5da62471-9f62-4509-8e9b-6f244ff54a60" />
<img width="1363" height="636" alt="15th" src="https://github.com/user-attachments/assets/1b05c7c2-0d35-410b-9aba-d5647b7d6319" />
<img width="1357" height="637" alt="14th" src="https://github.com/user-attachments/assets/8651610c-4b21-41ac-9c4c-e76c39c1d4ab" />
<img width="1364" height="660" alt="13th" src="https://github.com/user-attachments/assets/23f25874-0a62-4885-ab00-5c1d9e5bf6c5" />
