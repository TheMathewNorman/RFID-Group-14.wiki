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
3. Create a file php/sqlcreds.php and copy the following into the file changing the fields appropriately for your database.
`
<?php
    $GLOBALS['server'] = "localhost";
    $GLOBALS['user'] = "[Database user]";
    $GLOBALS['pass'] = "[Database password]";
    $GLOBALS['dbname'] = "[Database name]";
?>
`
4. Connect to the server.

## Current functionality




