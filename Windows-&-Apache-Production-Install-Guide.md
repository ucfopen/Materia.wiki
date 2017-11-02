# Installing Materia on Windows

This install guide runs you through installing Materia and all the required software on a brand new Windows Server 2012 machine.  You may have some pieces of this already installed if you're already running a web server.


* Created **November 2017**
* Materia version: **v3.5.2**
* Windows version: **Windows Server 2012**
* Apache version: **2.4.28**
* MySQL version: **5.7.20**
* PHP version: **7.0.25**
* Node version: **8.9.0**
* Yarn version: **1.2.1**


## Relax Windows Security (optional?)

Some of the default security settings on a new 2012 server make getting the software and setting up the server a chore.  Here's our temporary suggestions to make the install easier.

In the **Server Manager**, go to the **Dashboard tab**. It should be the default tab.

Click **Configure this local server**

Click 'On' next to 'IE Enhanced Security Configuration' and turn it **off** - at least for administrators.

Click 'Private: On' next to 'Windows Firewall'. Click 'Turn Windows Firewall on or off'. **Disable the private firewall**.

Open Internet Explorer. **Don't** use recommended security settings.


## A Unix Compatable Text Editor

Materia files will appear to be a single line on Windows (it's written with unix line endings), so you'll want a text editor that can display them properly.

Download [Notepad++](https://notepad-plus-plus.org/), [SublimeText](https://www.sublimetext.com/), [Atom](https://atom.io/) or other text editor you prefer to make editing the config files easier.


## Visual Studio Dependancies

You'll need following Visual Studio packages to build and run the server software.

1. vcredist_x64.exe (2013 x64)
2. vcredist_x86.exe (2013 x86)
3. vc_redist.x64.exe (2015 x64)

Visit [Visual C++ Redistributable Packages for Visual Studio 2013](https://microsoft.com/en-gb/download/details.aspx?id=40784).

Click 'Download'.

Select `vcredist_x64.exe` (that's **x64**) from the list. Click 'Next'.

Proceed through the installation process for Microsoft Visual C++ 2013 (x64).


Visit [Visual C++ Redistributable Packages for Visual Studio 2013](https://microsoft.com/en-gb/download/details.aspx?id=40784).

Click 'Download'.

Select `vcredist_x86.exe` (that's **x86** this time) from the list. Click 'Next'.

Proceed through the installation process for Microsoft Visual C++ 2013 (x86).


Visit [Visual C++ Redistributable for Visual Studio 2015](https://microsoft.com/en-gb/download/details.aspx?id=48145).

Click 'Download'.

Select `vc_redist.x64.exe` from the list. Click 'Next'.

Proceed through the installation process for Microsoft Visual C++ 2015 (x64).


## Install MySQL Server

Download the [MySQL Installer](http://dev.mysql.com/downloads/windows/installer).

Choose the **larger** of the two (currently `mysql-installer-community-5.7.20.0.msi`).

> Select the **No thanks** option to download without signing up.

Run the installer.

Choose **Custom** as setup type.

In the list, choose the following items from the list on the left to install by clicking the green arrow pointing right:

**MySQL Servers** -> **MySQL Server** -> **MySQL Server** (currently 5.7) -> **MySQL Server** (currently 5.7.20) - X64

**Applications** -> **MySQL Workbench** -> **MySQL Workbench** (currently 6.3) -> **MySQL Workbench** (currently 6.3.9) - X64

**Applications** -> **MySQL Utilities** -> **MySQL Utilities** (currently 1.6) -> **MySQL Utilities** (currently 1.6.5) - X64

Click 'Next'

Click 'Execute'.

Once the components are installed, clicking 'Next' should begin configuration of the MySQL server.

Select **Standalone MySQL Server / Classic MySQL Replication** and click 'Next'

Leave everything alone on the first page, and click 'Next'.

In the Accounts and Roles page, set the root user password as desired. **Remember this password.**

Click **Add User** and create a `materia` user with the desired password. The role choices aren't perfect here, for now, choose **DB Admin**.

> **Remember the materia user password too, you'll need to supply it to the Materia installation script later.**

After creating the user, click 'Next'.

Click 'Next' again.

Click 'Next' again.

Click 'Execute'.

Once everything is done running, click 'Finish'.

Click 'Next'.

Click 'Finish'.

## Create materia Database

Start the MySQL Workbench application.

Ignore the warning from MySQL Workbench that we're playing with forces beyond our control.

Click the only MySQL instance available and use the **root** user password set earlier.

Click the **Create a new schema in the connected server** button - looks like a **stack of pancakes with a plus sign**, fourth from the left.

In the Name box, enter `materia` and click 'Apply'.

Click 'Apply' in the new window that comes up.

Click 'Finish.'

Close the workbench.


## Install Apache Web Server

Go to [ApacheHaus](http://www.apachehaus.com/cgi-bin/download.plx) and download the latest package including OpenSSL

Extract the 'Apache24' folder to the root of the C:/ drive (Result: **C:/Apache24**).

In the command prompt (not PowerShell):

```
> cd C:/Apache24/bin
> httpd -k install
> httpd -k start
```

Verify that Apache is working by visiting [localhost](http://localhost) in your browser.

## Add XSendFile to Apache

Download [mod_xsendfile](https://github.com/nmaier/mod_xsendfile), click 'Clone or Download' then 'Download ZIP'.

Extract the contents of the file.

Copy **mod_xsendfile-master/bin/Apache24/Win64/mod_xsendfile.so** to **C:/Apache24/modules/mod_xsendfile.so**.

Edit **C:/Apache24/conf/httpd.conf** and add the following line under the last instance of **LoadModule**:

```
LoadModule xsendfile_module modules/mod_xsendfile.so
Define APACHE_LOG_DIR "/Apache24/logs"
```

Locate the line reading `#LoadModule rewrite_module modules/mod_rewrite.so` and remove the '#' at the beginning of the line.

Save those changes.

In Command Prompt:

```
> cd C:/Apache24/bin
> httpd -k restart
```

## Add Apache to Path


Go to Windows **Control Panel** -> **System and Security** -> **System**

Click **Advanced System Settings**

Click **Environment Variables**

Under 'System variables' find **Path**, then click 'Edit...'

Append `;C:\Apache24\bin` to the end of the 'Variable value' field and click 'OK'.


## Install PHP and Extensions

Download the appropriate [Thread Safe PHP 7.0 zip file](http://windows.php.net/download/)

Extract the .zip file's contents to `C:/php`.

Rename to `C:/php/php.ini-production` to `C:/php/php.ini`, then open it in your editor.

Change the line containing **extension_dir** and to `extension_dir = "C:\php\ext"`, note the lack of a semicolon at the front.

Change the value of **session.save_path** to `C:\Temp`

Locate and **remove** the semicolon at the beginning of each of the following lines:

1. `;extension=php_fileinfo.dll`
2. `;extension=php_gd2.dll`
3. `;extension=php_mbstring.dll`
4. `;extension=php_openssl.dll`
5. `;extension=php_pdo_mysql.dll`


## Add php to Path

Return to Windows **Control Panel** -> **System and Security** -> **System**

Click **Advanced System Settings**

Click **Environment Variables**

Under 'System variables' find **Path**, then click 'Edit...'

Append `;C:\php` to the end of the 'Variable value' field and click 'OK'.

## Add PHP module to Apache

Edit **C:/Apache24/conf/httpd.conf** again.

Find the last `LoadModule` and add the following directly under it:

```
LoadModule php7_module "c:/php/php7apache2_4.dll"
AddType application/x-httpd-php .php
PHPIniDir "C:/php"
```

Find the area containing `<IfModule dir_module>`.

Change `DirectoryIndex index.html` to `DirectoryIndex index.html index.php`

Save the file.


In Command Prompt:

```
> cd C:/Apache24/bin
> httpd -k restart
```

## Test PHP

Create the following `index.php` file in `C:/Apache24/htdocs`.

```
<?php phpinfo(); ?>

```

Now visit [http://localhost/index.php](http://localhost/index.php) to verify the php info page is functioning.


## Install Git

Download and run the [Git Installer](https://git-for-windows.github.io/)

Use all the default options, just keep clicking 'Next' until it installs.

Click 'Finish' once it's done.


## Install Node and Yarn

Download and run [64 bit Windows Node Installer](https://nodejs.org/en/download/) using all the default settings.


Download and run the [Yarn Installer](https://yarnpkg.com/lang/en/docs/install/#windows-tab).


## Create SSL Certs for HTTPS

In Command Prompt:

```
> mkdir C:\ssl\private
> mkdir C:\ssl\certs
> C:\Apache24\bin\openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout C:\ssl\private\materia-selfsigned.key -out C:\ssl\certs\materia-selfsigned.crt
```

Provided the requested information at each prompt.


## Add Materia Virtual Host to Apache

Edit **C:/Apache24/conf/httpd.conf** again.

Find a line reading '# Virtual Hosts'. Under this line, add

```
Include conf/extra/materia-vhosts.conf
```

Create and edit the file 'C:/Apache24/conf/extra/materia-vhosts.conf'.

Follow [Materia Apache Virtual Host Configuration](https://github.com/ucfcdl/Materia/wiki/Apache-Virtual-Host-Configuration)

Substitue the following values:

* replace all `materia.YOUR_DOMAIN.edu` with your domain (`localhost` for now)
* replace all `/var/www/materia` with `C:/Materia`
* replace all `/etc/ssl/` with `C:/ssl`

Restart Apache:

```
> cd C:/Apache24/bin
> httpd -k restart
```

## Install Materia

Now, in **Git Bash**:

```
$ cd C:/
$ git clone https://github.com/ucfcdl/Materia.git
```
You''ll be prompted for your Github username and password.


Now we'll install all the JavaScript dependencies

```
$ cd C:/Materia
$ yarn install
```

Download [Composer](https://getcomposer.org/download/) and follow the **command-line** installation instructions.


Install all the PHP libraries for Materia:

```
$ php composer.phar install --no-dev
```

## Configure Materia

Run the Materia Installer

```
$ php oil r install
```

When prompted to choose an environment, type `production`.

When prompted to run the configuration wizard, type `y`.

We're using xsendfile, so type `true` at the next prompt.

If you'd like to be able to install widgets through the web administration panel, type `true` at the next prompt.

Type `file` at the next prompt to choose a cache driver, then press Enter to accept the default file location (or specify one if you want).

Type `file` at the next prompt to choose a session driver, then press Enter to accept the default file location (or specify one if you want).

Press Enter to accept the default PDO connection setting.

For the next two options, make sure your Database user name and password match what you defined earlier in the MySQL step. If you'd like to use the generated password, make sure to make the appropriate changes through the MySQL Workbench.

Choose an LTI identifier in the next option. This should probably match the basic URL for your instance of Materia.

Unless you know better, use the default values for the LTI username variable.

If you want Materia to appear as a navigation option in the Canvas side bar, type 'true' at the next prompt. If not, 'false'.

Set shared secret and consumer keys in the next two steps - make sure your LTI installations match these later.

If you'd like to restrict logins for your instance of Materia to the LTI only (no users can log in through SAML or the normal Materia login interface), type 'true' at the next prompt. If you'd like to allow normal logins, type 'false'.

The next five options offer default values for various salts and encryption keys - you can use specific values if you desire, otherwise press 'Enter' to accept the defaults.

When prompted to make paths writable, type `y`.

When prompted to clear server cache, type `y`.

When prompted to run migrations, type `y`.

When prompted to populate user roles, type `y`.

When prompted to populate default semesters, type `y`.

> NOTE: the semester generator is written for UCF, in which case you'll have to handle generating those yourself in the [Semester script](https://github.com/ucfcdl/Materia/blob/master/fuel/packages/materia/tasks/semester.php).

When prompted to create default users, type `y`. This will print out a set of default users and the generated passwords for those users - keep track of these.
