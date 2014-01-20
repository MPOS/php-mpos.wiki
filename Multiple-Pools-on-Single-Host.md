If you plan to run more than a single pool on your host, please ensure that

* You have setup proper cronjobs for each pool
* You have setup different memcache key prefixes in your configuration files

Keep in mind that:

* MPOS does not support multiple pools with a single sign-on database
* MPOS does not support merged mining

Tickets regarding those issues will close since it's not a planned feature at the moment.