# Description

We started with the PPS Payout system. It seemed easiest to implement with the underlying shares table structure. We are doing all calculations on the `pushpoold` shares table to avoid overhead of moving shares around into temporary tables.

# Workflow

The basic workflow of this cron:

* Fetch all unaccounted blocks from Database
* Iterate through blocks finding shares between active and last blocks timestamp
* Calculate shares for all users
* Add shares to statistics
* Add proportional payout to transactions
* Archive shares for potential debug review
* Mark block as accounted