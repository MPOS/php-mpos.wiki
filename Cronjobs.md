**THIS IS A WORK IN PROGRESS AND WILL BE EXPANDED AS NEEDED**
# Description

While going through the existing mmcfe projects crons I noticed that I had absolutely no idea what was going on in the backend. Since we ran into some issues with crons failing and having to do payouts by hand I decided to re-write the crons. The resulting structure shall be documented here (and reference to in the README).

# Basic Crons

This project consists of the following basic crons working together to run all required tasks in the Backend:

* findblock [merged to [next](https://github.com/TheSerapher/php-mmcfe-ng/tree/next)]
* sharecounter [in branch [sharecounter-cron](https://github.com/TheSerapher/php-mmcfe-ng/tree/sharecounter-cron)]
* ledger [in branch [ledger-cron](https://github.com/TheSerapher/php-mmcfe-ng/tree/ledger-cron)]
* [...]

We are currently aiming for these cron to run independently of each other with no specific runtime order to update frequency. This might change in the future.

## findblock

This cron runs periodically and fetches the last transactions since our last found block from the Litecoin RPC Server. This is already a good improvement compared to the old cron which was limited to the last 240 transactions. Our [approach](https://github.com/TheSerapher/php-mmcfe-ng/blob/next/cronjobs/findblock.php#L31) was slightly different. We fetch the last block stored to database and start listing _all_ transactions since then. This will speed up the RPC itself as well as remove the overhead in the resulting PHP array that we need to parse.

Once we have found a new block, no matter in what state it is, we store it into our database for later use.

## sharecounter

We are dealing with our raw shares table to calculate each others valid and invalid shares, their percentage towards our round shares and their estimated payout. As you can see this is a simple PPLS system. We decided to go for this since it seemed easiest to implement with the limited time we had available.

This cron fetches all unaccounted blocks from the database and searches for shares that are matched to the block. While looking at the shares table we decided to go with the timestamp column to ensure shares are matched against a block. We take our blocks timestamp and the previous blocks timestamp and search for shares in the table between those two. This should result in all shares that were calculated for this block. While doing so we also look up the upstream accepted share which resolved the block. The block will be updated accordingly to hold the finders ID.

Once our shares are calculated we add an entry to our ledger for each users earnings. These are added as unconfirmed by default and will be updates by another cronjob once a block has reached the required confirmations count.

## ledger

Once we have confirmed a block we update the ledgers to credit the users the appropriate amounts. As the ledger entries were already inserted we simply update the rows that are now confirmed.

# Conclusion

We have some crons running already and others are still missing. This is an ongoing project and new crons will be added or existing ones improved as need be. If you read through our code and have ideas how to improve it or even add your own please let us know.