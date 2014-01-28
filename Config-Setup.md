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

**host** 
* location for the database, generally on the same server as the site
port

**port**
* which port accesses the database if hosted externally

**user**
* database user name

**pass**
* database user password

**name**
* name of the database used for the project, needs to match the name of the database created


## Security Configuration Options

#### Strict Mode

Extra security options that can help protect against a few different types of attacks.

Default Values:

```
strict                           =  true
strict__https_only               =  false
strict__mysql_filter             =  true
strict__verify_client            =  true
strict__verify_client_ip         =  true
strict__verify_client_useragent  =  true
strict__verify_client_sessionid  =  true
strict__verify_client_fails      =  0
strict__verify_server            =  false
strict__bind_protocol            =  'https'
strict__bind_host                =  ''
strict__bind_port                =  443
```

#### Explanations

**strict**
* Whether or not to use strict mode

**__https_only**
* Requires/pushes to https

**__mysql_filter**
* Uses a mysqli shim to use php filters on all incoming data

**__verify_client**
* Verifies the client using specified settings

**__verify_client_ip**
* If the client request suddenly switches IP, trigger a failure**

**__verify_client_useragent**
* If the client request suddenly switches Useragent, trigger a failure

**__verify_client_sessionid**
* If the client request suddenly switches SessionID, trigger a failure

**__verify_client_fails**
* Maximum number of client-side inconsistencies to accept before revoking sessions

**__verify_server**
* Verifies the server is valid for this request

**__bind_protocol**
* Server validate protocol; http or https

**__bind_host**
* Server validate host; ie. your domain or subdomain

**__bind_port**
* Server validate port; 80 / 443 / something else

#### Memcache Rate Limiting

Because bots/angry users can just fire away at pages or f5 us to death, we can attempt to rate limit requests using Nemcache.
