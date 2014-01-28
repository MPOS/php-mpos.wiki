## The Config File

The config file is one of the most important files for users in the PHP-MPOS project. It can be found in the /public/include/config directory under the name `global.inc.dist.php`. In this form the file is inactive and will not affect the site. Until the config file has been activated by changing the name to `global.inc.php` the PHP-MPOS project will not load. By activating this file a user can gain access to many powerful tools for changing the settings on all pages of the site.


## Configuration Options

#### Database Configuration

A MySQL database backend is required for MPOS. Creating a database is covered in the [Quick Start Guide] (https://github.com/MPOS/php-mpos/wiki/Quick-Start-Guide#wiki-database-setup). Additionally a base database structure is available for importation in the /sql folder by the name of `000_base_structures`. Future updates to the database are provided in individual table files. nsure the database structure is imported!

Default Values:

```
host = 'localhost'
port = 3306
user = 'someuser'
pass = 'somepass'
name = 'mpos'
```

#### Explanations

```
host = location for the database, generally on the same server as the site
port = which port accesses the database if hosted externally
user = database user name
pass = database user password
name = name of the database used for the project, needs to match the name of the database created
```