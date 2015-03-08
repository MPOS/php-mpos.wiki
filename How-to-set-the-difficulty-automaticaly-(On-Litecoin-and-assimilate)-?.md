# Just find the $config['difficulty'] line on the global.inc.php file and replace by that :

## $config['difficulty'] =  shell_exec ('litecoind -datadir=/home/{your_username}/.litecoin/ getdifficulty');