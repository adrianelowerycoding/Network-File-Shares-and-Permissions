<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>Network File Share Implementation in On-Premise Active Directory via Azure VMs</h1>
This lab outlines how to implement a network share in an on-premise active directory via Azure VMs. <br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services

<h2>Operating Systems Used </h2>

- Windows Server 2025
- Windows 11 Pro (24H2)

<h2>High-Level Steps</h2>

1. Create File Shares on Domain Controller 
2. Assign Permissions to Files 
3. Verify Permissions via Domain User

<h2>Managing Account Lockout with Group Policy:</h2>

<h4>Creating File Shares:</h4>

<p>
Log into DC-1 as jane_admin -> On C:\ drive create 4 folders: "read-access", "write-access", and "no-access" -> Place a text file in each folder called "test" -> Type the same simple sentence for each text file 
<p>
<p>
<img width="354" height="551" alt="Step 1" src="https://github.com/user-attachments/assets/ab34736b-611d-4341-a0f6-42990d91ae37" />
</p>

<h4>Assigning Permissions:</h4>

<p>
Right click folder -> Properties -> Sharing -> Share -> Search for and add group -> Select permission from dropdown menu -> Share

read-access: Group: "Domain Users", Permission: "Read" 
write-access: Group: "Domain Users", Permission: "Read/Write"
no-access: Group: "Domain Admin", Permission: "Read/Write"
<p>
<p>
<img width="1125" height="563" alt="Step 2" src="https://github.com/user-attachments/assets/ef3e7302-7cc1-4542-b773-736e7b993f6e" />
</p>

<h4>Verify Permissions via Client-1:</h4>

<p>
Log into Client-1 as johndoe -> Win + R -> \\DC-1 -> Try opening each folder to verify the permissions 

Ex. Domain user John Doe shouldn't be able to access the "no-access" folder because they're not a domain admin
<p>
<img width="845" height="622" alt="Step 3" src="https://github.com/user-attachments/assets/7c94b39e-35ff-430f-ba77-4e758d1d13c1" />
</p>


