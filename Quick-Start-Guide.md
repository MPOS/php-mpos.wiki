# Description

This guide will help you get your mmcfe-ng interface setup including all dependencies and software required.
Please use this as a guide on how get things to work but keep in mind that things change and maybe this Wiki page is outdated and things do not work anymore as expected.

If you intend to follow this quick start guide please ensure you know what you are doing. Basic concepts in Linux like compiling and installing software, configuring Apache and other services should be a no-brainer to you.

This guide is **NOT** taking care of security or any special setups to make this installation secure. You should consider:

* adding a special DB user just for `mmcfe-ng`
 * ensures you are not using root which could break things
* create a new virtual host and point the DocumentRoot towards the public folder
 * This way the cronjobs folder can be locked down and not be available to the website itself
* run all 3rd party services as non-root
 * if one of them has a flaw your root account is not compromised

# Website Footer

When you decide to use `mmcfe-ng` please be so kind and leave the footer intact. You are not the author of the software and should honor those that have worked on it. I don't mind changing the LTC donation address at the bottom, but keep in mind who really wrote this software and would deserve those ;-).

# OS Setup

My base system used in this guide is **Ubuntu Server 12.04 LTS**. During setup I kept most defaults and installed the OpenSSH (for easier access) and LAMP Server groups during software selection. Other software and tools required will be mentioned in this guide.

# Required Tools

In order to get started install some basic tools. Other tools will be installed when needed.

```
apt-get install git
```

# Litecoind

## Requirements

We need to install the dependencies required before we try to compile `litecoind`:

```
apt-get install build-essential libboost-all-dev libcurl4-openssl-dev libdb5.1-dev libdb5.1++-dev
```

## Download

You can grab the latest version from [Litecoin @ Github](https://github.com/litecoin-project/litecoin):

```
cd ~
git clone git://github.com/litecoin-project/litecoin.git
```

## Compile

With the source downloaded and all dependencies installed we can now try to compile `litecoind`:
```
# Change to src folder
cd ~
cd litecoin/src
# Compile litecoind
make -f makefile.unix USE_UPNP=-
# Copy to system path
cp litecoind /usr/bin
```

## Test Network

Now that we have a working executable we can fetch the testnet for Litecoin from Github:

```
cd ~
git clone git://github.com/xrobau/litecoin-testnet-box.git
cd litecoin-testnet-box
make start
```

If everything went well you should now get some information from the RPCs:

```
root@ubuntu-server:~/litecoin-testnet-box# make getinfo
litecoind -datadir=1  getinfo
{
    "version" : 60300,
    "protocolversion" : 60001,
    "walletversion" : 60000,
    "balance" : 0.00000000,
    "blocks" : 0,
    "connections" : 1,
    "proxy" : "",
    "difficulty" : 0.00024414,
    "testnet" : true,
    "keypoololdest" : 1369211361,
    "keypoolsize" : 101,
    "paytxfee" : 0.00000000,
    "mininput" : 0.00010000,
    "errors" : ""
}
litecoind -datadir=2  getinfo
{
    "version" : 60300,
    "protocolversion" : 60001,
    "walletversion" : 60000,
    "balance" : 0.00000000,
    "blocks" : 0,
    "connections" : 1,
    "proxy" : "",
    "difficulty" : 0.00024414,
    "testnet" : true,
    "keypoololdest" : 1369211361,
    "keypoolsize" : 101,
    "paytxfee" : 0.00000000,
    "mininput" : 0.00010000,
    "errors" : ""
}
```

Success! Litecoin is now setup and working properly running on a test network. No actual blocks are calculated here but this is enough for testing purposes later.

# Pushpoold

**NOTE**: Since commonly used mining software now supports stratum, you should consider to *not* run pushpoold. Straum should be your main software running the pool.

## Requirements

Install all depending packages so we are able to compile pushpoold:

```
apt-get install automake libevent-dev libmemcached-dev libjansson-dev libmysqlclient-dev
```

## Download

We need a very specific version of pushpoold to work properly:

``` 
cd ~
git clone git://github.com/ArtForz/pushpool.git
cd pushpool
git checkout tenebrix
```

## Compile

Now with the proper checkout and all dependencies installed we can compile `pushpoold`:

```
cd ~
cd pushpool
./autogen.sh
./configure
make -j2
cp pushpoold /usr/bin
```

## Configure

We will need a proper configuration for `pushpoold` to work with mmcfe-ng and our litecoin testnet. Please use the following file as your `server.json`:

```
{
  # network ports
  "listen" : [
    # HTTP JSON-RPC protocol, port 8337
    { "port" : 8337, "protocol" : "http-json" }
  ],

  # database settings
  "database" : {
    "engine" : "mysql",
    "port" : "3306",
    "name" : "mmcfe_ng_db",
    "username" : "root",
    "password" : "root",
    "sharelog" : true,
    "stmt.pwdb":"SELECT `password` FROM `pool_worker` WHERE `username` = ?",
    "stmt.sharelog":"INSERT INTO shares (rem_host, username, our_result, upstream_result, reason, solution) VALUES (?, ?, ?, ?, ?, ?)"
  },

  # cache settings
  "memcached" : {
    "servers" : [
      { "host" : "127.0.0.1", "port" : 11211 }
    ]
  },

  "pid" : "pushpoold.pid",

  # overrides local hostname detection
  "forcehost" : "localhost",

  "log.requests" : "request.log",
  "log.shares" : "shares.log",

  # the server assumes longpolling (w/ SIGUSR1 called for each blk)
  "longpoll.disable" : false,

  # length of time to cache username/password credentials, in seconds
  "auth.cred_cache.expire" : 75,

  # RPC settings
  "rpc.url" : "http://127.0.0.1:19334",
  "rpc.user" : "testnet",
  "rpc.pass" : "testnet",

  "rpc.target.bits" : 20,

  # allow clients to update the ntime field of their work
  "roll.ntime.disable" : false
}
```

Since we have not imported the database yet pushpoold will silently fail. We will configure the database in the next step and check that everything works at the end.

# Stratum Mining

Recently I have been pointed at stratum-mining for Litecoin. This is rather easy to implement so here a quick start guide if you wish to try it out. `mmcfe-ng` does support stratum, only requirement so far is setting difficulty to 20 in the configuration (which it is by default now).

## Requirements

First we need to install some packages required to run `stratum-mining`:

```
apt-get install python-twisted python-mysqldb python-dev python-setuptools python-memcache python-simplejson
easy_install -U distribute
easy_install stratum
```

## Downloading

We need to fetch `stratum-mining-litecoin` and some additional code for `stratum` implementation in LTC:

```
git clone https://github.com/Tydus/litecoin_scrypt.git
git clone https://github.com/moopless/stratum-mining-litecoin.git

```

That covers the download. Lets go ahead and prepare the software!

## Installation

We need to install `litecoin_scrypt` and `stratum`:

```
cd litecoin_scrypt
python setup.py install
easy_install stratum
```

This will compile and install two librarie that are required to run `stratum-mining-litecoin`.

## Configuration

Now that we have everything installed we can configure `startum-mining` to run with our testnet:

```
cd stratum-mining
cp conf/config_sample.py conf/config.py
vi conf/config.py
```

You will need to adjust some settings for this to work:

```
CENTRAL_WALLET = 'Your_Valid_Bitcoin_or_Litecoin_Address'
[...]
LITECOIN_TRUSTED_HOST = 'localhost'
LITECOIN_TRUSTED_PORT = 19334
LITECOIN_TRUSTED_USER = 'testnet'
LITECOIN_TRUSTED_PASSWORD = 'testnet'
[...]
DB_MYSQL_HOST = 'localhost'
DB_MYSQL_DBNAME = 'mmcfe_ng'
DB_MYSQL_USER = 'root'
DB_MYSQL_PASS = 'root'
[...]
POOL_TARGET = 0.0625
```

You can fetch your wallet address via litecoind inside your testnet checkout:

```
litecoind -datadir=1 getaccountaddress ""
```

Add the resulting address to `CENTRAL_WALLET` and you are good to go.

## Starting stratum-mining

This is the easy part. Change to the `stratum-mining` folder and fire up the service:

```
twistd -ny launcher_demo.tac
```

If you want to run it in the background you can remove the `-ny` and replace it with `-y`:

```
twistd -y launcher_demo.tac
```

## Special Notes

When running stratum-mining I noticed that stratum and pushpoold use different settings. @pooler was nice enough to explain it to me in detail:

`pushpoold` uses a target bits terminology and stratum a difficulty setting. These are different. When running `pushpoold` at a target bit of 20 you will match the default setting of 16 in `startum-mining`. This will ensure that hashrates on `mmcfe-ng` match up! If you'd think you could set `pushpoold` to 16 and match it with stratum you will be off.

He devised a formula that can be used to change `startum` difficulty and match `pushpoold` and `mmcfe-ng` to it:

`(stratum diff) ~= 2^((target bits in pushpool) - 16)`

So if you change your stratum dWhen running stratum-mining I noticed that stratum and pushpoold use different settings. @pooler was nice enough to explain it to me in detail:

pushpoold uses a target bits terminology and stratum a difficulty setting. These are different. When running pushpoold at a target bit of 20 you will match the default setting of 16 in startum-mining. This will ensure that hashrates on mmcfe-ng match up! If you'd think you could set pushpoold to 16 and match it with stratum you will be off.

He devised a formula that can be used to adjust `stratum` to match the difficulty used in `mmcfe-ng` (and `pushpoold`:

(stratum diff) ~= 2^((target bits in pushpool) - 16)

Example, you are running `mmcfe-ng` and `pushpoold` with a setting of `20`:

`16 ~= 2^(20 - 16)`

Add the resulting `16` as the `POOL_TARGET` in the stratum configuration.

# mmcfe-ng

## Requirements

We need to install some additional software to ensure `mmcfe-ng` will work as expected:

```
apt-get install memcached php5-memcached php5-mysqlnd php5-curl
apachectl stop; sleep 2; apachectl start
```

## Download

Fetch the latest version of `mmcfe-ng`:

```
# We move into the default webroot of Ubuntu
cd /var/www
git clone git://github.com/TheSerapher/php-mmcfe-ng.git mmcfe-ng
cd mmcfe-ng
git checkout next
```

## Database Setup

During server installation MySQL was installed by using the `LAMP Server` group. This also setup a password for your `root` user. Use this password now to create the database and import the structure:

```
cd /var/www/mmcfe-ng
# Create database
mysql -p -e "create database mmcfe_ng_db"
# Import strcuture
cat sql/*.sql | mysql -p mmcfe_ng_db
```

## Configuration

### Folder Permissions
First, give proper permissions to our compiled templates and caching folder. This example shows the procedure in *Ubuntu*, other distributions may vary (*apache* in *CentOS*, *httpd* in others). Ensure to give the service user access that will be executing the scripts!

```
cd /var/www/mmcfe-ng
chown www-data public/templates/compile public/templates/cache
```

### Main Configuration
We need to configure the project to work on our newly installed server:

```
cd /var/www/mmcfe-ng
cp public/include/config/global.inc.dist.php public/include/config/global.inc.php
```

Now edit the configuration file and adjust the settings to match your database and litecoin RPC Client:

```
$config['db']['host'] = 'localhost';
$config['db']['user'] = 'root';
$config['db']['pass'] = 'root';
$config['db']['port'] = 3306;
$config['db']['name'] = 'mmcfe_ng_db';
[...]
$config['wallet']['type'] = 'http';
$config['wallet']['host'] = 'localhost:19334';
$config['wallet']['username'] = 'testnet';
$config['wallet']['password'] = 'testnet';
```

Now everything is setup and we should be able to test things.

# Testing

## Pushpoold
Lets start up a `pushpoold` service using the previously described `server.json` file:

```
pushpoold -D 2 -E -F -c /path/to/server.json
```

This runs `pushpoold` in debug mode without forking into the background. If this works fine you can try running it without the `-D 2 -E -F` options so it runs as a service.

## mmcfe-ng

Open your browser and head over to `mmcfe-ng` on your server `http://<yourserverIP>/mmcfe-ng/

You should be greeted with the homepage. Create a new account on the registration page and add a new worker!

## Test the Pool

Now with everything in place and running you can fire up a miner of your choice and test if shares are committed:

```
minerd -o http://<yourserverIP>:8337 -O YourAccount.worker:WorkerPassword -t 1
```

If all went well you should see this:

```
minerd -o http://localhost:8336 -O DummyUser.test:test -t 1
[2013-05-22 11:01:20] 1 miner threads started, using 'scrypt' algorithm.
[2013-05-22 11:01:20] Long-polling activated for http://localhost:8336/LP
[2013-05-22 11:01:21] thread 0: 4104 hashes, 6.38 khash/s
[2013-05-22 11:01:34] thread 0: 137208 hashes, 10.85 khash/s
[2013-05-22 11:01:34] accepted: 1/1 (100.00%), 10.85 khash/s (yay!!!)
[2013-05-22 11:01:34] LONGPOLL detected new block
[2013-05-22 11:01:34] thread 0: 288 hashes, 10.66 khash/s
```

Please test the same with `cgminer` or a similar tool supporting stratum on port `3333`, the default port opened by the configuration in `stratum-mining`.

Now with shares being committed and new blocks being generated in our test network head to the webinterface and your stats should be updated!

# Cronjobs

`mmcfe-ng` comes with a few cronjobs that are part of the backend. Please set the up according to regular cron guides. `mmcfe-ng` comes with a wrapper script that will run all crons for you. It is called `run-cron.sh` and can be found in the cronjobs folder. Adjust this script to suit your needs, then add it to your cron service.

For testing purposes you can also run them from command line:

```
cd /var/www/mmcfe-ng/cronjobs
./run-crons.sh
```

If working properly you should see something like this:

```
Blockhash		Height	Amount	Confirmations	Diff		Time			Status
125ab050db047bd...	1	50	1		0.00024414	2013-05-22 11:01:34	Added

ID	Height	Time		Shares	Finder		Share ID	Prev Share		Status
1	1	1369213294	1	DummyUser	1		0		OK

ID	Username	Valid	Invalid	Percentage	Payout		Donation	Fee		Status
1	DummyUser	1	0	100.00000000	50.00000000	0.00000000	0		OK
------------------------------------------------------------------------

ID	Blockhash	Confirmations	
1	125ab050db047bdb550fd085cfa57e77824cb4070eaac7a377f09c5a24b6e0e0	1 -> 1	SKIPPED

No user has configured their AP > 0
Running updates
```

# Conclusion

Congratulations! You have now a running instance of `mmcfe-ng` to test with! Please consider donating if you like my work and find this guide helpful!