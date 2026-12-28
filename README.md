# Active-Directory-User-Management-Lab
<h1>Marc's Active Directory User Lab</h1>
<p>Hi I'm Marc and welcome to my Active Directory project. Also, I've added a link below to my demonstration on youtube of how to reset a password in an IT support role. Enjoy! </p>
 - [YouTube Demonstration] https://youtu.be/lDFLfExa95E

<h2>
Project Summary
</h2>

<p>This Active Directory User Management Lab demonstrates practical experience with Windows Server 2022, Active Directory Domain Services, and common Tier 1 IT support procedures</p>
<p>The project focuses on developing foundational skills in user account administration, organizational unit management, security group configuration, password management, and technical documentation.</p>
<p>Through this simulated business environment, I am building hands-on experience with the tools and responsibilities commonly associated with entry-level IT Support Technician and Help Desk positions.</p>

<br />


<h2>Lab Enviroment</h2>

-<b>Windows Server 2022 Evaluation</br>
-<b>VirtualBox or VMware Workstation</br>
-<b>Active Directory Domain Services (AD DS)</b>

<h2>Environments Used </h2>

- <b>Windows 11</b>

<h2>Program walk-through:</h2>

<p align="center">
(1)	Domain Overview	Windows Server Administration: <br/>
 <br>
<img width="514" height="424" alt="Open Server Manager" src="https://github.com/user-attachments/assets/326eaef0-ac67-4b49-83ac-9a5d70418686" height="80%" width="80%" alt="Server Manager"/>
<br />
<br />
 <br>Expand corp.local</br>
<img width="514" height="424" alt="Screenshot 2026-12-19 213429" src="https://github.com/user-attachments/assets/313a352c-800e-48da-94f7-3f715c953b49" height="80%" width="80%" alt="Domain Configuration
"/>
<br />
<br />
(2)	Organizational Units	Active Directory Management: <br/>
 <br>
<img width="514" height="424" alt="Screenshot 2026-12-20 011712" src="https://github.com/user-attachments/assets/52f14666-a2df-42eb-aa65-7270d10f675f" />
<br />
<br />
<br>Show the domain and its organizational structure.</br>
<br>
<br>Display your OUs:(Example:IT)</br>
<br>
<img width="514" height="424" alt="Server Manager OU" src="https://github.com/user-attachments/assets/2b58da3b-823c-435e-821c-0025167ebddb" />

<br />
<br />
<br>Open your IT organizational unit.</br>
</br>
<img width="514" height="424" alt="ITnew-user" src="https://github.com/user-attachments/assets/3e197471-96b9-4c2f-9877-421791879ad7" />

<br />
<br />
<img width="514" height="424" alt="ADITUserJohnSmith" src="https://github.com/user-attachments/assets/f47dc792-f6c6-45cd-b774-2d167b32641b" />

<br />
<br />
<br>Create Usernames (First initial, Last name).</br>
<img width="514" height="424" alt="Screenshot 2026-12-20 222915" src="https://github.com/user-attachments/assets/cb7d3a6c-acbb-4e46-b96c-2451d59b94f5" />
<br>
<br>Create password, Confirm password.</br>
</br>
<img width="514" height="424" alt="Screenshot 2026-12-20 223234" src="https://github.com/user-attachments/assets/6770be94-282c-4f1d-a07b-89551ea90b40" />
<br>
<br> Click finish to create username.</br>
<img width="514" height="424" alt="Screenshot 2026-12-20 223437" src="https://github.com/user-attachments/assets/8ea8328d-5b0c-4b3a-b3a9-7679e6359301" />
<br>
<br>(3)	Employee Accounts	User Provisioning:</br>
<br>
<br>Displaying three fictional IT employees.</br>
<img width="514" height="424" alt="6  Dwilson prperties" src="https://github.com/user-attachments/assets/d585f11b-83f9-4830-b03c-4e9aa18d6e98" />
<br>(4)	Security Groups	Access Management:</br>
<br>
<br>Create Security Group account names.</br>
<img width="514" height="424" alt="7  dwilson properties2" src="https://github.com/user-attachments/assets/aefd2498-df49-4567-94b3-ca475d369299" />
<img width="514" height="424" alt="8  add dwilson" src="https://github.com/user-attachments/assets/0ba6688b-4398-4b68-a5ab-18b213c2fa65" />
<br>Security groups were created successfully!</br>
<img width="514" height="424" alt="10  Financeuser properaties4" src="https://github.com/user-attachments/assets/86884d94-b119-4ce2-ab18-f3b971165f7a" />
<br>
<br>(5)	Group Membership	User Permissions:</br>
<br>
<img width="514" height="424" alt="11  Sales_UserPrompt" src="https://github.com/user-attachments/assets/47077c02-8dbf-4e1d-aff4-69bba89e0754" />
<img width="514" height="424" alt="12  Screenshot 2026-12-22 163823" src="https://github.com/user-attachments/assets/5ad850ca-4d0c-4c97-a9d3-d2b850b93400" />
<br>
<br>(6) Resetting User Password:</br>
<br>
<br>Open Active Directory Users and Computers from Server Manager.</br>
<br>
<img width="514" height="424" alt="PR1" src="https://github.com/user-attachments/assets/db3893cf-80d1-4207-9ec5-55d293aa0acb" />
<img width="514" height="424" alt="PR2" src="https://github.com/user-attachments/assets/748f88c3-a361-4dde-9737-5bbf9bbc69e1" />
<br>
<br>Find the employee account in the appropriate Organizational Unit (OU).</br>
<br>
<img width="514" height="424" alt="PR3" src="https://github.com/user-attachments/assets/7933143b-c97a-48ee-8fce-c31381fcfaf7" />
<br>
<br>Right-click the account and select Reset Password.</br>
<br>
<img width="514" height="424" alt="PR4" src="https://github.com/user-attachments/assets/586bc459-b2d1-440c-88d2-b77cf8cba41b" />
<br>
<br>Enter a temporary password and select "User must change password at next logon.</br>
<br>
<img width="514" height="424" alt="PR5" src="https://github.com/user-attachments/assets/a899a6f0-a68e-478f-8ffc-0aac89d4048e" />
<br>
<br>Confirm the password reset by clicking OK.</br>
<br>
<img width="514" height="424" alt="PR6" src="https://github.com/user-attachments/assets/65acb325-40d7-48e0-8315-705cd3395d04" />
<br>
<br>Verify the settings and notify the user through an approved secure method.</br>
<br>
<img width="514" height="424" alt="PR7" src="https://github.com/user-attachments/assets/37fdb47a-ad03-42b5-9ae0-2833947cc0eb" />
<img width="514" height="424" alt="PR8" src="https://github.com/user-attachments/assets/a1ac0dbf-3363-4bf7-8f8b-7f3d4ab4bba4" />





<br>(7)	Account Disabling	Account Security: </br>
<br>
<br>Selecting a fictional employee account.</br>
<img width="514" height="424" alt="13  disable dwilson" src="https://github.com/user-attachments/assets/42592c52-e622-48a8-a36a-4a8442873f61" />
<br>
<br>Demonstrate disabling the account.</br>
<img width="514" height="424" alt="14  dwilson disabled" src="https://github.com/user-attachments/assets/5ffc4bd6-d05d-4766-8637-f5cb8044868e" />
<br>
<br>Capturing the account's disabled status</br>
<br>
<img width="514" height="424" alt="15  dwildon disable finished" src="https://github.com/user-attachments/assets/68907477-83ee-4b41-aed1-5f774dc5bae9" />


</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
