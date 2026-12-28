<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket on a Windows 10 virtual machine in Microsoft Azure.<br />

> **Portfolio Note**
> I'm working towards my first IT Support role, and these projects are how I'm getting hands-on experience before I get there. They aren't expert-level builds. They're practice labs that show what I can do, and how I document my work so someone else could easily follow it.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)
- PHP and PHP Manager for IIS
- MySQL and HeidiSQL

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)

<h2>List of Prerequisites</h2>

**Setup**
- Azure subscription
- Azure Virtual Machine: Windows 10, 4 vCPUs, named `osticket-vm`
- Remote Desktop client (built into Windows; on Mac, use Microsoft Remote Desktop / Windows App)
- Installation files: [osTicket-Installation-Files.zip](https://drive.google.com/uc?export=download&id=1b3RBkXTLNGXbibeMuAynkfzdBC1NnqaD)

**Software, and what each one does**
- **IIS (with CGI):** turns Windows into a web server that can host osTicket.
- **PHP 7.3.8:** the language osTicket is written in. It builds the web pages.
- **PHP Manager for IIS:** lets you register PHP and turn its extensions on and off from inside IIS.
- **VC Redist (x86):** runtime files that PHP needs in order to start.
- **URL Rewrite Module:** handles osTicket's web addresses inside IIS.
- **MySQL 5.5.62:** the database that stores tickets, users and settings.
- **HeidiSQL:** a simple program for looking inside MySQL and creating the database.
- **osTicket v1.15.8:** the help desk ticketing system itself.

<h2>Overview</h2>

1. Build the VM and connect to it (Steps 1–2)
2. Turn Windows into a web server (Step 3)
3. Install PHP, its helpers and MySQL (Steps 4–7)
4. Install osTicket and fix missing extensions (Steps 8–9)
5. Prepare the config file and database, then finish the install (Steps 10–12)
6. Lock down files that are a security risk (Step 13)

<h2>Installation Steps</h2>

### Step 1: Create the Azure Virtual Machine
1. Sign in to the [Azure portal](https://portal.azure.com) and search for **Virtual machines** → **Create** → **Azure virtual machine**.
2. **Basics** tab:
   - **Resource group:** click **Create new** and name it, for example `osticket-rg`. A resource group is a folder that holds everything for this lab, so it's easy to delete later.
   - **Virtual machine name:** `osticket-vm`
   - **Region:** pick the one closest to you.
   - **Image:** Windows 10 Pro (latest version).
   - **Size:** choose a size with **4 vCPUs** (for example, Standard_D4s).
   - **Username and password:** create your own, and store them in a password manager.
   - **Inbound port rules:** allow **RDP (3389)**, so you can connect with Remote Desktop.
   - **Licensing:** tick the box confirming you have an eligible Windows 10 licence.
3. Click **Review + create**, then **Create**. Deployment takes a few minutes.
4. Open the VM's page and copy its **Public IP address**.
5. Open **Remote Desktop Connection** on your computer, paste the IP address, click **Connect**, and sign in with the username and password you created.

<!-- Add screenshots: Basics tab, inbound port rules, VM overview with public IP, RDP login -->

### Step 2: Download the Installation Files
1. Inside the VM, open the browser and download `osTicket-Installation-Files.zip` (link in Prerequisites).
2. Right-click the zip → **Extract All** → extract it to the desktop. The folder should be called `osTicket-Installation-Files`.

All the software used in the next steps comes from this folder.

<!-- Add screenshots: downloaded zip, extracted folder -->

### Step 3: Enable IIS with CGI
1. Click **Start**, type **Control Panel** and open it.
2. Go to **Programs** → **Turn Windows features on or off**.
3. Tick **Internet Information Services**, then expand it:
   - **Web Management Tools** → tick **IIS Management Console**
   - **World Wide Web Services** → **Application Development Features** → tick **CGI**
4. Click **OK** and wait for Windows to finish.
5. To check it worked, open the browser in the VM and go to `http://localhost`. You should see the blue IIS welcome page.

**Why:** IIS is the web server that hosts osTicket, CGI lets it run PHP, and the Management Console is the program you use to control IIS.

<!-- Add screenshots: Windows Features window with CGI ticked, IIS welcome page -->

### Step 4: Install PHP Manager and the Rewrite Module
From the `osTicket-Installation-Files` folder, double-click each installer and accept the defaults:
1. **PHP Manager for IIS** (`PHPManagerForIIS_V1.5.0.msi`)
2. **Rewrite Module** (`rewrite_amd64_en-US.msi`)

**Why:** PHP Manager lets you control PHP from inside IIS, and the Rewrite Module handles osTicket's web addresses.

<!-- Add screenshots: both installers completing -->

### Step 5: Set Up PHP
1. Open **File Explorer** → **This PC** → **Local Disk (C:)**, right-click → **New** → **Folder**, and name it `PHP`.
2. Right-click `php-7.3.8-nts-Win32-VC15-x86.zip` → **Extract All** → set the destination to `C:\PHP`.
3. Open `C:\PHP` and check it contains files such as `php-cgi.exe`, not another folder inside it.
4. Install **VC_redist.x86.exe** from the installation folder.

**Why:** PHP won't start without the VC Redist runtime files.

<!-- Add screenshots: C:\PHP contents, VC_redist install -->

### Step 6: Install MySQL
1. Run `mysql-5.5.62-win32.msi` and choose **Typical Setup**.
2. At the end, leave **Launch the MySQL Instance Configuration Wizard** ticked and click **Finish**.
3. In the wizard, choose **Standard Configuration** and keep the defaults until the security page.
4. Set a **root password** and write it in your password manager. You'll need it in Steps 11 and 12.
5. Click **Execute**. All items should show a green tick.

**Why:** MySQL is the database that stores all of osTicket's tickets, users and settings.

<!-- Add screenshots: setup type, configuration wizard, root password screen, green ticks -->

### Step 7: Register PHP in IIS
1. Click **Start**, type **IIS**, right-click **Internet Information Services (IIS) Manager** and choose **Run as administrator**.
2. Click the server name on the left, then double-click **PHP Manager** in the middle.
3. Click **Register new PHP version** and browse to `C:\PHP\php-cgi.exe`.
4. Restart the server: with the server name selected, click **Stop**, then **Start** on the right.

<!-- Add screenshots: PHP Manager register screen, IIS restart -->

### Step 8: Install osTicket
1. Extract `osTicket-v1.15.8.zip`.
2. Copy the `upload` folder into `C:\inetpub\wwwroot` and rename it to `osTicket`.
3. Restart IIS (Stop, then Start).
4. In IIS, expand **Sites** → **Default Web Site** → click **osTicket**, then click **Browse \*:80** on the right.
5. The osTicket installer opens in the browser.

<!-- Add screenshots: wwwroot folder, osTicket installer page in browser -->

### Step 9: Enable the Missing PHP Extensions
The installer page shows some extensions aren't enabled.
1. In IIS, go to **Sites** → **Default Web Site** → **osTicket** → double-click **PHP Manager**.
2. Click **Enable or disable an extension** and enable:
   - `php_imap.dll` (lets osTicket read support emails)
   - `php_intl.dll` (language and date formatting)
   - `php_opcache.dll` (makes pages load faster)
3. Refresh the osTicket page and check the extensions now show as enabled.

<!-- Add screenshots: before and after the extensions are enabled -->

### Step 10: Prepare the Config File
1. Go to `C:\inetpub\wwwroot\osTicket\include` and rename `ost-sampleconfig.php` to `ost-config.php`.
2. Right-click `ost-config.php` → **Properties** → **Security** → **Advanced**.
3. Click **Disable inheritance** → **Remove all inherited permissions from this object**.
4. Click **Add** → **Select a principal** → type `Everyone` → **Check Names** → **OK**.
5. Tick **Full control** → **OK** → **Apply**.

**Why:** The installer needs to write its settings into this file. This open permission is temporary and gets locked down in Step 13.

<!-- Add screenshots: renamed file, advanced security window, Everyone with full control -->

### Step 11: Create the Database
1. Back in the browser, click **Continue**.
2. Enter the **Helpdesk Name**, the **Default Email** (the address that receives customer emails), and create the admin account you'll use to log in.
3. Install **HeidiSQL** from the installation folder and open it.
4. Click **New**, enter the MySQL username `root` and the root password from Step 6, then click **Open**.
5. Right-click the connection on the left → **Create new** → **Database**, name it `osTicket`, and click **OK**.

<!-- Add screenshots: helpdesk settings, HeidiSQL session, new database -->

### Step 12: Finish the Installation
1. Back in the browser, enter the database details:
   - **MySQL Database:** `osTicket`
   - **MySQL Username:** `root`
   - **MySQL Password:** the root password from Step 6
2. Click **Install Now!** You should see the "Congratulations" page.

<!-- Add screenshot: "Congratulations" success page -->

### Step 13: Clean Up for Security
1. Delete the folder `C:\inetpub\wwwroot\osTicket\setup`, so nobody can rerun the installer and overwrite the help desk.
2. Right-click `ost-config.php` → **Properties** → **Security** → **Advanced**. Select **Everyone** → **Edit**, untick everything except **Read**, then **OK** → **Apply**. This stops the configuration being changed.

<!-- Add screenshots: setup folder deleted, read-only permissions -->

<h2>Access osTicket</h2>

- **Staff/Admin login:** `http://localhost/osTicket/scp/login.php` (sign in with the admin account from Step 11)
- **End-user portal:** `http://localhost/osTicket/` (where users submit tickets)

<h2>Troubleshooting</h2>

| Problem | Cause | Fix |
|---|---|---|
| Can't connect with Remote Desktop | RDP port not open, or the VM is stopped | Check the VM is **Running**, and that the inbound rule allows port 3389 |
| `http://localhost` shows nothing | IIS isn't installed or running | Repeat Step 3, then Start the server in IIS |
| "PHP Manager" isn't in IIS | IIS was open while PHP Manager installed | Close and reopen IIS as administrator |
| Can't register `php-cgi.exe` | VC Redist missing, or PHP extracted into a subfolder | Install VC_redist.x86.exe, and check `php-cgi.exe` is directly inside `C:\PHP` |
| Installer says extensions are missing | They're off by default | Enable them in PHP Manager (Step 9), then refresh |
| "Configuration file is not writable" | Permissions on `ost-config.php` not set | Redo Step 10 |
| "Unable to connect to database" | Wrong password, or the `osTicket` database wasn't created | Check the root password, and that the database exists in HeidiSQL |

<h2>What I Learned</h2>

- **A web app is built in layers.** osTicket needs a web server (IIS), a language (PHP) and a database (MySQL), and if one layer is missing, the whole site fails.
- **Error messages are clues.** The installer told me exactly which PHP extensions were missing, and fixing them was a matter of reading the message and enabling them.
- **Permissions protect systems.** The config file needed open access during setup, but leaving it like that would let anyone change the help desk, so it had to be locked to read-only.
- **Clean-up is part of the job.** Deleting the setup folder removes a way for someone to reinstall over a working system.

<h2>Security Note</h2>

This is a practice lab. In a real environment, use strong unique passwords stored in a password manager such as KeePass, LastPass or NordPass, never write them in documentation, and avoid using the database `root` account for applications. Instead, create a separate database user with only the permissions osTicket needs.
