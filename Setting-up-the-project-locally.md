NOTE: The following section assumes that you already have Apache, MySQL, and PHP installed on your system. If you don't, go to the [Environment Setup](#environment-setup) and [Database Setup](#database-setup) sections first, then come back here.

First get the code on your local machine either by cloning the repository with a git client (if you intend to submit any changes you make), or by downloading a zip archive.

After getting the code, inside the `application/config/` folder, there are two files that you would need to configure.
- Make copies of `config.php.default` and `database.php.default`. Make sure to leave these files unchanged.
- Rename the copies to `config.php` and `database.php`

### Config.php
In the `config.php` file, which holds configuration data for Code Igniter, you will need to set severak values: `$config["base_url"]`, `$config["base_uri"]`, `$config['clinic_name_abbr']`, `$config['clinic_name']`, and `$config["cookie_secure"]`. To properly configure the base_url and base_uri, you'll need the port number over which Apache serves HTTP. The default on is `80` on Windows and `8888` on Mac. But make sure to check your Apache configuration.

Assuming that your Apache port number is `8888`, set:

    $config["base_url"] = 'http://localhost:8888/vcp/index.php/';
    $config["base_uri"] = 'http://localhost:8888/vcp/';

    $config['clinic_name_abbr'] = 'VCP';
    $config['clinic_name'] = 'Volunteer Clinic Platform';

Now, set `$config["cookie_secure"] = FALSE`. We want this to be `FALSE` because when running locally, we only have insecure **http**. If set to TRUE, we would not be able to set cookies (and logins would consequently not work).

### database.php
In the `database.php` file, which holds configuration data for connecting to a MySQL database instance, you'll need to edit the `$db["default"]` associative array. To effectively do this, you'll need to know the port number your MySQL instance is running on (default on Windows: `3306`, and Mac: `8889`), its username, and password.

Assuming that your MySQL port number is `8889`, user is `root`, and password is `root`, and the database name is `vcp_db` set:

    "hostname" => "localhost:8889",
    "user" => "root",
    "password" => "root",
    "database" => "vcp_db",

## Environment Setup

There are many ways to set up a LAMP/MAMP/WAMP stack. You could individually install Apache, MySQL, and PHP, or you could use a bundled installer like [MAMP](https://www.mamp.info/en/), WAMP, XAMPP, etc. We suggest using [MAMP](https://www.mamp.info/en/) which seamlessly works on both Windows and Mac. If you're running a Linux distro, we assume you really know what you're doing and are accustomed to figuring out hairy issues.

#### Step 1

Download and install MAMP. It may download MAMP Pro as well, but the Pro part is superfluous for our needs

#### Step 2

Open MAMP

![MAMP Start Page](https://github.com/PhilipAdeoye/volunteer_clinic_platform/blob/master/www/img/mamp_start.PNG)

#### Step 3

Select Preferences and set the Apache and MySQL port numbers, or leave the defaults. As shown on Windows:

![MAMP Ports Preferences](https://github.com/PhilipAdeoye/volunteer_clinic_platform/blob/master/www/img/mamp_ports.PNG)

Set the PHP Version to at most version **7.0.x** The rationale for using PHP 7.0 is that we don't have control over what PHP version the public server we eventually deploy to is running, and using PHP 7.0 locally is a generally safe bet that any code we write will run out there. Eventually, the code will need to be upgraded as PHP versions and installations get older.

![MAMP PHP Version](https://github.com/PhilipAdeoye/volunteer_clinic_platform/blob/iusoc-kellie/images/mamp_php.PNG)

Set the Apache Document Root preferences, or leave the defaults. As shown on Windows:

![MAMP Document Root Preferences](https://github.com/PhilipAdeoye/volunteer_clinic_platform/blob/master/www/img/mamp_server.PNG)

Into this folder is where you will put the code you pull from this Github repository. Basically, this folder equates to localhost.

## Database Setup

You are welcome to use any MySQL client to manage your database. MySQL Workbench and myPhpAdmin (which is provided by MAMP) are good choices.

#### Step 1
Connect to your MySQL instance via your client

#### Step 2
Create a new database named `vcp_db`

#### Step 3
Run the query in the `vcp_db.sql` file. You can do this as an import.

#### Step 4
Check to see that the tables were created and that the table names are the correct case (lowercase, uppercase, mixed case, etc). The database created from `vcp_db.sql` will contain no data, only its structure. To get a populated database, export **`vcp_db`** from the COMET server

If the table names are all lower case when they shouldn't be (which tends to happen on Windows), locate your MySQL configuration file: `my.ini`. 
Depending on how you installed MySQL, it may be in a multitude of folders. You can just search your local file system for it. On MAMP installations, it's usually located in `C:\MAMP\conf\mysql`.

In `my.ini` under the `[mysqld]` header, add (or edit) the following entry:

    lower_case_table_names = 0
    
On XAMPP installations, you might need to set the value = `2`.

Save the `my.ini` file.
If you needed to make this change, delete the `vcp_db` database and repeat steps 2 to 4.