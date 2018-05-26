# Deployment Guidelines

## First Time Deployment

When deploying the application to a public server for the very first time, the following guidelines should be followed.

1. In the `.htaccess` file at the root of the project (at the same level as the `index.php` file), after copying the file to the server, edit the line that reads `SetEnv CI_ENV development` to `SetEnv CI_ENV production`. This sets the `$_SERVER["CI_ENV"]` environment variable to production settings and disables error reporting to the client (or web browser) and reduces security vulnerabilities. See `index.php` for more details.

1. [Configure `config.php` and `database.php`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Deploying-to-a-public-server#configuring-configphp-and-databasephp)

## Subsequent Deployments

1. Ensure that the `CI_ENV` environment variable is set to `production` in the `.htaccess` file in the project's root folder on the server.

1. Ensure that the `config.php` and `database.php` files are properly configured.

## Configuring config.php and database.php

In the `application/config/` folder are `config.php.default` and `database.php.default`. These files contain the default CodeIgniter framework configurations. Copy both of them and rename their copies to config.php and database.php, then follow the following guidelines.

### config.php
The variables `$config['base_url']`, `$config['base_uri']`, `$config['clinic_name_abbr']`, `$config['clinic_name']`, `$config['email_sent_from_address']`, `$config['email_sent_from_name']`, and `$config['log_threshold']` should be set.
For example, if the site is https://vcp.org, and this is just an example, then

    $config['base_url'] = 'https://vcp.org/index.php/';
    $config['base_uri'] = 'https://vcp.org/';

    $config['clinic_name_abbr'] = 'VCP';
    $config['clinic_name'] = 'Volunteer Clinic Platform';

    $config['email_sent_from_address'] = 'no-reply@vcp.org'
    $config['email_sent_from_name'] = 'Volunteer Clinic Platform';

    $config['log_threshold'] = 1;

Setting the `$config['log_threshold'] = 1` is not absolutely necessary, but it will help whomever ends up maintaining the server discover the causes of errors - which inevitably happen.

### database.php
The following assumes that a database already exists on the server you will be deploying to.

Four properties of the `$db['default']` associative array should be set based on the MySQL database server configuration on that server. For example, if the MySQL instance is running on the default port (3306), the username is `vcp`, the password is `lorem ipsum edit fixie hipster`, and the database name is `vcp_db`, then

    'hostname' => 'localhost',
    'username' => 'vcp',
    'password' => 'lorem ipsum edit fixie hipster',
    'database' => 'vcp_db',


## VERY IMPORTANT NOTE

If deploying to some environments e.g. AMI Linux on Amazon AWS, the `.htaccess` file is ignored by default. In such cases, delete the file and in `index.php`, replace 

`define('ENVIRONMENT', isset($_SERVER['CI_ENV']) ? $_SERVER['CI_ENV'] : 'development');` 

with 

`define('ENVIRONMENT', 'production');` 