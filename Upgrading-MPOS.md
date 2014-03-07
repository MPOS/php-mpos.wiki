## Preparation

This guide will help you to upgrade your existing PHP-MPOS instance to the latest version. Keep in mind that PHP-MPOS is heavily relying on git so make sure you cloned properly.


#### Checking for Changes

Check the local version to see if it needs upgrading. This is done from the folder which contains CHANGELOG.md:

```
git log -1
```

The output will look like this:

```
commit 971006b7a2ddf8315ed69c5a4a530da3d77d9b23
Author: *commit author and email*
Date:   *commit date*

   *change log*
```

This is the local version. The string in the commit line `971000...9b23` can be used to compare a local copy to the master version on GitHub. Copy the commit string and access GitHub at the following address to see what has been changed:

https://github.com/TheSerapher/php-mpos/compare/YOUR_COMMIT_STRING_HERE...master

This will show all the changes between the local copy and what's available in the repository.

#### Maintenance Mode

Enable the maintenance mode in PHP-MPOS from the web interface (Admin Panel -> Settings). This will notify site users of an update in progress. It is also advised to disable any cronjobs set in the crontab during an update to avoid errors, though during the upgrade crons will be disabled anyway (with error) if any manual steps are required.

### Enable Admin Checks

If you have disabled the first-time setup admin checks, please re-enable them. This way you can make sure you have not overlooked anything that may have changed. We will try to add tests for those things that we deem important whenever we add some changes that may be overlooked by people.

Just set `$config['skip_config_tests'] = true;` to `$config['skip_config_tests'] = false;` and you should all messages again.

## Update

These steps are all performed in the folder which contains CHANGELOG.md.

#### Clean Install

A direct clone on the next branch can perform this by calling:

```
git reset --hard HEAD
git clean -f
git pull
```

This will destroy all local file changes. However new files created, such as a copy of the config file, will be left alone.

#### Upgrade

A direct clone on the next branch can perform this by calling:

```
git stash
git pull
```

This saves any local changes made into the local stash then pulls and applies upgrades similar to a clean install. However if the update is found to be faulty, the previous version of the files can be restored by calling:

```
git stash pop
```

#### SQL Upgrades

During the output of `git pull` there may be new SQL files added to the [sql](https://github.com/TheSerapher/php-mpos/tree/next/sql) folder. These files should be imported into the proper database by entering the containing folder and executing:

```
mysql -uusername -ppassword DATA-BASE-NAME TABLE-NAME < XXX_SQL_DATA_FILE.sql 
```

#### Configuration Upgrades

If there has been a change to the global.inc.dist.php then any in use configuration file may need updating. To identify changes that need be applied use:

```
diff /PATH/TO/global.inc.dist.php /PATH/TO/global.inc.php
```

#### Disable Maintenance

Once the site update is finished, maintenance mode can be disabled. Re-enable crons on the crontab if disabled and check for errors.