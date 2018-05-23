# User Manual
23rd of May, 2018

## Introduction
The following document will detail the setup and use for the project as it exists on the date stamped at the top of this page.
_The portal (server) is currently the aspect of the project that contains any functional mechanics._

## Installing the server

### Requirements
* A WAMP/LAMP Server. †
* The RFID-Group-14 Project.

† WAMP: Windows + Apache + MySQL + PHP & LAMP: Linux + Apache + MySQL + PHP

### Installation
1. Move the contents of Portal into your HTTP server's directory root.
2. Create a database for the project.
3. Create a file php/sqlcreds.php and copy the following into the file between PHP tags, changing the fields appropriately for your database.
`
    $GLOBALS['server'] = "localhost";
    $GLOBALS['user'] = "[Database user]";
    $GLOBALS['pass'] = "[Database password]";
    $GLOBALS['dbname'] = "[Database name]";
`

4. Load the site in your browser. (The login screen is currently not functional, to view the project in its current state please browse to localhost/page/index.php)


## Current functionality
The site as it exists as of the data stamped at the top of this page has the following functionality:
* Members -> Add
* Members -> List
* Members -> List -> Delete
* Admins -> Add
* Admins -> List
* Admins -> List -> Delete

_Login functionality is ready to be added, but we are currently waiting for the client to view the work before it is implemented._



