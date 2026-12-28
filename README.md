<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket on a Windows 10 virtual machine in Microsoft Azure.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)


<h2>Operating Systems Used </h2>

- Windows 10 (21H2)

<h2>List of Prerequisites</h2>

**Setup**
- Azure subscription
- Azure Virtual Machine: Windows 10, 4 vCPUs, named `osticket-vm`
- Remote Desktop client 
- Installation files: [osTicket-Installation-Files.zip](https://drive.google.com/uc?export=download&id=1b3RBkXTLNGXbibeMuAynkfzdBC1NnqaD)

**Software, and what each one does**
- **osTicket v1.15.8:** the help desk system, where users log problems and IT staff track and fix them.
- **MySQL 5.5.62:** osTicket needs somewhere to save tickets, users and settings, so this database stores them.
- **HeidiSQL:** MySQL has no screen of its own, so we use HeidiSQL to create the `osTicket` database.
- **IIS (with CGI):** osTicket is a website, so Windows needs a web server to run it. CGI lets IIS run PHP.
- **URL Rewrite Module:** forwards web addresses to the right file. Without it, those links show "page not found".
- **PHP 7.3.8:** osTicket is written in PHP, and IIS can't read PHP on its own, so PHP turns the code into web pages.
- **PHP Manager for IIS:** tells IIS where PHP is, and lets you turn PHP extensions on with a click.
- **VC Redist (x86):** PHP won't start without these Microsoft files.

<h2>Lab Architecture</h2>

<p align="center">
<img src="https://github.com/user-attachments/assets/19fd31de-cd1e-47a6-8806-e1ed8ef9824f" width="400" alt="osTicket installation overview"/>
</p>
<p align="center"><i>My computer connects by Remote Desktop to the osTicket VM, which sits inside a subnet, virtual network and resource group in my Azure subscription.</i></p>

<h2>Installation Steps</h2>

### Step 1: Create the Azure Virtual Machine




### Step 2: Download the Installation Files





### Step 3: Enable IIS with CGI





### Step 4: Install PHP Manager and the Rewrite Module




### Step 5: Set Up PHP




### Step 6: Install MySQL





### Step 7: Register PHP in IIS




### Step 8: Install osTicket




### Step 9: Enable the Missing PHP Extensions




### Step 10: Prepare the Config File




### Step 11: Create the Database




### Step 12: Finish the Installation




### Step 13: Clean Up for Security

1. Delete the folder `C:\inetpub\wwwroot\osTicket\setup`, 
2. Set Permissions to “Read” only: C:\inetpub\wwwroot\osTicket\include\ost-config.php.

<h2>Access osTicket</h2>

- **Staff/Admin login:** `http://localhost/osTicket/scp/login.php`
- **End-user portal:** `http://localhost/osTicket/` 




